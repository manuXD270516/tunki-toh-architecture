# Documentacion Tecnica por Repositorio — Ecosistema Tunki TOH (AS-IS)

> **⚠️ NOTA:** Esta carpeta contiene la documentacion de los **18 repositorios de la version antigua (AS-IS)**. La arquitectura TO-BE (v3.4) con **15 microservicios** se define en [`migration-proposal-v3.md`](../migration-proposal-v3.md).

> **Fecha:** 2026-03-09
> **Proposito:** Indice maestro de navegacion para los 18 documentos tecnicos individuales de cada repositorio del ecosistema Tunki TOH (Tarjeta de Credito SIP / Tarjeta OH).
> **Documento base:** [Guia Tecnica Completa AS-IS](../technical-guide-as-is.md)

---

## 1. Diagrama de Arquitectura AS-IS

```mermaid
graph TB
    APP["App Movil / Web"] --> APIGEE["Apigee API Gateway<br/>Rate Limit - Routing"]

    subgraph ux ["CAPA UX (BFF) — 8 Microservicios"]
        direction LR
        UX_CMD["us-ux-cmd-toh-apigee<br/><i>16 controllers<br/>Comandos TC</i>"]
        UX_QRY["us-ux-qry-toh-apigee<br/><i>15 controllers<br/>Consultas TC</i>"]
        UX_EECC["us-ux-qry-toh-eecc<br/><i>2 controllers<br/>Estado de Cuenta</i>"]
        UX_PAY["us-ux-payment-toh<br/><i>2 controllers<br/>Pagos</i>"]
        UX_OPS["us-ux-operations-toh<br/><i>1 controller<br/>PIN (Circuit Breaker)</i>"]
        UX_DET["us-ux-details-toh<br/><i>1 controller<br/>Datos Tarjeta + OTP</i>"]
        UX_AHO["us-ux-ahorroh<br/><i>1 controller<br/>Cuenta AhorroH</i>"]
        UX_TOH["us-ux-toh<br/><i>Legacy BFF<br/>MySQL + Redis</i>"]
    end

    subgraph gw ["CAPA GATEWAY — 6 Microservicios"]
        direction LR
        GW_AUTH["us-gateway-auth-foh<br/><i>OAuth2 Tokens</i>"]
        GW_CMD["us-gateway-cmd-toh<br/><i>13 controllers<br/>Proxy CMD -> FOH</i>"]
        GW_QRY["us-gateway-qry-toh<br/><i>14 controllers<br/>Proxy QRY -> FOH</i>"]
        GW_EECC["us-gateway-qry-toh-eecc<br/><i>EECC -> FOH</i>"]
        GW_PROD["us-gateway-qproducts<br/><i>Productos + Cache</i>"]
        GW_AHO["us-gateway-qry-ahorroh<br/><i>AhorroH -> FOH</i>"]
    end

    subgraph dm ["CAPA DOMAIN — 3 Microservicios"]
        direction LR
        DM_DET["us-domain-details-toh<br/><i>Datos Tarjeta<br/>RSA+AES + JWT</i>"]
        DM_OPS["us-domain-operations-toh<br/><i>Cambio PIN<br/>Encryption</i>"]
        DM_PAY["us-domain-payment-toh<br/><i>Pagos<br/>Multi-fuente</i>"]
    end

    subgraph ext ["SERVICIO EXTERNO — Legacy"]
        EXT_FOH["us-ext-foh<br/><i>Java 1.8 / SB 2.3<br/>Adaptador 9 Core Services</i>"]
    end

    subgraph foh ["FOH API (Financiera OH)"]
        FOH_API["apis-saas.financieraoh.local<br/>apis.tarjetaoh.com.pe"]
    end

    subgraph core ["9 Core Services Internos"]
        CS_CUST["us-core-customer"]
        CS_ACC["us-core-account"]
        CS_OPS["us-core-operation"]
        CS_USER["us-core-user"]
        CS_WORK["us-core-worker"]
        CS_COMM["us-core-commerce"]
        CS_NOTIF["us-component-notification"]
        CS_CACHE["us-component-cache"]
        CS_PROF["us-ux-customer-profile"]
    end

    APIGEE --> UX_CMD & UX_QRY & UX_EECC & UX_PAY & UX_OPS & UX_DET & UX_AHO & UX_TOH

    UX_CMD --> GW_CMD
    UX_QRY --> GW_QRY
    UX_EECC --> GW_EECC
    UX_PAY --> DM_PAY
    UX_OPS --> DM_OPS
    UX_DET --> DM_DET
    UX_AHO --> GW_AHO
    UX_TOH --> GW_PROD & GW_AHO & GW_AUTH

    GW_CMD --> FOH_API
    GW_QRY --> FOH_API
    GW_EECC --> FOH_API
    GW_AHO --> FOH_API
    GW_PROD --> FOH_API
    GW_AUTH --> FOH_API

    DM_DET --> FOH_API
    DM_OPS --> FOH_API
    DM_PAY --> FOH_API

    EXT_FOH --> CS_CUST & CS_ACC & CS_OPS & CS_USER & CS_WORK & CS_COMM & CS_NOTIF & CS_CACHE & CS_PROF

    %% Foundation auth flow (transversal)
    UX_CMD & UX_QRY & UX_DET & UX_PAY -.->|"Foundation lib<br/>auto-auth"| GW_AUTH
    GW_AUTH -.->|"Token cache<br/>Redis 250s"| CS_CUST

    style EXT_FOH fill:#ff6b6b,stroke:#e03131,color:#fff
    style UX_TOH fill:#ffa94d,stroke:#e8590c,color:#fff
    style GW_AUTH fill:#51cf66,stroke:#2b8a3e,color:#fff
    style FOH_API fill:#748ffc,stroke:#4263eb,color:#fff
```

