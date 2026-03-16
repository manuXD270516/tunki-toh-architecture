# us-ux-ahorroh -- Documentacion Tecnica

> **Ultima actualizacion:** 2026-03-09
> **Estado:** AS-IS (produccion)
> **Complejidad:** Baja (1 controller, 2 @Service, 3 endpoints)

---

## 1. Identidad del Servicio

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-ux-ahorroh` |
| **groupId** | `pe.indigital.tunki` |
| **version** | `1.0.0` |
| **Spring Boot** | 3.5.3 |
| **Java** | 21 |
| **Puerto** | 8080 (configurable via `APP_PORT`) |
| **Base Path** | `/ahorroh/v2` |
| **Virtual Threads** | NO |
| **Circuit Breaker** | NO |
| **Spring Security** | NO (delegado a Apigee) |
| **Base de datos** | Ninguna (stateless) |
| **Repositorio Maven** | Azure DevOps -- BackendArtifactsInDigitalpePro |

---

## 2. Proposito y Contexto de Negocio

### Feature SIP

Este microservicio implementa la parte de **AhorroH v2** dentro del Feature SIP #07: Estado de Cuenta.

### Descripcion funcional

`us-ux-ahorroh` es el BFF (Backend For Frontend) version 2 para la **cuenta de ahorro AhorroH** vinculada a la tarjeta de credito SIP (Tarjeta OH). Permite consultar:

- **Saldo** de la cuenta de ahorro (balance disponible y retenido)
- **Detalle** de la cuenta (tasa de interes, CCI, estado, titular, moneda)
- **Movimientos** de ahorro (lista de transacciones con metadatos visuales)

### Contexto de negocio

AhorroH es una cuenta de ahorro que los clientes de Tarjeta OH pueden usar como fuente de fondos. Se accede desde la vista de producto o desde el estado de cuenta (EECC). Este servicio reemplaza la funcionalidad de ahorroh que anteriormente vivia en `us-ux-toh` (legacy).

### Scope v3

Migra a **`pd-sip-toh-eecc`** (capa Producto). AhorroH es parte del estado financiero de la cuenta y se agrupa con el estado de cuenta en la arquitectura v3.

---

## 3. Arquitectura Interna

### 3.1 Estructura de paquetes

```
pe.indigital.tunki.ahorroh
|-- MainApplication.java
|-- config/
|   |-- foundation/
|   |   +-- FoundationConfig.java           # Beans: HttpExecutor, RedisClient, SipCardExecutor
|   |-- interceptor/
|   |   +-- RequestHeaderInterceptor.java    # MDC logging de headers X-*
|   +-- web/
|       |-- ApplicationConfig.java           # PropertySourcesPlaceholderConfigurer
|       |-- CustomJsonSerializable.java      # Deserializers estrictos String/Integer
|       +-- WebConfig.java                   # Registro de interceptor en todas las rutas
|-- controller/
|   |-- AhorrohController.java              # 1 controller, 3 endpoints POST
|   |-- mapper/
|   |   |-- AhorrohMapper.java              # Request + CustomerInfo -> AhorrohCommand
|   |   +-- AhorrohMovementsMapper.java      # Enriquecimiento de movimientos con defaults
|   +-- request/
|       +-- AhorrohRequest.java              # DTO entrada: currency, accountType
|-- domain/
|   |-- command/
|   |   +-- AhorrohCommand.java              # Command: currency, accountType, docType, docNumber
|   +-- model/
|       |-- AhorrohBalance.java              # Modelo: availableBalance, retainedGuaranteeBalance
|       |-- AhorrohDetail.java               # Modelo: 9 campos (tasa, CCI, estado, titular...)
|       |-- AhorrohMovements.java            # Modelo: List<AhorrohTransaction>
|       |-- AhorrohTransaction.java          # Modelo: 11 campos por transaccion
|       |-- CustomerInfo.java                # Modelo: documentType, documentNumber
|       +-- DocumentType.java                # Enum: NONE(0), DNI(1), CE(2), PASSPORT(3), RUC(4)
|-- infra/
|   +-- client/
|       |-- customer/
|       |   |-- CustomerClient.java          # HTTP client -> us-core-customer (HttpExecutor)
|       |   +-- model/
|       |       +-- CustomerResponse.java    # Response generico: metadata + result
|       |-- qryahorroh/
|       |   |-- QryAhorrohClient.java        # HTTP client -> us-gateway-qry-ahorroh (SipCardExecutor)
|       |   +-- model/
|       |       |-- AhorrohConsultRequest.java  # Request downstream
|       |       |-- BalanceResponse.java       # Response: BigDecimal balances
|       |       |-- DetailResponse.java        # Response: 9 campos detalle
|       |       |-- MovementsResponse.java     # Response: List<TransactionResponse>
|       |       +-- TransactionResponse.java   # Response: 11 campos transaccion
|       +-- util/
|           |-- HttpRequestBuilderHelper.java  # Builder para SipCardHttpRequest
|           |-- RequestContextUtil.java        # Acceso al HttpServletRequest actual
|           |-- RequestHeaderHelper.java       # Extraccion de headers X-* del request
|           +-- RequestHeadersEnum.java        # Enum: 11 headers propagados
|-- repository/
|   |-- CustomerRepository.java              # Interface
|   |-- QryAhorrohRepository.java            # Interface
|   +-- impl/
|       |-- CustomerRepositoryImpl.java      # Implementacion con mapeo de CustomerResponse
|       +-- QryAhorrohRepositoryImpl.java    # Implementacion con conversion a domain models
|-- service/
|   |-- AhorrohService.java                 # Interface: getBalance, getDetails, getMovements
|   |-- CustomerService.java                # Interface: getCustomerInfo
|   +-- impl/
|       |-- AhorrohServiceImpl.java          # Delegacion al QryAhorrohRepository
|       +-- CustomerServiceImpl.java         # Delegacion al CustomerRepository
+-- utils/
    +-- NumberUtil.java                      # Parseo de montos: "+ S/ 100.00" -> 100.00
