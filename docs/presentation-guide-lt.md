# Guia de Presentacion — Migracion Arquitectonica Tunki TOH
## Para Leadership Team (LT) — Marzo 2026

**Preparado por:** Equipo de Arquitectura
**Fecha:** 2026-03-02
**Confidencial:** Documento interno Novacomp / SomosOH

> **NOTA (2026-03-12):** Este documento contiene la guia de presentacion basada en la propuesta v1 (19→4 MS). La propuesta vigente actual es **v3.4 (18→15 MS)** con naming convention `{tipo}-sip-toh-{micro}`. La Parte 1 (AS-IS) sigue siendo valida. La Parte 3 (Propuesta de Migracion) debe presentarse con los datos de [`migration-proposal-v3.md`](migration-proposal-v3.md) que incluye 15 MS en 3 capas: Journey (jn), Producto (pd), Negocio (bs). Sub-productos comparten prefijo `pd`. OTP centralizado en `bs-sip-toh-product-requests`.

---

## Indice

- **[Parte 1: Estado Actual del Ecosistema (AS-IS)](#parte-1-estado-actual-del-ecosistema-as-is)** — Que es Tunki TOH, numeros, arquitectura, inventario
- **[Parte 2: Hallazgos Tecnicos Criticos](#parte-2-hallazgos-técnicos-críticos)** — 5 problemas criticos encontrados en el AS-IS
- **[Parte 3: Propuesta de Migracion v3.4](#parte-3-propuesta-de-migracion-v34)** — 15 MS, naming, arquitectura TO-BE, ADRs
- **[Parte 4: Roadmap, Metricas y Riesgos](#parte-4-roadmap-metricas-y-riesgos-v34)** — Timeline 38 sem, KPIs, comparativa, riesgos, FAQ

---

# PARTE 1: ESTADO ACTUAL DEL ECOSISTEMA (AS-IS)

---

## 1.1 ¿Qué es Tunki TOH?

Tunki TOH es la plataforma backend que soporta el ciclo de vida completo de la **Tarjeta OH** (tarjeta de crédito emitida por Financiera OH). Gestiona:

- **Consultas:** saldos, movimientos, campañas, estados de cuenta, productos disponibles
- **Pagos:** OhPay (crédito), Ahorramas, débito desde otros bancos
- **Operaciones:** configuración de tarjeta, cambio de PIN, activación, bloqueo
- **Productos financieros:** avance de efectivo, crédito efectivo (Disef/MaxiCash), pase a cuotas, AplazaloH, incremento de línea
- **AhorroH:** cuenta de ahorro asociada a la tarjeta garantizada
- **Autenticación:** tokens OAuth con FOH Core Bank, OTP

Todo esto se conecta al **FOH Core Banking** (sistema core externo de Financiera OH) que es el sistema de registro de todas las transacciones financieras.

## 1.2 Números del Ecosistema

| Métrica | Valor |
|---------|-------|
| **Repositorios totales** | 20 (19 activos + 1 placeholder) |
| **Archivos Java totales** | 1,870 |
| **Archivos de Test** | 385 (20.6% del código) |
| **Controllers totales** | 161 |
| **Endpoints REST estimados** | ~95 endpoints únicos |
| **Capas arquitectónicas** | 3 (UX/BFF → Gateway → Domain) |
| **Versiones de Spring Boot** | 9 versiones distintas (2.3.12 a 3.5.9) |
| **Lenguaje** | Java 21 (18 repos) + Java 8 (1 repo legacy) |
| **Infraestructura** | Kubernetes + Docker + Azure DevOps CI/CD |

## 1.3 Arquitectura Actual — Vista General

El sistema sigue un patrón **CQRS** (Command Query Responsibility Segregation) con tres capas intermedias entre el cliente y el Core Banking:

```mermaid
graph TB
    subgraph "Cliente"
        APP["📱 App Móvil / Web"]
    end

    subgraph "API Gateway"
        APIGEE["Apigee<br/>API Management"]
    end

    subgraph "Capa 1: UX / BFF — 8 servicios"
        direction TB
        UX["Transforma requests del frontend<br/>Agrega datos de múltiples fuentes<br/>Maneja versioning de app<br/><b>250 archivos Java el más grande</b>"]
    end

    subgraph "Capa 2: Gateway — 6 servicios"
        direction TB
        GW["Enruta hacia FOH Core Bank<br/>Gestiona encriptación/desencriptación<br/>Cache de tokens y queries<br/><b>207 archivos Java el más grande</b>"]
    end

    subgraph "Capa 3: Domain — 3 servicios"
        direction TB
        DOM["Lógica de negocio<br/>para pagos, datos de tarjeta,<br/>y cambio de PIN<br/><b>104 archivos Java el más grande</b>"]
    end

    subgraph "Servicios de Soporte"
        AUTH["Auth FOH<br/>(Tokens + OTP)"]
        EXT["ext-foh<br/>(LEGACY Java 8)<br/>Integraciones externas"]
    end

    FOH[("🏦 FOH Core Banking<br/>(Sistema Externo)")]

    APP --> APIGEE
    APIGEE --> UX
    UX --> GW
    UX --> DOM
    GW --> FOH
    DOM --> FOH
    UX -.-> AUTH
    GW -.-> AUTH
    AUTH --> FOH
    EXT --> FOH

    style EXT fill:#ff6b6b,stroke:#c92a2a,color:#fff
    style FOH fill:#748ffc,stroke:#4c6ef5,color:#fff
```

**Lo que esto significa:** Cada request del usuario atraviesa **3 a 4 servicios** antes de llegar al Core Bank. Por ejemplo, cuando un usuario consulta sus movimientos:

```
App → Apigee → ux-qry-toh-apigee → gw-qry-toh-apigee → FOH Core Bank
       (hop 1)     (hop 2)              (hop 3)            (hop 4)
```

Cada hop adicional agrega **5-20ms de latencia** (serialización, red, deserialización), más el riesgo de fallo en cada punto.

---

## 1.4 Inventario Detallado de Cada Repositorio

### CAPA UX / BFF (Backend for Frontend) — 8 servicios

Estos servicios son la primera capa que recibe los requests del frontend (App móvil). Su rol es transformar, agregar y validar datos antes de enviarlos a los Gateways o Domain services.

---

#### 1. `us-ux-cmd-toh-apigee` — El servicio más grande del ecosistema

| Atributo | Valor |
|----------|-------|
| **Propósito** | BFF de **escritura** (Command). Maneja todas las operaciones que modifican datos: pagos, configuración de tarjeta, OTP, avance efectivo, diferidos. |
| **Archivos Java** | 250 (el más grande) |
| **Controllers** | 32 (la mayor cantidad) |
| **Tests** | 55 |
| **Spring Boot** | 3.5.8 |
| **Java** | 21 |
| **Último commit** | 2026-01-29 |

**Endpoints clave:**
- `POST /c-toh/v1/payment/ohpay` — Pago con tarjeta de crédito vía OhPay
- `POST /c-toh/v1/payment/ahorramas` — Pago con tarjeta Ahorramas
- `POST /c-toh/v1/config` — Configurar tarjeta (compras internet, extranjero, sobregiro, efectivo)
- `POST /c-toh/v1/sign-in` — Autenticación del usuario
- `POST /c-toh/v1/otp` — Generar OTP
- `POST /c-toh/v1/bank-account/validate` — Validar cuenta bancaria

**Dependencias principales:** `foundation-toh-spring-boot-httpclient` (HTTP client), `exception-handler`, `obfuscate` (JWT), `tunki-common`

**Conexión downstream:** → `us-gateway-cmd-toh-apigee-private` → FOH Core Bank

**⚠️ Problema identificado:** Este servicio tiene **lógica de pago OhPay y Ahorramas duplicada** con `us-ux-payment-toh`. Ambos servicios hacen esencialmente lo mismo pero con DTOs ligeramente diferentes. Esto genera mantenimiento doble y riesgo de inconsistencia.

---

#### 2. `us-ux-qry-toh-apigee-private` — BFF de consultas principal

| Atributo | Valor |
|----------|-------|
| **Propósito** | BFF de **lectura** (Query). Consultas de campañas, cliente, movimientos, cuotas, MaxiCash, calificación. |
| **Archivos Java** | 218 |
| **Controllers** | 25 |
| **Tests** | 53 |
| **Spring Boot** | 3.5.7 |
| **Último commit** | 2026-02-10 |

**Endpoints clave:**
- `GET /q-toh/v1/campaigns` — Campañas disponibles
- `GET /q-toh/v1/customer` — Información del cliente
- `GET /q-toh/v1/customer/validation` — Validación del cliente
- `GET /q-toh/v1/transactions` — Historial de movimientos
- `GET /q-toh/v1/payment-detail` — Detalle de pago
- `GET /q-toh/v1/defer` — Opciones de diferimiento
- `GET /q-toh/v1/installment-plans` — Planes de cuotas
- `GET /q-toh/v1/maxi-cash` — Opciones MaxiCash
- `GET /q-toh/v1/quota` — Información de cuotas

**Conexión downstream:** → `us-gateway-qry-toh-apigee-private` → FOH Core Bank

**Nota técnica:** Este servicio usa `foundation-toh-spring-boot-httpclient` para comunicarse con el gateway. Los headers del request original (`USER_ID`, `X-App-Version`, etc.) se propagan mediante un `RequestHeaderInterceptor` que los almacena en el MDC (Mapped Diagnostic Context) para trazabilidad.

---

#### 3. `us-ux-qry-toh-eecc-apigee` — Estados de Cuenta

| Atributo | Valor |
|----------|-------|
| **Propósito** | BFF de lectura para **Estados de Cuenta (EECC)**. Consultas de ciclos de facturación, detalles consolidados, generación de PDF. |
| **Archivos Java** | 73 |
| **Controllers** | 4 |
| **Tests** | 11 |
| **Spring Boot** | 3.5.7 |
| **Último commit** | 2026-01-26 |

**Endpoints clave:**
- `GET /q-cards-toh/v1/card-statements/details` — Vista general del estado de cuenta
- `GET /q-cards-toh/v1/card-statements/billing-cycles` — Ciclos de facturación
- `GET /q-cards-toh/v1/card-statements/{id}/consolidated-details` — Detalle consolidado
- `GET /q-cards-toh/v1/card-statements/{id}/group-details` — Detalle por grupo
- `GET /q-cards-toh/v1/card-statements/{id}/pdf-link` — Enlace al PDF del estado de cuenta

**Conexión downstream:** → `us-gateway-qry-toh-eecc-apigee` → FOH Core Bank

**Particularidad:** Usa `lib-foundation-toh` (una variante diferente de la librería foundation) con arquitectura Ports & Adapters parcial. Es el único BFF que implementa este patrón.

---

#### 4. `us-ux-toh` — Productos y Catálogo

| Atributo | Valor |
|----------|-------|
| **Propósito** | BFF para **catálogo de productos**. Gestiona la lista de productos disponibles para el usuario (Tarjeta OH, AhorroH, etc.). |
| **Archivos Java** | 80 |
| **Controllers** | 4 |
| **Tests** | 18 |
| **Spring Boot** | 3.5.9 |
| **Último commit** | 2025-12-30 |

**⚡ Único servicio con base de datos propia:**
- **MySQL** vía HikariCP: `max-pool-size: 10`, `idle-timeout: 60000ms`, `max-lifetime: 3600000ms`
- **Redis** para caché: TTL de 150s a 3600s según el tipo de dato
- **Flyway** para migraciones de schema

**Conexión downstream:** → `us-gateway-qproducts-toh` → FOH Core Bank

**⚠️ Problema identificado:** El pool de MySQL tiene solo **10 conexiones máximas**. Si hay picos de tráfico concurrente (ej: inicio de mes cuando los usuarios consultan sus productos), las conexiones se agotan y los requests se encolan. El `idle-timeout` de 60s es demasiado corto, causando reconexiones innecesarias.

---

#### 5. `us-ux-ahorroh` — Cuenta AhorroH

| Atributo | Valor |
|----------|-------|
| **Propósito** | BFF para la **Cuenta AhorroH** (cuenta de ahorro vinculada a tarjeta garantizada). Consulta balance, detalles y movimientos. |
| **Archivos Java** | 47 |
| **Controllers** | 2 |
| **Tests** | 9 |
| **Spring Boot** | 3.5.3 |
| **Último commit** | 2026-01-29 |

**Endpoints clave:**
- `POST /ahorroh/v2/balance` — Balance de la cuenta AhorroH
- `POST /ahorroh/v2/details` — Detalles de la cuenta
- `POST /ahorroh/v2/movements` — Movimientos de la cuenta

**Conexión downstream:** → `us-gateway-qry-ahorroh` → FOH Core Bank

**Particularidad:** Usa `sip` (3.3.0) como librería foundation en lugar de `foundation-toh-spring-boot-httpclient`. Esto significa que hay **una tercera variante** de HTTP client en el ecosistema. Los endpoints son POST en vez de GET porque el request body incluye datos encriptados.

---

#### 6. `us-ux-payment-toh` — Pagos (servicio dedicado)

| Atributo | Valor |
|----------|-------|
| **Propósito** | BFF dedicado a **pagos**. Maneja OhPay, Ahorramas, débito, y consulta de detalles/métodos de pago. |
| **Archivos Java** | 64 |
| **Controllers** | 4 |
| **Tests** | 12 |
| **Spring Boot** | 3.5.3 |
| **Último commit** | 2026-01-16 |

**Endpoints clave:**
- `GET /payment/toh/v2/details` — Detalles de pago
- `POST /payment/toh/v2/ohpay` — Pago OhPay
- `POST /payment/toh/v2/ahorramas` — Pago Ahorramas
- `GET /payment/toh/v2/accounts` — Métodos de pago disponibles
- `POST /payment/toh/v2/debit/billing` — Generar facturación débito
- `GET /payment/toh/v2/debit/confirmation/{orderNumber}` — Confirmación de pago débito

**Conexión downstream:** → `us-domain-payment-toh` → FOH Core Bank

**⚠️ Duplicación confirmada:** Los endpoints `ohpay` y `ahorramas` **duplican la funcionalidad** de `us-ux-cmd-toh-apigee`. El servicio `ux-cmd` fue el original y `ux-payment` se creó después como refactor parcial que nunca se completó. Ambos siguen activos en producción, recibiendo tráfico según el flujo del frontend.

---

#### 7. `us-ux-details-toh` — Datos de Tarjeta

| Atributo | Valor |
|----------|-------|
| **Propósito** | BFF para mostrar **datos sensibles de la tarjeta** (número, CVV, fecha de vencimiento). Requiere OTP previo. |
| **Archivos Java** | 27 |
| **Controllers** | 2 |
| **Tests** | 5 |
| **Spring Boot** | 3.5.7 |
| **Último commit** | 2026-02-17 |

**Endpoint único:**
- `POST /detail/toh/v1/card/data` — Obtener datos de tarjeta (encriptados)

**Conexión downstream:** → `us-domain-details-toh` → FOH Core Bank

**Seguridad:** Los datos de tarjeta viajan encriptados con **RSA+AES** (tunki-encrypt-util). El flujo requiere validación OTP previa. El servicio usa `lib-foundation-toh` con AOP (`@FohResponseValidate`) para validar respuestas del Core Bank automáticamente.

---

#### 8. `us-ux-operations-toh` — Operaciones de Tarjeta

| Atributo | Valor |
|----------|-------|
| **Propósito** | BFF para **cambio de PIN** y operaciones sobre la tarjeta. |
| **Archivos Java** | 40 |
| **Controllers** | 2 |
| **Tests** | 8 |
| **Spring Boot** | 3.5.6 |
| **Último commit** | 2025-12-03 |

**Endpoint clave:**
- `POST /operations-toh/v1/pin/change` — Cambio de PIN (encriptado)

**Conexión downstream:** → `us-domain-operations-toh` → FOH Core Bank

**⭐ Único servicio con Circuit Breaker:** Este es el **único de los 19 servicios** que implementa Resilience4j Circuit Breaker. Fue agregado como prueba de concepto pero nunca se replicó al resto del ecosistema. Esto deja a los otros 18 servicios **sin protección ante fallos del Core Bank**.

---

### CAPA GATEWAY — 6 servicios

Los Gateways actúan como intermediarios entre la capa UX y el FOH Core Bank. Su rol es encriptar/desencriptar comunicaciones, cachear respuestas, y gestionar tokens de autenticación.

---

#### 9. `us-gateway-cmd-toh-apigee-private` — Gateway de escritura

| Atributo | Valor |
|----------|-------|
| **Propósito** | Gateway para todas las **operaciones de escritura** hacia FOH. Enruta pagos, configuraciones, avances de efectivo, créditos, planes de cuotas. |
| **Archivos Java** | 201 |
| **Controllers** | 26 |
| **Tests** | 39 |
| **Spring Boot** | 3.5.8 |
| **Último commit** | 2026-01-27 |

**Endpoints principales (via `gw-cmd`):**
- `POST /v1/ctoh/payment/ahorramas` — Pago Ahorramas
- `POST /v1/ctoh/payment/ohpay` — Pago OhPay
- `POST /v1/ctoh/config` — Configuración de tarjeta
- `POST /v1/ctoh/operation` — Operación sobre tarjeta
- `POST /v1/ctoh/cash-advance` — Avance de efectivo
- `POST /v1/ctoh/cash-advance/simulation` — Simulación de avance
- `POST /v1/ctoh/cash-credit` — Crédito efectivo (Disef/MaxiCash)
- `POST /v1/ctoh/cash-credit/simulation` — Simulación de crédito
- `POST /v1/ctoh/credit-line` — Incremento de línea de crédito
- `POST /v1/c-toh/defer/reschedule` — Reprogramación de diferido
- `POST /v1/ctoh/installment-plan` — Pase a cuotas
- `POST /v1/ctoh/bank-account/detail` — Detalle de cuenta bancaria
- `POST /v1/ctoh/sending-information` — Envío de información

**Nota técnica:** Este gateway contiene la lógica de **encriptación RSA+AES** para comunicarse con FOH, manejo de tokens vía `obfuscate` (JWT obfuscation), y validación de respuestas FOH con `foh-response-validator`. Mantiene **endpoints v0 legacy** para backward compatibility con versiones anteriores de la app.

---

#### 10. `us-gateway-qry-toh-apigee-private` — Gateway de lectura

| Atributo | Valor |
|----------|-------|
| **Propósito** | Gateway para todas las **operaciones de lectura** hacia FOH. Consultas de campañas, clientes, movimientos, cuotas, calificación. |
| **Archivos Java** | 207 |
| **Controllers** | 28 |
| **Tests** | 52 |
| **Spring Boot** | 3.5.7 |
| **Último commit** | 2026-01-27 |

**Tecnología relevante:** Usa **Redis (Redisson 3.28.0)** para cachear consultas frecuentes. Implementa **Resilience4j** para timeout y retry (pero sin circuit breaker completo). Los headers del request se propagan con `PostmanSipCardHttpClientInterceptor`.

---

#### 11. `us-gateway-qry-toh-eecc-apigee` — Gateway de Estados de Cuenta

| Atributo | Valor |
|----------|-------|
| **Propósito** | Gateway dedicado a **estados de cuenta (EECC)**: ciclos, detalles, PDF. |
| **Archivos Java** | 76 |
| **Controllers** | 4 |
| **Tests** | 9 |
| **Spring Boot** | 3.5.7 |
| **Último commit** | 2025-11-25 |

**Nota:** Usa `lib-foundation-toh` (variante distinta de foundation) con Ports & Adapters parcial.

---

#### 12. `us-gateway-qproducts-toh` — Gateway de Productos

| Atributo | Valor |
|----------|-------|
| **Propósito** | Gateway para consulta de **productos disponibles** (catálogo). |
| **Archivos Java** | 32 |
| **Controllers** | 1 |
| **Tests** | **0 (sin tests)** |
| **Spring Boot** | **3.4.2** (versión más antigua después de ext-foh) |
| **Último commit** | 2026-02-20 |

**⚠️ Sin tests.** Este servicio no tiene ningún archivo de test. Cualquier cambio en producción no tiene red de seguridad automatizada.

**Tecnología:** Usa **Spring Data Redis** para cachear la lista de productos con TTL de 60 minutos. Incluye **Flyway** para migraciones. Tiene perfil `local` disponible (único servicio con este perfil).

---

#### 13. `us-gateway-qry-ahorroh` — Gateway AhorroH

| Atributo | Valor |
|----------|-------|
| **Propósito** | Gateway para consultas de la **Cuenta AhorroH**: balance, detalles, movimientos. |
| **Archivos Java** | 40 |
| **Controllers** | 3 |
| **Tests** | 2 |
| **Spring Boot** | **3.4.3** |
| **Último commit** | **2025-10-23** (el repo más antiguo sin actualizar — 5 meses) |

**⚠️ Servicio estancado.** No ha tenido actualizaciones en 5 meses y está en una versión de Spring Boot anterior al resto (3.4.3 vs 3.5.x). Usa `sip` como foundation (la tercera variante de HTTP client).

---

#### 14. `us-gateway-auth-foh` — Autenticación FOH

| Atributo | Valor |
|----------|-------|
| **Propósito** | Servicio **transversal** de autenticación. Gestiona tokens OAuth con FOH Core Bank, OTP, y sesiones. Todos los demás servicios dependen de él. |
| **Archivos Java** | 53 |
| **Controllers** | 4 |
| **Tests** | 8 |
| **Spring Boot** | 3.5.9 |
| **Último commit** | 2025-12-18 |

**Endpoints:**
- `POST /gateway/auth-foh` — Obtener token de autenticación
- `POST /gateway/auth-foh/user-id` — Token por user ID
- `POST /gateway/auth-foh/public` — Token público
- `POST /gateway/auth-foh/otp/send` — Enviar OTP

**Infraestructura:**
- **Redis (Jedis)** para cache de tokens con TTL de 299 segundos
- **Retrofit 3.0** como HTTP client (otra variante más)

**⚠️ Single Point of Failure:** Este servicio es un **bottleneck crítico**. Cada operación en el ecosistema necesita un token de FOH, que se obtiene a través de este servicio. Si auth-foh se cae o se satura:
- **Todos los servicios fallan** (pagos, consultas, operaciones — todo)
- Redis es single instance (no cluster) — si Redis falla, los tokens no se cachean
- No tiene circuit breaker → fallo cascada inmediato
- Timeout configurado en 100s hacia FOH → threads bloqueados por tiempo excesivo

---

### CAPA DOMAIN — 3 servicios

Los Domain services contienen la **lógica de negocio core**: pagos, datos de tarjeta, y operaciones sobre la tarjeta.

---

#### 15. `us-domain-payment-toh` — Dominio de Pagos

| Atributo | Valor |
|----------|-------|
| **Propósito** | Lógica de negocio para **procesamiento de pagos**: OhPay, Ahorramas, débito, validación de métodos de pago. |
| **Archivos Java** | 104 |
| **Controllers** | 4 (incluye PaymentValidationController) |
| **Tests** | 10 |
| **Spring Boot** | 3.5.0 |
| **Último commit** | 2026-02-20 (el más activo) |

**Endpoints:**
- `GET /domain/payment/toh/v2/details` — Detalles de pago
- `POST /domain/payment/toh/v2/ahorramas` — Ejecutar pago Ahorramas
- `POST /domain/payment/toh/v2/ohpay` — Ejecutar pago OhPay
- `GET /domain/payment/toh/v2/accounts` — Métodos de pago
- `POST /domain/payment/toh/v2/debit/billing` — Facturación débito
- `GET /domain/payment/toh/v2/debit/confirmation/{orderNumber}` — Confirmación débito
- `POST /domain/payment/toh/v2/validation/next-step` — Validar siguiente paso

**Conexiones externas (IPs hardcodeadas en config):**
- FOH Gateway: `https://apis.tarjetaoh.com.pe/qas/`
- Ahorramas service: `http://10.104.13.39:8080`
- OhPay service: `http://10.104.6.155:8080`
- Core Account: `http://10.104.11.137:8080`
- Gateway Processor: `http://10.104.3.29:8080`

**⚠️ IPs hardcodeadas:** Las URLs de servicios internos están como IPs en los archivos de configuración, lo que dificulta el mantenimiento y el descubrimiento de servicios.

---

#### 16. `us-domain-details-toh` — Dominio de Datos de Tarjeta

| Atributo | Valor |
|----------|-------|
| **Propósito** | Lógica de negocio para **obtener datos sensibles de tarjeta** (número, CVV, vencimiento) de forma segura. |
| **Archivos Java** | 31 |
| **Controllers** | 2 |
| **Tests** | 3 |
| **Spring Boot** | 3.5.7 |
| **Último commit** | 2025-11-06 |

**Endpoint único:**
- `POST /domain/detail/toh/v1/card/data` — Obtener datos de tarjeta

**Seguridad implementada:**
- **RSA+AES encryption** (tunki-encrypt-util 2.1.1)
- **JWT** (jjwt 0.12.1) para obfuscación de datos sensibles
- **AOP** con `@FohResponseValidate` para validación automática
- **Virtual Threads** habilitados
- **Redis** para cache de card details (TTL: 300 segundos)

**Configuración de encryption:**
- AES password configurable vía environment variable
- RSA public/private keys en base64
- JWT private key con flag de sanitización

---

#### 17. `us-domain-operations-toh` — Dominio de Operaciones

| Atributo | Valor |
|----------|-------|
| **Propósito** | Lógica de negocio para **cambio de PIN** de la tarjeta. |
| **Archivos Java** | 25 |
| **Controllers** | 2 |
| **Tests** | 3 |
| **Spring Boot** | 3.5.7 |
| **Último commit** | 2026-02-06 |

**Endpoint único:**
- `POST /domain/operation/toh/v1/pin/change` — Cambiar PIN

**Tecnología:**
- `sip` 3.3.0 + `encryption` 3.3.0 (Foundation libs)
- `obfuscate` 3.3.0 para JWT
- **GCP PubSub** configurado con 2 topics: `debit-payment-notification`, `debit-payment-notification-completed`
- **Virtual Threads** habilitados
- **Logstash-Logback-Encoder** para logging estructurado JSON

---

### SERVICIOS DE SOPORTE — 2 servicios

---

#### 18. `us-ext-foh` — Integración Externa FOH (⚠️ LEGACY CRÍTICO)

| Atributo | Valor |
|----------|-------|
| **Propósito** | Servicio de **integración externa** con FOH. Maneja usuarios financieros, notificaciones de cashout, transacciones interoperabilidad, y datos de procesador. |
| **Archivos Java** | **222** (segundo más grande) |
| **Controllers** | 8 |
| **Tests** | **50** (mayor cantidad de tests) |
| **Spring Boot** | **2.3.12.RELEASE** ⚠️ |
| **Java** | **1.8 (Java 8)** ⚠️ |
| **Servidor web** | **Jetty** (el resto usa Tomcat/Netty) |
| **Último commit** | 2025-12-02 |

**¿Por qué es crítico?**

Este es el servicio más problemático del ecosistema:

1. **Java 8** mientras todo el resto es Java 21. Esto significa:
   - No puede usar Virtual Threads
   - No tiene records, sealed classes, ni pattern matching
   - Las dependencias empiezan a dejar de soportar Java 8
   - Vulnerabilidades de seguridad sin parchar

2. **Spring Boot 2.3.12** (released 2021) — 4 años de atraso:
   - Sin soporte de seguridad desde hace años
   - Incompatible con Spring Boot 3.x (requiere migración a Jakarta EE)
   - Spring Cloud Greenwich (2019)

3. **Conecta a 11+ servicios internos** con timeouts de **100 segundos**:
   - us-core-operation-service (100s timeout)
   - us-core-account-service (100s timeout)
   - us-core-card-service (100s timeout)
   - us-core-transaction-service (100s timeout)
   - us-core-worker-service (100s timeout)
   - us-core-commerce-service (100s timeout)
   - us-component-notification-service (100s timeout)
   - us-core-customer-service (5s timeout — la excepción)
   - us-ux-customer-profile-service (5s timeout)
   - us-component-cache-service (5s timeout)
   - us-core-user-service (5s timeout)

4. **Swagger Code Generation** con 9 contratos JSON que generan clientes automáticamente
5. **Redis** (Jedis 3.0.1) para distributed locking y deduplicación
6. **GCP PubSub** para publicar eventos (7+ topics)
7. **Firebase Admin** para notificaciones push
8. **SSL deshabilitado** (`hostnameVerifier: (s, ssl) → true`)

**Endpoints:**
- `GET /foh/financial-user?documentType=X&documentNumber=Y` — Datos del usuario financiero
- `PUT /foh/user-email` — Actualizar email
- `PUT /foh/user-phone` — Actualizar teléfono (con interoperabilidad)
- `PUT /foh/disbursements` — Actualizar estado de desembolsos (bulk)
- `POST /foh/transaction` — Notificar transacción completada
- `POST /foh/interoperability-transaction` — Transacción de interoperabilidad
- `GET /foh/data-user?phone=X` — Datos de usuario por teléfono
- `GET /foh/processor/data-user?accountUuid=X` — Datos del procesador

---

#### 19. `agora-migration-database` — Migración de BD (placeholder)

| Atributo | Valor |
|----------|-------|
| **Propósito** | Repositorio para scripts de migración de base de datos del sistema Agora. |
| **Estado** | **Solo README template** — sin código, sin scripts, sin migraciones. |

**No tiene contenido activo.** Es un placeholder que nunca se desarrolló.

---

## 1.5 Librerías Internas Compartidas

El ecosistema depende de **12 librerías internas** hospedadas en Azure DevOps Artifacts:

| Librería | Versión(es) en uso | Repos que la usan | Propósito |
|----------|-------------------|-------------------|-----------|
| **tunki-common** | 1.5.0 — 1.5.13 | 18/19 | SSL utilities, logging config, constantes compartidas |
| **foundation-toh-spring-boot-httpclient** | 3.18.5 — 3.18.10 | 8 repos | HTTP client wrapper, interceptors, timeouts. Variante más usada. |
| **lib-foundation-toh** | 1.2.3 — 1.2.5 | 4 repos | Variante de foundation con Ports/Adapters. Incluye Redis, encryption. |
| **sip** | 3.3.0 | 3 repos | Tercera variante de foundation. Para SIP card operations. |
| **encryption** | 3.3.0 — 3.4.1 | 2 repos | Módulo de encriptación (complemento de sip) |
| **tunki-encrypt-util** | 2.1.1 | 4 repos | Encriptación RSA+AES para comunicación con FOH |
| **exception-handler** | 3.17.0 — 3.18.10 | 12 repos | Manejo de errores centralizado, GlobalExceptionHandler |
| **foh-response-validator** | 3.17.0 — 3.18.10 | 10 repos | Validación de respuestas del Core Bank FOH |
| **obfuscate** | 3.3.0 | 3 repos | JWT obfuscation para datos sensibles |
| **tunki-pubsub** | 1.7.2 | 1 repo (ext-foh) | Wrapper de GCP PubSub |
| **tunki-cache-redis** | 1.0.1 | 1 repo (ux-toh) | Redis cache abstraction |
| **logstash-logback-encoder** | 5.2 — 7.4 | 6 repos | Logging estructurado JSON para ELK/Logstash |

**⚠️ Problema de fragmentación:** Existen **3 variantes de la misma funcionalidad base** (HTTP client + foundation):
1. `foundation-toh-spring-boot-httpclient` (la más usada)
2. `lib-foundation-toh` (con Ports/Adapters)
3. `sip` (para operaciones SIP)

Esto genera confusión, mantenimiento triple, y comportamientos inconsistentes entre servicios.

---

# PARTE 2: HALLAZGOS TÉCNICOS CRÍTICOS

---

## 2.1 Resumen Visual de Problemas

```mermaid
mindmap
  root((Hallazgos<br/>Críticos))
    🔴 Riesgo Alto
      Sin protección contra<br/>double-submit en pagos
      Solo 1/19 servicios<br/>con Circuit Breaker
      Timeouts de 100s<br/>bloquean threads
      ext-foh en Java 8<br/>sin soporte de seguridad
      Auth-foh es SPOF<br/>sin fallback
    🟡 Riesgo Medio
      Duplicación de lógica<br/>de pagos en 2 servicios
      3 variantes de<br/>HTTP client
      9 versiones distintas<br/>de Spring Boot
      IPs hardcodeadas<br/>en configuraciones
      SSL verificación<br/>deshabilitada
    🟠 Deuda Técnica
      0 tests en<br/>gw-qproducts-toh
      MySQL pool max 10
      Sin distributed tracing
      Sin rate limiting
      V0 endpoints legacy<br/>sin deprecar
      Redis single instance<br/>para tokens
```

## 2.2 Hallazgo #1 — Sin protección contra pagos duplicados

**Severidad:** 🔴 CRÍTICA

**Situación:** Ninguno de los servicios de pago implementa **idempotency keys** ni **distributed locking**. Esto significa que:

- Si el usuario hace doble tap en "Pagar" → **se ejecutan 2 pagos**
- Si el frontend hace retry por timeout de red → **se ejecutan 2 pagos**
- Si hay un retry automático del load balancer → **se ejecutan 2 pagos**

Dado que los timeouts actuales son de **100 segundos**, la probabilidad de que el cliente haga retry por timeout es alta.

**Impacto:** Doble cobro al usuario. Requiere intervención manual del equipo de soporte para reversar.

**Donde se evidencia en código:**
- `us-ux-cmd-toh-apigee` y `us-ux-payment-toh` no verifican si el pago ya fue procesado
- `us-domain-payment-toh` no tiene tabla de idempotency ni distributed lock
- Ningún servicio envía ni valida el header `X-Idempotency-Key`

---

## 2.3 Hallazgo #2 — Circuit Breaker ausente en 18 de 19 servicios

**Severidad:** 🔴 CRÍTICA

**Situación:** Solo `us-ux-operations-toh` tiene Circuit Breaker (Resilience4j). Los otros 18 servicios no tienen ningún mecanismo de protección ante fallos del downstream (FOH Core Bank).

**¿Qué pasa cuando FOH se cae?**

```
Estado actual (sin CB):
FOH se cae → Todos los servicios siguen enviando requests →
Threads bloqueados 100s cada uno → Pool de threads agotado →
Servicios dejan de responder → Apigee devuelve 503 →
App muestra error al usuario → TODOS los usuarios afectados

Con Circuit Breaker:
FOH se cae → CB detecta failures → CB se abre →
Requests rechazados inmediatamente con fallback →
Servicios siguen respondiendo →
Solo funcionalidad FOH degradada → MÍNIMO impacto
```

---

## 2.4 Hallazgo #3 — Timeouts de 100 segundos

**Severidad:** 🔴 ALTA

**Situación:** Los timeouts HTTP hacia el FOH Core Bank están configurados en **100 segundos** en la mayoría de los servicios (evidenciado en `us-ext-foh/application-dev.properties`).

**Impacto:**
- Un thread bloqueado 100s = 1 thread menos disponible para atender requests
- Con pool de threads de ~200 (Tomcat default), solo 200 requests lentos agotan el servidor
- Efecto cascada: UX espera a Gateway, Gateway espera a FOH → 100s × 2 capas = timeout de hasta 200s para el usuario

**Valor correcto:** Las mejores prácticas de sistemas financieros recomiendan **5-15 segundos** como timeout máximo, con retry automático si es idempotente.

---

## 2.5 Hallazgo #4 — ext-foh es un riesgo de seguridad activo

**Severidad:** 🔴 ALTA

**Situación:** `us-ext-foh` corre Java 8 y Spring Boot 2.3.12, ambos **fuera de soporte de seguridad**:

| Componente | Versión actual | Fin de soporte | Años sin soporte |
|-----------|---------------|----------------|-----------------|
| Java 8 | 1.8 | Mar 2025 (Oracle public) | ~1 año |
| Spring Boot 2.3 | 2.3.12 | Mayo 2021 | **~5 años** |
| Spring Cloud Greenwich | SR1 | ~2020 | **~6 años** |
| Jetty (embedded) | 9.x | ~2023 | **~3 años** |

Adicionalmente, **SSL hostname verification está deshabilitado** (`hostnameVerifier: (s, ssl) → true`), lo que permite ataques man-in-the-middle.

---

## 2.6 Hallazgo #5 — auth-foh como Single Point of Failure

**Severidad:** 🔴 ALTA

**Situación:** `us-gateway-auth-foh` es un servicio transversal del que **dependen todos los demás**. Sin embargo:

- Redis es **single instance** (no cluster) → si Redis falla, no hay cache de tokens
- **No tiene circuit breaker** → si FOH OAuth falla, auth-foh falla, y todo el ecosistema falla
- Timeout de **100s** hacia FOH → threads bloqueados
- **No hay pre-warming de tokens** → token expirado + request concurrente = todos esperan

---

## 2.7 Tabla Resumen de Hallazgos por Impacto

| # | Hallazgo | Impacto | Servicios afectados | Esfuerzo de fix |
|---|----------|---------|---------------------|-----------------|
| 1 | Sin idempotency en pagos | Double-charging | 4 servicios de pago | Alto |
| 2 | Sin circuit breaker | Cascading failures | 18/19 servicios | Medio |
| 3 | Timeouts de 100s | Thread exhaustion | 19/19 servicios | Bajo (config) |
| 4 | ext-foh Java 8 legacy | Seguridad, mantenimiento | 1 servicio (crítico) | Alto |
| 5 | auth-foh es SPOF | Total system failure | 19/19 servicios | Medio |
| 6 | Duplicación de pagos | Mantenimiento doble | 2 servicios | Medio |
| 7 | 3 variantes de HTTP client | Inconsistencia | 19/19 servicios | Alto |
| 8 | MySQL pool max=10 | Connection exhaustion | 1 servicio | Bajo (config) |
| 9 | 0 tests en gw-qproducts | Regresiones silenciosas | 1 servicio | Medio |
| 10 | Sin distributed tracing | No observability | 19/19 servicios | Medio |

---

# PARTE 3: PROPUESTA DE MIGRACION v3.4

> **Actualizado 2026-03-12** — Esta seccion refleja la propuesta v3.4 (18→15 MS).
> Ver [`migration-proposal-v3.md`](migration-proposal-v3.md) para el detalle completo.

---

## 3.1 Vision de la Solucion

**Reestructurar 18 microservicios en 15**, organizados en **3 capas por scope de negocio** (Journey, Producto, Negocio), con naming convention uniforme (`jn/pd/bs`), patrones de resiliencia, OTP centralizado y MongoDB como database principal.

```mermaid
graph LR
    subgraph "ACTUAL: 18 servicios (3 capas tecnicas)"
        direction TB
        A1["8 UX/BFF"]
        A2["6 Gateway"]
        A3["3 Domain"]
        A4["1 Auth (fuera de scope)"]
    end

    subgraph "NUEVO: 15 servicios (3 capas de negocio)"
        direction TB
        N0["🟡 1 Journey<br/>jn-sip-toh-dispatcher"]
        N1["🟠 8 Producto<br/>home · eecc · campaigns · installments<br/>cash-credit · cash-advance · defer · credit-line"]
        N2["🔵 6 Negocio<br/>payments · product-requests<br/>activation · card-change-pin<br/>card-config · card-cvv-data"]
    end

    A1 -->|"se redistribuyen"| N0 & N1 & N2
    A2 -->|"se eliminan"| N1 & N2 & N3
    A3 -->|"se absorben"| N2

    style N0 fill:#fcc419,stroke:#f59f00,color:#000
    style N1 fill:#ff922b,stroke:#e8590c,color:#fff
    style N2 fill:#339af0,stroke:#1c7ed6,color:#fff
```

## 3.2 ¿Por que 15 servicios y naming convention?

**Principio: 1 MS = 1 scope de negocio**, con naming convention `{tipo}-sip-toh-{micro}` (3 prefijos: jn/pd/bs).

| Capa | Prefijo | MS | Naturaleza | Patron tecnico |
|------|---------|-----|-----------|---------------|
| **Journey** | `jn` | 1: dispatcher | Routing non-blocking, channel-aware | WebFlux (unico MS reactivo) |
| **Producto** | `pd` | 8: home, eecc, campaigns, installments, cash-credit, cash-advance, defer, credit-line | Read-heavy (producto), campaign-driven (sub-producto) | MVC + Virtual Threads + Multi-Level Cache |
| **Negocio** | `bs` | 6: payments, product-requests, activation, card-change-pin, card-config, card-cvv-data | Write-heavy, transaccional, OTP | MVC + VT + Idempotency + Distributed Lock |

**¿Por que no menos MS (e.g., 4 como en v1)?**
- 4 MS genera monolitos internos — payments + activation + card-config en un solo servicio acopla dominios con ciclos de vida diferentes
- Deploy de un fix en pagos fuerza re-deploy de activacion — riesgo innecesario en sistema financiero

**¿Por que no mas de 15?**
- Cada MS tiene justificacion de bounded context (ver propuesta v3.4)
- Maven archetype + shared libs reduce el overhead operacional
- 15 MS con naming convention (3 prefijos) es manejable y permite deploy independiente

**Auth y OTP:**
- Auth esta fuera de scope — la autenticacion la maneja FOH directamente
- OTP centralizado en `bs-sip-toh-product-requests` para TODOS los sub-productos (cash-credit, cash-advance, defer, credit-line)
- MS que necesitan OTP propio (card-cvv-data, payments, card-change-pin) llaman directo a `us-core-user`

## 3.3 Arquitectura TO-BE v3.4

```mermaid
graph TB
    APP["📱 App SIP"] --> APIGEE["🌐 Apigee"]
    APIGEE --> DISP

    subgraph journey ["🟡 JOURNEY (1 MS)"]
        DISP["jn-sip-toh-dispatcher<br/><i>WebFlux · Channel-Aware</i>"]
    end

    subgraph product ["🟠 PRODUCTO (8 MS)"]
        direction LR
        subgraph prod_core ["Producto"]
            P1["home"]
            P2["eecc"]
            P3["campaigns"]
            P4["installments"]
        end
        subgraph prod_sub ["Sub-Producto"]
            P5["cash-credit"]
            P6["cash-advance"]
            P7["defer"]
            P8["credit-line"]
        end
    end

    subgraph business ["🔵 NEGOCIO (6 MS)"]
        direction LR
        B1["payments"]
        B2["product-requests<br/><i>OTP centralizado</i>"]
        B3["activation"]
        B4["card-change-pin"]
        B5["card-config"]
        B6["card-cvv-data"]
    end

    DISP --> P1 & P2 & P3 & P4
    DISP -->|"Simulations (directo)"| P5 & P6 & P7 & P8
    DISP --> B1 & B2 & B3 & B4 & B5 & B6

    P3 -.->|"Navegacion<br/>(gateway READ)"| P5 & P6 & P7 & P8
    B2 ==>|"Ejecutar post-OTP<br/>(WRITE)"| P5 & P6 & P7 & P8

    style DISP fill:#fcc419,stroke:#f59f00,color:#000
    style P1 fill:#ff922b,stroke:#e8590c,color:#fff
    style P2 fill:#ff922b,stroke:#e8590c,color:#fff
    style P3 fill:#ff922b,stroke:#e8590c,color:#fff
    style P4 fill:#ff922b,stroke:#e8590c,color:#fff
    style P5 fill:#e8590c,stroke:#c92a2a,color:#fff
    style P6 fill:#e8590c,stroke:#c92a2a,color:#fff
    style P7 fill:#e8590c,stroke:#c92a2a,color:#fff
    style P8 fill:#e8590c,stroke:#c92a2a,color:#fff
    style B1 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B2 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B3 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B4 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B5 fill:#339af0,stroke:#1c7ed6,color:#fff
    style B6 fill:#339af0,stroke:#1c7ed6,color:#fff
```

> **Leyenda:** 🟠 naranja claro = Producto (`pd-sip-toh-*`), naranja oscuro = Sub-Producto (`pd-sip-toh-*`), 🔵 azul = Negocio (`bs-sip-toh-*`)
> **Linea punteada (-.->):** Navegacion — `campaigns` actua como gateway READ a sub-productos (elegibilidad, info de campana).
> **Linea gruesa (==>):** Ejecucion OTP — `product-requests` delega ejecucion post-OTP a sub-productos (WRITE).
> **Infraestructura (no mostrada):** Todos los MS → MongoDB (DB propia), Redis (cache/locks), 8 Core Services.

## 3.4 Decisiones Tecnicas Clave (ADRs v3.4)

### ADR-001: WebFlux solo para Dispatcher, Virtual Threads para el resto

| Aspecto | jn-sip-toh-dispatcher | Demas 14 MS |
|---------|----------------------|-------------|
| **Modelo** | WebFlux (non-blocking) | MVC + Virtual Threads |
| **Razon** | Routing puro, sin logica de negocio | Flujos secuenciales (validar → lock → ejecutar → persist) |
| **Concurrencia** | Event loop (Netty) | VT: ~1KB por thread, 10K+ concurrentes |
| **Beneficio** | Maximo throughput para routing | Codigo simple de debuggear + @Transactional funciona nativamente |

**Decision:** WebFlux **solo** en el dispatcher. Si el equipo no se siente comodo, alternativa: **Spring Cloud Gateway** (configuracion declarativa, sin codigo custom).

### ADR-002: MongoDB reemplaza MySQL como database principal

| Aspecto | MySQL (AS-IS) | MongoDB (TO-BE) |
|---------|---------------|-----------------|
| **Uso actual** | Solo 1 MS con DB propia (ux-toh) | 14 databases (1 por MS, excepto dispatcher) |
| **Schema** | Relacional, migraciones Flyway | Documentos flexibles, schema validation |
| **Outbox** | Polling cada 1s | Change Streams (~50ms) |
| **Escalamiento** | Vertical | Horizontal (Replica Set, sharding futuro) |

### ADR-003: Idempotency + Distributed Lock para transacciones financieras

Aplica a: `bs-sip-toh-payments`, `bs-sip-toh-product-requests`, `pd-sip-toh-cash-credit`, `pd-sip-toh-cash-advance`

```mermaid
sequenceDiagram
    participant App as 📱 App
    participant Pay as 🔵 bs-sip-toh-payments
    participant Redis as 🔴 Redis
    participant Mongo as 🍃 MongoDB
    participant Core as 🏛️ Core

    App->>Pay: POST /debit-card<br/>X-Idempotency-Key: abc-123
    Pay->>Mongo: Check idempotency key
    alt Ya procesado
        Mongo-->>Pay: Respuesta cacheada
        Pay-->>App: 200 OK (sin re-ejecutar)
    else Nuevo
        Pay->>Redis: SETNX lock:payment:user-456 (30s)
        Pay->>Core: Ejecutar pago
        Note over Pay,Mongo: MongoDB ACID Transaction
        Pay->>Mongo: INSERT payment + idempotency + outbox
        Pay->>Redis: DEL lock
        Pay-->>App: 200 OK
        Mongo-->>Mongo: Change Stream → Pub/Sub
    end
```

### ADR-004: Strangler Fig para migracion gradual

- Deploy MS nuevo **junto al legacy** (shadow mode 2 semanas)
- Apigee traffic split: 10% → 50% → 100% (canary deployment)
- **Rollback automatico** si error_rate > 0.5%
- Cada fase entrega valor independiente (no es todo-o-nada)

### ADR-005: OTP centralizado en `bs-sip-toh-product-requests` (NUEVO v3.4)

| Aspecto | v3.3 (OTP embebido) | v3.4 (OTP centralizado) |
|---------|---------------------|------------------------|
| **OTP** | Cada sub-producto maneja su propio OTP | `product-requests` centraliza para todos |
| **Consistency** | 4 implementaciones distintas de OTP | 1 implementacion, 1 punto de auditoria |
| **Hop adicional** | No | Si: product-requests → sub-producto (+2-3s) |
| **SPOF** | Distribuido (no SPOF) | Centralizado (mitigado con multi-replica) |

**Decision:** Centralizar OTP. El beneficio de consistencia y auditoria supera el costo del hop adicional. Simulaciones van DIRECTO al sub-producto (sin OTP).

### ADR-006: Prefijo `pd` unificado para productos y sub-productos (NUEVO v3.4)

- En v3.3: 4 prefijos (`jn`, `pd`, `bs`, `product`) — `product` solo para sub-productos
- En v3.4: 3 prefijos (`jn`, `pd`, `bs`) — sub-productos comparten `pd` con productos
- **Razon:** Simplifica naming, reduccion de conceptos mentales, sub-productos SON productos derivados

### ADR-007: Multi-canal con headers estandarizados (NUEVO v3.4)

- Un solo set de endpoints para todos los canales (mobile, web, desktop)
- Dispatcher adapta timeouts/routing por canal via headers (`X-Platform`, `X-App-Version`, `X-Channel`)
- No se crean BFFs por canal — la diferenciacion es via headers, no via endpoints

---

## 3.5 Reduccion de Hops

```mermaid
graph LR
    subgraph "ACTUAL: 4 hops"
        C1["App"] -->|"5ms"| AP1["Apigee"]
        AP1 -->|"10ms"| UX["UX Service"]
        UX -->|"10ms"| GW["Gateway"]
        GW -->|"10ms"| F1["FOH"]
    end

    subgraph "NUEVO: 2-3 hops"
        C2["App"] -->|"5ms"| AP2["Apigee"]
        AP2 -->|"~5ms"| DISP2["Dispatcher"]
        DISP2 -->|"~5ms"| MS["MS Destino"]
        MS --> F2["FOH"]
    end

    style UX fill:#ffc9c9,stroke:#e03131
    style GW fill:#ffc9c9,stroke:#e03131
    style DISP2 fill:#fcc419,stroke:#f59f00
    style MS fill:#d3f9d8,stroke:#2f9e44
```

**Ahorro:** 20-40ms de latencia + eliminacion de 2 ciclos de serializacion/deserializacion por request.

---

# PARTE 4: ROADMAP, METRICAS Y RIESGOS (v3.4)

---

## 4.1 Timeline de Migracion (~38 semanas)

```mermaid
gantt
    title Migracion v3.4 (~38 semanas)
    dateFormat YYYY-MM-DD
    axisFormat %b %Y

    section Phase 0 — Foundation (2 sem)
    Infra MongoDB + Redis Cluster             :f0, 2026-03-16, 14d
    Maven Archetype SB4 + shared libs         :f1, 2026-03-16, 14d

    section Phase 1 — Journey + Producto (8 sem)
    jn-sip-toh-dispatcher (WebFlux)           :jn1, after f0, 14d
    pd-sip-toh-home                           :p1, after f0, 14d
    pd-sip-toh-eecc                           :p2, after f0, 21d
    pd-sip-toh-campaigns                      :p3, after f0, 14d
    pd-sip-toh-installments                   :inst1, after f0, 14d
    Shadow + Cutover Journey+Producto         :c1, after p2, 14d

    section Phase 2 — Negocio + OTP (10 sem)
    bs-sip-toh-payments                       :pay1, after c1, 21d
    bs-sip-toh-product-requests (OTP)         :pr1, after c1, 21d
    bs-sip-toh-activation                     :act1, after c1, 10d
    bs-sip-toh-card-change-pin                :pin1, after c1, 7d
    bs-sip-toh-card-config                    :cfg1, after c1, 7d
    bs-sip-toh-card-cvv-data                  :cvv1, after c1, 14d
    Shadow + Cutover Negocio                  :c2, after pay1, 14d

    section Phase 3 — Sub-Productos + OTP Integration (8 sem)
    pd-sip-toh-cash-credit                    :cc1, after c2, 14d
    pd-sip-toh-cash-advance                   :ca1, after c2, 14d
    pd-sip-toh-defer                          :df1, after c2, 10d
    pd-sip-toh-credit-line                    :cl1, after c2, 7d
    Integracion OTP product-requests          :otp1, after cc1, 14d
    Shadow + Cutover Sub-Productos            :c3, after otp1, 14d

    section Phase 4 — Cleanup (2 sem)
    Decommission legacy repos                 :cl, after c3, 14d
```

| Phase | Duracion | Que se logra | Repos legacy eliminados |
|-------|----------|-------------|------------------------|
| **0 — Foundation** | 2 sem | MongoDB, Redis Cluster, Maven archetype, shared libs | 0 |
| **1 — Journey + Producto** | 8 sem | 5 MS nuevos (dispatcher + home + eecc + campaigns + installments) | ~9 repos |
| **2 — Negocio + OTP** | 10 sem | 6 MS nuevos (payments, product-requests, activation, pin, config, cvv) | ~6 repos |
| **3 — Sub-Productos + OTP** | 8 sem | 4 MS nuevos (cash-credit, cash-advance, defer, credit-line) + integracion OTP | ~3 repos |
| **4 — Cleanup** | 2 sem | Decommission repos legacy, documentacion | Archivados |
| **TOTAL** | **~38 sem** | **18 → 15 MS** | **18 repos legacy** |

---

## 4.2 Metricas de Exito (KPIs)

| Categoria | Metrica | Actual (AS-IS) | Target (TO-BE) | Mejora |
|-----------|---------|----------------|----------------|--------|
| **Performance** | P99 latencia queries | 2-5s (4 hops) | <500ms (2 hops) | **4-10x** |
| | P99 latencia pagos | 5-10s (100s timeout) | <1s (10s timeout) | **5-10x** |
| | Max TPS | ~100-200 | >1,000 | **5-10x** |
| **Reliability** | Circuit breaker coverage | 5% (1/19) | 100% (15/15) | **20x** |
| | Timeout FOH | 100s (uniforme) | 3-15s (per-endpoint) | **7-33x** |
| | Idempotency en pagos | 0% | 100% | **critico** |
| | OTP centralizado | Embebido (3 MS) | 1 MS dedicado (product-requests) | **unificado** |
| **Operacional** | Servicios en produccion | 18 (3 capas tecnicas) | 15 (3 capas negocio) | **-17% repos** |
| | Versiones Spring Boot | 9 distintas | 1 (SB 4.0) | **unificado** |
| | Variantes HTTP client | 3 foundation libs | 1 shared lib | **unificado** |
| | Database | MySQL (1 MS) + none | MongoDB (14 dbs) | **data ownership** |
| | Redis | Single instance | Cluster (6 nodos) | **HA + failover** |

---

## 4.3 Comparativa AS-IS vs TO-BE v3.4

```mermaid
graph TB
    subgraph "AS-IS (18 repos)"
        direction TB
        AS1["3 capas tecnicas (UX/GW/Domain)"]
        AS2["Java 8 + 21 (mixto)"]
        AS3["Timeouts: 100s uniforme"]
        AS4["Circuit Breaker: 1/18"]
        AS5["Sin Idempotency"]
        AS6["4 hops por request"]
        AS7["Naming inconsistente"]
        AS8["Sin DB propia (excepto 1)"]
        AS9["OTP embebido (3 MS)"]
    end

    subgraph "TO-BE v3.4 (15 MS)"
        direction TB
        TO1["3 capas de negocio (Jn/Pd/Bs)"]
        TO2["Java 25 LTS unificado"]
        TO3["Timeouts: 3-15s per-endpoint"]
        TO4["Circuit Breaker: 15/15"]
        TO5["Idempotency + Distributed Lock"]
        TO6["2-3 hops por request"]
        TO7["Naming: {tipo}-sip-toh-{micro}"]
        TO8["MongoDB: 14 databases"]
        TO9["OTP centralizado (1 MS)"]
    end

    AS1 -.->|"reorganiza"| TO1
    AS2 -.->|"unifica"| TO2
    AS3 -.->|"granulariza"| TO3
    AS4 -.->|"generaliza"| TO4
    AS5 -.->|"implementa"| TO5
    AS6 -.->|"reduce"| TO6
    AS7 -.->|"estandariza"| TO7
    AS8 -.->|"data ownership"| TO8
    AS9 -.->|"centraliza"| TO9

    style AS1 fill:#ffc9c9,stroke:#e03131
    style AS3 fill:#ffc9c9,stroke:#e03131
    style AS4 fill:#ffc9c9,stroke:#e03131
    style AS5 fill:#ffc9c9,stroke:#e03131
    style AS9 fill:#ffc9c9,stroke:#e03131
    style TO1 fill:#d3f9d8,stroke:#2f9e44
    style TO3 fill:#d3f9d8,stroke:#2f9e44
    style TO4 fill:#d3f9d8,stroke:#2f9e44
    style TO5 fill:#d3f9d8,stroke:#2f9e44
    style TO7 fill:#d3f9d8,stroke:#2f9e44
    style TO9 fill:#d3f9d8,stroke:#2f9e44
```

---

## 4.4 Analisis de Riesgos (Top 7)

> Ver [`risk-matrix-v3.md`](risk-matrix-v3.md) para la matriz completa de 16 riesgos.

| # | Riesgo | I×P | Score | Mitigacion clave |
|---|--------|-----|-------|-----------------|
| R03 | 15 MS overhead operacional | 3×4 | **12** 🟠 | Maven archetype + Helm charts + GitOps |
| R08 | Migracion MySQL → MongoDB | 4×3 | **12** 🟠 | Dual-write + validacion post-migracion |
| R10 | Scope creep durante migracion | 3×4 | **12** 🟠 | Feature freeze + cadencia bisemanal |
| R14 | Complejidad de rollback | 4×3 | **12** 🟠 | Canary deployment + dual-write 48h |
| R01 | Core services downtime | 5×2 | **10** 🟠 | Circuit breaker obligatorio + shadow mode |
| R15 | Product-requests orchestration overhead | 3×3 | **9** 🟡 | Tier 4 timeout (15s) + idempotency + circuit breaker |
| R16 | OTP centralization SPOF | 4×2 | **8** 🟡 | Multi-replica + health checks + READ ops unaffected |

---

## 4.5 Preguntas Frecuentes para el LT

**P: ¿Hay riesgo de afectar a los usuarios durante la migracion?**
R: Minimo. Usamos Strangler Fig con canary deployment (10% → 50% → 100%). Shadow mode 2 semanas antes de cada cutover. Rollback en <15 minutos.

**P: ¿Por que 15 MS y no menos (como v1 proponia 4)?**
R: 4 MS genera monolitos internos que acoplan dominios con ciclos de vida distintos. 15 MS con naming convention (3 prefijos: jn/pd/bs) y Maven archetype es operacionalmente manejable y permite deploy independiente por bounded context. El MS adicional (product-requests) centraliza OTP para sub-productos, evitando duplicacion en 4 MS.

**P: ¿Cuanto tiempo va a tomar?**
R: ~38 semanas (~9.5 meses) en 4 fases. Phase 1 (Journey + Producto) ya entrega valor a las 10 semanas. Cada fase es independiente.

**P: ¿Necesitamos nueva infraestructura?**
R: Si. MongoDB 7.x (Replica Set), Redis Cluster (6 nodos), GCP Pub/Sub. El costo se compensa con la eliminacion de capas intermedias (6 gateways).

**P: ¿El frontend necesita cambios?**
R: No durante la migracion. Apigee re-rutea transparentemente. Los nuevos endpoints siguen la convencion `/{tipo}-sip-toh-{micro}/v1/{resource}` — compatible con el contrato actual. La estrategia multi-canal (headers X-Platform, X-App-Config, X-App-Version) permite diferenciar comportamiento sin cambiar endpoints.

**P: ¿Por que centralizar OTP en un MS dedicado?**
R: Evita duplicar logica OTP en 4 sub-productos. `bs-sip-toh-product-requests` centraliza: generacion OTP, validacion, idempotency y distributed lock. Las simulaciones/validaciones van directo a cada sub-producto (sin OTP). Solo la ejecucion pasa por product-requests.

**P: ¿Que pasa con ext-foh (Java 8 legacy)?**
R: ext-foh queda fuera del scope de esta migracion. Cada MS nuevo integra directamente con los core services que necesita, eliminando la dependencia indirecta con ext-foh.

**P: ¿Que pasa si un MS nuevo falla post-cutover?**
R: Canary deployment con traffic split. Si error_rate > 0.5%, rollback automatico a legacy. MySQL se mantiene read-only 30 dias como safety net para MS transaccionales.

---

## DOCUMENTOS DE REFERENCIA

| Documento | Contenido | Ubicacion |
|-----------|-----------|-----------|
| **Esta guia** | Presentacion completa para LT (AS-IS + TO-BE v3.4) | `presentation-guide-lt.md` |
| **Propuesta v3.4** | Detalle de 15 MS, endpoints, diagramas, timeline | [`migration-proposal-v3.md`](migration-proposal-v3.md) |
| **Modelo C4** | 5 niveles: Context, Container, Component, Code, Deployment | [`c4-model-v3.md`](c4-model-v3.md) |
| **Matriz de Riesgos** | 16 riesgos con mitigacion, scoring, plan de monitoreo | [`risk-matrix-v3.md`](risk-matrix-v3.md) |
| **Guia Tecnica AS-IS** | Analisis detallado de 18 repos (2251+ lineas) | [`technical-guide-as-is.md`](technical-guide-as-is.md) |
| **Per-repo docs** | 18 documentos individuales por repositorio | [`as-is-repos/README.md`](as-is-repos/README.md) |
| **Implementation Guide** | Patrones de codigo, scaffolding, shared libs | [`implementation-guide.md`](implementation-guide.md) |
| **MongoDB Schemas** | Collections, indices, Change Streams, migracion | [`mongodb-schemas.md`](mongodb-schemas.md) |
| **Propuesta v2 (referencia)** | MongoDB schemas, Outbox pattern, propuestas de reactividad | [`migration-proposal-v2.md`](migration-proposal-v2.md) |
| **Propuesta v1 (historico)** | Propuesta original 19→4 MS | [`migration-proposal-toh.md`](migration-proposal-toh.md) |

---

> **Suite de Arquitectura Tunki TOH v3.4** — Ver [`as-is-repos/README.md`](as-is-repos/README.md) para el indice completo de documentacion.