---

## 2. Indice de Repositorios

### 2.1 Capa UX (BFF) — 8 Microservicios

| Repositorio | Descripcion | Endpoints | Complejidad | Documento |
|-------------|-------------|:---------:|:-----------:|-----------|
| us-ux-toh | Legacy BFF original. MySQL + Redis. Productos AhorroH, sesiones. Unico con DB relacional | 5 | Alta | [us-ux-toh.md](ux/us-ux-toh.md) |
| us-ux-cmd-toh-apigee | BFF central de comandos (escritura). 16 controllers. Pagos, cuotas, bloqueo, credito, maxicash, PIN, OTP, login | 26+ | Muy Alta | [us-ux-cmd-toh-apigee.md](ux/us-ux-cmd-toh-apigee.md) |
| us-ux-qry-toh-apigee | BFF central de consultas (lectura). 15 controllers. Transacciones, campanas, config, cuotas, maxicash, diferimiento | 21 | Muy Alta | [us-ux-qry-toh-apigee.md](ux/us-ux-qry-toh-apigee.md) |
| us-ux-operations-toh | Cambio de PIN. UNICO con circuit breaker (Resilience4j). RSA+AES, control de intentos | 1 | Media | [us-ux-operations-toh.md](ux/us-ux-operations-toh.md) |
| us-ux-payment-toh | BFF de pagos TC. OhPay, Ahorramas, debito. Validacion multi-paso (next-step) | 7 | Alta | [us-ux-payment-toh.md](ux/us-ux-payment-toh.md) |
| us-ux-qry-toh-eecc | Estado de Cuenta (EECC). Ciclos facturacion, consolidado, PDF. Dominio regulado | 6 | Media | [us-ux-qry-toh-eecc.md](ux/us-ux-qry-toh-eecc.md) |
| us-ux-details-toh | Datos PCI-DSS sensibles (numero, CVV, exp). OTP obligatorio. Datos NUNCA cacheados | 1 | Media | [us-ux-details-toh.md](ux/us-ux-details-toh.md) |
| us-ux-ahorroh | Cuenta AhorroH v2. Saldo, detalle, movimientos de ahorro | 3 | Baja | [us-ux-ahorroh.md](ux/us-ux-ahorroh.md) |

### 2.2 Capa Gateway — 6 Microservicios

| Repositorio | Descripcion | Endpoints | Complejidad | Documento |
|-------------|-------------|:---------:|:-----------:|-----------|
| us-gateway-auth-foh | Autenticacion OAuth2 con FOH. Transversal a todos los MS. Cache tokens Redis 250s | 4 | Media | [us-gateway-auth-foh.md](gateway/us-gateway-auth-foh.md) |
| us-gateway-cmd-toh | Gateway de comandos. 13 controllers. Proxy escritura UX -> FOH. Pub/Sub pagos debito | 15 | Alta | [us-gateway-cmd-toh.md](gateway/us-gateway-cmd-toh.md) |
| us-gateway-qry-toh | Gateway de consultas. 14 controllers. Proxy lectura UX -> FOH. Unico con Redisson + Pub/Sub | 14 | Alta | [us-gateway-qry-toh.md](gateway/us-gateway-qry-toh.md) |
| us-gateway-qproducts-toh | Productos TC con cache Redis (TTL 60 min). Catalogo de tarjetas | 2 | Baja | [us-gateway-qproducts-toh.md](gateway/us-gateway-qproducts-toh.md) |
| us-gateway-qry-ahorroh | Consultas AhorroH -> FOH. Saldo, detalle, movimientos | 3 | Baja | [us-gateway-qry-ahorroh.md](gateway/us-gateway-qry-ahorroh.md) |
| us-gateway-qry-toh-eecc | EECC Gateway. Mayor cantidad de endpoints GET (11). Facturacion, compras, seguros, PDF | 11 | Media | [us-gateway-qry-toh-eecc.md](gateway/us-gateway-qry-toh-eecc.md) |

