# us-ux-qry-toh-eecc-apigee - Documento Tecnico Completo

> **Generado:** 2026-03-09 | **Version del analisis:** basado en codigo fuente y `technical-guide-as-is.md`

---

## 1. Identidad del Servicio

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-ux-qry-toh-eecc-apigee` |
| **groupId** | `pe.indigital.tunki.ux` |
| **version** | `1.0.0` |
| **Spring Boot** | 3.5.7 |
| **Java** | 21 |
| **Puerto** | 8080 (configurable via `APP_PORT`) |
| **Base Paths** | `/q-cards-toh/v1/card-statements`, `/q-cards-toh/v0/card-statements` |
| **Virtual Threads** | SI (`spring.threads.virtual.enabled: true`) |
| **Circuit Breaker** | NO |
| **Capa Arquitectonica** | UX (BFF) |
| **Foundation Library** | `lib-foundation-toh` v1.2.3 |
| **Perfil de ambiente** | Dinamico via `APP_ENVIRONMENT` |
| **Feature SIP** | #07 - Estado de Cuenta |
| **Complejidad AS-IS** | Baja (2 controllers, 3 @Service, 6 endpoints) |

---

## 2. Proposito y Contexto de Negocio

### Feature SIP #07 - Estado de Cuenta (EECC)

Este microservicio implementa el **BFF (Backend for Frontend)** para la consulta de estados de cuenta de la tarjeta de credito OH. Opera dentro de un **dominio financiero regulado** con requerimientos de auditoria, lo que implica que toda la informacion expuesta esta sujeta a regulaciones de la SBS (Superintendencia de Banca, Seguros y AFP del Peru).

### Flujo de Negocio

El usuario interactua con la app movil de la siguiente manera:

1. Desde la vista de producto (`pd-sip-toh-home`), el usuario toca **"Estado de Cuenta"**.
2. El BFF solicita al gateway EECC (`us-gateway-qry-toh-eecc-apigee`) el detalle del estado de cuenta actual.
3. Se muestra el resumen: linea de credito, deuda total, pago minimo, pago mensual, fecha de corte.
4. El usuario puede navegar a **ciclos de facturacion** anteriores (hasta 6 ciclos).
5. Para cada ciclo, puede ver el **detalle consolidado por grupo**: compras sin cuotas, compras en cuotas, comisiones, seguros, devoluciones, credito efectivo.
6. Dentro de cada grupo, puede expandir el detalle item por item.
7. El usuario puede descargar el **PDF del estado de cuenta** via un link generado por FOH.

### Caracteristicas del Dominio

- **Read-heavy:** Este servicio es exclusivamente de lectura (solo GET). No modifica datos.
- **Datos pesados:** Los estados de cuenta contienen informacion financiera detallada con multiples niveles de agrupacion, a diferencia de las transacciones que son livianas.
- **Picos de carga:** Se experimentan picos al **cierre de ciclo de facturacion** (mensual), cuando los usuarios consultan su nuevo estado de cuenta.
- **Regulado:** La informacion financiera del EECC esta regulada por la SBS. Las fechas, montos y conceptos deben ser exactos.

### Separacion de ux-product

La razon principal por la que este servicio existe como microservicio independiente (y no como parte de `us-ux-qry-toh-apigee-private`) es la **diferencia en el perfil de carga**: el EECC maneja payloads mas grandes y tiene patrones de acceso diferentes al resto de queries de producto. En v3, esta separacion se mantiene como `pd-sip-toh-eecc`.

### Transformacion UX

Este BFF realiza transformaciones significativas sobre los datos crudos del gateway:
- **Fechas:** Convierte fechas ISO a formato en espanol (ej: "15 de enero de 2026").
- **Montos:** Formatea montos a formato peruano con prefijo `S/` y signo (+/-).
- **Colores e iconos:** Asigna colores (rojo/verde) e iconos de Firebase segun el tipo de movimiento.
- **Descripciones:** Mapea IDs de grupo a descripciones en espanol (ej: grupo 0 = "Deuda inicial del mes").
- **Title case:** Convierte descripciones de comisiones a title case.

---

## 3. Arquitectura Interna

### Estructura de Paquetes

```
pe.indigital.tunki.ux/
|-- MainApplication.java                              # Main Spring Boot Application
|-- config/
|   |-- foundation/
|   |   |-- FoundationConfig.java                     # Configuracion Foundation lib (Redis, Auth, Customer, SipCardExecutor)
|   |-- interceptor/
|   |   |-- RequestHeaderInterceptor.java             # Interceptor MDC para trazabilidad con RequestHeaderEnum
|   |-- web/
|       |-- ApplicationConfig.java                    # PropertySources config
|       |-- CustomJsonSerializable.java               # Deserializadores custom Jackson (String, Integer)
|       |-- WebConfig.java                            # Registro del interceptor de headers
|-- controller/
|   |-- CardStatementController.java                  # Controller v1 - 5 endpoints con transformacion UX
|   |-- CardStatementRawController.java               # Controller v0 - 1 endpoint raw passthrough
|   |-- parser/
|       |-- CardStatementParser.java                  # Parser FOH->UX con 9 metodos de transformacion
|-- business/
|   |-- CardStatementServiceImpl.java                 # Service principal - Strategy pattern con 7 handlers
|   |-- CardStatementRawServiceImpl.java              # Service raw - passthrough sin transformacion
|   |-- input/
|   |   |-- GatewayTohPort.java                       # Puerto de entrada - interfaz con 11 metodos (gateway v1)
|   |   |-- GatewayRawTohPort.java                    # Puerto de entrada - interfaz raw (gateway v0)
|   |-- output/
|   |   |-- CardStatementService.java                 # Interfaz de servicio v1
|   |   |-- CardStatementRawService.java              # Interfaz de servicio v0
|   |-- domain/
|       |-- DetailType.java                           # Enum con 7 tipos de detalle consolidado
|       |-- DetailsResponse.java                      # DTO respuesta detalle EECC
|       |-- DetailsFohResponse.java                   # DTO respuesta FOH detalle
|       |-- BillingCycleResponse.java                 # DTO respuesta ciclos facturacion
|       |-- BillingCycleFohResponse.java              # DTO respuesta FOH ciclos
|       |-- BillingCycleFohDetailResponse.java        # DTO detalle ciclo FOH
|       |-- BillingCycleDetailResponse.java           # DTO detalle ciclo UX
|       |-- ConsolidatedDetailsResponse.java          # DTO generico consolidado <T>
|       |-- GroupResponse.java                        # DTO respuesta grupos
|       |-- GroupFohResponse.java                     # DTO respuesta FOH grupos
|       |-- GroupResponseDetails.java                 # DTO detalle grupo individual
|       |-- PendingPurchases[Foh]Response.java        # DTOs compras pendientes
|       |-- FeesPenalties[Foh|Item|ItemFoh]Response   # DTOs comisiones y penalidades
|       |-- MultipleInstallmentPurchases[*]Response   # DTOs compras multiples cuotas
|       |-- NonInstallmentPurchases[*]Response        # DTOs compras sin cuotas
|       |-- CashLoanInstallments[*]Response           # DTOs cuotas credito efectivo
|       |-- RefundsAdjustments[*]Response             # DTOs devoluciones y ajustes
|       |-- Insurance[*]Response                      # DTOs seguros
|       |-- PdfLink[Foh]Response.java                 # DTOs link PDF
|-- service/
|   |-- proxy/
|       |-- GatewayTohRestAdapter.java                # Adapter HTTP v1 -> gateway EECC via SipCardExecutor
|       |-- TohRawRestAdapter.java                    # Adapter HTTP v0 -> gateway EECC raw
|-- utils/
    |-- Constants.java                                # Constantes: descripciones grupos, headers adicionales
    |-- HeadersUtil.java                              # Utilidad para propagar headers (X-Transactional-Id, X-App-Config)
    |-- AmountUtils.java                              # Formateo de montos: S/ +/-, 2 decimales
    |-- TextUtils.java                                # Utilidad toTitleCase (excluye "de")
    |-- exception/
        |-- ApiExceptionHandler.java                  # @ControllerAdvice para HttpClientException
        |-- ApiResponseError.java                     # DTO error response (code, message)
