Este documento detalla la justificación técnica detrás de la elección de **Woodpecker CI** y **Kaniko** para el proyecto **OBFSSB**, comparándolo con soluciones comerciales como Docker Hub y explicando por qué es la arquitectura superior para una entidad financiera.

---

## 1. El Problema: Seguridad en Ambientes Financieros

Tradicionalmente, la construcción de imágenes Docker (como se hace en Docker Hub o Jenkins) requiere acceso al **Docker Socket** (`/var/run/docker.sock`) o ejecutar el contenedor en **Modo Privilegiado**.

### Riesgos de la arquitectura tradicional:
*   **Escape de Contenedor:** Si un atacante compromete el pipeline, el acceso al socket le da control total sobre el servidor host.
*   **Inelegibilidad en Cloud:** Muchos proveedores de nube y orquestadores (K8s) prohíben el modo privilegiado por seguridad.
*   **Privacidad:** Usar Docker Hub implica que el código y secretos viajan a nubes de terceros (SaaS).

---

## 2. La Solución OBFSSB: Woodpecker + Kaniko

Hemos implementado un modelo de **"Construcción Soberana y Sin Privilegios"**.

### ¿Qué es Kaniko?
Es una herramienta diseñada por Google para construir imágenes Docker dentro de un contenedor o clúster de Kubernetes **sin necesidad de un demonio Docker**.

### Ventajas Clave sobre Docker Hub:

| Característica | Docker Hub / Jenkins (DinD) | OBFSSB (Woodpecker + Kaniko) |
| :--- | :--- | :--- |
| **Seguridad** | Requiere privilegios (Dinero/Sock). | **Daemonless (Seguridad total)**. |
| **Aislamiento** | Acceso al Kernel compartido. | **Espacio de usuario aislado**. |
| **Costo** | Basado en suscripción/minutos. | **Auto-alojado (Costo Cero)**. |
| **Privacidad** | Datos en nube pública (SaaS). | **Infraestructura Privada (On-Premise)**. |
| **Soberanía** | Dependencia de terceros. | **Control total del ciclo de vida**. |

---

## 3. Diagrama de Flujo de Ciclo Completo (Build & Deploy)

El siguiente diagrama ilustra el flujo integral: desde que el código es enviado, pasando por la construcción segura en espacio de usuario, hasta el despliegue atómico donde la UI/UX queda disponible para el usuario final.

```mermaid
sequenceDiagram
    participant Dev as Desarrollador
    participant GH as GitHub Repo
    participant WP as Woodpecker CI
    participant KN as Contenedor Kaniko
    participant GHCR as GitHub Container Registry
    participant SRV as Servidor Pre-QA (106)
    participant UX as Usuario Final (UI/UX)

    Dev->>GH: Git Push (Código Frontend/Backend)
    GH-->>WP: Webhook Trigger
    
    rect rgb(200, 230, 255)
    Note over WP, KN: Fase de Construcción Segura
    WP->>KN: Instancia Contenedor Kaniko
    KN->>KN: Build Context (Sin Socket Docker)
    KN->>GHCR: Push Imagen Final (HTTPS)
    end

    rect rgb(215, 255, 215)
    Note over WP, SRV: Fase de Despliegue Atómico
    WP->>SRV: Comando SSH (deploy-atomic.sh)
    SRV->>GHCR: Docker Pull (Nueva Imagen)
    SRV->>SRV: Re-crear Contenedores (Compose)
    SRV-->>WP: Despliegue Exitoso
    end

    UX->>SRV: Acceso vía Browser
    SRV-->>UX: Renderizado de UI/UX (Angular)
```

---

## 4. El Ciclo de Vida de la UI/UX en OBFSSB

Para que el usuario final vea los cambios en la interfaz, el sistema realiza tres pasos críticos post-construcción:

1.  **Notificación de Infraestructura:** Una vez que Kaniko confirma que la imagen de la UI está en GHCR, el pipeline notifica al orquestador de infraestructura.
2.  **Despliegue Atómico SSH:** El sistema se conecta al servidor Rocky Linux (`172.16.32.106`) y ejecuta un script de despliegue que asegura que no haya tiempo de inactividad mientras se actualiza el contenedor de Nginx.
3.  **Entrega UX (Edge):** El servidor Nginx dentro del contenedor sirve los archivos estáticos de Angular 20, permitiendo que el usuario interactúe con la nueva funcionalidad de inmediato.

---

## 5. Por qué es mejor que Docker Hub

1.  **Seguridad Bancaria (Zero Trust):** En una entidad financiera, no se permiten procesos con `root` en el sistema operativo real. Kaniko resuelve esto ejecutando todo el proceso de "build" como un proceso de usuario normal.
2.  **Auditabilidad:** Woodpecker mantiene logs detallados de cada capa construida en nuestro propio servidor, permitiendo auditorías forenses sin depender de logs de terceros.
3.  **Independencia de Red:** La construcción ocurre en nuestra red pre-qa, evitando latencias de subida de archivos pesados hacia nubes públicas durante la fase de desarrollo.
4.  **Optimización de Capas:** Kaniko utiliza un sistema de snapshots que detecta cambios exactos en el sistema de archivos, haciendo las construcciones más rápidas en el monorepo.

---
> **Documento de Arquitectura de Seguridad - OBFSSB**  
> **Área:** DevOps & Infrastructure  
> **Fecha:** 2026-04-13