### 2.3 Capa Domain — 3 Microservicios

| Repositorio | Descripcion | Endpoints | Complejidad | Documento |
|-------------|-------------|:---------:|:-----------:|-----------|
| us-domain-details-toh | Datos PCI-DSS. Desencripta datos FOH, re-encripta RSA+AES para cliente, firma JWT | 1 | Media | [us-domain-details-toh.md](domain/us-domain-details-toh.md) |
| us-domain-operations-toh | Cambio de PIN domain. Transforma PIN encriptado al formato FOH. Typo en package: `domian` | 1 | Media | [us-domain-operations-toh.md](domain/us-domain-operations-toh.md) |
| us-domain-payment-toh | Pagos domain. UNICO con integracion a servicios business (us-bs-ohpay, us-bs-ahorramas) + core-account | 7 | Alta | [us-domain-payment-toh.md](domain/us-domain-payment-toh.md) |

### 2.4 Servicio Externo — 1 Microservicio

| Repositorio | Descripcion | Endpoints | Complejidad | Documento |
|-------------|-------------|:---------:|:-----------:|-----------|
| us-ext-foh | Adaptador legacy CRITICO. Java 1.8 / SB 2.3 / Jetty. Conecta con 9 core services. Pub/Sub. Mayor riesgo tecnico | 8 | Muy Alta | [us-ext-foh.md](external/us-ext-foh.md) |

> **Total: 18 repositorios | ~120+ endpoints REST | 172 clases @Service**

---

## 3. Matriz de Tecnologias

| Repo | Spring Boot | Java | Virtual Threads | Redis | DB | Circuit Breaker | Pub/Sub | Foundation Lib |
|------|-------------|------|-----------------|-------|-----|-----------------|---------|----------------|
| us-ux-toh | 3.5.9 | 21 | No | Jedis + @Cacheable | MySQL/JPA/Flyway | No | No | Retrofit/OkHttp |
| us-ux-cmd-toh-apigee | 3.5.8 | 21 | Si | Via foundation | - | No | No | foundation-toh-httpclient |
| us-ux-qry-toh-apigee | 3.5.7 | 21 | No | Via foundation | - | No | No | foundation-toh-httpclient |
| us-ux-operations-toh | 3.5.6 | 21 | No | Via foundation | - | **Si (Resilience4j)** | No | sip + encryption |
| us-ux-payment-toh | 3.5.3 | 21 | No | Via foundation | - | No | No | foundation-toh-httpclient |
| us-ux-qry-toh-eecc | 3.5.7 | 21 | Si | Via foundation | - | No | No | lib-foundation-toh |
| us-ux-details-toh | 3.5.7 | 21 | Si | Via foundation | - | No | No | foundation-toh-httpclient |
| us-ux-ahorroh | 3.5.3 | 21 | No | Via foundation | - | No | No | sip + encryption |
| **us-ext-foh** | **2.3.12** | **1.8** | **No** | **Jedis** | **-** | **No** | **GCP Pub/Sub** | **Retrofit/OkHttp** |
| us-gateway-auth-foh | 3.5.9 | 21 | No | Jedis | - | No | No | Retrofit 3.0 |
| us-gateway-cmd-toh | 3.5.8 | 21 | Si | Via foundation | - | No | No | foundation-toh-httpclient |
| us-gateway-qproducts-toh | 3.4.2 | 21 | No | Spring Data Redis | - | No | No | sip + encryption |
| us-gateway-qry-ahorroh | 3.4.3 | 21 | No | - | - | No | No | sip + foh-response-validator |
| us-gateway-qry-toh | 3.5.7 | 21 | No | **Redisson** | - | No | GCP Pub/Sub | foundation-toh-httpclient |
| us-gateway-qry-toh-eecc | 3.5.7 | 21 | Si | Via foundation | - | No | No | lib-foundation-toh |
| us-domain-details-toh | 3.5.7 | 21 | Si | Via foundation | - | No | No | lib-foundation-toh |
| us-domain-operations-toh | 3.5.7 | 21 | Si | Via foundation | - | No | No | sip + foh-response-validator |
| us-domain-payment-toh | 3.5.0 | 21 | No | - | - | No | No | foh-response-validator |