```

**Total clases Java:** 61 (2 controllers, 2 services, 2 adapters, 1 parser, ~40 domain DTOs, 7 config/utils)

### Patron Hexagonal Simplificado

El servicio implementa una variante simplificada de arquitectura hexagonal:
- **Puertos de entrada:** `GatewayTohPort`, `GatewayRawTohPort` (interfaces)
- **Adaptadores:** `GatewayTohRestAdapter`, `TohRawRestAdapter` (implementaciones HTTP)
- **Servicio de dominio:** `CardStatementServiceImpl` (logica de negocio + strategy pattern)
- **Parser:** `CardStatementParser` (transformacion FOH -> UX)

---

## 4. Diagrama de Flujo

### Flujo Principal (v1 - con transformacion UX)

::: mermaid
sequenceDiagram
    participant App as App Movil
    participant Apigee as Apigee Gateway
    participant UX as us-ux-qry-toh-eecc
    participant GW as us-gateway-qry-toh-eecc
    participant FOH as FOH API (tarjetaoh)
    participant Redis as Redis (Auth Cache)
    participant Customer as us-core-customer
    participant Auth as us-gateway-auth-foh

    App->>Apigee: GET /q-cards-toh/v1/card-statements/{endpoint}
    Apigee->>UX: Forward con headers (X-User-Id, X-Transactional-Id, X-App-Config)

    Note over UX: RequestHeaderInterceptor -> MDC

    UX->>UX: CardStatementController recibe request
    UX->>UX: CardStatementServiceImpl procesa

    Note over UX,GW: SipCardExecutor (Foundation lib)

    UX->>Redis: Buscar token FOH en cache (TTL: 250s)

    alt Token no existe en cache
        UX->>Customer: GET /customer (resolver customer ID)
        Customer-->>UX: Customer data
        UX->>Auth: POST /auth (obtener token FOH)
        Auth-->>UX: Token FOH
        UX->>Redis: Guardar token (TTL: 250s)
    end

    UX->>GW: GET /gateway/q-cards-toh/v1/card-statements/{endpoint}
    GW->>FOH: GET /cuentas/v1/eecc/{endpoint-foh}
    FOH-->>GW: Respuesta FOH (datos crudos)
    GW-->>UX: Respuesta transformada (nivel gateway)

    UX->>UX: CardStatementParser transforma datos
    Note over UX: Formateo fechas espanol, montos S/, colores, iconos

    UX-->>Apigee: Respuesta UX formateada
    Apigee-->>App: JSON con datos listos para renderizar
:::

### Flujo Detalle Consolidado (Strategy Pattern)

::: mermaid
flowchart TD
    REQ[GET /{statementId}/consolidated-details?type=X] --> CTRL[CardStatementController]
    CTRL --> SVC[CardStatementServiceImpl.getDetailsByType]
    SVC --> ENUM[DetailType.fromValue type]

    ENUM --> MAP{detailsHandlers Map}

    MAP -->|pending-purchases| PP[getPendingPurchasesDetails]
    MAP -->|multiple-installment-purchases| MIP[getMultipleInstallmentPurchasesDetails]
    MAP -->|fees-penalties| FP[getFeesPenaltiesDetails]
    MAP -->|non-installment-purchases| NIP[getNonInstallmentPurchasesDetails]
    MAP -->|cash-loan-installments| CLI[getCashLoanInstallmentsDetails]
    MAP -->|refunds-adjustments| RA[getRefundsAdjustmentsDetails]
    MAP -->|insurance| INS[getInsuranceDetails]

    PP --> GW[Gateway EECC]
    MIP --> GW
    FP --> GW
    NIP --> GW
    CLI --> GW
    RA --> GW
    INS --> GW

    GW --> PARSER[CardStatementParser]
    PARSER --> RESP["ConsolidatedDetailsResponse&lt;T&gt;"]
:::

---

## 5. Endpoints REST

### Controller v1: CardStatementController

| # | Metodo | Path | Descripcion | Params | Response Type |
|---|--------|------|-------------|--------|---------------|
| 1 | GET | `/q-cards-toh/v1/card-statements/details` | Detalle del estado de cuenta actual (resumen principal) | - | `DetailsResponse` |
| 2 | GET | `/q-cards-toh/v1/card-statements/billing-cycles` | Lista de ciclos de facturacion (max 6) | - | `BillingCycleResponse` |
| 3 | GET | `/q-cards-toh/v1/card-statements/{statementId}/consolidated-details` | Detalle consolidado por tipo de grupo | `@PathVariable statementId`, `@RequestParam type` | `ConsolidatedDetailsResponse<?>` |
| 4 | GET | `/q-cards-toh/v1/card-statements/{statementId}/group-details` | Lista de grupos del EECC con montos | `@PathVariable statementId` | `GroupResponse` |
| 5 | GET | `/q-cards-toh/v1/card-statements/{statementId}/pdf-link` | URL para descargar el PDF del EECC | `@PathVariable statementId` | `PdfLinkResponse` |

### Controller v0: CardStatementRawController (Legacy)

| # | Metodo | Path | Descripcion | Params | Response Type |
|---|--------|------|-------------|--------|---------------|
| 6 | GET | `/q-cards-toh/v0/card-statements/details` | Detalle raw sin transformacion UX | - | `Object` |

**Total endpoints:** 6 (5 v1 + 1 v0 legacy)

### Tipos de Detalle Consolidado (enum DetailType)

El endpoint `consolidated-details` utiliza un query param `type` que acepta 7 valores:

| Valor | Descripcion | Grupo ID |
|-------|-------------|----------|
| `pending-purchases` | Compras pendientes / Deuda inicial del mes | 0 |
| `non-installment-purchases` | Compras sin cuotas | 1 |
| `multiple-installment-purchases` | Compras en varias cuotas | 2 |
| `insurance` | Seguros contratados | 3 |
| `cash-loan-installments` | Cuotas de credito efectivo | 4 |
| `fees-penalties` | Comisiones, gastos e intereses | 5 |
| `refunds-adjustments` | Devoluciones, ajustes y compras no reconocidas | 6 |

---

## 6. Dependencias Maven

### Dependencias de Produccion

| GroupId | ArtifactId | Version | Proposito |
|---------|-----------|---------|-----------|
| `org.springframework.boot` | `spring-boot-starter-web` | 3.5.7 (parent) | Framework web MVC |
| `org.springframework.boot` | `spring-boot-starter-actuator` | 3.5.7 (parent) | Health checks y metricas |
| `org.springframework.boot` | `spring-boot-starter-validation` | 3.5.7 (parent) | Validacion Bean (Jakarta) |
| `pe.indigital.toh.foundation` | `lib-foundation-toh` | **1.2.3** | SipCardExecutor, sesion FOH, Redis auth cache |
| `pe.indigital.tunki.common` | `tunki-common` | 1.5.0 | Utilidades comunes del ecosistema Tunki |
| `org.projectlombok` | `lombok` | 1.18.30 | Reduccion boilerplate (optional) |
| `net.logstash.logback` | `logstash-logback-encoder` | 7.4 | Logging JSON estructurado para ELK |

### Dependencias de Test

| GroupId | ArtifactId | Version | Proposito |
|---------|-----------|---------|-----------|
| `org.springframework.boot` | `spring-boot-starter-test` | 3.2.5 | Framework de testing |
| `org.mockito` | `mockito-inline` | 2.28.2 | Mocking de clases finales |

### Plugins de Build

| Plugin | Version | Proposito |
|--------|---------|-----------|
| `spring-boot-maven-plugin` | (parent) | Empaquetado ejecutable (`includeSystemScope: true`) |
| `maven-resources-plugin` | 3.1.0 | Procesamiento de recursos |
| `jacoco-maven-plugin` | 0.8.11 | Cobertura de codigo (excluye: MainApplication, Constants, config, domain, tests) |

### Repositorios Maven

- `BackendArtifactsInDigitalpePro` - Azure DevOps Artifacts (InDigitalpe)

---

## 7. Integraciones

### Diagrama de Dependencias

```
                    +---------------------------+
                    |   Apigee (API Gateway)    |
                    +-------------|-------------+
                                  |
                    +-------------|-------------+
                    | us-ux-qry-toh-eecc-apigee |  <-- ESTE SERVICIO
                    +-------------|-------------+
                                  |
              +-------------------|-------------------+
              |                                       |
    +---------v-----------+            +--------------v-----------+
    | us-gateway-qry-toh- |            |   Foundation Library     |
    | eecc-apigee:8080    |            | (auto-auth + customer)  |
    | (Gateway EECC)      |            +-------|--------|---------+
    +---------------------+                    |        |
                                    +----------v--+  +--v--------------+
                                    | us-core-    |  | us-gateway-     |
                                    | customer    |  | auth-foh        |
                                    | :8080       |  | :8080           |
                                    +-------------+  +-----------------+
                                                            |
                                                     +------v------+
                                                     |   Redis     |
                                                     | (Auth TTL:  |
                                                     |  250s)      |
                                                     +-------------+
