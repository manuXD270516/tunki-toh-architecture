# us-gateway-qry-toh-apigee-private --- Documento Tecnico AS-IS

> **Ultima actualizacion:** 2026-03-09
> **Estado migracion v3:** ELIMINADO --- logica distribuida en `pd-sip-toh-home`, `bs-sip-toh-card-config`, `bs-sip-toh-installments`, `product-sip-toh-cash-advance`, `product-sip-toh-defer`
> **Capa:** Gateway (Query)

---

## 1. Identidad del Servicio

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-gateway-qry-toh-apigee-private` |
| **groupId** | `pe.indigital.tunki.gateway` |
| **Version** | 1.0.0 |
| **Spring Boot** | 3.5.7 |
| **Java** | 21 |
| **Puerto** | 8080 (default) |
| **Virtual Threads** | **No habilitado** |
| **Circuit Breaker** | No |
| **Spring Security** | No (delegado a Apigee) |
| **Base Path v1** | `/gateway/q-toh/v1/*` |
| **Base Path v0** | `/gateway/q-toh/v0/*` |
| **Complejidad** | **Alta** (14 controllers, 23 @Service, ~19 endpoints) |
| **Library Foundation** | `foundation-toh-spring-boot-httpclient` 3.18.5 |
| **Exception Handler** | Modo `SIMPLE` (respuesta simple para capa Gateway) |
| **Redis Client** | **Redisson 3.28.0** (unico servicio del ecosistema) |

---

## 2. Proposito y Contexto de Negocio

Este microservicio es el **gateway de consultas (lectura) mas grande** del ecosistema Tunki TOH. Actua como proxy entre la capa UX de queries (`us-ux-qry-toh-apigee-private`) y la API de FOH (Financiera OH), cubriendo la ruta de lectura del patron CQRS implementado en el sistema.

**Responsabilidades principales:**

1. **Traducir requests** del formato interno SIP al formato esperado por los endpoints REST de FOH API.
2. **Transformar responses** del formato FOH (con campos `codigo`/`mensaje`/`data`) al modelo de dominio normalizado para la capa UX.
3. **Resolver autenticacion FOH** automaticamente via `foundation-toh-spring-boot-httpclient` (patron SipCardExecutor).
4. **Validar responses FOH** mediante un aspecto AOP custom (`@FohResponseValidate`) que intercepta codigos de error.
5. **Propagar headers de contexto** (X-User-Id, X-Transactional-Id, X-Auth-FOH, etc.) entre capas.

**Ambito funcional:** Transacciones, cuotas, detalle de pagos, campanas, maxicash, diferimiento, calificacion/precalificacion, configuracion de tarjeta, datos de cliente, bancos, credito efectivo y revision de tarjetas.

**Features SIP cubiertas:** Este gateway alimenta datos para 8+ features SIP: #01 Vista Principal (transacciones), #02 Campanas (banners), #08 Maxicash (montos), #09 Diferimiento (simulacion), #10 Pago Cuota, #12 Credito Efectivo, #13 Linea de Credito y consultas auxiliares.

**Relacion con el flujo de negocio:** Es el **puente de lectura central** entre la capa UX y FOH. Alimenta la vista principal de producto, las campanas que disparan sub-productos, y las consultas previas necesarias antes de operaciones transaccionales (comando). Sin este gateway, la capa UX de queries no puede renderizar ninguna pantalla de consulta.

**Caracteristicas unicas en el ecosistema:**
- **Unico gateway con Redisson** como cliente Redis (todos los demas usan Jedis).
- **Unico gateway con dependencia tunki-pubsub** declarada para GCP Pub/Sub.
- El gateway con **mayor numero de controllers** (14) en toda la capa Gateway.

---

## 3. Arquitectura Interna

### Estructura de paquetes (codigo fuente real)

```
src/main/java/pe/indigital/tunki/gateway/
|-- MainApplication.java                     (@SpringBootApplication + @EnableAspectJAutoProxy)
|-- config/
|   |-- aop/
|   |   |-- FohResponseValidate.java         (anotacion custom @Target METHOD/TYPE)
|   |   |-- FohResponseValidateAspect.java   (aspecto AOP @AfterReturning)
|   |-- foundation/
|   |   |-- FoundationConfig.java            (beans: HttpExecutor, SipCardExecutor)
|   |-- interceptor/
|   |   |-- RequestHeaderInterceptor.java    (MDC propagation, HandlerInterceptor)
|   |   |-- RequestHeadersEnum.java          (enum: 12 headers, TRANSACTION_ID..APP_CONFIG)
|   |-- web/
|       |-- ApplicationConfig.java           (@ComponentScan pe.indigital.tunki.*, pe.indigital.agora.*)
|       |-- CustomJsonSerializable.java      (deserializadores estrictos String/Integer)
|       |-- WebConfig.java                   (registra interceptor en /**)
|-- controller/                              (14 controllers)
|   |-- TransactionController.java           (v1: 1 endpoint GET)
|   |-- QuotaController.java                 (v1: 1 endpoint GET)
|   |-- PaymentController.java               (v1: 1 endpoint GET)
|   |-- CustomerController.java              (v1: 2 endpoints GET)
|   |-- InstallmentPlanController.java       (v1: 1 endpoint GET)
|   |-- CheckCardConfigController.java       (v1: 1 endpoint GET)
|   |-- CampaignController.java              (v1: 1 endpoint GET)
|   |-- MaxiCashController.java              (v1: 1 endpoint GET)
|   |-- BankController.java                  (v1: 1 endpoint GET)
|   |-- ListReviewCardController.java        (v1: 1 endpoint GET)
|   |-- DeferController.java                 (v1: 1 endpoint GET)
|   |-- QualificationController.java         (v1: 1 endpoint POST)
|   |-- CashCreditController.java            (v1: 2 endpoints GET)
|   |-- V0Controller.java                    (v0: 5 endpoints GET legacy)
|-- domain/                                  (~18 DTOs de dominio interno)
|   |-- banks/Bank.java
|   |-- campaigns/Campaign.java, CampaignMessage.java
|   |-- cards/CardDetail.java, CheckCardConfig.java, CheckCardConfigDetail.java
|   |-- cashcredit/CashCreditCampaign.java, CashCreditValidation.java
|   |-- customers/Customer.java, CustomerValidation.java
|   |-- defer/DeferQuota.java, DeferSimulation.java
|   |-- installment_plan/InstallmentPlan.java
|   |-- maxicash/MaxicashAmount.java
|   |-- payment/PaymentAmount.java, PaymentDetail.java, PaymentsData.java
|   |-- qualification/DataRequest.java, DataResponse.java, QualificationResponse.java
|   |-- quotas/Quota.java
|   |-- transactions/Transaction.java, TransactionDetail.java
|-- repositories/                            (14 interfaces + 14 implementaciones)
|   |-- BankRepository.java                  (interface)
|   |-- CampaignRepository.java
|   |-- CardDetailRepository.java
|   |-- CashCreditRepository.java
|   |-- CheckCardConfigRepository.java
|   |-- CustomerRepository.java
|   |-- DeferRepository.java
|   |-- InstallmentPlanRepository.java
|   |-- MaxicashRepository.java
|   |-- PaymentRepository.java
|   |-- QualificationRepository.java
|   |-- QuotaRepository.java
|   |-- TransactionRepository.java
|   |-- V0Respository.java                   (nota: typo "Respository")
|   |-- impl/                                (14 @Service implementations)
|   |   |-- BankRepositoryImpl.java
|   |   |-- CampaignRepositoryImpl.java
|   |   |-- CardDetailRepositoryImpl.java
|   |   |-- CashCreditRepositoryImpl.java
|   |   |-- CheckCardConfigRepositoryImpl.java
|   |   |-- CustomerRepositoryImpl.java
|   |   |-- DeferRepositoryImpl.java
|   |   |-- InstallmentPlanRepositoryImpl.java   (logica especial: HTTP 422 -> 200)
|   |   |-- MaxicashRepositoryImpl.java
|   |   |-- PaymentRepositoryImpl.java
|   |   |-- QualificationRepositoryImpl.java
|   |   |-- QuotaRepositoryImpl.java
|   |   |-- TransactionRepositoryImpl.java
|   |   |-- V0RepositoryImpl.java
|   |-- domain/                              (~30 DTOs de respuesta FOH)
|       |-- banks/BankFoh.java, BankFohResponse.java
|       |-- campaigns/CampaignDataFohResponse.java, CampaignFohMessage.java, CampaignFohResponse.java
|       |-- cards/CheckCardConfig*FohResponse.java (3), ListCard*Response.java (4)
|       |-- cashcredit/CashCredit*FohResponse.java (3)
|       |-- customers/Customer*Foh*.java (4)
|       |-- defer/DeferQuotaFoh.java, DeferSimulation*Foh*.java (2)
|       |-- installment_plans/InstallmentPlan*Foh*.java (2)
|       |-- maxicash/AmountFoh.java, AmountFohData.java, AmountFohResponse.java
|       |-- payment/AmountsFohData.java, PaymentDetail*Foh*.java (2), PaymentsFohData.java
|       |-- quotas/QuotaFoh.java, QuotaFohData.java, QuotaFohResponse.java
|       |-- transactions/TransactionDataFohResponse.java, TransactionFohDetail.java, TransactionFohResponse.java
|-- services/                                (13 interfaces + 13 implementaciones + 11 parsers)
|   |-- BankService.java, CampaignService.java, CardDetailService.java
|   |-- CashCreditService.java, CheckCardConfigService.java, CustomerService.java
|   |-- DeferService.java, InstallmentPlanService.java, MaxicashService.java
|   |-- PaymentService.java, QualificationService.java, QuotaService.java
|   |-- TransactionService.java
|   |-- impl/                                (13 @Service implementations)
|   |   |-- BankServiceImpl.java ... TransactionServiceImpl.java
|   |-- parser/                              (11 clases @UtilityClass)
|       |-- BankParser.java, CampaignParser.java, CardDetailParser.java
|       |-- CashCreditParser.java, CheckCardConfigParser.java, CustomerParser.java
|       |-- DeferParser.java, InstallmentPlanParser.java, MaxicashParser.java
|       |-- PaymentParser.java, QuotaParser.java, TransactionParser.java
|-- utils/
    |-- BuildRequest.java                    (@Component, construye SipCardHttpRequest)
    |-- Constants.java                       (GATEWAY_QRY_TOH tag, ADDITIONAL_HEADERS)
    |-- DateUtils.java                       (utilidades de fecha)
    |-- FohResponseValidateHandler.java      (validador codigo/mensaje FOH)
    |-- HeaderConstants.java                 (constantes de headers)
    |-- RequestContextUtil.java              (obtiene HttpServletRequest del contexto)
```

**Metricas del codigo:**
- **Archivos .java (main):** 155
- **Controllers:** 14 (13 v1 + 1 v0)
- **Repository interfaces:** 14
- **Repository implementations (@Service):** 14
- **Service interfaces:** 13
- **Service implementations (@Service):** 13
- **Parser classes:** 11
- **DTOs dominio interno:** ~18
- **DTOs respuesta FOH:** ~30
- **Clases de configuracion:** 7
- **Clases utilitarias:** 6

---

## 4. Diagrama de Flujo

### 4.1 Flujo general del gateway

```mermaid
sequenceDiagram
    autonumber
    participant UX as us-ux-qry-toh-apigee-private
    participant GW as us-gateway-qry-toh-apigee-private<br/>(ESTE SERVICIO)
    participant FOH as FOH API<br/>apis-saas-qas.financieraoh.local

    Note over UX,GW: Headers requeridos:<br/>X-User-Id, X-Auth-FOH,<br/>X-Transactional-Id, x-platform,<br/>x-app-version, X-Role-Code,<br/>X-Application, X-Device-Id

    UX->>GW: GET /gateway/q-toh/v1/{endpoint}

    Note over GW: 1. RequestHeaderInterceptor<br/>Propaga headers a MDC para logging

    Note over GW: 2. BuildRequest construye SipCardHttpRequest<br/>- userId de X-User-Id<br/>- Authorization: Bearer + X-Auth-FOH<br/>- codigo-canal: 14 (o 6 para Preca)<br/>- x-api-key: CLIENT_TOH

    GW->>FOH: GET {base-url}/{foh-path}<br/>via SipCardExecutor (foundation-toh-httpclient)
    FOH-->>GW: FohResponse (codigo, mensaje, data)

    Note over GW: 3. @FohResponseValidate (AOP @AfterReturning)<br/>Valida: codigo == -1 o 999 -> BusinessException 500<br/>codigo >= 1 -> BusinessException con codigo<br/>codigo == 0 -> exito

    Note over GW: 4. ServiceImpl invoca Parser<br/>XxxParser.toXxx() mapea FohDTO -> Domain DTO<br/>Patron Optional.ofNullable() seguro

    GW-->>UX: Response normalizado (JSON)
```

### 4.2 Flujo detallado de un request (ejemplo: transacciones)

```mermaid
graph TD
    A["Request entrante<br/>GET /gateway/q-toh/v1/transactions?items=5"] --> B["RequestHeaderInterceptor<br/>Propaga 12 headers a MDC"]
    B --> C["TransactionController.getTransactions(items)"]
    C --> D["TransactionService.getTransactions(items)<br/>(interface)"]
    D --> E["TransactionServiceImpl.getTransactions(items)"]
    E --> F["TransactionRepository.getTransactions(items)<br/>(interface)"]
    F --> G["TransactionRepositoryImpl.getTransactions(items)<br/>@FohResponseValidate a nivel de clase"]
    G --> H["BuildRequest.execute()<br/>SipCardHttpRequest:<br/>- path: /cuentas/v2/movimiento/movimientosFechaCorte/5<br/>- method: GET<br/>- headers: Authorization, codigo-canal, x-api-key"]
    H --> I["SipCardExecutor.execute()<br/>(foundation-toh-spring-boot-httpclient)"]
    I --> J["FOH API Response<br/>TransactionFohResponse"]
    J --> K["FohResponseValidateAspect<br/>@AfterReturning<br/>FohResponseValidateHandler.validate()"]
    K --> L["TransactionParser.toTransactions()<br/>Mapea FohResponse -> List Transaction<br/>Invierte signo para DISPOSICION EFECTIVO<br/>y CREDITO EFECTIVO"]
    L --> M["Response al UX layer<br/>List de Transaction"]

    style A fill:#4dabf7,color:#fff
    style I fill:#ff6b6b,color:#fff
    style K fill:#ffa94d,color:#fff
    style M fill:#51cf66,color:#fff
```

### 4.3 Flujo especial: Pre-Calificacion (Preca)

```mermaid
sequenceDiagram
    participant UX as us-ux-qry-toh-apigee-private
    participant GW as ESTE SERVICIO
    participant FOH as FOH API

    UX->>GW: POST /gateway/q-toh/v1/qualification
    Note over GW: BuildRequest.executePreQualification()<br/>canal-code: 6 (Preca, no 14)<br/>x-api-key: CLIENT_TOH_PUBLIC
    GW->>FOH: POST /originacion/v1/preca-agora<br/>Body: DataRequest
    FOH-->>GW: QualificationResponse
    Note over GW: Sin @FohResponseValidate<br/>(QualificationRepositoryImpl no tiene la anotacion)
    GW-->>UX: QualificationResponse
```

---

## 5. Endpoints REST

### 5.1 Endpoints v1 (vigentes)

| # | Metodo | Path Completo | Path FOH | Descripcion | Controller |
|---|--------|---------------|----------|-------------|------------|
| 1 | GET | `/gateway/q-toh/v1/transactions` | `/cuentas/v2/movimiento/movimientosFechaCorte/{items}` | Transacciones por fecha de corte | TransactionController |
| 2 | GET | `/gateway/q-toh/v1/quotas` | `/disef/v1/cuotas` | Cuotas disponibles | QuotaController |
| 3 | GET | `/gateway/q-toh/v1/payment-detail` | `/pasarelapagos/v1/detalle-pago/{code}` | Detalle de pago (usa ahorramas code) | PaymentController |
| 4 | GET | `/gateway/q-toh/v1/customer` | `/clientes/v1/cliente/datos` | Datos del cliente | CustomerController |
| 5 | GET | `/gateway/q-toh/v1/customer/validation` | `/disef/v1/validacionCliente` | Validacion del cliente | CustomerController |
| 6 | GET | `/gateway/q-toh/v1/installment-plans` | `/pasecuotas/v1/listar` | Planes de cuotas | InstallmentPlanController |
| 7 | GET | `/gateway/q-toh/v1/config` | `/tarjetas/v1/configuracion/consultarBotones` | Configuracion de tarjeta (botones) | CheckCardConfigController |
| 8 | GET | `/gateway/q-toh/v1/campaigns` | `/campanha/v1/campanhas/listadoCampanhas` | Listado de campanas | CampaignController |
| 9 | GET | `/gateway/q-toh/v1/maxicash/available-amounts/{available-line}` | `/disef/v1/montosMaxiCash/{available-line}` | Montos disponibles Maxicash | MaxiCashController |
| 10 | GET | `/gateway/q-toh/v1/banks/{disbursement-type}` | `/disef/v1/listarBancos/{disbursement-type}` | Listado de bancos por tipo de desembolso | BankController |
| 11 | GET | `/gateway/q-toh/v1/review-card` | `/tarjetas/v2/asociacion/listarTarjetasySolicitudes` | Revision de tarjetas y solicitudes | ListReviewCardController |
| 12 | GET | `/gateway/q-toh/v1/defer/simulation` | `/reprodeuda/v2/simulador` | Simulacion de diferimiento | DeferController |
| 13 | POST | `/gateway/q-toh/v1/qualification` | `/originacion/v1/preca-agora` | Pre-calificacion (Preca) | QualificationController |
| 14 | GET | `/gateway/q-toh/v1/cash-credit/campaign` | `/creditoefectivo/v4/verCampanha` | Campana de credito efectivo | CashCreditController |
| 15 | GET | `/gateway/q-toh/v1/cash-credit/validation` | `/creditoefectivo/v4/validar` | Validacion de credito efectivo | CashCreditController |

### 5.2 Endpoints v0 (legacy --- raw passthrough)

| # | Metodo | Path Completo | Path FOH | Descripcion | Nota |
|---|--------|---------------|----------|-------------|------|
| 1 | GET | `/gateway/q-toh/v0/config` | `/tarjetas/v1/configuracion/consultarBotones` | Config tarjeta (raw) | Retorna `Object` sin tipado |
| 2 | GET | `/gateway/q-toh/v0/installment-plans` | `/pasecuotas/v1/listar` | Planes cuotas (raw) | Retorna `Object` sin tipado |
| 3 | GET | `/gateway/q-toh/v0/payment-detail` | `/pasarelapagos/v1/detalle-pago/{code}` | Detalle pago (raw) | Retorna `Object` sin tipado |
| 4 | GET | `/gateway/q-toh/v0/transactions` | `/cuentas/v2/movimiento/movimientosFechaCorte/{items}` | Transacciones (raw) | Retorna `Object` sin tipado |
| 5 | GET | `/gateway/q-toh/v0/review-card` | `/tarjetas/v2/asociacion/listarTarjetasySolicitudes` | Revision tarjeta (raw) | Retorna `ListCardv0Response` |

**Total endpoints:** 20 (15 v1 + 5 v0)

**Patron de parametros:**
- La mayoria de endpoints v1 no reciben parametros (usan el userId del header).
- `transactions` recibe `?items={n}` como query param.
- `maxicash` y `banks` reciben path variables `{available-line}` y `{disbursement-type}`.
- `qualification` es el **unico endpoint POST** del gateway, recibiendo `DataRequest` en el body.

---

## 6. Dependencias Maven

### 6.1 Dependencias principales

| GroupId | ArtifactId | Version | Proposito |
|---------|-----------|---------|-----------|
| `org.springframework.boot` | `spring-boot-starter-web` | 3.5.7 (parent) | Framework web MVC |
| `org.springframework.boot` | `spring-boot-starter-actuator` | 3.5.7 (parent) | Health checks, metricas |
| `org.springframework.boot` | `spring-boot-starter-validation` | 3.5.7 (parent) | Validacion de requests (`@Valid`) |
| `org.springframework.boot` | `spring-boot-starter-aop` | 3.5.7 (parent) | Soporte AOP para `@FohResponseValidate` |
| `pe.indigital.toh.spring.utils` | **`foundation-toh-spring-boot-httpclient`** | **3.18.5** | SipCardExecutor, HttpExecutor, Factory, PostmanMock |
| `pe.indigital.toh.spring.utils` | **`exception-handler`** | **3.18.5** | Manejo de excepciones modo SIMPLE |
| `pe.indigital.tunki.common` | `tunki-common` | 1.5.0 | Utilidades comunes del ecosistema |
| **`org.redisson`** | **`redisson`** | **3.28.0** | **Cliente Redis distribuido (UNICO en ecosistema)** |
| `com.google.guava` | `guava` | 28.1-jre | Utilidades generales (version antigua 2019) |
| `com.google.code.gson` | `gson` | 2.10.1 | Serializacion/deserializacion JSON alternativa |
| `org.projectlombok` | `lombok` | 1.18.30 | Reduccion de boilerplate |
| `net.logstash.logback` | `logstash-logback-encoder` | 7.4 | Logs estructurados JSON para ELK |

### 6.2 Dependencias de test

| GroupId | ArtifactId | Version | Nota |
|---------|-----------|---------|------|
| `org.springframework.boot` | `spring-boot-starter-test` | **3.2.5** | Version diferente al parent 3.5.7 |
| `org.mockito` | `mockito-inline` | 2.28.2 | Version antigua de Mockito |

### 6.3 Dependencias declaradas pero no utilizadas en codigo

| ArtifactId | Version | Observacion |
|-----------|---------|-------------|
| `tunki-pubsub` | 1.8.1 | **Version declarada en properties pero no incluida como `<dependency>`**. Posiblemente removida del pom pero la property persiste. |
| `jedis` | 5.1.2 | **Version declarada en properties pero no usada directamente**. Probablemente transitiva via foundation lib. |

### 6.4 Plugins

- `spring-boot-maven-plugin` --- empaquetado Spring Boot (`includeSystemScope: true`)
- `maven-resources-plugin` 3.3.1 --- procesamiento de recursos
- `jacoco-maven-plugin` 0.8.11 --- cobertura de codigo (excluye MainApplication, utils, config, domain)

**Repositorio Maven:** Azure DevOps Artifacts (`BackendArtifactsInDigitalpePro@Local`)

---

## 7. Integraciones

### 7.1 Downstream (este servicio llama a)

| Servicio | URL | Protocolo | Timeouts | Proposito |
|----------|-----|-----------|----------|-----------|
| **FOH API** | `https://apis-saas-qas.financieraoh.local/` (env `FOH_URL`) | HTTPS + api-key | **100s / 100s / 100s** (connect/read/write) | Consulta datos de tarjeta via 13 endpoints FOH |

**Endpoints FOH consumidos:**

| API FOH | Path FOH | Modulo |
|---------|----------|--------|
| Cuentas | `/cuentas/v2/movimiento/movimientosFechaCorte/{items}` | Transacciones |
| DISEF | `/disef/v1/cuotas` | Cuotas |
| DISEF | `/disef/v1/validacionCliente` | Validacion cliente |
| DISEF | `/disef/v1/montosMaxiCash/{line}` | Montos maxicash |
| DISEF | `/disef/v1/listarBancos/{type}` | Listado bancos |
| Pasarela Pagos | `/pasarelapagos/v1/detalle-pago/{code}` | Detalle pago |
| Pase Cuotas | `/pasecuotas/v1/listar` | Planes cuotas |
| Tarjetas | `/tarjetas/v1/configuracion/consultarBotones` | Configuracion |
| Tarjetas | `/tarjetas/v2/asociacion/listarTarjetasySolicitudes` | Revision tarjetas |
| Campana | `/campanha/v1/campanhas/listadoCampanhas` | Campanas |
| Credito Efectivo | `/creditoefectivo/v4/verCampanha` | Campana credito efectivo |
| Credito Efectivo | `/creditoefectivo/v4/validar` | Validacion credito efectivo |
| Repro Deuda | `/reprodeuda/v2/simulador` | Simulacion diferimiento |
| Originacion | `/originacion/v1/preca-agora` | Pre-calificacion |

### 7.2 Foundation Services (indirectos via foundation-toh-httpclient)

| Servicio | Proposito |
|----------|-----------|
| `us-core-customer-service` | Resolucion de customer ID (automatica via SipCardExecutor) |
| `us-gateway-auth-foh-service` | Obtencion de token OAuth2 FOH (cache Redis TTL 250s) |

### 7.3 Upstream (quien llama a este servicio)

| Servicio | Path |
|----------|------|
| `us-ux-qry-toh-apigee-private` | `/gateway/q-toh/v1/*` y `/gateway/q-toh/v0/*` |

### 7.4 Headers de integracion con FOH

| Header | Origen | Descripcion |
|--------|--------|-------------|
| `Authorization` | `Bearer` + header `X-Auth-FOH` del request | Token OAuth2 FOH |
| `codigo-canal` | Config: `14` (estandar) o `6` (Preca) | Canal de acceso SIP |
| `x-api-key` | Config: `CLIENT_TOH` (estandar) o `CLIENT_TOH_PUBLIC` (Preca) | API key FOH |
| `X-Transactional-Id` | Propagado del request entrante | Trazabilidad distribuida |
| `X-Plataform` | Mapeado desde `x-platform` (renombrado) | Plataforma (Android/iOS) |
| `X-Version` | Mapeado desde `x-app-version` (renombrado) | Version de la app |
| `Content-Type` | `application/json` (fijo) | Tipo de contenido |
| Todos los de `RequestHeadersEnum` | Propagados del request original | 12 headers de contexto |

**Nota sobre header mapping:** El servicio renombra `x-platform` a `X-Plataform` (con typo intencional) y `x-app-version` a `X-Version` al enviar a FOH.

---

## 8. Configuracion

### 8.1 application.yml

```yaml
# Identidad
appName: us-gateway-qry-toh-apigee-private
spring:
  application:
    name: us-gateway-qry-toh-apigee-private
  profiles:
    active: ${APP_ENVIRONMENT}
  # NOTA: NO tiene spring.threads.virtual.enabled

# Server
server:
  port: ${APP_PORT:8080}

# Foundation Library
foundation:
  httpclient:
    ttl: ${HTTP_CLIENT_TTL:15}          # 15 segundos timeout Foundation

# Postman Mock Server
toh-foundation:
  httpclient:
    postman:
      enabled: ${POSTMAN_MOCK_SERVER_ENABLED:false}
      chain-mock-apps:
        core-bank-api: ...

# FOH API
services-api:
  gateway:
    foh:
      base-url: ${FOH_URL:https://apis-saas-qas.financieraoh.local/}
      connect-timeout: 100              # 100 SEGUNDOS (critico)
      read-timeout: 100                 # 100 SEGUNDOS (critico)
      write-timeout: 100                # 100 SEGUNDOS (critico)
      max-request: 100
      client-id: ${CLIENT_TOH:...}      # API key estandar
      channel-code: 14                  # Canal SIP
      client-id-public: ${CLIENT_TOH_PUBLIC:abc}   # API key Preca
      preca:
        channel-code: 6                 # Canal Preca (diferente)

# Exception handler modo SIMPLE (gateway)
toh:
  exception-handler:
    response-type: SIMPLE

# Ahorramas
ux-ahorramas:
  code: ${AHORRAMAS_CODE:1}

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
| `HTTP_CLIENT_TTL` | `15` | TTL del HTTP client Foundation (segundos) |
| `FOH_URL` | `https://apis-saas-qas.financieraoh.local/` | URL base FOH API |
| `CLIENT_TOH` | (api-key default en yml) | API key FOH estandar |
| `CLIENT_TOH_PUBLIC` | `abc` | API key FOH para Preca |
| `AHORRAMAS_CODE` | `1` | Codigo producto para pagos y detalle |
| `POSTMAN_MOCK_SERVER_ENABLED` | `false` | Habilitar mock server para dev/qa |
| `POSTMAN_MOCK_CORE_BANK_API` | (url postman) | URL del mock de core-bank-api |
| `POSTMAN_API_KEY` | (key) | API key de Postman |

### 8.3 Configuracion Redisson (unica en ecosistema)

La dependencia Redisson 3.28.0 esta declarada en el pom.xml pero **no se encontro configuracion explicita de Redisson en el application.yml** ni clases de configuracion `@Bean` para `RedissonClient`. Esto sugiere que:
1. Redisson se configura via auto-configuracion de Spring Boot si existe `redisson.yml` en el classpath (no verificado en recursos empaquetados).
2. Puede estar siendo utilizado transitivamente por alguna libreria del ecosistema.
3. Es posible que se haya agregado como dependencia para uso futuro y no este activamente en uso.

**Contraste:** Todos los demas servicios del ecosistema usan **Jedis** para Redis (via foundation library o Spring Data Redis).

---

## 9. Patrones y Librerias

### 9.1 foundation-toh-spring-boot-httpclient (v3.18.5)

Libreria central para integracion con FOH. En este servicio provee:

- **SipCardExecutor:** HTTP client wrapper con sesion FOH automatica. Ejecuta requests tipo `SipCardHttpRequest` y deserializa la respuesta.
- **HttpExecutor:** Cliente HTTP con SSL. Configurado via `Factory.createHttpClientWithSsl(15, true)` (15s timeout, SSL habilitado).
- **PostmanSipCardHttpClientInterceptor:** Interceptor para redirigir requests a Postman Mock Server en entornos de desarrollo.

**Configuracion en FoundationConfig:**
```java
@Bean
public HttpExecutor httpExecutor(PostmanSipCardHttpClientInterceptor interceptor) {
    var httpClient = Factory.createHttpClientWithSsl(httpClientTTL, true); // 15s
    HttpExecutor httpExecutor = new HttpExecutor(httpClient);
    httpExecutor.addRequestInterceptor(interceptor);
    return httpExecutor;
}

@Bean
public SipCardExecutor sipCardExecutor(HttpExecutor httpExecutor) {
    return new SipCardExecutor(null, null, httpExecutor); // sin auth ni customer resolver directo
}
```

**Nota critica:** El `SipCardExecutor` se crea con `null` para auth y customer resolver, lo que significa que este gateway delega esas responsabilidades al header `X-Auth-FOH` propagado desde la capa UX (que ya resolvio el token previamente).

### 9.2 Validacion de Response FOH (AOP Custom)

Implementacion propia via aspecto AOP:

- **`@FohResponseValidate`**: Anotacion custom aplicable a `METHOD` o `TYPE` (clase completa).
- **`FohResponseValidateAspect`**: Aspecto `@AfterReturning` que invoca `FohResponseValidateHandler.validate()`.
- **`FohResponseValidateHandler`**: Logica de validacion sobre el campo `codigo` de la respuesta FOH:
  - `codigo == -1` o `codigo == 999` -> `BusinessException(INTERNAL_SERVER_ERROR, mensaje)`
  - `codigo >= 1` -> `BusinessException(String.valueOf(code), mensaje)`
  - `codigo == 0` -> exito (no lanza excepcion)

**Aplicacion en repositorios:** La anotacion `@FohResponseValidate` se aplica a nivel de clase en la mayoria de los repositorios, excepto:
- `QualificationRepositoryImpl` --- **no tiene la anotacion** (pre-calificacion no valida response FOH estandar)
- `CashCreditRepositoryImpl` --- la tiene a nivel de **metodo** en `getCampaign()` pero no en `validation()`

### 9.3 Parser Pattern (Mapper FOH -> Domain)

Cada dominio funcional tiene un `XxxParser` como clase utilitaria (`@UtilityClass` de Lombok):

- Metodos estaticos de mapeo: `toXxx(FohResponse)` -> `DomainDTO`
- Patron consistente: `Optional.ofNullable(response).map(...).orElseGet(() -> empty)`
- Manejo seguro de nulls en toda la cadena
- Logging informativo con tag `[GATEWAY_QRY_TOH_APIGEE_PRIVATE]` cuando no hay datos

**Ejemplo (TransactionParser):** Incluye logica de negocio como invertir el signo del monto para transacciones tipo "DISPOSICION EFECTIVO" y "CREDITO EFECTIVO".

### 9.4 BuildRequest Pattern

`BuildRequest` es un `@Component` que centraliza la construccion de `SipCardHttpRequest`:

- **`execute(path, method)`**: Request estandar con canal 14 y client-id normal.
- **`executePreQualification(path, method)`**: Request Preca con canal 6 y client-id publico.
- Ambos metodos construyen headers de contexto propagados del request original.
- El campo `ignorePrivateToken` siempre es `true` (el token viene del header, no se resuelve internamente).

### 9.5 Exception Handler Modo SIMPLE

Configurado con `toh.exception-handler.response-type: SIMPLE`. La libreria `exception-handler` de spring-utils provee un formato de respuesta simplificado apropiado para la capa gateway (sin formato UX).

Mensaje sanitizado por defecto: "Algo inesperado ocurrio. Estamos trabajando para solucionarlo."

### 9.6 InstallmentPlan --- Manejo Especial HTTP 422

`InstallmentPlanRepositoryImpl` es el unico repositorio con logica de manejo de errores custom:

- **HTTP 422 con customCode 304**: Convierte a respuesta exitosa (codigo 0) con lista vacia. Esto representa "sin datos" como condicion normal.
- **HTTP 422 con customCode 300-303**: Mantiene el HTTP 422 con el codigo custom original.
- **Otros codigos**: Re-lanza la excepcion original.

### 9.7 Header Interceptor y MDC

`RequestHeaderInterceptor` registrado via `WebConfig` en `/**`:
- En `preHandle`: Limpia MDC y propaga los 12 headers definidos en `RequestHeadersEnum` al MDC para logging estructurado.
- En `afterCompletion`: Limpia MDC para evitar memory leaks.

Los 12 headers soportados: `X-Transactional-Id`, `access_token`, `X-Auth-FOH`, `X-User-Id`, `X-Role-Code`, `X-Application`, `X-Platform`, `X-Device-Id`, `X-Device-UUID`, `X-Device-Ip`, `X-App-Version`, `X-Model`, `X-App-Config`.

### 9.8 Custom JSON Deserializers

`CustomJsonSerializable` define deserializadores estrictos:
- **StringDeserializer**: Rechaza si el token JSON es un numero o booleano cuando se espera String.
- **IntegerDeserializer**: Rechaza si el token JSON no es exactamente un entero.

Esto previene coercion silenciosa de tipos en los requests entrantes.

---

## 10. Mapeo a Migracion v3

### 10.1 Destino en v3

| AS-IS | TO-BE |
|-------|-------|
| `us-gateway-qry-toh-apigee-private` | **ELIMINADO** |
| Funcionalidad distribuida en | 5 microservicios v3 |
| Capa v3 | N/A (eliminado) |

### 10.2 Distribucion de endpoints a servicios v3

| Endpoints AS-IS | MS v3 Destino | Capa v3 | Feature SIP |
|----------------|---------------|---------|-------------|
| `/transactions`, `/campaigns`, `/banks`, `/qualification`, `/review-card`, `/customer`, `/customer/validation` | **`pd-sip-toh-home`** | Producto | #01 Vista Principal |
| `/config` | **`bs-sip-toh-card-config`** | Producto | #03 Gestion Tarjeta |
| `/quotas`, `/installment-plans` | **`bs-sip-toh-installments`** | Negocio | #10 Pago Cuota |
| `/maxicash/available-amounts` | **`product-sip-toh-cash-advance`** | Sub-Producto | #08 Maxicash |
| `/defer/simulation` | **`product-sip-toh-defer`** | Sub-Producto | #09 Diferimiento |
| `/cash-credit/campaign`, `/cash-credit/validation` | **`product-sip-toh-cash-credit`** | Sub-Producto | #12 Credito Efectivo |
| `/payment-detail` | **`bs-sip-toh-payments`** | Negocio | #10 Pago |
| Todos los endpoints v0 | **Eliminados** | N/A | Legacy raw passthrough |

### 10.3 Que se elimina completamente

| Componente AS-IS | Razon de eliminacion |
|-----------------|---------------------|
| **Capa Gateway completa** | En v3, cada MS integra directamente con core services (sin proxy) |
| `SipCardExecutor` / Foundation lib | Ya no se necesita proxy a FOH |
| `@FohResponseValidate` (AOP) | Core services tienen su propia validacion |
| `BuildRequest` (headers FOH) | Sin FOH, sin headers FOH |
| 14 Repository interfaces + impls | Reemplazados por clientes directos a core services |
| 30+ DTOs FohResponse | Eliminados con la integracion FOH |
| `V0Controller` (5 endpoints) | Legacy, no se migra |
| Redisson dependency | Cache se implementa con Caffeine L1 + Redis Jedis L2 en v3 |

### 10.4 Core services que los MS v3 usaran directamente

| Core Service | Reemplaza endpoint(s) FOH |
|-------------|--------------------------|
| `us-core-account` | transacciones, cuotas, saldos |
| `us-core-operation` | pagos, diferimiento, simulacion |
| `us-core-customer` | datos cliente, validacion |
| `us-core-commerce` | bancos, maxicash |
| `us-component-cache` | campanas, configuracion |

---

## 11. Deuda Tecnica y Observaciones

### 11.1 Problemas criticos

| # | Problema | Severidad | Detalle |
|---|----------|-----------|---------|
| 1 | **Virtual Threads NO habilitado** | **Critica** | Siendo el gateway de queries **mas grande** del ecosistema (14 controllers, 20 endpoints), cada request bloquea un platform thread. Con timeouts de 100s hacia FOH, un pico de carga puede agotar el thread pool rapidamente. |
| 2 | **Timeouts de 100s a FOH** | **Critica** | `connect-timeout`, `read-timeout` y `write-timeout` todos en 100 segundos. Un endpoint lento de FOH bloquea el thread caller por hasta 100s sin ninguna proteccion. |
| 3 | **Sin circuit breaker** | **Alta** | Ninguna proteccion contra fallos de FOH API. Sin VT ni CB, un servicio FOH degradado causa cascading failures que afectan todos los 14 dominios funcionales. |
| 4 | **Redisson vs Jedis: inconsistencia** | **Alta** | Es el unico servicio con Redisson 3.28.0 como cliente Redis. Todos los demas (17 servicios) usan Jedis. Esto genera: (a) inconsistencia operacional, (b) mayor superficie de dependencias, (c) complejidad de debugging. Ademas, no se encontro configuracion activa de Redisson en el codigo. |
| 5 | **tunki-pubsub declarada pero no utilizada** | **Media** | La version 1.8.1 de `tunki-pubsub` esta en las properties del pom.xml pero no se incluyo como `<dependency>`. Dependencia fantasma que confunde el analisis. |

### 11.2 Problemas moderados

| # | Problema | Severidad | Detalle |
|---|----------|-----------|---------|
| 6 | **API keys/credentials en application.yml** | Media | `CLIENT_TOH` y `CLIENT_TOH_PUBLIC` tienen valores default en el yml. Deberian ser solo env vars sin default. |
| 7 | **5 endpoints v0 legacy** | Media | `V0Controller` retorna `Object` sin tipado en 4 de 5 endpoints. Sin transformacion de datos, sin validacion de tipos. Duplica funcionalidad v1. |
| 8 | **@CrossOrigin(origins = "*")** | Media | CORS abierto a todos los origenes en **todos los 14 controllers**. Deberia ser restrictivo en produccion. |
| 9 | **Guava 28.1-jre (2019)** | Media | Version con 6+ anos de antiguedad. Posibles vulnerabilidades CVE. |
| 10 | **Typo en V0Respository** | Baja | La interfaz se llama `V0Respository` (falta una "i" en Repository). |
| 11 | **spring-boot-starter-test 3.2.5** | Baja | Version diferente al parent 3.5.7. Posible conflicto de dependencias transitivas. |
| 12 | **mockito-inline 2.28.2** | Baja | Version antigua (2019). La version actual es 5.x+ y viene incluida en spring-boot-starter-test. |
| 13 | **Validacion @FohResponseValidate inconsistente** | Media | `QualificationRepositoryImpl` no tiene la anotacion, `CashCreditRepositoryImpl` la tiene solo en `getCampaign()` pero no en `validation()`. Politica de validacion no uniforme. |
| 14 | **Un controller por endpoint (over-granular)** | Baja | 13 controllers para 15 endpoints v1 cuando la logica de enrutamiento es identica. Otros gateways usan 1-3 controllers. |

### 11.3 Observaciones positivas

- Patron Service-Repository-Parser bien separado y consistente.
- Parsers manejan nulls de forma segura con `Optional.ofNullable()`.
- Header propagation centralizada en `BuildRequest` y `RequestHeaderInterceptor`.
- MDC logging habilitado para trazabilidad distribuida.
- Soporte dual de canales (estandar canal 14, Preca canal 6) bien encapsulado.
- `InstallmentPlanRepositoryImpl` demuestra manejo sofisticado de codigos HTTP custom.
- `CustomJsonSerializable` previene coercion silenciosa de tipos JSON.

### 11.4 Riesgo operacional actual

La combinacion de: (a) sin Virtual Threads, (b) timeouts de 100s, (c) sin circuit breaker, y (d) 20 endpoints que dependen de una unica API downstream (FOH), hace de este servicio el **punto de mayor riesgo de cascading failure** en la ruta de lectura del ecosistema. Un unico endpoint lento de FOH puede degradar todas las funcionalidades de consulta de la app.

---

## 12. Referencias

| Documento | Seccion | Contenido |
|-----------|---------|-----------|
| [Guia Tecnica AS-IS](../../technical-guide-as-is.md) | 5.2.3 | Identidad, endpoints y descripcion de este servicio |
| [Guia Tecnica AS-IS](../../technical-guide-as-is.md) | 7.1 | Foundation Library (foundation-toh-spring-boot-httpclient) |
| [Guia Tecnica AS-IS](../../technical-guide-as-is.md) | 7.2 | Exception Handler (modo SIMPLE) |
| [Guia Tecnica AS-IS](../../technical-guide-as-is.md) | 7.4 | Timeouts (problema critico: 100s uniformes) |
| [Guia Tecnica AS-IS](../../technical-guide-as-is.md) | 7.5 | Redis (Redisson unico en ecosistema) |
| [Guia Tecnica AS-IS](../../technical-guide-as-is.md) | 7.6 | Virtual Threads (no habilitado en este servicio) |
| [Guia Tecnica AS-IS](../../technical-guide-as-is.md) | 8.1 | Deuda tecnica |
| [Guia Tecnica AS-IS](../../technical-guide-as-is.md) | 8.2 | Complejidad de servicios (Alta: 14 ctrl, 23 @Service) |
| [Guia Tecnica AS-IS](../../technical-guide-as-is.md) | 8.3 | Endpoints v0 a deprecar |
| [Guia Tecnica AS-IS](../../technical-guide-as-is.md) | 8.4 | Inventario de librerias foundation |
| [Propuesta Migracion v3](../../migration-proposal-v3.md) | Multiples | Distribucion en 5+ MS v3 |
| [us-gateway-auth-foh](./us-gateway-auth-foh.md) | - | Servicio de autenticacion FOH (upstream indirecto) |
| [us-gateway-qry-toh-eecc](./us-gateway-qry-toh-eecc.md) | - | Gateway EECC (comparte patron similar) |
