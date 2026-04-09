Este plan detalla la creación de un pipeline de CI/CD automatizado a través de los nuevos repositorios de GitHub para el proyecto **OBFSSB** (Digital Onboarding & Banking Framework). El objetivo es permitir un despliegue sin fricciones desde el push de código hasta el entorno de Pre-QA.

## Revisión del Usuario Requerida

> [!IMPORTANT]
> Para implementar esto, deberá configurar los siguientes **GitHub Actions Secrets** en su organización o repositorios individuales:
> - `GHCR_PAT`: Un Token de Acceso Personal (PAT) con permisos `repo`, `write:packages` y `workflow`.
> - `SSH_HOST`: La IP o nombre de host de su servidor de Pre-QA.
> - `SSH_USER`: El nombre de usuario para el acceso SSH (ej. `ubuntu` o `root`).
> - `SSH_PRIVATE_KEY`: La clave privada RSA/Ed25519 para la autenticación.

## Cambios Propuestos

### 1. [NUEVO] obf-shared-lib (`.github/workflows/publish-lib.yml`)
Compila y publica las librerías Java comunes en GitHub Packages (Maven) bajo el namespace `obfssb`.

### 2. [NUEVO] obf-backend-services (`.github/workflows/pipeline.yml`)
- Configura JDK 21.
- Se autentica con GitHub Packages para obtener `obf-shared-lib`.
- Construye imágenes Docker para los microservicios: `bff-onboarding`, `ms-document`, `ms-identity`, `ms-account`, `ms-risk`, `ms-admin`.
- Sube las imágenes al GitHub Container Registry (GHCR) como `ghcr.io/sifv3-org/obfssb-*`.
- Dispara un `repository_dispatch` hacia `obf-core-infra`.

### 3. [NUEVO] obf-frontend-apps (`.github/workflows/pipeline.yml`)
- Configura Node 20.
- Compila los assets de producción de Angular para: `onboarding-web` y `backoffice-web`.
- Los empaqueta en imágenes Docker de NGINX.
- Sube las imágenes a GHCR.
- Dispara un `repository_dispatch` hacia `obf-core-infra`.

### 4. [NUEVO] obf-core-infra (`.github/workflows/deploy.yml`)
- Escucha el evento `deploy-preqa`.
- Utiliza `appleboy/ssh-action` para conectarse al servidor.
- Ejecuta `deploy-atomic.sh` corregido para reflejar el nuevo nombre **OBFSSB**.

---

## Procedimiento Operativo para los Equipos de Desarrollo

### 1. Desarrollo y Push
Los desarrolladores envían cambios a la rama `develop` de sus respectivos repositorios.

### 2. Automatización (CI)
GitHub Actions compila el código, ejecuta tests (si existen) y genera una nueva imagen Docker etiquetada como `latest` (o por versión/commit).

### 3. Orquestación (CD)
Una vez la imagen está en el registro (GHCR), el repositorio de infraestructura recibe una notificación y se conecta al servidor mediante SSH para aplicar los cambios de forma atómica.

---

## Detalles Técnicos del Despliegue

| Componente | Imagen GHCR (Propuesta) |
| :--- | :--- |
| **Backend Core** | `ghcr.io/sifv3-org/obfssb-backend:latest` |
| **Document MS** | `ghcr.io/sifv3-org/obfssb-ms-document:latest` |
| **Identity MS** | `ghcr.io/sifv3-org/obfssb-ms-identity:latest` |
| **Web Portal** | `ghcr.io/sifv3-org/obfssb-frontend-web:latest` |

## Plan de Verificación

### Pruebas Automatizadas
- Validación de sintaxis YAML.
- Test de conexión SSH usando los secretos configurados.

### Verificación Manual
1. Ejecución manual del workflow de Backend.
2. Confirmación de pull exitoso en el servidor de Pre-QA.
3. Revisión de salud del sistema mediante `./check-health.sh`.
