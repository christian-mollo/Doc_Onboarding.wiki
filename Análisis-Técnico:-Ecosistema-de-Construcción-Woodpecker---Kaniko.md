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

## 3. Diagrama de Funcionamiento

El siguiente diagrama ilustra cómo Woodpecker gestiona la construcción sin comprometer la seguridad del servidor Rocku Linux.

```mermaid
sequenceDiagram
    participant Dev as Desarrollador
    participant GH as GitHub Repo
    participant WP as Woodpecker CI
    participant KN as Contenedor Kaniko
    participant GHCR as GitHub Container Registry

    Dev->>GH: Git Push (Código)
    GH-->>WP: Webhook Trigger
    Note over WP: Orquesta el Pipeline
    WP->>KN: Instancia Contenedor Kaniko
    Note over KN: Ejecuta en Espacio de Usuario
    Note over KN: SIN socket /var/run/docker.sock
    KN->>KN: Extrae Sistema de Archivos
    KN->>KN: Ejecuta Dockerfile (Snapshotting)
    KN->>KN: Comprime Capas
    KN->>GHCR: Push Imagen Final (HTTPS)
    GHCR-->>Dev: Imagen Lista para Despliegue
```

---

## 4. Por qué es mejor que Docker Hub

1.  **Seguridad Bancaria (Zero Trust):** En una entidad financiera, no se permiten procesos con `root` en el sistema operativo real. Kaniko resuelve esto ejecutando todo el proceso de "build" como un proceso de usuario normal.
2.  **Auditabilidad:** Woodpecker mantiene logs detallados de cada capa construida en nuestro propio servidor, permitiendo auditorías forenses sin depender de logs de terceros.
3.  **Independencia de Red:** La construcción ocurre en nuestra red pre-qa, evitando latencias de subida de archivos pesados hacia nubes públicas durante la fase de desarrollo.
4.  **Optimización de Capas:** Kaniko utiliza un sistema de snapshots que detecta cambios exactos en el sistema de archivos, haciendo las construcciones más rápidas en el monorepo.

---
> **Documento de Arquitectura de Seguridad - OBFSSB**  
> **Área:** DevOps & Infrastructure  
> **Fecha:** 2026-04-13