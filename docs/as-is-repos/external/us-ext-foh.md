# us-ext-foh — Adaptador Legacy de Servicios Core

> **Fecha:** 2026-03-10
> **Capa:** Servicio Externo | **Complejidad:** Muy Alta (Legacy)
> **Referencia:** [Guia Tecnica AS-IS](../../technical-guide-as-is.md) — Seccion 5.4.1
> **⚠️ ALERTA: Java 1.8 + Spring Boot 2.3.12 — UNICO servicio legacy del ecosistema**

---

## 1. Identidad del Servicio

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-ext-foh` |
| **groupId** | `pe.indigital.tunki` |
| **Spring Boot** | **2.3.12** ⚠️ |
| **Java** | **1.8** ⚠️ |
| **Servidor Web** | **Jetty** (no Tomcat) |
| **Puerto** | 8080 |
| **Virtual Threads** | **No** (incompatible con Java 1.8) |
| **Circuit Breaker** | No |
| **Base Path** | `/foh` |
| **Foundation Lib** | Retrofit/OkHttp (no usa Foundation lib) |
| **Archivos Java** | 172 |
| **Controllers** | 3 |
| **Clases @Service** | 14+ |
| **Spring Cloud** | Greenwich |

---

## 2. Proposito y Contexto de Negocio

Es el **adaptador legacy critico** que conecta el ecosistema Tunki TOH con **9 servicios core internos** de Financiera OH. Funciona como un **proxy/adapter centralizado** donde cada core service tiene su propio sub-paquete de proxy.

**Razon de existencia historica:** Originalmente, los servicios core no estaban estandarizados. us-ext-foh abstraia las diferencias de cada core service detras de una interfaz unificada. Con la evolucion de los core services, esta capa de abstraccion ya no es necesaria.

**Posicion en el User Journey:** No es visible para el usuario final. Funciona como infraestructura interna que procesa eventos asincronos (Pub/Sub) relacionados con:
- Cash-out incorporations (retiros de efectivo)
- Notificaciones de transacciones
- Interoperabilidad con otras entidades

**Este servicio es el de MAYOR RIESGO para la migracion** porque Java 1.8 es incompatible con Java 21+.

---

## 3. Arquitectura Interna

### 3.1 Estructura de Paquetes

```
pe.indigital.tunki.ext/
├── config/
│   ├── logger/               # Configuracion de logging
│   ├── queue/                # GCP Pub/Sub subscribers
│   │   ├── incorporate/      # Cash-out incorporation queues
│   │   └── interoperability/ # Interop queues (CCE transfers)
│   ├── redis/                # Redis Jedis configuration
│   ├── retrofit/             # Retrofit HTTP client config
│   └── web/                  # Web/Jetty config
├── foh/
│   ├── business/
│   │   ├── domain/           # Modelos de negocio core
│   │   ├── input/            # DTOs de entrada
│   │   └── output/           # DTOs de salida
│   ├── controller/
│   │   ├── request/          # Request objects
│   │   └── response/         # Response objects
│   │   ├── CashOutController.java
│   │   ├── MonitorController.java
│   │   └── NotificationRestAdapter.java
│   └── services/
│       ├── proxy/            # ⭐ 11 proxy packages (1 por core service)
│       │   ├── account/      # → us-core-account
│       │   ├── card/         # → us-core-account (sub-recurso)
│       │   ├── commerce/     # → us-core-commerce
│       │   ├── component_cache/ # → us-component-cache
│       │   ├── customer/     # → us-core-customer
│       │   ├── notification/ # → us-component-notification
│       │   ├── operation/    # → us-core-operation
│       │   ├── profile/      # → us-ux-customer-profile
│       │   ├── transaction/  # → us-core-operation (sub-recurso)
│       │   ├── user/         # → us-core-user
│       │   └── worker/       # → us-core-worker
│       └── queue/            # Handlers de mensajes Pub/Sub
│           ├── incorporate/  # Cash-out incorporation handlers
│           └── interoperability/ # CCE transfer handlers
└── util/
    ├── constants/            # Constantes del negocio
    └── exception/            # Excepciones personalizadas