```

### 3.2 Clases clave

| Clase | Responsabilidad |
|-------|----------------|
| `AhorrohController` | Unico controller REST. Patron generico `handleRequest()` que orquesta: obtener customer info -> mapear a command -> llamar servicio -> enriquecer respuesta |
| `AhorrohMovementsMapper` | Logica de presentacion para movimientos: asigna reason (Cargo/Deposito), color (#FF7A7A/#1CCF78), imagen default (Firebase), gloss y title segun signo del monto |
| `FoundationConfig` | Configuracion de la foundation lib SIP: `HttpExecutor`, `RedisClient` (Jedis, 8 conexiones max), `PublicTokenService` (auto-auth FOH via Redis cache), `SipCardExecutor` |
| `QryAhorrohClient` | Cliente HTTP hacia gateway-qry-ahorroh usando `SipCardExecutor` (con token FOH automatico). Construye URL con query params |
| `CustomerClient` | Cliente HTTP hacia us-core-customer usando `HttpExecutor` directo (sin SIP wrapping). Consulta por userId del header |
| `NumberUtil` | Utilidad para parsear montos con formato variado: maneja signos (+/-), simbolos de moneda (S/, $), espacios |

### 3.3 Total de archivos Java: 37

| Tipo | Cantidad |
|------|----------|
| Controllers | 1 |
| Mappers | 2 |
| Request DTOs | 1 |
| Domain Models | 6 |
| Service Interfaces | 2 |
| Service Implementations | 2 |
| Repository Interfaces | 2 |
| Repository Implementations | 2 |
| HTTP Clients | 2 |
| Client Models | 5 |
| Utilities (infra) | 4 |
| Utilities (app) | 1 |
| Config | 5 |
| Main | 1 |
| Enum | 1 |

---

## 4. Diagrama de Flujo

### 4.1 Flujo general de consulta

```mermaid
sequenceDiagram
    autonumber
    participant App as App Movil
    participant Apigee as Apigee
    participant BFF as us-ux-ahorroh<br/>(BFF v2)
    participant Foundation as Foundation SIP
    participant GWAuth as us-gateway-auth-foh
    participant Redis as Redis (Jedis)
    participant CoreCust as us-core-customer
    participant GWQry as us-gateway-qry-ahorroh
    participant FOH as FOH API

    App->>Apigee: POST /ahorroh/v2/{balance|details|movements}
    Apigee->>BFF: Forward con headers X-*

    Note over BFF: RequestHeaderInterceptor: MDC logging

    BFF->>CoreCust: GET /v2/customers?userId={X-User-Id}
    CoreCust-->>BFF: CustomerResponse (documentType, documentNumber)

    Note over BFF: AhorrohMapper: request + customerInfo -> command

    BFF->>Foundation: SipCardExecutor.execute()
    Foundation->>Redis: Buscar token FOH en cache
    alt Token en cache
        Redis-->>Foundation: Token valido (TTL 250s)
    else Token expirado/inexistente
        Foundation->>GWAuth: Obtener nuevo token OAuth2
        GWAuth-->>Foundation: Token FOH
        Foundation->>Redis: Guardar token (TTL 250s)
    end

    Foundation->>GWQry: GET /gateway/ahorroh/{balance|details|movements}?params
    GWQry->>FOH: Consulta FOH
    FOH-->>GWQry: Respuesta FOH
    GWQry-->>Foundation: BalanceResponse | DetailResponse | MovementsResponse
    Foundation-->>BFF: Respuesta deserializada

    Note over BFF: Repository: convertToDomainModel()
    Note over BFF: Solo movements: enrichMovementsWithDefaults()

    BFF-->>Apigee: 200 OK + JSON
    Apigee-->>App: Respuesta al usuario