```

### Upstream (quien lo llama)

| Servicio | Protocolo | Descripcion |
|----------|-----------|-------------|
| Apigee API Gateway | HTTP/REST | Puerta de entrada desde la app movil |

### Downstream (a quien llama)

| Servicio | URL Base | Protocolo | Via | Descripcion |
|----------|----------|-----------|-----|-------------|
| `us-gateway-qry-toh-eecc-apigee` | `http://us-gateway-qry-toh-eecc-apigee-service:8080` | HTTP/REST | SipCardExecutor | Gateway EECC (11 endpoints) |
| `us-core-customer-service` | `http://us-core-customer-service:8080` | HTTP/REST | Foundation lib | Resolucion de customer ID |
| `us-gateway-auth-foh-service` | `http://us-gateway-auth-foh-service:8080` | HTTP/REST | Foundation lib | Obtencion de token OAuth2 FOH |
| Redis | `localhost:6379` | Redis Protocol | Foundation lib (Jedis) | Cache de token FOH (TTL: 250s) |

### Headers Propagados

| Header | Descripcion | Propagado a Gateway |
|--------|-------------|---------------------|
| `X-User-Id` | ID del usuario (via Foundation RequestHeaderEnum) | SI (automatico via SipCardExecutor) |
| `X-Transactional-Id` | ID de trazabilidad del request | SI (via HeadersUtil) |
| `X-App-Config` | Configuracion de la app cliente | SI (via HeadersUtil) |