```

### 3.2 Patron Proxy/Adapter

Cada core service tiene su propio proxy package con:
- `*RestClientAdapter.java` — Implementacion del proxy HTTP (Retrofit)
- `*RestClient.java` — Interfaz Retrofit (declarativa)
- DTOs de request/response especificos del core service

---

## 4. Diagrama de Flujo en el Ecosistema

::: mermaid
graph TB
    subgraph ext ["us-ext-foh (Java 1.8 / SB 2.3)"]
        CTRL1["CashOutController"]
        CTRL2["NotificationRestAdapter"]
        CTRL3["MonitorController"]

        subgraph proxies ["11 Proxy Adapters"]
            P_ACC["AccountProxy"]
            P_CARD["CardProxy"]
            P_COMM["CommerceProxy"]
            P_CACHE["CacheProxy"]
            P_CUST["CustomerProxy"]
            P_NOTIF["NotificationProxy"]
            P_OPS["OperationProxy"]
            P_PROF["ProfileProxy"]
            P_TXN["TransactionProxy"]
            P_USER["UserProxy"]
            P_WORK["WorkerProxy"]
        end

        subgraph queues ["Pub/Sub Handlers"]
            Q1["IncorporateHandler"]
            Q2["InteropHandler"]
        end
    end

    subgraph core ["9 Core Services"]
        CS1["us-core-customer"]
        CS2["us-core-account"]
        CS3["us-core-operation"]
        CS4["us-core-user"]
        CS5["us-core-worker"]
        CS6["us-core-commerce"]
        CS7["us-component-notification"]
        CS8["us-component-cache"]
        CS9["us-ux-customer-profile"]
    end

    PUBSUB["☁️ GCP Pub/Sub"]

    P_CUST --> CS1
    P_ACC & P_CARD --> CS2
    P_OPS & P_TXN --> CS3
    P_USER --> CS4
    P_WORK --> CS5
    P_COMM --> CS6
    P_NOTIF --> CS7
    P_CACHE --> CS8
    P_PROF --> CS9

    PUBSUB -->|"Subscriptions"| Q1 & Q2
    Q1 & Q2 -->|"Publish"| PUBSUB

    style ext fill:#ff6b6b,stroke:#e03131,color:#fff
:::

---

## 5. Endpoints REST

| Metodo | Path | Controller | Descripcion |
|--------|------|-----------|-------------|
| POST | `/foh/cash-out` | CashOutController | Confirmacion de cash-out |
| POST | `/foh/cash-out/notification` | CashOutController | Notificacion de cash-out |
| GET | `/foh/cash-out/confirmation` | CashOutController | Estado confirmacion cash-out |
| PUT | `/foh/disbursements` | NotificationRestAdapter | Notificar desembolso |
| POST | `/foh/transaction` | NotificationRestAdapter | Notificar transaccion |
| POST | `/foh/interoperability-transaction` | NotificationRestAdapter | Transaccion interoperabilidad |
| GET | `/foh/data-user` | NotificationRestAdapter | Datos usuario (notificacion) |
| GET | `/foh/processor/data-user` | MonitorController | Monitor datos usuario |

> **Total: 8 endpoints**

---

## 6. Dependencias Maven

| Dependencia | Version | Proposito |
|-------------|---------|-----------|
| `spring-boot-starter-web` | 2.3.12 | REST API (⚠️ Java 1.8) |
| `spring-boot-starter-jetty` | 2.3.12 | Servidor web (excluye Tomcat) |
| `spring-boot-starter-hateoas` | 2.3.12 | HATEOAS links en respuestas |
| `spring-data-redis` | (managed) | Cache Redis via Jedis |
| `com.squareup.retrofit2:retrofit` | 2.x | HTTP client declarativo |
| `com.squareup.okhttp3:okhttp` | 3.x | HTTP client base |
| `tunki-pubsub` | (parent) | GCP Pub/Sub client |
| `spring-cloud-dependencies` | Greenwich | Spring Cloud BOM |
| Swagger Codegen | - | 9 contratos JSON → modelos Java |

> ⚠️ **Todas las dependencias son version Java 1.8 / Spring Boot 2.x** — incompatibles con el ecosistema actual Java 21 / SB 3.x

---

## 7. Integraciones

### 7.1 Servicios Core (9 integraciones directas)

| Servicio Core | URL (dev) | Timeout |
|--------------|-----------|---------|
| `us-core-operation-service` | :8080 | 100s |
| `us-core-account-service` | :8080 | 100s |
| `us-core-worker-service` | :8080 | 100s |
| `us-core-commerce-service` | :8080 | 100s |
| `us-component-notification-service` | :8080 | 100s |
| `us-core-customer-service` | :8080 | **5s** |
| `us-ux-customer-profile-service` | :8080 | **5s** |
| `us-component-cache-service` | :8080 | **5s** |
| `us-core-user-service` | :8080 | **5s** |

> **Nota:** 5 servicios con timeout 100s y 4 con timeout 5s. Sin circuit breaker en ninguno.

### 7.2 GCP Pub/Sub Topics

| Topic | Direccion | Proposito |
|-------|-----------|-----------|
| `incorporate-started-publish` | Publish | Cash-out incorporation started |
| `ehost-incorporate-completed-publish` | Publish | Cash-out incorporate completed |
| `savings-operation-completed-publish` | Publish | Operacion ahorro completada |
| `savings-operation-failed-publish` | Publish | Operacion ahorro fallida |
| `interoperability-cce-transfer-completed-publish` | Publish (v1+v2) | Transferencia CCE completada |
| `interoperability-cce-update-phone-publish` | Publish | Actualizacion telefono CCE |

---

## 8. Configuracion

```yaml
# application.yml (Java 1.8 format)
server:
  port: 8080