```

### 4.2 Enriquecimiento de movimientos

```mermaid
flowchart TD
    A[Recibir lista de movimientos] --> B{Lista nula o vacia?}
    B -- Si --> C[Retornar sin cambios]
    B -- No --> D[Iterar cada transaccion]
    D --> E{amount parseado < 0?}
    E -- Si --> F[tipo = Cargo]
    E -- No --> G[tipo = Deposito]
    F --> H[reason = Cargo<br/>color = #FF7A7A<br/>gloss = CARGO<br/>title = Cargo]
    G --> I[reason = Deposito<br/>color = #1CCF78<br/>gloss = DEPOSITO<br/>title = Deposito]
    H --> J{imageUrl vacio?}
    I --> J
    J -- Si --> K[imageUrl = Firebase default]
    J -- No --> L[Mantener imageUrl]
    K --> M[Retornar movimientos enriquecidos]
    L --> M

    style F fill:#ff7a7a,color:#000
    style G fill:#1ccf78,color:#000
```

---

## 5. Endpoints REST

### 5.1 Tabla de endpoints

| # | Metodo | Path | Descripcion | Request Body | Response |
|---|--------|------|-------------|--------------|----------|
| 1 | POST | `/ahorroh/v2/balance` | Consultar saldo de cuenta AhorroH | `AhorrohRequest` | `AhorrohBalance` |
| 2 | POST | `/ahorroh/v2/details` | Consultar detalle de cuenta AhorroH | `AhorrohRequest` | `AhorrohDetail` |
| 3 | POST | `/ahorroh/v2/movements` | Consultar movimientos de cuenta AhorroH | `AhorrohRequest` | `AhorrohMovements` |

### 5.2 Request body comun

```json
{
  "currency": "PEN",
  "accountType": "01"
}
```

> **Nota:** Los campos `documentType` y `documentNumber` se obtienen automaticamente del servicio `us-core-customer` usando el header `X-User-Id`.

### 5.3 Response models

**AhorrohBalance:**
```json
{
  "availableBalance": 1500.00,
  "retainedGuaranteeBalance": 200.00,
  "savingsAccountNumber": "123456789012"
}
```

**AhorrohDetail:**
```json
{
  "interestRate": "3.50",
  "cciNumber": "00912345678901234567",
  "accountState": "ACTIVA",
  "openingDate": "2024-01-15",
  "accountId": "ACC001",
  "holderName": "JUAN PEREZ",
  "currency": "PEN",
  "accountType": "01",
  "accountCreationDate": "2024-01-15"
}
```

**AhorrohMovements:**
```json
{
  "movements": [
    {
      "shortDate": "15/01",
      "amount": "- S/ 50.00",
      "color": "#FF7A7A",
      "imageUrl": "https://firebasestorage.googleapis.com/...",
      "operationId": "OP001",
      "gloss": "CARGO",
      "title": "Cargo",
      "reason": "Cargo",
      "dateDetail": "15/01/2024",
      "hour": "14:30",
      "namesBeneficiary": "MARIA GARCIA"
    }
  ]
}
```

### 5.4 Headers requeridos

| Header | Descripcion | Uso |
|--------|-------------|-----|
| `X-User-Id` | ID del usuario autenticado | Consulta a us-core-customer y propagacion downstream |
| `X-Transactional-Id` | ID de transaccion | Trazabilidad (MDC logging) |
| `X-Role-Code` | Codigo de rol | Propagacion downstream |
| `X-Application` | Aplicacion origen | Propagacion downstream |
| `X-Platform` | Plataforma (iOS/Android) | Propagacion downstream |
| `X-Device-Id` | ID del dispositivo | Propagacion downstream |
| `X-Device-UUID` | UUID del dispositivo | Propagacion downstream |
| `X-Device-Ip` | IP del dispositivo | Propagacion downstream |
| `X-App-Version` | Version de la app | Propagacion downstream |
| `X-Model` | Modelo del dispositivo | Propagacion downstream |
| `X-App-Config` | Configuracion de la app | Propagacion downstream |

---

## 6. Dependencias Maven

### 6.1 Spring Boot Starters

| Dependencia | Scope | Proposito |
|-------------|-------|-----------|
| `spring-boot-starter-web` | compile | Servidor web Tomcat embebido + Spring MVC |
| `spring-boot-starter-actuator` | compile | Health checks, metricas, info (`/actuator/health`) |
| `spring-boot-starter-validation` | compile | Bean Validation (JSR 380) para `@Valid` |
| `spring-boot-starter-test` | test | JUnit 5, Mockito, AssertJ |

### 6.2 Foundation / Librerias internas

| Dependencia | groupId | Version | Proposito |
|-------------|---------|---------|-----------|
| `sip` | `pe.indigital.toh.foundation` | 3.3.0 | SipCardExecutor, HttpExecutor, RedisClient, PublicTokenService (auto-auth FOH) |
| `tunki-common` | `pe.indigital.tunki.common` | 1.5.0 | Utilidades comunes Tunki |
| `exception-handler` | `pe.indigital.toh.spring.utils` | 3.17.0 | Manejo de excepciones formato UX |

### 6.3 Terceros

| Dependencia | Version | Proposito |
|-------------|---------|-----------|
| `lombok` | 1.18.30 | Generacion de boilerplate (@Data, @Builder, @RequiredArgsConstructor) |

### 6.4 Plugins de build

| Plugin | Version | Proposito |
|--------|---------|-----------|
| `spring-boot-maven-plugin` | (parent) | Empaquetado ejecutable (includeSystemScope=true) |
| `jacoco-maven-plugin` | 0.8.11 | Cobertura de codigo. Excluye: MainApplication, config/**, domain/**, tests |

### 6.5 Variante de Foundation Library

Este servicio usa la variante **`sip`** (no `foundation-toh-spring-boot-httpclient` ni `lib-foundation-toh`). Esta variante proporciona:

- `SipCardExecutor`: Cliente HTTP con sesion FOH automatica (token OAuth2 cacheado en Redis)
- `HttpExecutor`: Cliente HTTP plano (usado para llamar a core-customer sin wrapping SIP)
- `RedisClient`: Jedis configurado para cache de tokens
- `PublicTokenService`: Servicio de obtencion y cache de token publico FOH

> **Nota de la guia tecnica:** La lib `foh-response-validator` v3.17.0 aparece referenciada en la guia maestra pero **no esta declarada explicitamente en el pom.xml** de este servicio. Puede estar incluida como dependencia transitiva de `sip` o `tunki-common`.

---

## 7. Integraciones

### 7.1 Servicios downstream

| Servicio | URL interna | Protocolo | Cliente | Proposito |
|----------|-------------|-----------|---------|-----------|
| `us-gateway-qry-ahorroh-service` | `http://us-gateway-qry-ahorroh-service:8080` | HTTP/REST | `QryAhorrohClient` (via `SipCardExecutor`) | Consultas de balance, detalle y movimientos AhorroH |
| `us-core-customer-service` | `http://us-core-customer-service:8080` | HTTP/REST | `CustomerClient` (via `HttpExecutor`) | Obtencion de documentType y documentNumber del usuario |
| `us-gateway-auth-foh-service` | `http://us-gateway-auth-foh-service:8080` | HTTP/REST | `PublicAuthFoundationRepository` (via Foundation lib) | Obtencion de token OAuth2 para FOH |

### 7.2 Infraestructura

| Componente | Host | Uso |
|------------|------|-----|
| Redis | `${REDIS_HOST}:${REDIS_PORT}` (default: localhost:6379) | Cache de token FOH (TTL: 250s). Jedis, max 8 conexiones |

### 7.3 Diagrama de integraciones

```mermaid
graph LR
    subgraph "us-ux-ahorroh"
        CTRL["AhorrohController"]
        SVC_A["AhorrohServiceImpl"]
        SVC_C["CustomerServiceImpl"]
        QRY_CLIENT["QryAhorrohClient<br/>(SipCardExecutor)"]
        CUST_CLIENT["CustomerClient<br/>(HttpExecutor)"]
    end

    subgraph "Downstream Services"
        GW_QRY["us-gateway-qry-ahorroh<br/>:8080"]
        CORE_CUST["us-core-customer<br/>:8080"]
        GW_AUTH["us-gateway-auth-foh<br/>:8080"]
    end

    subgraph "Infraestructura"
        REDIS["Redis<br/>Token cache TTL 250s"]
    end

    CTRL --> SVC_C --> CUST_CLIENT --> CORE_CUST
    CTRL --> SVC_A --> QRY_CLIENT --> GW_QRY
    QRY_CLIENT -.-> GW_AUTH
    QRY_CLIENT -.-> REDIS

    style GW_QRY fill:#339af0,color:#fff
    style CORE_CUST fill:#51cf66,color:#000
    style GW_AUTH fill:#ffa94d,color:#000
    style REDIS fill:#ff6b6b,color:#fff
```

### 7.4 Detalle de llamadas downstream

**Hacia us-gateway-qry-ahorroh:**
- `GET /gateway/ahorroh/balance?currency={}&accountType={}&documentType={}&documentNumber={}`
- `GET /gateway/ahorroh/details?currency={}&accountType={}&documentType={}&documentNumber={}`
- `GET /gateway/ahorroh/movements?currency={}&accountType={}&documentType={}&documentNumber={}`

**Hacia us-core-customer:**
- `GET /v2/customers?userId={X-User-Id}`

---

## 8. Configuracion

### 8.1 application.properties (base)

| Propiedad | Valor / Variable | Descripcion |
|-----------|-----------------|-------------|
| `spring.application.name` | `us-ux-ahorroh` | Nombre del servicio |
| `server.port` | `${APP_PORT:8080}` | Puerto HTTP |
| `spring.profiles.active` | `${APP_ENVIRONMENT}` | Perfil activo (dev/qa/uat/prod) |
| `foundation.services-api.gateway-auth` | `${GATEWAY_AUTH:http://us-gateway-auth-foh-service:8080}` | URL del gateway de autenticacion FOH |
| `foundation.redis.host` | `${REDIS_HOST:localhost}` | Host Redis |
| `foundation.redis.port` | `${REDIS_PORT:6379}` | Puerto Redis |
| `foundation.redis.ttl` | `${TTL_TOKEN_FOH:250}` | TTL del token FOH en cache (segundos) |
| `foundation.httpclient.ttl` | `${HTTP_CLIENT_TTL:10}` | TTL del HTTP client (segundos) |
| `toh.exception-handler.response-type` | `UX` | Formato de respuesta de errores (para frontend) |
| `logging.level.ROOT` | `INFO` | Nivel de logging |
| `management.endpoints.web.exposure.include` | `health, info, metrics` | Endpoints Actuator expuestos |

### 8.2 Perfiles por ambiente

Los perfiles `application-dev.properties`, `application-qa.properties`, `application-uat.properties` y `application-prod.properties` comparten **exactamente la misma configuracion**:

| Propiedad | Valor |
|-----------|-------|
| `services-api.gateway.qry-ahorroh.base-url` | `http://us-gateway-qry-ahorroh-service:8080` |
| `services-api.us-core-customer.base-url` | `http://us-core-customer-service:8080` |

> **Observacion:** No hay diferenciacion entre ambientes para las URLs de servicios. Esto indica que la resolucion de endpoints se hace via DNS interno de Kubernetes (service discovery) y los nombres de servicio son los mismos en todos los ambientes. Las URLs reales cambian segun el namespace de Kubernetes activo.

### 8.3 Variables de entorno requeridas

| Variable | Requerida | Default | Descripcion |
|----------|-----------|---------|-------------|
| `APP_ENVIRONMENT` | Si | -- | Perfil activo (dev/qa/uat/prod) |
| `APP_PORT` | No | 8080 | Puerto del servidor |
| `APP_RELEASE` | No | 0 | Numero de release |
| `AZURE_DEVOPS_BUILD_VERSION` | No | 0 | Version del build Azure DevOps |
| `GATEWAY_AUTH` | No | `http://us-gateway-auth-foh-service:8080` | URL gateway auth FOH |
| `REDIS_HOST` | No | localhost | Host Redis |
| `REDIS_PORT` | No | 6379 | Puerto Redis |
| `TTL_TOKEN_FOH` | No | 250 | TTL token FOH en Redis (s) |
| `HTTP_CLIENT_TTL` | No | 10 | TTL HTTP client (s) |

---

## 9. Patrones y Librerias

### 9.1 Patron Foundation SIP

Este servicio utiliza la variante **`sip`** de la Foundation library. El patron funciona asi:

1. El `SipCardExecutor` recibe un `SipCardHttpRequest` con `addPublicToken=true`
2. Internamente, el `PublicTokenService` verifica si hay un token FOH valido en Redis
3. Si el token expiro (TTL 250s), obtiene uno nuevo via `us-gateway-auth-foh`
4. El `SipCardExecutor` adjunta el token al request HTTP y ejecuta la llamada
5. La respuesta se deserializa al tipo indicado

### 9.2 Patron Handler generico en Controller

El `AhorrohController` implementa un patron DRY con el metodo `handleRequest()`:

```java
private <T, R> ResponseEntity<R> handleRequest(
        AhorrohRequest request,
        Function<AhorrohCommand, T> serviceMethod,
        Function<T, R> responseHandler) {
    var customerInfo = customerService.getCustomerInfo();
    var command = ahorrohMapper.toCommand(request, customerInfo);
    T serviceResponse = serviceMethod.apply(command);
    R finalResponse = responseHandler.apply(serviceResponse);
    return ResponseEntity.ok(finalResponse);
}
```

Esto evita duplicar la logica de: obtener customer -> mapear command -> llamar servicio -> transformar respuesta en cada endpoint.

### 9.3 Deserializacion estricta de tipos

`CustomJsonSerializable` implementa deserializers estrictos que rechazan coercion automatica:
- `StringDeserializer`: Rechaza numeros y booleanos donde se espera String
- `IntegerDeserializer`: Solo acepta enteros literales, rechaza strings numericos

### 9.4 Interceptor de Headers (MDC)

`RequestHeaderInterceptor` implementa `HandlerInterceptor` para:
- **preHandle:** Copia los 11 headers `X-*` al MDC (Mapped Diagnostic Context) para trazabilidad en logs
- **afterCompletion:** Limpia el MDC al finalizar el request

### 9.5 Exception Handler tipo UX

Configurado con `toh.exception-handler.response-type=UX`, el exception handler formatea los errores con un mensaje sanitizado para el frontend. Los errores de negocio se lanzan como `BusinessException`.

### 9.6 Enriquecimiento de movimientos

`AhorrohMovementsMapper` aplica valores por defecto a transacciones basandose en el signo del monto:
- **Cargo (monto negativo):** reason="Cargo", color="#FF7A7A" (rojo), gloss="CARGO"
- **Deposito (monto positivo):** reason="Deposito", color="#1CCF78" (verde), gloss="DEPOSITO"
- **Imagen por defecto:** URL de Firebase cuando `imageUrl` viene vacio

---

## 10. Mapeo v3

### 10.1 Servicio destino

| AS-IS | TO-BE v3 | Capa v3 |
|-------|----------|---------|
| `us-ux-ahorroh` | **`pd-sip-toh-eecc`** | Producto |

### 10.2 Mapeo de endpoints

| # | Endpoint AS-IS | Endpoint v3 (propuesto) |
|---|----------------|------------------------|
| 1 | `POST /ahorroh/v2/balance` | `POST /pd-sip-toh-eecc/v1/savings/balance` |
| 2 | `POST /ahorroh/v2/details` | `POST /pd-sip-toh-eecc/v1/savings/details` |
| 3 | `POST /ahorroh/v2/movements` | `POST /pd-sip-toh-eecc/v1/savings/movements` |

### 10.3 Cambios en la migracion v3

| Aspecto | AS-IS | TO-BE v3 |
|---------|-------|----------|
| Servicio | `us-ux-ahorroh` (dedicado) | `pd-sip-toh-eecc` (compartido con EECC) |
| Intermediario | `us-gateway-qry-ahorroh` -> FOH | Directo a core services |
| Auth FOH | Via Foundation lib + `us-gateway-auth-foh` | Embebido en Foundation lib del MS |
| Base de datos | Ninguna (stateless) | MongoDB (database propia en ux-eecc) |
| Cache | Solo token FOH en Redis | Caffeine L1 + Redis Cluster L2 |
| Timeout | HTTP Client TTL 10s (sin per-endpoint) | Per-endpoint: 3s (queries simples) |
| Circuit Breaker | No | Resilience4j |
| Virtual Threads | No | Si |

---

## 11. Deuda Tecnica

### 11.1 Resumen de complejidad

| Metrica | Valor |
|---------|-------|
| Controllers | 1 |
| @Service classes | 2 |
| Endpoints | 3 |
| Archivos Java | 37 |
| Complejidad global | **Baja** |

### 11.2 Hallazgos

| # | Hallazgo | Severidad | Detalle |
|---|----------|-----------|---------|
| 1 | **Sin Virtual Threads** | Media | No tiene `spring.threads.virtual.enabled=true`. Las llamadas HTTP bloqueantes a gateway-qry-ahorroh y core-customer ocupan threads de plataforma |
| 2 | **Sin Circuit Breaker** | Media | No hay Resilience4j. Si `us-gateway-qry-ahorroh` o `us-core-customer` se degradan, los requests se acumulan sin proteccion |
| 3 | **HTTP Client TTL generico (10s)** | Baja | El timeout de 10s es unico para todos los clients. En v3, deberia diferenciarse: queries de balance (3s) vs movimientos paginados (5s) |
| 4 | **Sin perfiles diferenciados** | Baja | Los 4 archivos de perfil (dev/qa/uat/prod) son identicos. No hay configuracion especifica por ambiente |
| 5 | **Sin validaciones en Request** | Baja | `AhorrohRequest` tiene `@Valid` en el controller pero no tiene anotaciones de validacion (`@NotNull`, `@NotBlank`) en sus campos |
| 6 | **NOSONAR suppressions** | Baja | 20+ `//NOSONAR` en modelos de dominio y DTOs de infraestructura. Probablemente para suprimir reglas de SonarQube sobre naming conventions |
| 7 | **CustomerRepositoryImpl puede retornar null** | Media | El metodo `convertToDomainModel` puede retornar `null` si ocurre una excepcion en el mapeo (catch con log.warn y return null), pero el caller (`getCustomerInfo`) no valida este caso y lo propagaria al controller |
| 8 | **URL de imagen Firebase hardcodeada** | Baja | La URL default de imagen en `AhorrohMovementsMapper` esta hardcodeada. Deberia ser configurable via properties |

### 11.3 Riesgo de migracion

**Riesgo: BAJO.** Este servicio es uno de los mas simples del ecosistema con solo 3 endpoints de consulta (read-only). La migracion a `pd-sip-toh-eecc` en v3 implica principalmente:
- Absorber los 3 endpoints dentro del MS de estado de cuenta
- Reemplazar la cadena `us-ux-ahorroh -> us-gateway-qry-ahorroh -> FOH` por una integracion directa con core services
- Agregar circuit breaker, virtual threads y per-endpoint timeouts

---

## 12. Referencias

| Recurso | Ubicacion |
|---------|-----------|
| Guia tecnica AS-IS (seccion 5.1.8) | `docs/architecture/technical-guide-as-is.md` lineas 844-883 |
| Propuesta de migracion v3 | `docs/architecture/migration-proposal-v3.md` |
| Codigo fuente | `us-ux-ahorroh/src/main/java/pe/indigital/tunki/ahorroh/` |
| Configuracion | `us-ux-ahorroh/src/main/resources/application.properties` |
| Gateway downstream | Repo `us-gateway-qry-ahorroh` |
| Tabla de complejidad (seccion 8.2) | `docs/architecture/technical-guide-as-is.md` linea 1686 |
| Foundation libraries inventory (seccion 8.4) | `docs/architecture/technical-guide-as-is.md` lineas 1710-1723 |