---

## 8. Configuracion

### application.yml - Propiedades Principales

| Propiedad | Valor Default | Variable Env | Descripcion |
|-----------|---------------|--------------|-------------|
| `spring.threads.virtual.enabled` | `true` | - | Virtual threads habilitados |
| `server.port` | `8080` | `APP_PORT` | Puerto del servidor |
| `spring.profiles.active` | - | `APP_ENVIRONMENT` | Perfil activo (dev/qa/prod) |
| `services-api.gateway-qry-toh-card-statements.base-url` | `http://us-gateway-qry-toh-eecc-apigee-service:8080` | `GATEWAY_EECC` | URL base del gateway EECC |
| `foundation.services-api.core-customer` | `http://us-core-customer-service:8080` | `CORE_CUSTOMER` | URL us-core-customer |
| `foundation.services-api.gateway-auth` | `http://us-gateway-auth-foh-service:8080` | `GATEWAY_AUTH` | URL us-gateway-auth-foh |
| `foundation.redis.host` | `localhost` | `REDIS_HOST` | Host Redis |
| `foundation.redis.port` | `6379` | `REDIS_PORT` | Puerto Redis |
| `foundation.redis.ttl` | `250` | `TTL_TOKEN_FOH` | TTL cache token FOH (segundos) |
| `logging.level.ROOT` | `INFO` | - | Nivel de logging |