spring:
  redis:
    host: ${REDIS_HOST:localhost}
    port: ${REDIS_PORT:6379}

# Retrofit HTTP clients (9 core services)
core-services:
  customer:
    url: http://us-core-customer-service:8080
    timeout: 5
  account:
    url: http://us-core-account-service:8080
    timeout: 100
  operation:
    url: http://us-core-operation-service:8080
    timeout: 100
  # ... (9 servicios core)

# GCP Pub/Sub
pubsub:
  project-id: ${GCP_PROJECT_ID}
  topics:
    incorporate-started: incorporate-started-publish
    # ... (6 topics)
```

---

## 9. Patrones y Librerias

### 9.1 Patron Proxy/Adapter
Cada core service tiene un `*RestClientAdapter` que:
1. Define la interfaz HTTP con anotaciones Retrofit
2. Maneja la serializacion/deserializacion
3. Transforma errores a excepciones del dominio

### 9.2 GCP Pub/Sub (Asynchronous Processing)
- **Subscribers:** Recibe eventos de colas (incorporate, interop)
- **Publishers:** Emite eventos de resultado (completed, failed)
- Patron request-reply asincrono

### 9.3 Swagger Codegen
Genera modelos Java automaticamente desde 9 contratos JSON de los core services. Evita duplicacion manual de DTOs.

### 9.4 Redis (Jedis Direct)
Cache directo via Jedis (no Spring Data Redis, no Foundation lib). Configuracion manual.

---

## 10. Mapeo a Migracion v3

### 10.1 Estado: **ELIMINADO**

En v3, **us-ext-foh se elimina completamente**. Cada microservicio v3 integra directamente con los core services que necesita:

::: mermaid
graph TB
    subgraph before ["ANTES: ext-foh como intermediario"]
        EXT["us-ext-foh - Java 1.8"] --> CS1["us-core-customer"]
        EXT --> CS2["us-core-account"]
        EXT --> CS3["us-core-operation"]
        EXT --> CS4["us-core-user"]
        EXT --> CS5["us-core-worker"]
        EXT --> CS6["us-core-commerce"]
        EXT --> CS7["us-component-notification"]
        EXT --> CS8["us-component-cache"]
        EXT --> CS9["us-ux-customer-profile"]
    end

    subgraph after ["DESPUES: integracion directa"]
        P1["🟠 ux-product"] --> CS1B["us-core-customer"]
        P1 --> CS8B["us-component-cache"]
        B1["🔵 ux-payments"] --> CS2B["us-core-account"]
        B1 --> CS3B["us-core-operation"]
        B1 --> CS4B["us-core-user"]
        B1 --> CS7B["us-component-notification"]
    end

    before -.->|"ELIMINADO"| after

    style EXT fill:#ff6b6b,stroke:#e03131,color:#fff
    style P1 fill:#ff922b,stroke:#e8590c,color:#fff
    style B1 fill:#339af0,stroke:#1c7ed6,color:#fff
:::

### 10.2 Estrategia de Migracion
1. **Fase 1:** Identificar que core services usa cada MS v3
2. **Fase 2:** Implementar integracion directa (HTTP client moderno) en cada MS
3. **Fase 3:** Migrar Pub/Sub handlers a los MS correspondientes
4. **Fase 4:** Descomisionar us-ext-foh

### 10.3 Pub/Sub Migration
- Cash-out topics → `bs-sip-toh-payments` o nuevo MS de cash-out
- Interoperability topics → MS especifico de interoperabilidad
- Savings topics → `pd-sip-toh-eecc`

---

## 11. Deuda Tecnica y Observaciones

| # | Hallazgo | Severidad | Impacto |
|---|----------|-----------|---------|
| 1 | **Java 1.8 — incompatible con Java 21+** | **Blocker** | No puede usar records, sealed classes, virtual threads, pattern matching |
| 2 | **Spring Boot 2.3.12 (EOL)** | **Blocker** | Sin parches de seguridad, incompatible con SB 3.x/4.x |
| 3 | **Spring Cloud Greenwich (EOL)** | Critica | Dependencia obsoleta |
| 4 | **Jetty en vez de Tomcat** | Alta | Diferente servidor web que el resto del ecosistema |
| 5 | **Sin circuit breaker** | Alta | 9 core services sin proteccion — un core caido afecta todo |
| 6 | **Timeouts 100s** en 5 de 9 core services | Alta | Thread blocking prolongado |
| 7 | **Retrofit 2.x + OkHttp 3.x** | Media | Versiones legacy del HTTP client |
| 8 | **Swagger Codegen** genera modelos | Media | 9 contratos JSON → build time dependency |

**Metricas de complejidad:**

| Metrica | Valor |
|---------|-------|
| Controllers | 3 |
| Clases @Service | 14+ |
| Proxy packages | 11 |
| Core service integrations | 9 |
| Pub/Sub topics | 6 |
| Archivos Java | 172 |
| Complejidad | **Muy Alta** (por legacy + integraciones) |

**⚠️ RIESGO PRINCIPAL:** Este servicio es el **blocker #1** para la migracion v3. Mientras exista en Java 1.8, ningun MS v3 puede asumir las responsabilidades de integracion con core services sin antes reimplementar los 11 proxies.

---

## 12. Referencias

| Documento | Enlace |
|-----------|--------|
| Guia Tecnica AS-IS | [technical-guide-as-is.md](../../technical-guide-as-is.md) — Seccion 5.4.1 |
| Propuesta Migracion v3 | [migration-proposal-v3.md](../../migration-proposal-v3.md) |
| Outbox pattern / MongoDB | [implementation-guide.md](../../implementation-guide.md), [mongodb-schemas.md](../../mongodb-schemas.md) |
