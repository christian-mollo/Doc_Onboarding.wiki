Este documento detalla la arquitectura, el flujo de trabajo y los procedimientos operativos del mecanismo de Integración y Despliegue Continuo (CI/CD) diseñado para el ecosistema **OBFSSB** (Digital Onboarding & Banking Framework).

---

## 1. Visión General de la Arquitectura

El sistema de CI/CD de OBFSSB está diseñado bajo una arquitectura de **Orquestación Desacoplada**. Los repositorios de código (Backend/Frontend) se encargan de la "Integración" (Build & Push), mientras que el repositorio de infraestructura centraliza el "Despliegue" (Remote Execution).

### Componentes del Ecosistema:
*   **obf-shared-lib:** Librerías base compartidas (Seguridad, Modelos, Utils).
*   **obf-backend-services:** Monorepo de microservicios Java 21 / Spring Boot 3.4+.
*   **obf-frontend-apps:** Aplicaciones Angular 20 (Client Onboarding & Backoffice Admin).
*   **obf-core-infra:** Definiciones de Docker Compose, configuraciones de red, seguridad y monitoreo.

---

## 2. Diagrama de Flujo del CI/CD

El siguiente diagrama ilustra el flujo desde que un desarrollador realiza un `push` hasta que el cambio está operativo en el servidor de Pre-QA.

```mermaid
graph TD
    %% Repositorios de Código
    subgraph "Capas de Desarrollo"
        Lib[obf-shared-lib] -->|Maven Deploy| GHP[GitHub Packages]
        BE[obf-backend-services] -->|Docker Build| GHCR[GitHub Container Registry]
        FE[obf-frontend-apps] -->|Docker Build| GHCR
    end

    %% Eventos y Orquestación
    subgraph "Orquestación de GitHub Actions"
        BE -.->|Repository Dispatch| InfraRepo[obf-core-infra]
        FE -.->|Repository Dispatch| InfraRepo
        GHP -.->|Dependency| BE
    end

    %% Despliegue
    subgraph "Infraestructura Pre-QA (Rocky Linux)"
        InfraRepo -->|SSH Connection| SSH[appleboy/ssh-action]
        SSH -->|Run| Atomic[deploy-atomic.sh]
        Atomic -->|Pull| GHCR
        Atomic -->|Restart| Stack[Docker Compose Stack]
    end

    style InfraRepo fill:#f96,stroke:#333,stroke-width:2px
    style Stack fill:#00ff00,stroke:#333,stroke-width:2px
```

---

## 3. Detalle de los Pipeline (Workflows)

### 3.1. Publicación de Librerías (`publish-lib.yml`)
*   **Trigger:** Push a `main` o `develop`.
*   **Acción:** Compila el proyecto con Maven y despliega el `.jar` en GitHub Packages.
*   **Importante:** Proporciona la base de dependencias para los microservicios, asegurando consistencia en modelos de datos.

### 3.2. Pipeline de Microservicios (`backend-pipeline.yml`)
*   **Estrategia:** Matriz de construcción paralela para los servicios `bff-onboarding`, `ms-document`, `ms-identity`, `ms-account`, `ms-risk`, `ms-admin`.
*   **Proceso:** Construcción de imagen Docker -> Push a GHCR -> Notificación a Infra.

### 3.3. Pipeline de Aplicaciones Web (`frontend-pipeline.yml`)
*   **Tecnología:** Node 20 + Angular CLI.
*   **Proceso:** `npm run build --configuration=production` -> Empaquetado en NGINX -> Push a GHCR -> Notificación a Infra.

### 3.4. Orquestador de Despliegue (`infra-deploy.yml`)
*   **Trigger:** Evento `repository_dispatch` (deploy-preqa).
*   **Método:** Conexión SSH segura hacia el host de Pre-QA.
*   **Script Atómico:** Ejecuta `./scripts/deploy-atomic.sh`, el cual realiza:
    1.  Login en GHCR.
    2.  `docker compose pull`.
    3.  `docker compose up -d` (Reemplazo no disruptivo).
    4.  Limpieza de imágenes antiguas (`prune`).

---

## 4. Configuración del Entorno (Secrets)

Para la ejecución exitosa de los pipelines, se requieren los siguientes secretos configurados en GitHub (Organization level preferido):

| Secret | Descripción | Ámbito |
| :--- | :--- | :--- |
| **GHCR_PAT** | Personal Access Token con permisos `repo` y `write:packages`. | Todos los repos. |
| **SSH_HOST** | Dirección IP o Hostname del servidor Pre-QA (ej. 172.16.32.106). | obf-core-infra |
| **SSH_USER** | Usuario con permisos de Docker en el servidor (ej. root/ci-user). | obf-core-infra |
| **SSH_PRIVATE_KEY** | Clave privada SSH para el login automático. | obf-core-infra |

---

## 5. Matriz de Contenedores SIF-PREQA

El stack final desplegado se compone de los siguientes servicios auditados:

| Categoría | Contenedores |
| :--- | :--- |
| **Core Services** | `sif-bff-onboarding`, `sif-ms-identity`, `sif-ms-onboarding` |
| **Support MS** | `sif-ms-document`, `sif-ms-account`, `sif-ms-risk`, `sif-ms-admin` |
| **Data & Messaging** | `sif-db-master` (Postgres), `sif-kafka-master`, `sif-cache` (Redis) |
| **Frontend** | `sif-onboarding-web`, `sif-backoffice-web` |
| **Edge & Sec** | `sif-gateway-v1` (NGINX), `sif-iam-master` (Keycloak) |

---

## 6. Procedimientos Administrativos

### Verificación de Salud
Después de cada despliegue automático, el desarrollador puede verificar el estado mediante:
1.  **GitHub Actions Tab:** Ver el check verde en el workflow de Infra.
2.  **Health Check Script:** Ejecutar `./check-health.sh` desde la terminal del servidor para ver el estado de los 15 servicios.

### Rollback (Reversión)
Si una nueva versión es inestable, se puede realizar un rollback manual ejecutando el workflow de `obf-core-infra` seleccionando manualmente el tag/imagen de la versión anterior estable.

---
> **Documento generado por Antigravity AI para el proyecto OBFSSB.**  
> **Versión:** 1.0.0  
> **Fecha:** 2026-04-09
