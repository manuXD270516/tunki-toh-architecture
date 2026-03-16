# us-gateway-qry-toh-eecc-apigee — Documento Tecnico AS-IS

> **Ultima actualizacion:** 2026-03-09
> **Estado migracion v3:** ELIMINADO — absorbido por `pd-sip-toh-eecc`
> **Capa:** Gateway (Query)

---

## 1. Identidad del Servicio

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-gateway-qry-toh-eecc-apigee` |
| **groupId** | `pe.indigital.tunki.gateway` |
| **Version** | 1.0.0 |
| **Spring Boot** | 3.5.7 |
| **Java** | 21 |
| **Puerto** | 8080 (default) |
| **Virtual Threads** | Habilitado (`spring.threads.virtual.enabled: true`) |
| **Circuit Breaker** | No |
| **Spring Security** | No (delegado a Apigee) |
| **Base Path v1** | `/gateway/q-cards-toh/v1/card-statements` |
| **Base Path v0** | `/gateway/q-cards-toh/v0/card-statements` |
| **Complejidad** | Media (2 controllers, 2 adapters, 11 endpoints) |

---

## 2. Proposito y Contexto de Negocio

Este microservicio actua como **gateway proxy de estados de cuenta (EECC)** entre la capa UX (`us-ux-qry-toh-eecc-apigee`) y la API de FOH (Financiera OH). Su responsabilidad principal es:

1. **Traducir requests** del formato interno SIP al formato esperado por FOH API.
2. **Transformar responses** del formato FOH al formato normalizado para la capa UX.
3. **Resolver autenticacion FOH** automaticamente via `lib-foundation-toh` (SipCardExecutor).
4. **Validar responses FOH** mediante un aspecto AOP (`@FohResponseValidate`).

**Feature SIP:** #07 — Estado de Cuenta.

Este gateway tiene el **mayor numero de endpoints GET en un solo gateway** del ecosistema Tunki (11 endpoints). Cubre toda la informacion financiera detallada del EECC: saldos, ciclos de facturacion, compras por tipo, comisiones, seguros, devoluciones y descarga de PDF.

**Picos de carga:** Se producen durante el cierre de ciclo de facturacion, cuando los usuarios consultan masivamente sus estados de cuenta.

**Flujo general:**
```
App -> us-ux-qry-toh-eecc-apigee -> [ESTE SERVICIO] -> FOH API (apis.tarjetaoh.com.pe)
```

---

## 3. Arquitectura Interna

### Estructura de paquetes (codigo fuente real)

```
src/main/java/pe/indigital/tunki/gateway/
|-- MainApplication.java
|-- business/
|   |-- domain/v1/
|   |   |-- BillingCycleDataFohResponse.java
|   |   |-- BillingCycleDetailResponse.java
|   |   |-- BillingCycleFohDetailResponse.java
|   |   |-- BillingCycleFohResponse.java
|   |   |-- BillingCycleResponse.java
|   |   |-- CashLoanInstallmentsDataFohResponse.java
|   |   |-- CashLoanInstallmentsFohResponse.java
|   |   |-- CashLoanInstallmentsItemFohResponse.java
|   |   |-- CashLoanInstallmentsItemResponse.java
|   |   |-- CashLoanInstallmentsResponse.java
|   |   |-- DataFohResponse.java
|   |   |-- DetailsFohResponse.java
|   |   |-- DetailsResponse.java
|   |   |-- FeesPenaltiesDataFohResponse.java
|   |   |-- FeesPenaltiesFohResponse.java
|   |   |-- FeesPenaltiesItemFohResponse.java
|   |   |-- FeesPenaltiesItemResponse.java
|   |   |-- FeesPenaltiesResponse.java
|   |   |-- GroupDataFohResponse.java
|   |   |-- GroupFohResponse.java
|   |   |-- GroupResponse.java
|   |   |-- InsuranceDataFohResponse.java
|   |   |-- InsuranceFohResponse.java
|   |   |-- InsuranceItemFohResponse.java
|   |   |-- InsuranceItemResponse.java
|   |   |-- InsuranceResponse.java
|   |   |-- MultipleInstallmentPurchasesDataFohResponse.java
|   |   |-- MultipleInstallmentPurchasesFohResponse.java
|   |   |-- MultipleInstallmentPurchasesItemFohResponse.java
|   |   |-- MultipleInstallmentPurchasesItemResponse.java
|   |   |-- MultipleInstallmentPurchasesResponse.java
|   |   |-- NonInstallmentPurchasesDataFohResponse.java
|   |   |-- NonInstallmentPurchasesFohResponse.java
|   |   |-- NonInstallmentPurchasesItemFohResponse.java
|   |   |-- NonInstallmentPurchasesItemResponse.java
|   |   |-- NonInstallmentPurchasesResponse.java
|   |   |-- PdfLinkDataFohResponse.java
|   |   |-- PdfLinkFohResponse.java
|   |   |-- PdfLinkResponse.java
|   |   |-- PendingPurchasesDataFohResponse.java
|   |   |-- PendingPurchasesFohResponse.java
|   |   |-- PendingPurchasesResponse.java
|   |   |-- RefundsAdjustmentsDataFohResponse.java
|   |   |-- RefundsAdjustmentsFohResponse.java
|   |   |-- RefundsAdjustmentsItemFohResponse.java
|   |   |-- RefundsAdjustmentsItemResponse.java
|   |   |-- RefundsAdjustmentsResponse.java
|   |-- input/
|       |-- GatewayFohClientPort.java          (interface - 11 metodos)
|       |-- GatewayFohRawClientPort.java       (interface - 1 metodo)
|-- config/
|   |-- aop/
|   |   |-- FohResponseValidate.java          (anotacion custom)
|   |   |-- FohResponseValidateAspect.java    (aspecto AOP)
|   |-- foundation/
|   |   |-- FoundationConfig.java             (beans: HttpExecutor, SipCardExecutor)
|   |-- interceptor/
|   |   |-- RequestHeaderInterceptor.java     (interceptor de headers)
|   |-- web/
|       |-- ApplicationConfig.java
|       |-- CustomJsonSerializable.java
|       |-- WebConfig.java                    (registra interceptor en /**)
|-- controller/
|   |-- CardStatementController.java          (v1 - 11 endpoints GET)
|   |-- CardStatementRawController.java       (v0 - 1 endpoint GET legacy)
|   |-- parser/
|       |-- CardStatementParser.java          (11 metodos de mapeo FOH -> Response)
|-- proxy/adapter/
|   |-- FohRestAdapter.java                   (@Component, implementa GatewayFohClientPort)
|   |-- FohRawRestAdapter.java                (@Service, implementa GatewayFohRawClientPort)
|-- utils/
    |-- Constants.java                        (headers adicionales)
    |-- FohHeadersUtil.java                   (@Service, construye headers FOH)
    |-- FohResponseValidateHandler.java       (validador de response codigo/mensaje)
    |-- exception/
        |-- ApiExceptionHandler.java          (@ControllerAdvice)
        |-- ApiResponseError.java             (DTO de error)
```

**Metricas del codigo:**
- **Archivos .java (main):** 64
- **Archivos .java (test):** 8
- **Controllers:** 2
- **Adapters (Service):** 2
- **DTOs domain:** ~48 (patron FohResponse + Response por endpoint)
- **Clases de configuracion:** 7

---

## 4. Diagrama de Flujo

```mermaid
sequenceDiagram
    autonumber
    participant UX as us-ux-qry-toh-eecc-apigee
    participant GW as us-gateway-qry-toh-eecc-apigee<br/>(ESTE SERVICIO)
    participant FOH as FOH API<br/>apis.tarjetaoh.com.pe

    Note over UX,GW: Headers requeridos:<br/>X-User-Id, X-Auth-FOH,<br/>X-Transactional-Id, x-platform,<br/>x-app-version, X-App-Config

    UX->>GW: GET /gateway/q-cards-toh/v1/card-statements/{endpoint}

    Note over GW: 1. RequestHeaderInterceptor valida headers
    Note over GW: 2. FohHeadersUtil construye headers FOH<br/>(Authorization, codigo-canal, x-api-key)

    GW->>FOH: GET {base-url}/cuentas/v1/eecc/{foh-path}<br/>via SipCardExecutor (lib-foundation-toh)
    FOH-->>GW: FohResponse (codigo, mensaje, data)

    Note over GW: 3. @FohResponseValidate (AOP Aspect)<br/>Valida: codigo == -1 o 999 -> 500<br/>codigo >= 1 -> 422
    Note over GW: 4. CardStatementParser.toXxxResponse()<br/>Mapea FOH DTO -> Response DTO

    GW-->>UX: Response normalizado (JSON)
```

### Flujo detallado de un request v1

```mermaid
graph TD
    A["Request entrante<br/>GET /gateway/q-cards-toh/v1/card-statements/details"] --> B["RequestHeaderInterceptor<br/>Valida headers obligatorios"]
    B --> C["CardStatementController.getDetails()"]
    C --> D["GatewayFohClientPort.getDetails()<br/>(interface)"]
    D --> E["FohRestAdapter.getDetails()<br/>(@FohResponseValidate a nivel de clase)"]
    E --> F["buildRequest()<br/>SipCardHttpRequest con:<br/>- userId from X-User-Id<br/>- url: baseUrl + /cuentas/v2/eecc/consultaSaldo<br/>- method: GET<br/>- headers: FohHeadersUtil<br/>- ignoreFindToken: true"]
    F --> G["SipCardExecutor.execute()<br/>(lib-foundation-toh)"]
    G --> H["FOH API Response"]
    H --> I["FohResponseValidateAspect<br/>@AfterReturning<br/>FohResponseValidateHandler.validate()"]
    I --> J["CardStatementParser.toDetailsResponse()<br/>Mapeo Optional.ofNullable() seguro"]
    J --> K["Response al UX layer"]

    style A fill:#4dabf7,color:#fff
    style G fill:#ff6b6b,color:#fff
    style I fill:#ffa94d,color:#fff
    style K fill:#51cf66,color:#fff
```

---

## 5. Endpoints REST

### 5.1 Endpoints v1 (vigentes)

| # | Metodo | Path Completo | Path FOH | Descripcion |
|---|--------|---------------|----------|-------------|
| 1 | GET | `/gateway/q-cards-toh/v1/card-statements/details` | `/cuentas/v2/eecc/consultaSaldo` | Detalle del EECC (saldo, linea credito, deuda) |
| 2 | GET | `/gateway/q-cards-toh/v1/card-statements/billing-cycles` | `/cuentas/v2/eecc/fechaCorte` | Ciclos de facturacion disponibles |
| 3 | GET | `/gateway/q-cards-toh/v1/card-statements/{statementId}/group-details` | `/cuentas/v1/eecc/detalleAgrupado/{id}` | Detalle agrupado por categoria |
| 4 | GET | `/gateway/q-cards-toh/v1/card-statements/{statementId}/pending-purchases` | `/cuentas/v1/eecc/detalleComenzasteMesDebiendo/{id}` | Compras pendientes del mes |
| 5 | GET | `/gateway/q-cards-toh/v1/card-statements/{statementId}/fees-penalties` | `/cuentas/v1/eecc/detalleComisionesGastosPenalidades/{id}` | Comisiones, gastos y penalidades |
| 6 | GET | `/gateway/q-cards-toh/v1/card-statements/{statementId}/multiple-installment-purchases` | `/cuentas/v1/eecc/detalleComprarMasUnaCuota/{id}` | Compras con multiples cuotas |
| 7 | GET | `/gateway/q-cards-toh/v1/card-statements/{statementId}/non-installment-purchases` | `/cuentas/v1/eecc/detalleComprarSinCuotas/{id}` | Compras sin cuotas |
| 8 | GET | `/gateway/q-cards-toh/v1/card-statements/{statementId}/cash-loan-installments` | `/cuentas/v1/eecc/detalleCuotaCreditoEfectivo/{id}` | Cuotas de credito efectivo |
| 9 | GET | `/gateway/q-cards-toh/v1/card-statements/{statementId}/refunds-adjustments` | `/cuentas/v1/eecc/detalleDevolucionesAjustes/{id}` | Devoluciones y ajustes |
| 10 | GET | `/gateway/q-cards-toh/v1/card-statements/{statementId}/insurance` | `/cuentas/v1/eecc/detalleSegurosContratados/{id}` | Seguros contratados |
| 11 | GET | `/gateway/q-cards-toh/v1/card-statements/{statementId}/pdf-link` | `/cuentas/v1/eecc/reportePdfEecc/{id}` | Link de descarga del PDF del EECC |

### 5.2 Endpoints v0 (legacy)

| # | Metodo | Path Completo | Descripcion | Nota |
|---|--------|---------------|-------------|------|
| 1 | GET | `/gateway/q-cards-toh/v0/card-statements/details` | Detalle EECC raw (sin transformacion) | Requiere header `X-Auth-FOH` explicito. Retorna `Object` sin mapeo. A deprecar en v3. |

**Total endpoints:** 12 (11 v1 + 1 v0)

**Patron de parametros:**
- Los endpoints 1 y 2 (details, billing-cycles) no requieren `statementId` (consulta general).
- Los endpoints 3-11 requieren `{statementId}` como path variable (consulta especifica por ciclo).

---

## 6. Dependencias Maven

| GroupId | ArtifactId | Version | Proposito |
|---------|-----------|---------|-----------|
| `org.springframework.boot` | `spring-boot-starter-web` | 3.5.7 (parent) | Framework web MVC |
| `org.springframework.boot` | `spring-boot-starter-actuator` | 3.5.7 (parent) | Health checks, metricas |
| `org.springframework.boot` | `spring-boot-starter-validation` | 3.5.7 (parent) | Validacion de requests (`@NotBlank`) |
| `org.springframework.boot` | `spring-boot-starter-aop` | 3.5.7 (parent) | Soporte AOP para `@FohResponseValidate` |
| `pe.indigital.toh.foundation` | `lib-foundation-toh` | 1.2.4 | SipCardExecutor, HttpExecutor, Factory, enums |
| `pe.indigital.tunki.common` | `tunki-common` | 1.5.0 | Utilidades comunes del ecosistema Tunki |
| `com.google.guava` | `guava` | 28.1-jre | Utilidades generales (version muy antigua) |
| `org.projectlombok` | `lombok` | 1.18.30 | Reduccion de boilerplate |
| `net.logstash.logback` | `logstash-logback-encoder` | 7.4 | Logs estructurados JSON para ELK |
| `org.springframework.boot` | `spring-boot-starter-test` | 3.2.5 | Testing (version diferente al parent) |
| `org.mockito` | `mockito-inline` | 2.28.2 | Mocking en tests |

**Plugins:**
- `spring-boot-maven-plugin` — empaquetado Spring Boot
- `maven-resources-plugin` 3.1.0 — procesamiento de recursos
- `jacoco-maven-plugin` 0.8.11 — cobertura de codigo

**Repositorio Maven:** Azure DevOps Artifacts (`BackendArtifactsInDigitalpePro@Local`)

---

## 7. Integraciones

### 7.1 Downstream (este servicio llama a)

| Servicio | URL | Protocolo | Timeout | Proposito |
|----------|-----|-----------|---------|-----------|
| **FOH API** | `https://apis.tarjetaoh.com.pe/qas/` (env var `FOH_URL`) | HTTPS + api-key | Heredado de lib-foundation-toh (10s SSL) | Consulta datos EECC (11 endpoints de cuentas) |

### 7.2 Foundation Services (indirectos via lib-foundation-toh)

| Servicio | URL | Proposito |
|----------|-----|-----------|
| `us-core-customer-service` | `http://us-core-customer-service:8080` (env var `CORE_CUSTOMER`) | Resolucion de customer ID |
| `us-gateway-auth-foh-service` | `http://us-gateway-auth-foh-service:8080` (env var `GATEWAY_AUTH`) | Obtencion de token OAuth2 FOH (cache Redis TTL 250s) |

### 7.3 Upstream (quien llama a este servicio)

| Servicio | Path |
|----------|------|
| `us-ux-qry-toh-eecc-apigee` | `/gateway/q-cards-toh/v1/card-statements/*` |

### 7.4 Headers de integracion con FOH

| Header | Origen | Descripcion |
|--------|--------|-------------|
| `Authorization` | `Bearer` + header `X-Auth-FOH` del request entrante | Token OAuth2 FOH |
| `codigo-canal` | Config: `services-api.gateway.foh.channel-code` = `14` | Canal de acceso (SIP) |
| `x-api-key` | Config: `services-api.gateway.foh.api-key` (env var `CLIENT_TOH`) | API key de FOH |
| `X-Transactional-Id` | Propagado del request entrante | Trazabilidad |
| `X-Plataform` | Mapeado desde `x-platform` del request | Plataforma (Android/iOS) |
| `X-Version` | Mapeado desde `x-app-version` del request | Version de la app |
| `X-App-Config` | Propagado del request entrante | Configuracion de la app |

---

## 8. Configuracion

### 8.1 application.yml

```yaml
# Identidad
appName: us-gateway-qry-toh-eecc-apigee
spring:
  application:
    name: us-gateway-qry-toh-eecc-apigee
  profiles:
    active: ${APP_ENVIRONMENT}
  threads:
    virtual:
      enabled: true

# Server
server:
  port: ${APP_PORT:8080}

# FOH API
services-api:
  gateway:
    foh:
      base-url: ${FOH_URL:https://apis.tarjetaoh.com.pe/qas/}
      channel-code: 14
      api-key: ${CLIENT_TOH:...}

# Foundation Library
foundation:
  services-api:
    core-customer: ${CORE_CUSTOMER:http://us-core-customer-service:8080}
    gateway-auth: ${GATEWAY_AUTH:http://us-gateway-auth-foh-service:8080}
  redis:
    host: ${REDIS_HOST:localhost}
    port: ${REDIS_PORT:6379}
    timeout: ${REDIS_TIMEOUT:5000}

# Logging
logging:
  level:
    ROOT: INFO

# Actuator
management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics
```

### 8.2 Variables de entorno

| Variable | Default | Descripcion |
|----------|---------|-------------|
| `APP_ENVIRONMENT` | (requerido) | Perfil activo (dev, qas, pro) |
| `APP_PORT` | `8080` | Puerto del servidor |
| `APP_RELEASE` | `0` | Version de release |
| `AZURE_DEVOPS_BUILD_VERSION` | `0` | Tag de imagen Docker |
| `FOH_URL` | `https://apis.tarjetaoh.com.pe/qas/` | URL base FOH API |
| `CLIENT_TOH` | (api-key default en yml) | API key de FOH |
| `CORE_CUSTOMER` | `http://us-core-customer-service:8080` | URL us-core-customer |
| `GATEWAY_AUTH` | `http://us-gateway-auth-foh-service:8080` | URL us-gateway-auth-foh |
| `REDIS_HOST` | `localhost` | Host Redis (para foundation auth cache) |
| `REDIS_PORT` | `6379` | Puerto Redis |
| `REDIS_TIMEOUT` | `5000` | Timeout Redis (ms) |

---

## 9. Patrones y Librerias

### 9.1 Patron Ports & Adapters

El servicio implementa un patron hexagonal simplificado:
- **Port (interface):** `GatewayFohClientPort` (11 metodos), `GatewayFohRawClientPort` (1 metodo)
- **Adapter:** `FohRestAdapter` implementa `GatewayFohClientPort`, `FohRawRestAdapter` implementa `GatewayFohRawClientPort`
- **Controller:** Inyecta el port, no el adapter directamente

### 9.2 lib-foundation-toh (v1.2.4)

Libreria central del ecosistema. En este servicio provee:
- **SipCardExecutor:** HTTP client wrapper con sesion FOH automatica
- **HttpExecutor:** Cliente HTTP con SSL (timeout 10s en `Factory.createHttpClientWithSsl`)
- **RequestHeaderEnum:** Enum de headers estandar (`USER_ID`, `AUTH_FOH`, etc.)

**Configuracion de Factory:**
```java
Factory.createHttpClientWithSsl(10, true)  // 10s timeout, SSL habilitado
```

### 9.3 Validacion de Response FOH (AOP Custom)

Implementacion propia (no usa `foh-response-validator` de spring-utils):
- **`@FohResponseValidate`**: Anotacion custom aplicable a metodo o clase
- **`FohResponseValidateAspect`**: Aspecto `@AfterReturning` que invoca la validacion
- **`FohResponseValidateHandler.validate()`**: Logica de validacion:
  - `codigo == -1` o `codigo == 999` -> `HttpClientException(INTERNAL_SERVER_ERROR)`
  - `codigo >= 1` -> `HttpClientException(UNPROCESSABLE_ENTITY, code, message)`
  - `codigo == 0` -> exito (no lanza excepcion)

### 9.4 Parser Pattern (Mapper)

`CardStatementParser` es una clase utilitaria con 11 metodos estaticos de mapeo:
- Patron consistente: `Optional.ofNullable(fohResponse).map(...).orElseGet(() -> new EmptyResponse())`
- Manejo seguro de nulls en toda la cadena
- Logging informativo cuando no hay datos

### 9.5 Exception Handling

`ApiExceptionHandler` (`@ControllerAdvice`) captura `HttpClientException` y retorna `ApiResponseError` con:
- `code`: Codigo custom de FOH o HTTP status code
- `message`: Mensaje de error de FOH o mensaje HTTP generico

**Nota:** Este servicio NO usa la libreria `exception-handler` de spring-utils (la maneja internamente).

### 9.6 Header Interceptor

`RequestHeaderInterceptor` registrado via `WebConfig` en el path pattern `/**` para:
- Validar presencia de headers obligatorios
- Propagar contexto de request

---

## 10. Mapeo a Migracion v3

### 10.1 Destino en v3

| AS-IS | TO-BE |
|-------|-------|
| `us-gateway-qry-toh-eecc-apigee` | **ELIMINADO** |
| Funcionalidad absorbida por | `pd-sip-toh-eecc` (Capa Producto) |
| Feature SIP | #07 — Estado de Cuenta |
| Capa v3 | Producto |

### 10.2 Que se migra

| Componente AS-IS | Destino v3 | Cambio |
|-----------------|------------|--------|
| 11 endpoints v1 GET | `pd-sip-toh-eecc` (8 endpoints consolidados) | Se reducen de 11 a 8 por consolidacion de detalle |
| 1 endpoint v0 GET | **Eliminado** | Legacy raw passthrough, no se migra |
| `FohRestAdapter` (proxy a FOH) | Integracion directa con `us-core-account` y `us-core-operation` | Elimina la dependencia de FOH API |
| `CardStatementParser` (mapeo) | Mapeo en `pd-sip-toh-eecc` | Se simplifica al integrar directo con core services |
| `lib-foundation-toh` (SipCardExecutor) | Eliminado | Ya no se necesita proxy a FOH |
| Validacion FOH custom (AOP) | Eliminada | Core services tienen su propia validacion |
| `FohHeadersUtil` | Eliminado | Sin FOH, sin headers FOH |

### 10.3 Endpoints v3 de ux-eecc (nuevos)

```yaml
GET  /pd-sip-toh-eecc/v1/statements
GET  /pd-sip-toh-eecc/v1/statements/{id}/consolidated
GET  /pd-sip-toh-eecc/v1/statements/{id}/groups
GET  /pd-sip-toh-eecc/v1/statements/{id}/pdf
GET  /pd-sip-toh-eecc/v1/billing-cycles
POST /pd-sip-toh-eecc/v1/savings/balance
POST /pd-sip-toh-eecc/v1/savings/details
POST /pd-sip-toh-eecc/v1/savings/movements
```

### 10.4 Core services que ux-eecc usara directamente

| Core Service | Proposito |
|-------------|-----------|
| `us-core-account` | Cuentas, saldos, estados de cuenta |
| `us-core-operation` | Operaciones financieras, PDF link |

### 10.5 Servicios AS-IS que ux-eecc reemplaza (completo)

| Servicio AS-IS | Capa | Rol |
|---------------|------|-----|
| `us-ux-qry-toh-eecc-apigee` | UX | Frontend-facing EECC |
| **`us-gateway-qry-toh-eecc-apigee`** | **Gateway** | **Proxy EECC a FOH (este servicio)** |
| `us-ux-ahorroh` | UX | Consulta ahorros OH |
| `us-gateway-qry-ahorroh` | Gateway | Proxy ahorros OH a FOH |

---

## 11. Deuda Tecnica y Observaciones

### 11.1 Problemas identificados

| # | Problema | Severidad | Detalle |
|---|----------|-----------|---------|
| 1 | **Sin circuit breaker** | Alta | Ninguna proteccion contra fallos de FOH API. Un timeout en FOH bloquea threads aunque tenga VT habilitado. |
| 2 | **Timeouts heredados de foundation** | Alta | El `Factory.createHttpClientWithSsl(10, true)` configura 10s de SSL timeout, pero no hay control granular per-endpoint. |
| 3 | **API key en application.yml** | Media | La api-key de FOH tiene un valor default en el yml (`jTEwCz6tepE2HiYLWqGXuOG37Ge8jcOrALfuomCOxrz0sOAN`). Deberia ser solo env var sin default. |
| 4 | **Guava 28.1-jre (2019)** | Baja | Version con 5+ anos de antiguedad. Posibles vulnerabilidades. |
| 5 | **spring-boot-starter-test version diferente** | Baja | Usa 3.2.5 explicitamente cuando el parent es 3.5.7. Posible conflicto de dependencias. |
| 6 | **Endpoint v0 legacy** | Media | `CardStatementRawController` retorna `Object` sin tipado. Usa `javax.validation.Valid` (Java EE) mezclado con `jakarta.validation` (Jakarta EE). |
| 7 | **@Autowired en controllers** | Baja | `CardStatementController` usa `@Autowired` field injection en lugar de constructor injection. `CardStatementRawController` tambien. |
| 8 | **@CrossOrigin(origins = "*")** | Media | CORS abierto a todos los origenes en ambos controllers. Deberia ser restrictivo en produccion. |
| 9 | **48 DTOs para 11 endpoints** | Baja | Patron FohResponse + Response duplicado por cada endpoint. Mucho boilerplate que se elimina en v3. |
| 10 | **Sin Spring Security** | Media | Seguridad completamente delegada a Apigee. Sin validacion JWT interna. |
| 11 | **Validacion FOH custom en lugar de lib** | Baja | Implementa su propia validacion FOH via AOP en vez de usar `foh-response-validator` de spring-utils. Duplicacion de logica. |

### 11.2 Observaciones positivas

- Virtual Threads habilitados correctamente.
- Patron Ports & Adapters bien implementado.
- CardStatementParser maneja nulls de forma segura con Optional.
- Tests unitarios presentes para controllers, adapters, parser y utils.
- Codigo limpio y consistente en la capa de mapeo.

---

## 12. Referencias

| Documento | Seccion | Contenido |
|-----------|---------|-----------|
| [Guia Tecnica AS-IS](../../../technical-guide-as-is.md) | 5.2.6 | Identidad y descripcion de este servicio |
| [Guia Tecnica AS-IS](../../../technical-guide-as-is.md) | 7.1 | Foundation Library (lib-foundation-toh) |
| [Guia Tecnica AS-IS](../../../technical-guide-as-is.md) | 7.4 | Timeouts (problema critico) |
| [Guia Tecnica AS-IS](../../../technical-guide-as-is.md) | 7.6 | Virtual Threads |
| [Guia Tecnica AS-IS](../../../technical-guide-as-is.md) | 8.1 | Deuda tecnica |
| [Guia Tecnica AS-IS](../../../technical-guide-as-is.md) | 8.2 | Complejidad de servicios |
| [Guia Tecnica AS-IS](../../../technical-guide-as-is.md) | 8.3 | Endpoints v0 a deprecar |
| [Guia Tecnica AS-IS](../../../technical-guide-as-is.md) | 8.4 | Inventario de librerias foundation |
| [Propuesta Migracion v3](../../../migration-proposal-v3.md) | 4.2 | ux-eecc (destino v3) |
| [us-ux-qry-toh-eecc-apigee](../ux/us-ux-qry-toh-eecc-apigee.md) | - | Capa UX que consume este gateway |
| [us-gateway-auth-foh](./us-gateway-auth-foh.md) | - | Servicio de autenticacion FOH |