### Propiedades UI (Presentacion)

| Propiedad | Valor Default | Variable Env | Descripcion |
|-----------|---------------|--------------|-------------|
| `color-red` | `#FF7A7A` | `COLOR_RED` | Color para montos negativos |
| `color-green` | `#1CCF78` | `COLOR_GREEN` | Color para montos positivos |
| `icon-income-url` | Firebase URL (Sign in icon) | `ICON_INCOME_URL` | Icono para ingresos/devoluciones |
| `icon-expense-url` | Firebase URL (Logout icon) | `ICON_INCOME_URL` | Icono para gastos/cargos |

### Actuator Endpoints Expuestos

- `/actuator/health` - Health check
- `/actuator/info` - Informacion del servicio
- `/actuator/metrics` - Metricas

### Configuracion de Deploy

| Propiedad | Variable Env | Descripcion |
|-----------|--------------|-------------|
| `version` | `APP_RELEASE` | Version de release (formato: `release-{n}`) |
| `image.tag` | `AZURE_DEVOPS_BUILD_VERSION` | Tag de imagen Docker |

---

## 9. Patrones y Librerias

### 9.1 Foundation Library (`lib-foundation-toh` v1.2.3)

A diferencia de los servicios que usan `foundation-toh-spring-boot-httpclient`, este servicio usa la variante **`lib-foundation-toh`** que provee:

- **SipCardExecutor:** Wrapper HTTP que automatiza la sesion FOH (autenticacion + customer resolution).
- **SessionService:** Orquesta la obtencion/cache del token FOH via `AuthRepository` y `CustomerRepository`.
- **RedisClient:** Cliente Jedis para cache del token FOH con TTL configurable (250s default).
- **HttpExecutor:** Cliente HTTP base para las llamadas REST.
- **RequestHeaderEnum:** Enum estandar con los headers de la plataforma SIP.
- **DateUtils:** Utilidades de formateo de fechas (ISO -> espanol).

**Configuracion en `FoundationConfig.java`:**
- `HttpExecutor` sin SSL custom (default).
- `AuthRepository` apuntando a `us-gateway-auth-foh`.
- `CustomerRepository` apuntando a `us-core-customer`.
- `RedisClient` con maxTotalConnections: 8.
- `SessionService` con TTL de token: 250s.

### 9.2 Strategy Pattern (Detalle Consolidado)

`CardStatementServiceImpl` usa un **Map de funciones** como strategy pattern para resolver el tipo de detalle consolidado:

```java
Map<DetailType, Function<String, ConsolidatedDetailsResponse<?>>> detailsHandlers = Map.of(
    DetailType.PENDING_PURCHASES,              this::getPendingPurchasesDetails,
    DetailType.MULTIPLE_INSTALLMENT_PURCHASES, this::getMultipleInstallmentPurchasesDetails,
    DetailType.FEES_PENALTIES,                 this::getFeesPenaltiesDetails,
    DetailType.NON_INSTALLMENT_PURCHASES,      this::getNonInstallmentPurchasesDetails,
    DetailType.CASH_LOAN_INSTALLMENTS,         this::getCashLoanInstallmentsDetails,
    DetailType.REFUNDS_ADJUSTMENTS,            this::getRefundsAdjustmentsDetails,
    DetailType.INSURANCE,                      this::getInsuranceDetails
);
```

Este patron permite resolver 7 tipos de detalle con un unico endpoint, evitando 7 endpoints separados.

### 9.3 Parser Layer (Transformacion FOH -> UX)

`CardStatementParser` (375 lineas) es la clase mas compleja del servicio, con responsabilidades de:
- **Mapeo de descripciones:** `DESCRIPTION_MAP` traduce IDs de grupo (0-8) a textos en espanol.
- **Formateo de montos:** Via `AmountUtils` (prefijo S/, signo +/-, 2 decimales).
- **Formateo de fechas:** Via `DateUtils` de Foundation (formato espanol).
- **Asignacion de colores:** Verde para la mayoria de grupos, rojo para devoluciones (grupo 6).
- **Control de flechas UI:** `shouldShowArrow` - oculta flecha para pagos adelantados (7) y deuda refinanciada (8).
- **Iconos Firebase:** Asigna `iconExpenseUrl` o `iconIncomeUrl` segun el tipo de movimiento.

### 9.4 MDC Interceptor (Trazabilidad)

`RequestHeaderInterceptor` extrae todos los headers definidos en `RequestHeaderEnum` y los registra en el MDC de SLF4J para trazabilidad distribuida via logging estructurado (Logstash).

### 9.5 Exception Handling