> **Nota critica:** `us-ext-foh` es el UNICO servicio en Java 1.8 + Spring Boot 2.x. Todo el resto esta en Java 21 + Spring Boot 3.x.

---

## 4. Resumen Antes/Despues: AS-IS vs TO-BE (v3.4)

```mermaid
mindmap
  root((Migracion<br/>AS-IS → TO-BE))
    Arquitectura
      4 capas → 3 capas nuevas (jn/pd/bs)
      18 MS → 15 MS
      CQRS fisico → Single MS
      4 hops → 2 hops
      Sin naming → {tipo}-sip-toh-{micro}
    Runtime
      Java 1.8+21 → Java 25 LTS
      SB 2.3+3.5 → SB 4.0
      39% VT → 100% VT + WebFlux (dispatcher)
      5 foundation libs → 2 libs
    Datos
      MySQL + sin DB → MongoDB 14 DBs
      3 Redis impl → Redis Cluster + Caffeine
      Sin outbox → Change Streams 50ms
      Sin idempotency → TTL 24h keys
    Resiliencia
      1/18 CB → 15/15 CB
      100s timeout → 3-15s tiers
      Sin retry → Exponential backoff
      Sin locks → Redis SETNX
    Endpoints
      ~120 endpoints → ~70 endpoints
      11 legacy v0 → 0 legacy
      73% en 2 MS → max 12% en 1 MS
      Sin convencion → /{tipo}-sip-toh-{micro}/v1/
    Nuevos MS
      jn-sip-toh-dispatcher (WebFlux)
      pd-sip-toh-campaigns (READ catalogo)
      bs-sip-toh-product-requests (OTP centralizado)
```

---

## 5. Suite de Documentacion Arquitectonica (v3.4)

### Documentos Vigentes

| # | Documento | Descripcion | Ruta |
|---|-----------|-------------|------|
| 1 | **Propuesta de Migracion v3.4** | 15 MS, ~70 endpoints, timeline 38 sem, stack tecnologico | [`migration-proposal-v3.md`](../migration-proposal-v3.md) |
| 2 | **Guia de Implementacion** | Patrones de codigo, scaffolding, @EndpointTimeout, IdempotencyKey, CB, Cache, Outbox | [`implementation-guide.md`](../implementation-guide.md) |
| 3 | **MongoDB Schemas** | 14 databases, ~27 collections, ~35 indices, Change Streams, migracion MySQL→Mongo | [`mongodb-schemas.md`](../mongodb-schemas.md) |
| 4 | **Modelo C4** | 5 niveles: System Context, Container, Component, Code, Deployment | [`c4-model-v3.md`](../c4-model-v3.md) |
| 5 | **Matriz de Riesgos** | 16 riesgos con scoring, heatmap, plan de monitoreo | [`risk-matrix-v3.md`](../risk-matrix-v3.md) |
| 6 | **Presentacion LT** | Guia de presentacion para Leadership Team (AS-IS + TO-BE + Roadmap) | [`presentation-guide-lt.md`](../presentation-guide-lt.md) |
| 7 | **Guia Tecnica AS-IS** | Analisis detallado de los 18 repos existentes (2251+ lineas) | [`technical-guide-as-is.md`](../technical-guide-as-is.md) |
| 8 | **Indice de Repos** | Este documento — hub de navegacion con 18 docs per-repo | `README.md` (este archivo) |

### Documentos de Referencia (Historicos)

| Documento | Descripcion | Ruta |
|-----------|-------------|------|
| Propuesta v2 | Referencia para schemas MongoDB, patron Outbox, reactividad | [`migration-proposal-v2.md`](../migration-proposal-v2.md) |
| Propuesta v1 | Propuesta original 19→4 MS (historico) | [`migration-proposal-toh.md`](../migration-proposal-toh.md) |
| Vision de Alto Nivel | Resumen ejecutivo v1 con justificacion tecnica | [`migration-high-level.md`](../migration-high-level.md) |

---

> **Suite de Arquitectura Tunki TOH v3.4** — Hub de navegacion para la documentacion tecnica del ecosistema.
