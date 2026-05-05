**Versión:** 2.1.0  
**Fecha:** 2026-05-05  
**Servidor Host:** 172.16.32.106 (Rocky Linux)  
**Dominio Principal:** `dev-bfo.intersoftfintechservices.com`

---

## 1. Topología de Red Docker (Subredes)

El sistema utiliza 4 redes bridge dedicadas para aislar el tráfico según su criticidad.

| Red Docker | Rango IP (Subnet) | Propósito |
| :--- | :--- | :--- |
| **obf_frontend-net** | `172.26.0.0/24` | Tráfico público, Gateway y Herramientas Admin. |
| **obf_backend-net** | `172.24.0.0/24` | Comunicación entre BFFs y Microservicios. |
| **obf_data-net** | `172.25.0.0/24` | Acceso a Bases de Datos, Kafka y Redis. |
| **obf_monitoring-net** | `172.23.0.0/24` | Tráfico de métricas y telemetría. |

---

## 2. Inventario Detallado de Contenedores

### 🌐 Capa de Acceso (Frontend & Gateway)
| Contenedor | IP Interna | Puerto | Descripción Funcional |
| :--- | :--- | :--- | :--- |
| **obf-gateway-v1** | `172.26.0.8` | 80/443 | **Punto de Entrada Único**: NGINX configurado como Reverse Proxy y terminación SSL. |
| **obf-onboarding-web**| `172.26.0.4` | 80 | **Portal del Cliente**: Aplicación Angular para el flujo de alta de usuarios. |
| **obf-backoffice-web**| `172.26.0.2` | 80 | **Panel Administrativo**: Gestión y auditoría de procesos de onboarding. |

### ⚙️ Capa de Aplicación (Microservicios)
| Contenedor | IP Interna | Puerto | Descripción Funcional |
| :--- | :--- | :--- | :--- |
| **obf-bff-onboarding**| `172.24.0.6` | 8080 | **Orquestador**: Backend For Frontend que coordina las llamadas a microservicios. |
| **obf-ms-identity** | `172.25.0.11` | 8080 | **Identidad**: Verificación OCR y validación biométrica de documentos. |
| **obf-ms-onboarding** | `172.25.0.13` | 8080 | **Core**: Motor de estados y persistencia del proceso de alta digital. |
| **obf-ms-account** | `172.25.0.3` | 8080 | **Cuentas**: Generación de números de cuenta e integración con Core Bancario. |
| **obf-ms-document** | `172.25.0.2` | 8080 | **Documentos**: Generación de PDFs y gestión de firma digital. |
| **obf-ms-communication**| `172.25.0.12` | 8080 | **Notificaciones**: Envío de OTP (SMS/Email) y alertas del sistema. |
| **obf-ms-risk** | `172.25.0.5` | 8080 | **Cumplimiento**: Evaluación de riesgos (PEP, Listas Negras). |
| **obf-ms-audit** | `172.25.0.10` | 8080 | **Auditoría**: Trazabilidad completa de eventos de negocio y logs técnicos. |

### 📊 Capa de Datos e Infraestructura
| Contenedor | IP Interna | Puerto | Descripción Funcional |
| :--- | :--- | :--- | :--- |
| **obf-db-master** | `172.25.0.7` | 5432 | **PostgreSQL**: Base de datos relacional principal (v17). |
| **obf-kafka-master** | `172.25.0.9` | 9092 | **Kafka**: Broker de mensajería para arquitectura dirigida por eventos. |
| **obf-cache** | `172.25.0.6` | 6379 | **Redis**: Almacenamiento rápido para OTPs y sesiones efímeras. |
| **obf-iam-master** | `172.26.0.7` | 8080 | **Keycloak**: Gestión de identidad y control de acceso (OAuth2/OIDC). |

---

## 3. Herramientas de Administración y Monitoreo

| Herramienta | URL de Acceso | Descripción |
| :--- | :--- | :--- |
| **Grafana** | `/grafana` | Visualización de métricas de rendimiento y salud de microservicios. |
| **Prometheus** | `/prometheus` | Motor de recolección de métricas y alertas. |
| **pgAdmin** | `/pgadmin` | Consola de gestión para la base de datos PostgreSQL. |
| **Kafka UI** | `/kafka-ui` | Interfaz gráfica para inspeccionar tópicos y mensajes de Kafka. |

---

## 4. Diagrama de Red (Mermaid)
```mermaid
graph LR
    subgraph "External"
        Internet((Internet)) -->|443| GW[Gateway NGINX]
    end

    subgraph "obf_frontend-net (172.26.0.x)"
        GW --> ONB[Onboarding Web]
        GW --> BO[Backoffice Web]
        GW --> IAM[Keycloak IAM]
    end

    subgraph "obf_backend-net (172.24.0.x)"
        ONB --> BFF[BFF Onboarding]
        BFF --> MS_ID[MS Identity]
        BFF --> MS_ONB[MS Onboarding]
    end

    subgraph "obf_data-net (172.25.0.x)"
        MS_ONB --> DB[(Postgres DB)]
        MS_ONB --> KFK{Kafka Broker}
        MS_ONB --> RDS((Redis Cache))
    end
```

---
> **Documento de Auditoría Técnica**  
> Elaborado por Christian Mollo [EMAIL_ADDRESS] Scandinavian - Scandinavian Digital Onboarding Lab.