`ApiExceptionHandler` captura `HttpClientException` de la Foundation library y transforma a `ApiResponseError` con:
- Codigo HTTP correspondiente.
- Codigo custom de FOH (si existe).
- Mensaje de error.

### 9.6 CORS

Ambos controllers permiten CORS desde cualquier origen (`*`) pero solo para metodos GET.

---

## 10. Mapeo a Migracion v3

### Destino v3: `pd-sip-toh-eecc` (Capa Producto)

| Aspecto | AS-IS | TO-BE (v3) |
|---------|-------|------------|
| **Nombre** | `us-ux-qry-toh-eecc-apigee` | `pd-sip-toh-eecc` |
| **Capa** | UX (BFF) | Producto |
| **Gateway** | Requiere `us-gateway-qry-toh-eecc-apigee` | **ELIMINADO** - integra directo |
| **Integracion** | Gateway -> FOH | Directo a `us-core-account`, `us-core-operation` |
| **Auth** | Foundation lib auto-auth (us-gateway-auth-foh) | **Fuera de scope** (Apigee/externo) |
| **Base de datos** | Sin BD propia | MongoDB (cache/read model) |
| **Cache** | Solo Redis para token FOH | L1 Caffeine + L2 Redis |
| **Endpoints v0** | 1 endpoint legacy (`/v0/card-statements/details`) | **ELIMINADO** |
| **Virtual Threads** | SI | SI (mantenido) |
| **Circuit Breaker** | NO | SI (obligatorio por MS) |
| **Timeout** | Foundation default (5s) | Per-endpoint @EndpointTimeout (3s/5s) |
| **Framework** | Java 21 + SB 3.5.7 | Java 25 + SB 4.0 |

### Endpoints que migran a ux-eecc

Segun la propuesta v3, `pd-sip-toh-eecc` tendra **5 endpoints** (se elimina v0):

| # | Endpoint v3 | Origen AS-IS |
|---|-------------|--------------|
| 1 | `GET /pd-sip-toh-eecc/v1/details` | `/q-cards-toh/v1/card-statements/details` |
| 2 | `GET /pd-sip-toh-eecc/v1/billing-cycles` | `/q-cards-toh/v1/card-statements/billing-cycles` |
| 3 | `GET /pd-sip-toh-eecc/v1/{id}/consolidated-details` | `/q-cards-toh/v1/card-statements/{id}/consolidated-details` |
| 4 | `GET /pd-sip-toh-eecc/v1/{id}/group-details` | `/q-cards-toh/v1/card-statements/{id}/group-details` |
| 5 | `GET /pd-sip-toh-eecc/v1/{id}/pdf-link` | `/q-cards-toh/v1/card-statements/{id}/pdf-link` |

### Cambios Clave en la Migracion

1. **Eliminacion del gateway EECC:** `pd-sip-toh-eecc` absorbe la logica de `us-gateway-qry-toh-eecc-apigee`, integrando directamente con `us-core-account` y `us-core-operation`.
2. **Eliminacion de Foundation lib:** Se reemplaza `lib-foundation-toh` por integracion directa con core services. Ya no se necesita auto-auth FOH ni customer resolution.
3. **Cache multi-nivel:** Se agrega L1 (Caffeine) para datos hot como ciclos de facturacion, y L2 (Redis) para estados de cuenta.
4. **MongoDB read model:** Se introduce un read model en MongoDB para pre-calcular datos del EECC, reduciendo la dependencia de FOH en tiempo real.
5. **Idempotency:** Aunque es read-only, se agrega soporte de idempotency key para consistencia en reintentos del cliente.

---

## 11. Deuda Tecnica

### DT-01: Sin Circuit Breaker

**Severidad:** Alta
**Descripcion:** No hay circuit breaker en las llamadas al gateway EECC ni a los servicios de Foundation. Un fallo sostenido en FOH puede causar cascading failures.
**Impacto:** En picos de cierre de ciclo, un FOH lento bloquea threads (aunque sean virtuales, el pool de conexiones HTTP es limitado).
**Remediacion v3:** Circuit breaker obligatorio por MS con Resilience4j.

### DT-02: Timeout Implicito de Foundation (5s)

**Severidad:** Media
**Descripcion:** El timeout HTTP lo controla la Foundation library con un valor fijo de 5s. No es configurable por endpoint.
**Impacto:** Endpoints como `consolidated-details` (que agrega multiples datos) podrian necesitar mas tiempo, mientras `pdf-link` deberia tener un timeout menor.
**Remediacion v3:** @EndpointTimeout per-endpoint (3s para pdf-link, 5s para details, 10s para consolidated).

### DT-03: Endpoint v0 Legacy

**Severidad:** Baja
**Descripcion:** El endpoint `/q-cards-toh/v0/card-statements/details` retorna `Object` (sin tipado) y hace passthrough sin transformacion. Existe para compatibilidad backward.
**Impacto:** Mantenimiento de dos paths paralelos. El v0 no tiene las transformaciones UX necesarias.
**Remediacion v3:** Eliminar v0 completamente. Solo mantener v1 con transformaciones.

### DT-04: Bug en Variable de Entorno del Icono de Gasto

**Severidad:** Baja
**Descripcion:** En `application.yml`, `icon-expense-url` usa la variable `${ICON_INCOME_URL}` en lugar de `${ICON_EXPENSE_URL}`. Ambas propiedades apuntan a la misma variable de entorno.
**Impacto:** Si se configura `ICON_EXPENSE_URL` en el ambiente, no tendra efecto. Actualmente funciona porque el default esta correcto.
**Remediacion:** Corregir a `${ICON_EXPENSE_URL}`.

### DT-05: Credenciales Hardcoded como Defaults

**Severidad:** Media
**Descripcion:** Los valores default en `application.yml` apuntan a servicios internos. Sin embargo, los defaults de Redis y URLs base estan en texto plano.
**Impacto:** En un leak de config, las URLs internas serian visibles.
**Remediacion v3:** Externalizar completamente sin defaults en el YAML.

### DT-06: Constructor Duplicado en CardStatementServiceImpl

**Severidad:** Baja
**Descripcion:** `CardStatementServiceImpl` tiene dos constructores: uno manual (3 params) y otro con `@Autowired` (2 params). El constructor con `@Autowired` inicializa el mapa de handlers, el otro no. Esto es confuso y propenso a errores.
**Impacto:** Riesgo de instanciacion incorrecta en tests.
**Remediacion:** Consolidar a un unico constructor.

### DT-07: Spring @Autowired Field Injection en Controllers

**Severidad:** Baja
**Descripcion:** `CardStatementController` usa `@Autowired` field injection en vez de constructor injection (a diferencia de `CardStatementRawController` que usa `@RequiredArgsConstructor`).
**Impacto:** Dificulta testing y no es best practice actual de Spring.
**Remediacion:** Migrar a constructor injection.

### DT-08: Sin Spring Security

**Severidad:** Media
**Descripcion:** No hay Spring Security configurado. La seguridad depende completamente de Apigee.
**Impacto:** Si Apigee falla o es bypassed, el servicio queda expuesto sin autenticacion.
**Remediacion v3:** Evaluar defensa en profundidad con validacion de tokens JWT.

---

## 12. Referencias

| Referencia | Ubicacion |
|------------|-----------|
| Codigo fuente | `D:\works\novacomp\somosoh\code-Tunki\us-ux-qry-toh-eecc-apigee\` |
| Documento maestro AS-IS | `docs/architecture/technical-guide-as-is.md` (Seccion 5.1.6, lineas 762-803) |
| Propuesta migracion v3 | `docs/architecture/migration-proposal-v3.md` |
| Gateway EECC (downstream) | `D:\works\novacomp\somosoh\code-Tunki\us-gateway-qry-toh-eecc-apigee\` |
| Foundation library | `lib-foundation-toh` v1.2.3 (Azure Artifacts) |
| Tabla de complejidad AS-IS | `technical-guide-as-is.md` Seccion 8.2 (linea 1684) |
| Inventario Foundation libs | `technical-guide-as-is.md` Seccion 8.4 (linea 1715) |
| Endpoints v0 legacy | `technical-guide-as-is.md` Seccion 8.3 (linea 1708) |
