# us-ux-toh -- Documentacion Tecnica

> **Ultima actualizacion:** 2026-03-09
> **Estado:** AS-IS (produccion)
> **Complejidad:** Media / Legacy (2 controllers, 5 @Service, 5 endpoints)

---

## 1. Identidad del Servicio

| Campo | Valor |
|-------|-------|
| **artifactId** | `uxtoh` |
| **groupId** | `pe.indigital.tunki.ux` |
| **version** | `1.0.0` |
| **Spring Boot** | 3.5.9 |
| **Java** | 21 |
| **Puerto** | 8080 (configurable via `APP_PORT`) |
| **Base Path** | `/toh` (API REST), `/` (Home Thymeleaf) |
| **Virtual Threads** | NO |
| **Circuit Breaker** | NO |
| **Spring Security** | NO (delegado a Apigee) |
| **Base de datos** | MySQL (HikariCP) -- UNICO servicio con DB relacional |
| **Cache** | Redis (Jedis) -- @Cacheable + tunki-cache-redis |
| **HTTP Client** | Retrofit 2.11.0 + OkHttp 4.12.0 (NO usa Foundation lib) |
| **Templates** | Thymeleaf (pagina home/index) |
| **Repositorio Maven** | Azure DevOps -- BackendArtifactsInDigitalpePro |

### Unicidad en el ecosistema

`us-ux-toh` es un servicio **singular** dentro del ecosistema Tunki TOH. Acumula multiples "unicos" que lo distinguen del resto de los 18 microservicios:

| Caracteristica unica | Detalle |
|----------------------|---------|
| UNICO con MySQL | Pool HikariCP (min:2, max:10), esquema `us_ux_toh` |
| UNICO con Retrofit/OkHttp directo | No usa `foundation-toh-spring-boot-httpclient` ni `lib-foundation-toh` |
| UNICO con Thymeleaf | Template HTML para pagina de home/diagnostico |
| UNICO con Swagger Codegen | Genera modelos Java desde contratos JSON de gateway-foh y core-customer |
| UNICO con timeout de 600s | 10 minutos de timeout para us-core-customer-service |
| UNICO con Flyway (deshabilitado) | Tiene la dependencia pero `spring.flyway.enabled=false` |

---

## 2. Proposito y Contexto de Negocio

### Importancia historica

`us-ux-toh` es el **BFF original del ecosistema Tarjeta OH**. Fue el primer servicio construido para exponer funcionalidad financiera de la tarjeta de credito SIP hacia la app Tunki. Es la **puerta de entrada historica** al ecosistema, y su nombre refleja directamente el producto: TOH = Tarjeta OH.

### Feature SIP

Este microservicio implementa parcialmente los Features SIP:

- **Feature #07:** Estado de Cuenta -- consulta de productos AhorroH (balance, detalles, movimientos)
- **Feature #01:** Catalogo de Productos -- listado de productos de ahorro vinculados

### Descripcion funcional

`us-ux-toh` es el BFF legacy para la **cuenta de ahorro AhorroH** vinculada a la tarjeta de credito SIP (Tarjeta OH). Proporciona:

- **Balance AhorroH:** Consulta de saldo disponible y retenido de la cuenta de ahorro
- **Detalle AhorroH:** Informacion detallada de la cuenta (tasa, CCI, estado, titular)
- **Movimientos AhorroH:** Historial de transacciones de la cuenta de ahorro
- **Productos AhorroH:** Listado de productos de ahorro vinculados al cliente
- **Home:** Pagina de diagnostico con informacion del servicio (nombre, ambiente, version)

### Flujo de negocio

Cuando el usuario abre la seccion de Tarjeta OH en la app Tunki, `us-ux-toh` es el **punto de entrada legacy**. El flujo tipico es:

1. App Tunki envia request con `X-User-Id` al BFF
2. BFF resuelve el `userId` a `documentNumber` + `documentType` via `us-core-customer-service` (cacheado en Redis)
3. BFF inyecta datos del cliente en el request y delega a los gateways correspondientes
4. Los gateways (foh, auth, qproducts, ahorroh) procesan y devuelven la respuesta

### Relacion con us-ux-ahorroh

`us-ux-ahorroh` fue creado como reemplazo v2 de la funcionalidad de AhorroH que originalmente vivia en este servicio. Sin embargo, `us-ux-toh` sigue activo en produccion y no ha sido dado de baja. Ambos servicios coexisten, con `us-ux-toh` manteniendo la ruta `/toh/ahorroh/*` y `us-ux-ahorroh` exponiendo `/ahorroh/v2/*`.

### Scope v3

En la arquitectura v3, `us-ux-toh` se fragmenta en:

- **`pd-sip-toh-home`** (capa Producto): Catalogo de productos, listado de cuentas de ahorro
- **`pd-sip-toh-eecc`** (capa Producto): AhorroH balance, detalles, movimientos (estado de cuenta)

La base de datos MySQL se **elimina completamente**. Redis y MongoDB la reemplazan.

---

## 3. Arquitectura Interna

### Arbol de paquetes

```
pe.indigital.tunki.ux
+-- MainApplication.java                              # @SpringBootApplication
+-- config/
|   +-- cache/
|   |   +-- CacheConfig.java                          # @EnableCaching, CompositeCacheManager (tunki-cache-redis)
|   +-- flyway/
|   |   +-- FlywayMigrationConfig.java                # Flyway bean (pero spring.flyway.enabled=false)
|   +-- logging/
|   |   +-- LoggingInterceptor.java                   # OkHttp Interceptor para log de requests/responses
|   |   +-- PreLoggingInterceptor.java                # Spring MVC HandlerInterceptor para pre-logging
|   +-- redis/
|   |   +-- RedisConfig.java                          # JedisConnectionFactory + RedisTemplate manual
|   +-- retrofit/
|   |   +-- RestClientConfig.java                     # Factory de OkHttpClient con timeouts
|   |   +-- RetrofitRestClient.java                   # Base generica para crear clientes Retrofit
|   |   +-- clients/
|   |       +-- AhorrohConfig.java                    # Cliente Retrofit -> us-gateway-foh (100s)
|   |       +-- AhorrohV2Config.java                  # Cliente Retrofit -> us-gateway-qry-ahorroh (100s)
|   |       +-- ApigeeAuthConfig.java                 # Cliente Retrofit -> us-gateway-auth-foh (100s)
|   |       +-- ApigeeProductsConfig.java             # Cliente Retrofit -> us-gateway-qproducts (100s)
|   |       +-- CustomerRestClientConfig.java         # Cliente Retrofit -> us-core-customer (600s!)
|   +-- web/
|       +-- ApplicationConfig.java                    # @EntityScan, @EnableJpaRepositories, @EnableRedisRepositories
|       +-- ResponseEntityList.java                   # Wrapper de respuesta
|       +-- WebConfig.java                            # ObjectMapper, deepLinkPrefix, PreLoggingInterceptor
+-- toh/
|   +-- business/
|   |   +-- AhorrohServiceImpl.java                   # @Service principal -- orquesta customer + cache + gateways
|   |   +-- domain/
|   |   |   +-- request/
|   |   |   |   +-- HeaderAhorroh.java                # DTO headers para gateway-foh v1
|   |   |   |   +-- ProductConsultRequest.java        # DTO request consulta productos
|   |   |   |   +-- ProductDataFohRequest.java        # DTO request productos para FOH via Apigee
|   |   |   |   +-- ProductRequestAhorroh.java        # DTO wrapper de headers + body productos
|   |   |   |   +-- ProductRequestParser.java         # Utility de parseo entre formatos de request
|   |   |   |   +-- RequestAhorroh.java               # DTO wrapper de headers + body ahorroh
|   |   |   |   +-- RequestHeaders.java               # DTO headers estandar (v2/Apigee)
|   |   |   |   +-- TohConsultRequest.java            # DTO request generico (currency, accountType, doc)
|   |   |   +-- response/
|   |   |       +-- AccessTokenPublicResponse.java    # DTO respuesta token auth FOH
|   |   |       +-- CustomerInfo.java                 # DTO info cliente (docNumber + docType), Serializable
|   |   |       +-- ProductResponseItem.java          # DTO producto ahorroh (desc, estado, id, uidCuenta)
|   |   |       +-- ProductResponseParser.java        # Conversion entre ProductResponseItem <-> Swagger models
|   |   +-- input/
|   |   |   +-- AhorrohPort.java                      # Interface puerto v1 (gateway-foh directo)
|   |   |   +-- AhorrohV2Port.java                    # Interface puerto v2 (gateway-qry-ahorroh via Apigee)
|   |   |   +-- ProductsPort.java                     # Interface puerto productos (gateway-qproducts via Apigee)
|   |   +-- output/
|   |       +-- AhorrohService.java                   # Interface del servicio de negocio
|   +-- controller/
|   |   +-- HomeController.java                       # @Controller -- GET / (Thymeleaf home)
|   |   +-- TohController.java                        # @RestController -- POST /toh/ahorroh/* (4 endpoints)
|   |   +-- parser/
|   |       +-- AhorrohParser.java                    # Parser de request del controller a dominio
|   +-- proxy/
|   |   +-- AhorrohRestAdapter.java                   # Adapter v1 -> gateway-foh (balance, details, movements, products)
|   |   +-- AhorrohRestClient.java                    # Interface Retrofit v1 -> gateway-foh (POST)
|   |   +-- AhorrohRestClientV2.java                  # Interface Retrofit v2 -> gateway-qry-ahorroh (GET)
|   |   +-- AhorrohV2Adapter.java                     # Adapter v2 -> gateway-qry-ahorroh (con auth token)
|   |   +-- AuthApigeeRestClient.java                 # Interface Retrofit -> gateway-auth-foh (POST token)
|   |   +-- AuthFohRestAdapter.java                   # Adapter autenticacion FOH (obtiene access token)
|   |   +-- ProductFohApigeeRestClient.java           # Interface Retrofit -> gateway-qproducts (POST)
|   |   +-- ProductFohRestAdapter.java                # Adapter productos -> gateway-qproducts (con auth token)
|   |   +-- RequestExecutor.java                      # @FunctionalInterface para ejecutar requests v2
|   +-- services/
|       +-- customers/
|           +-- CustomerClientPort.java               # Interface puerto customer
|           +-- CustomerRestClient.java               # Interface Retrofit -> us-core-customer (GET /customers)
|           +-- CustomerRestClientAdapter.java        # Adapter customer (busca por userId)
|           +-- CustomerRestClientParser.java         # Parser busqueda + respuesta de customer
+-- util/
    +-- ResponseLogUtils.java                         # Utilidad para log de respuestas de error
    +-- constants/
    |   +-- App.java                                  # APP_NAME constante
    |   +-- HeaderConstants.java                      # 20+ constantes de headers HTTP
    |   +-- LoggerConstants.java                      # Constantes de logging
    |   +-- RegExpConstants.java                      # Regex para validacion de headers
    |   +-- RestExceptionMessages.java                # Mensajes de excepcion
    +-- exception/
    |   +-- ApiException.java                         # Excepcion custom con HttpErrors
    |   +-- ApiExceptionHandler.java                  # @RestControllerAdvice global
    |   +-- ApiResponseError.java                     # DTO respuesta de error
    |   +-- DocumentException.java                    # Excepcion cuando no se encuentra documento
    |   +-- ExceptionHandlerUtils.java                # Utilidad para manejar respuestas de error HTTP
    |   +-- HttpErrors.java                           # Enum de errores HTTP
    +-- redis/
        +-- CacheDataRedis.java                       # @Cacheable para CustomerInfo y Products (TTL 150s)
```

**Total:** 61 archivos Java (sin contar generados por Swagger Codegen).

### Estructura atipica

A diferencia del resto de microservicios del ecosistema que siguen un patron homogeneo:

- **Tiene capa de persistencia JPA:** `ApplicationConfig` habilita `@EnableJpaRepositories` y `@EntityScan`, lo cual es unico ya que es el unico servicio con MySQL.
- **Dual versioning interno:** Mantiene dos flujos paralelos: v1 (gateway-foh directo via POST) y v2 (gateway-qry-ahorroh via GET con auth token). Un flag `qproducts.apigee.status` y `gateway-qry-ahorroh.apigee.status` decide cual usar.
- **Swagger Codegen como dependencia de build:** Genera modelos Java automaticamente desde contratos JSON en `src/main/resources/swagger/clients/contracts/`.
- **No tiene dependencia de Foundation lib:** Es el unico servicio que construye sus propios clientes HTTP con Retrofit/OkHttp directamente.

---

## 4. Diagrama de Flujo

```mermaid
flowchart TB
    subgraph APP["App Tunki"]
        CLIENT[Mobile App]
    end

    subgraph APIGEE["API Gateway"]
        AG[Apigee]
    end

    subgraph UX_TOH["us-ux-toh (BFF Legacy)"]
        HC[HomeController<br/>GET /]
        TC[TohController<br/>POST /toh/ahorroh/*]
        SVC[AhorrohServiceImpl]
        CACHE[CacheDataRedis<br/>@Cacheable TTL 150s]
        THY[Thymeleaf<br/>home/index.html]

        subgraph PROXY_V1["Proxy v1 (gateway-foh)"]
            ARA[AhorrohRestAdapter]
            ARC[AhorrohRestClient<br/>Retrofit POST]
        end

        subgraph PROXY_V2["Proxy v2 (Apigee)"]
            AV2A[AhorrohV2Adapter]
            AV2C[AhorrohRestClientV2<br/>Retrofit GET]
            AFOH[AuthFohRestAdapter]
            AAUTH[AuthApigeeRestClient]
            PFOH[ProductFohRestAdapter]
            PARC[ProductFohApigeeRestClient]
        end

        subgraph CUSTOMER["Customer Service"]
            CCA[CustomerRestClientAdapter]
            CRC[CustomerRestClient<br/>Retrofit GET]
        end
    end

    subgraph DB["Persistencia"]
        MYSQL[(MySQL<br/>us_ux_toh<br/>HikariCP 2-10)]
        REDIS[(Redis<br/>Jedis)]
    end

    subgraph GATEWAYS["Servicios Gateway"]
        GW_FOH[us-gateway-foh<br/>:8080]
        GW_AUTH[us-gateway-auth-foh<br/>:8080]
        GW_QPROD[us-gateway-qproducts-toh<br/>:8080]
        GW_QAHR[us-gateway-qry-ahorroh<br/>:8080]
    end

    subgraph CORE["Core Services"]
        CUST[us-core-customer<br/>:8080]
    end

    CLIENT -->|HTTPS| AG
    AG -->|HTTP| TC
    AG -->|HTTP| HC

    HC --> THY

    TC --> SVC
    SVC --> CACHE
    CACHE -->|@Cacheable CustomerInfo| CCA
    CACHE -->|@Cacheable Products| PFOH

    CCA --> CRC

    SVC -->|"apigeeStatus=OFF"| ARA
    ARA --> ARC

    SVC -->|"apigeeStatus=ON"| AV2A
    SVC -->|"apigeeStatus=ON"| PFOH
    AV2A --> AFOH
    AFOH --> AAUTH
    AV2A --> AV2C
    PFOH --> AFOH
    PFOH --> PARC

    ARC -->|"100s timeout"| GW_FOH
    AV2C -->|"100s timeout"| GW_QAHR
    AAUTH -->|"100s timeout"| GW_AUTH
    PARC -->|"100s timeout"| GW_QPROD
    CRC -->|"600s timeout!"| CUST

    CACHE <-->|TTL 150s| REDIS
    SVC -.->|JPA/HikariCP| MYSQL

    style MYSQL fill:#e74c3c,stroke:#c0392b,color:#fff
    style REDIS fill:#3498db,stroke:#2980b9,color:#fff
    style CUST fill:#e67e22,stroke:#d35400,color:#fff
    style UX_TOH fill:#f9f9f9,stroke:#333
```

### Flujo de decision v1/v2

El servicio mantiene un **feature flag** por integracion:

- `gateway-qry-ahorroh.apigee.status` = `ON` / `OFF` -- controla si balance, details y movements usan v2 (gateway-qry-ahorroh) o v1 (gateway-foh)
- `qproducts.apigee.status` = `ON` / `OFF` -- controla si products usa el gateway-qproducts via Apigee o v1

Cuando el flag es `ON`, el flujo v2 requiere obtener un **access token** de `us-gateway-auth-foh` antes de llamar al gateway correspondiente. Este token no se cachea en el servicio (a diferencia de Foundation lib que cachea en Redis por 250s).

---

## 5. Endpoints REST

### 5.1 TohController (`/toh`)

| # | Metodo | Path | Descripcion | Request Body | Response |
|---|--------|------|-------------|--------------|----------|
| 1 | POST | `/toh/ahorroh/balance` | Consulta saldo de cuenta AhorroH | `TohConsultRequest` | `BalanceResponse` (Swagger) |
| 2 | POST | `/toh/ahorroh/details` | Detalle de cuenta AhorroH | `TohConsultRequest` | `DetailsResponse` (Swagger) |
| 3 | POST | `/toh/ahorroh/movements` | Movimientos de cuenta AhorroH | `TohConsultRequest` | `MovementsResponse` (Swagger) |
| 4 | POST | `/toh/ahorroh/products` | Productos AhorroH del cliente | Sin body (solo headers) | `ProductResponse` (Swagger) |

### 5.2 HomeController (`/`)

| # | Metodo | Path | Descripcion | Response |
|---|--------|------|-------------|----------|
| 5 | GET | `/` | Pagina de diagnostico (Thymeleaf) | HTML con appName, environment, imageTag |

### Headers requeridos (endpoints /toh/ahorroh/*)

| Header | Requerido | Validacion |
|--------|-----------|------------|
| `X-User-Id` | SI | `@NotBlank` |
| `X-Platform` | NO | `@Pattern(PLATFORM_PATTERN)` |
| `X-Application` | NO | `@Pattern(APPLICATION_PATTERN)` |
| `X-Device-UUID` | NO | `@NotBlank` |
| `X-Device-Ip` | NO | `@NotBlank` |
| `X-App-Version` | SI | Requerido |
| `X-Model` | SI | `@NotBlank` |
| `X-App-Config` | NO | Opcional |
| `X-Transactional-Id` | Solo `/products` | `@NotBlank` en products |

### Modelo de request

```java
// TohConsultRequest -- body para balance, details, movements
{
    "currency": "PEN",
    "accountType": "01",
    "documentType": "1",       // Inyectado por el servicio
    "documentNumber": "12345678" // Inyectado por el servicio
}
```

> **Nota:** `documentType` y `documentNumber` se inyectan automaticamente desde `us-core-customer-service` (cacheado). El frontend envia solo `currency` y `accountType`.

### Modelos de respuesta

Los modelos de respuesta (`BalanceResponse`, `DetailsResponse`, `MovementsResponse`, `ProductResponse`) son **generados por Swagger Codegen** desde los contratos JSON ubicados en:

- `src/main/resources/swagger/clients/contracts/gateway-foh.json`
- `src/main/resources/swagger/clients/contracts/core-customer.json`

Package generado: `pe.indigital.tunki.gateway.model.third.party.gateway.foh.*`

---

## 6. Dependencias Maven

### 6.1 Dependencias de Spring Boot

| Dependencia | Proposito |
|-------------|-----------|
| `spring-boot-starter-web` | REST API (Tomcat embebido) |
| `spring-boot-starter-web-services` | Soporte SOAP/WS (legacy, probablemente innecesario) |
| `spring-boot-starter-data-jpa` | JPA + Hibernate para MySQL |
| `spring-boot-starter-cache` | Abstraccion de cache Spring |
| `spring-boot-starter-actuator` | Health, metrics, prometheus |
| `spring-boot-starter-validation` | Bean Validation (Jakarta) |
| `spring-boot-starter-thymeleaf` | Motor de templates HTML |
| `spring-boot-devtools` | Hot reload en desarrollo |
| `spring-boot-configuration-processor` | Metadata de @ConfigurationProperties |

### 6.2 Persistencia y Cache

| Dependencia | Version | Proposito |
|-------------|---------|-----------|
| `mysql-connector-j` | 8.0.31 | Driver JDBC MySQL |
| `HikariCP` | 6.3.0 | Connection pool |
| `flyway-core` | 7.15.0 | Migraciones DB (deshabilitado) |
| `jedis` | (SB managed) | Cliente Redis |
| `tunki-cache-redis` | 1.0.1 | Libreria interna de cache Redis con TTL por cache name |

### 6.3 HTTP Client (UNICO en ecosistema)

| Dependencia | Version | Proposito |
|-------------|---------|-----------|
| `retrofit` | 2.11.0 | HTTP client declarativo |
| `converter-gson` | 2.11.0 | Serializacion Gson para Retrofit |
| `converter-jackson` | 2.11.0 | Serializacion Jackson para Retrofit |
| `okhttp` | 4.12.0 | HTTP client subyacente |

> **Contraste con ecosistema:** Los demas 17 servicios usan `foundation-toh-spring-boot-httpclient` o `lib-foundation-toh` que abstraen la comunicacion HTTP. `us-ux-toh` construye sus clientes manualmente con `RestClientConfig` + `RetrofitRestClient<T>`.

### 6.4 Librerias internas Tunki

| Dependencia | Version | Proposito |
|-------------|---------|-----------|
| `tunki-common` | 1.5.1 | Utilidades comunes (search client, parser engine, retrofit adapter) |
| `agora-common-entity` | 1.6.0 | Entidades compartidas del ecosistema Agora |
| `tunki-encrypt-util` | 2.1.1 | Encriptacion AES + RSA |

### 6.5 Utilidades

| Dependencia | Version | Proposito |
|-------------|---------|-----------|
| `lombok` | 1.18.38 | Reduccion de boilerplate |
| `gson` | 2.10.1 | Serializacion JSON alternativa |
| `commons-lang3` | 3.12.0 | Utilidades de String/Object |
| `jackson-datatype-jsr310` | 2.14.0 | Soporte LocalDateTime en Jackson |
| `logstash-logback-encoder` | 7.4 | Logging estructurado JSON |
| `micrometer-registry-prometheus` | 1.11.5 | Metricas Prometheus |
| `jakarta.xml.bind-api` + `jaxb-runtime` | 3.0.x | Soporte XML/JAXB |
| `springfox-swagger2` | 2.9.2 | Documentacion API (legacy, incompatible con SB 3.x) |

### 6.6 Build Plugins

| Plugin | Version | Proposito |
|--------|---------|-----------|
| `swagger-codegen-maven-plugin` | 2.4.43 | Genera modelos Java desde contratos Swagger JSON |
| `jacoco-maven-plugin` | 0.8.12 | Cobertura de codigo |
| `maven-jaxb2-plugin` | 0.14.0 | Generacion de clases desde XSD |

### Swagger Codegen -- configuracion

Genera modelos para dos contratos:

1. **gateway-foh** (`gateway-foh.json`): Modelos de respuesta de AhorroH (Balance, Details, Movements, Product)
   - Package: `pe.indigital.tunki.gateway.model.third.party.gateway.foh`
2. **core-customer** (`core-customer.json`): Modelos de respuesta de Customer
   - Package: `pe.indigital.tunki.gateway.model.third.party.core.customer`

Ambos usan `library=retrofit2` y `dateLibrary=java8-localdatetime`.

---

## 7. Integraciones

### 7.1 Mapa de integraciones

| # | Servicio destino | Base URL | Timeout (C/R/W) | Proposito | Feature Flag |
|---|-----------------|----------|-----------------|-----------|--------------|
| 1 | `us-gateway-foh-service` | `:8080` | **100s / 100s / 100s** | AhorroH v1 (balance, details, movements, products) | `apigeeStatus=OFF` |
| 2 | `us-gateway-auth-foh-service` | `:8080` | **100s / 100s / 100s** | Obtener access token para FOH | Usado cuando v2 esta ON |
| 3 | `us-gateway-qproducts-toh-service` | `:8080` | **100s / 100s / 100s** | Productos AhorroH via Apigee | `qproducts.apigee.status=ON` |
| 4 | `us-gateway-qry-ahorroh-service` | `:8080` | **100s / 100s / 100s** | AhorroH v2 (balance, details, movements) | `apigeeStatusAhorroh=ON` |
| 5 | `us-core-customer-service` | `:8080` | **600s / 600s / 600s** | Resolucion userId -> documentNumber/documentType | Siempre activo |

### 7.2 Detalle de integracion: us-core-customer-service (CRITICO)

**Timeout: 600 segundos (10 minutos)**

Esta es la integracion mas problematica del ecosistema. El servicio llama a `GET /customers?search=userId:eq:{value}` para resolver el `userId` del header a un par `documentNumber` + `documentType`.

- **Flujo:** `CacheDataRedis.searchCustomerByUserId()` -> `CustomerRestClientAdapter` -> `CustomerRestClient` (Retrofit) -> `us-core-customer-service`
- **Cache:** `@Cacheable(CUSTOMER_INFO_CACHE)` con TTL de **150 segundos** en Redis
- **Riesgo:** Si el cache expira y el core-customer responde lento, un thread se bloquea hasta 600 segundos. Sin circuit breaker ni virtual threads, esto puede agotar el pool de threads de Tomcat.

### 7.3 Detalle de integracion: Flujo v2 (Apigee)

El flujo v2 para balance/details/movements requiere dos llamadas HTTP secuenciales:

1. **Obtener token:** `AuthFohRestAdapter.getToken()` -> `POST /gateway/public-auth-foh` en `us-gateway-auth-foh` (100s timeout)
2. **Consultar AhorroH:** `AhorrohV2Adapter.executeRequest()` -> `GET /gateway/ahorroh/{operation}` en `us-gateway-qry-ahorroh` (100s timeout)

**Timeout acumulado maximo:** 200 segundos para una sola operacion de negocio.

### 7.4 Detalle de integracion: Flujo productos (Apigee)

El flujo de productos tambien requiere dos llamadas secuenciales:

1. **Obtener token:** `AuthFohRestAdapter.getToken()` -> 100s timeout
2. **Consultar productos:** `ProductFohRestAdapter.getProducts()` -> `POST /gateway/qproducts/v1` en `us-gateway-qproducts` -> 100s timeout

Los productos se cachean con `@Cacheable(PRODUCTS_CACHE)` con key `userId_documentNumber` y TTL de 150s.

### 7.5 Resolucion de cliente (customer resolution)

Todos los endpoints de negocio requieren resolver el `userId` a datos del cliente:

```
userId (header) -> us-core-customer-service -> { documentNumber, documentType }
```

La resolucion usa `tunki-common` ParserEngine para construir la query DSL: `userId:eq:{value}`. El resultado se cachea como `CustomerInfo` (documentNumber + documentType) en Redis.

La conversion de `documentType` es manual: `"DNI"` -> `"1"`, cualquier otro -> `"2"`.

---

## 8. Configuracion

### 8.1 MySQL (HikariCP)

```properties
# Esquema
spring.datasource.url=jdbc:mysql://${DATABASE_HOST}:${DATABASE_PORT}/${DATABASE_NAME:us_ux_toh}
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# Pool HikariCP
spring.datasource.hikari.minimum-idle=2
spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.idle-timeout=60000          # 60s
spring.datasource.hikari.connection-timeout=10000     # 10s
spring.datasource.hikari.max-lifetime=3600000         # 1 hora
spring.datasource.hikari.login-timeout=3              # 3s
spring.datasource.hikari.validation-timeout=3000      # 3s
spring.datasource.hikari.initialization-fail-timeout=5

# JPA
spring.jpa.hibernate.ddl-auto=validate                # Solo valida, no crea esquema
spring.jpa.show-sql=false
spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect

# Flyway DESHABILITADO
spring.flyway.enabled=false
```

> **Nota:** Aunque `spring.flyway.enabled=false`, existe `FlywayMigrationConfig` que crea un bean `Flyway` y ejecuta `flyway.migrate()`. Esto es una contradiccion que potencialmente causa problemas al arrancar si la DB no tiene las migraciones esperadas.

### 8.2 Redis (dual configuracion)

El servicio tiene **dos configuraciones de Redis** que coexisten:

**1. Spring @Cacheable (via tunki-cache-redis):**
```properties
spring.cache.type=redis
spring.cache.redis.cache-null-values=false
spring.cache.redis.use-key-prefix=true
spring.cache.redis.time-to-live=600000                # 600s = 10 min (default global)
```

**2. Cache manual tunki-cache-redis:**
```properties
tunki.service.cache.hostName=${REDIS_HOST}
tunki.service.cache.timeout-millis=100                 # 100ms timeout conexion
tunki.service.cache.extended-ttl=3600                  # 1 hora extended
tunki.service.cache.ttl=150                            # 150s TTL para CUSTOMER_INFO y PRODUCTS caches
```

**3. Redis manual (RedisConfig):**
```properties
spring-ux-toh.redis.port=${REDIS_PORT}
spring-ux-toh.redis.host=${REDIS_HOST}
```

> **Problema:** Existen tres configuraciones Redis superpuestas. El `spring.cache.redis.time-to-live=600000` (600s) es el default global, pero `CacheConfig` usa `tunki.service.cache.ttl=150` (150s) como override para los caches especificos (CUSTOMER_INFO_CACHE y PRODUCTS_CACHE). La `RedisConfig` manual crea un `RedisTemplate` separado que no se usa directamente en el codigo visible.

### 8.3 Prometheus y Actuator

```properties
management.endpoints.web.exposure.include=refresh, health, prometheus, info, metrics
management.endpoint.health.show-details=always
management.endpoint.metrics.access=READ_ONLY
management.endpoint.prometheus.access=READ_ONLY
management.prometheus.metrics.export.enabled=true
management.metrics.distribution.percentiles-histogram.http.server.requests=true
```

### 8.4 Deep Links

```properties
deeplink.prefix=qa.agora.com://     # Prefix de deep links (ambiente dev)
```

### 8.5 Redis Auto-Configuration deshabilitada

```properties
spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.data.redis.RedisAutoConfiguration,\
  org.springframework.boot.autoconfigure.data.redis.RedisRepositoriesAutoConfiguration
```

Se desactiva la auto-configuracion de Redis de Spring Boot porque el servicio configura Redis manualmente via `RedisConfig` y `CacheConfig`.

---

## 9. Patrones y Decisiones de Diseno

### 9.1 Retrofit/OkHttp en lugar de Foundation lib

Mientras que 7 de 18 servicios usan `foundation-toh-spring-boot-httpclient` y 3 usan `lib-foundation-toh` para comunicacion HTTP, `us-ux-toh` implementa su propia infraestructura:

**RestClientConfig** -- Factory de OkHttpClient:
```java
public OkHttpClient getHttpClient(int maxRequest, long connectTimeout,
                                  long readTimeout, long writeTimeout) {
    Dispatcher dispatcher = new Dispatcher();
    dispatcher.setMaxRequests(maxRequest);
    return new OkHttpClient.Builder()
        .addInterceptor(new LoggingInterceptor())
        .dispatcher(dispatcher)
        .connectTimeout(connectTimeout, TimeUnit.SECONDS)
        .readTimeout(readTimeout, TimeUnit.SECONDS)
        .writeTimeout(writeTimeout, TimeUnit.SECONDS)
        .hostnameVerifier((s, sslSession) -> true)  // INSEGURO: acepta cualquier host
        .build();
}
```

**RetrofitRestClient<T>** -- Base generica parametrizada:
```java
public T buildRESTClient(ObjectMapper objectMapper, Class<T> retrofitInterface) {
    return new Retrofit.Builder()
        .client(new RestClientConfig().getHttpClient(...))
        .baseUrl(baseUrl)
        .addConverterFactory(JacksonConverterFactory.create(objectMapper))
        .build()
        .create(retrofitInterface);
}
```

Cada integracion extiende `RetrofitRestClient<T>` con `@ConfigurationProperties` para inyectar base-url y timeouts.

> **Problema de seguridad:** `.hostnameVerifier((s, sslSession) -> true)` desactiva la verificacion de hostname SSL, aceptando cualquier certificado. Esto es un riesgo de seguridad significativo.

### 9.2 @Cacheable con tunki-cache-redis

El cache usa la libreria interna `tunki-cache-redis` que construye un `CompositeCacheManager` con `RedisCacheBuilder`:

```java
// CacheConfig
@Bean @Primary
public CacheManager cacheManager() {
    return new CompositeCacheManager(
        forType(appName, CustomerInfo.class)
            .cacheNames(CUSTOMER_INFO_CACHE).ttl(150s).connect(properties).build(),
        forType(appName, List<ProductResponseItem>.class)
            .cacheNames(PRODUCTS_CACHE).ttl(150s).connect(properties).build()
    );
}
```

```java
// CacheDataRedis
@Cacheable(value = "CUSTOMER_INFO_CACHE", key = "#userId", unless = "#result == null")
public CustomerInfo searchCustomerByUserId(String userId) { ... }

@Cacheable(value = "PRODUCTS_CACHE", key = "#headers.userId + '_' + #request.documentNumber", unless = "#result == null")
public List<ProductResponseItem> getProducts(RequestHeaders headers, ProductDataFohRequest request) { ... }
```

### 9.3 Dual-path v1/v2 con feature flags

El patron de decision v1/v2 usa un simple `String.equals("ON")` en lugar de un enum o boolean:

```java
if (apigeeStatusAhorroh.equals("ON")) {
    return ahorrohV2Port.getBalancesAhorroh(headers, body);
}
return ahorrohPort.getBalancesAhorroh(request);
```

> **Problema:** Comparacion por String es fragil. Un typo como "On" o "on" causaria que siempre se use v1 sin error visible.

### 9.4 RequestExecutor -- Functional Interface

Para evitar duplicacion de codigo en el flujo v2, se usa un `@FunctionalInterface` con 11 parametros:

```java
@FunctionalInterface
public interface RequestExecutor<T> {
    Call<T> execute(String userId, String application, String platform,
                    String deviceId, String deviceUuid, String deviceIp,
                    String appVersion, String model, String accessToken,
                    String transactionId, Map<String, Object> request);
}
```

Esto permite que `AhorrohV2Adapter.executeRequest()` reciba el metodo de `AhorrohRestClientV2` como referencia y lo ejecute con los mismos parametros para balance, details y movements.

### 9.5 Thymeleaf home page

`HomeController` es un `@Controller` (no `@RestController`) que renderiza `templates/home/index.html` con atributos de diagnostico:

- `appName`: nombre del servicio
- `environment`: ambiente actual (dev, qa, uat, prod)
- `imageTag`: version de la imagen Docker

Este patron de pagina de diagnostico HTML es **unico** en el ecosistema; los demas servicios usan actuator `/health` para verificacion.

### 9.6 Logging OkHttp Interceptor

`LoggingInterceptor` intercepta cada request/response HTTP de Retrofit y registra URL, metodo, body del request, tiempo de respuesta y body de la respuesta completo. Esto es diferente al patron de logging de Foundation lib.

> **Problema de rendimiento:** El interceptor lee el body completo de la respuesta (`responseBody.string()`) y lo reconstruye. Esto duplica el consumo de memoria para cada respuesta HTTP.

---

## 10. Mapeo a Arquitectura v3

### 10.1 Fragmentacion del servicio

| Funcionalidad actual (us-ux-toh) | Servicio v3 | Capa v3 |
|-----------------------------------|-------------|---------|
| `/toh/ahorroh/products` | **ux-product** | Producto |
| `/toh/ahorroh/balance` | **ux-eecc** | Producto |
| `/toh/ahorroh/details` | **ux-eecc** | Producto |
| `/toh/ahorroh/movements` | **ux-eecc** | Producto |
| `GET /` (home) | Eliminado | N/A (actuator health) |

### 10.2 Eliminaciones en v3

| Componente actual | Eliminado en v3 | Reemplazo |
|-------------------|-----------------|-----------|
| MySQL (us_ux_toh) | SI | MongoDB + Redis |
| Flyway | SI | N/A (MongoDB no lo necesita) |
| Retrofit/OkHttp | SI | Spring WebClient o RestClient (reactivo) |
| Swagger Codegen | SI | Modelos definidos directamente |
| Thymeleaf | SI | Actuator health endpoint |
| tunki-cache-redis | SI | Caffeine L1 + Redis L2 (patron Multi-Level Cache) |
| OkHttp LoggingInterceptor | SI | Spring observability (Micrometer tracing) |
| Feature flags v1/v2 | SI | Solo ruta directa a core services |

### 10.3 Integraciones v3

| Integracion actual | Reemplazo en v3 |
|-------------------|-----------------|
| us-gateway-foh -> us-ext-foh -> FOH | Eliminado (cada MS v3 integra directo con core) |
| us-gateway-auth-foh | Eliminado (auth fuera del scope de app) |
| us-gateway-qproducts-toh | Eliminado (ux-product integra directo) |
| us-gateway-qry-ahorroh | Eliminado (ux-eecc integra directo) |
| us-core-customer-service (600s!) | us-core-customer con @EndpointTimeout 3s-5s |

### 10.4 Migracion de datos de customer resolution

En v3, la resolucion de `userId` -> `documentNumber` se maneja de forma diferente:

- **Cache L1 (Caffeine):** In-process, ~0ms, TTL corto
- **Cache L2 (Redis):** Cluster, TTL configurado por endpoint
- **Timeout:** Maximo 3-5 segundos (vs 600s actual)
- **Circuit Breaker:** Resilience4j con fallback

---

## 11. Deuda Tecnica

### 11.1 Severidad Critica

| # | Deuda | Impacto | Riesgo |
|---|-------|---------|--------|
| 1 | **Timeout customer 600s** | Un thread bloqueado 10 minutos. Sin VT (11 threads Tomcat), 11 requests lentos agotan el pool | **Denegacion de servicio** |
| 2 | **Sin Circuit Breaker** | Si `us-core-customer-service` cae, cada request espera 600s antes de fallar. Cascading failure garantizado | **Cascading failure** |
| 3 | **Sin Virtual Threads** | Pool fijo de threads de Tomcat (default ~200). Con timeouts de 100-600s, saturacion rapida | **Saturacion de threads** |
| 4 | **hostnameVerifier deshabilitado** | `(s, sslSession) -> true` acepta cualquier certificado SSL | **Vulnerabilidad de seguridad (MITM)** |

### 11.2 Severidad Alta

| # | Deuda | Impacto |
|---|-------|---------|
| 5 | **Flyway contradiccion** | `spring.flyway.enabled=false` pero `FlywayMigrationConfig` ejecuta `flyway.migrate()` manualmente. Comportamiento impredecible |
| 6 | **Timeouts 100s en gateways** | 4 integraciones con 100s de timeout. Un request lento bloquea el thread 100 segundos |
| 7 | **Feature flags como String** | `"ON".equals()` en lugar de boolean/enum. Fragil ante typos |
| 8 | **Token auth no cacheado** | Cada request v2 obtiene un nuevo token (100s timeout). Foundation lib cachea por 250s; aqui no |
| 9 | **Triple configuracion Redis** | `spring.cache.redis.*`, `tunki.service.cache.*`, y `spring-ux-toh.redis.*` coexisten creando confusion |
| 10 | **springfox-swagger2 2.9.2** | Incompatible con Spring Boot 3.x (Jakarta namespace). Probablemente no funciona |

### 11.3 Severidad Media

| # | Deuda | Impacto |
|---|-------|---------|
| 11 | **Coexistencia con us-ux-ahorroh** | Dos servicios activos para la misma funcionalidad |
| 12 | **spring-boot-starter-web-services** | Dependencia SOAP innecesaria para un servicio REST |
| 13 | **OkHttp LoggingInterceptor** | Lee y reconstruye el body completo de cada respuesta HTTP, duplicando memoria |
| 14 | **@Autowired en lugar de constructor injection** | Multiple `@Autowired` field injection en `TohController` y `AhorrohServiceImpl` |
| 15 | **//NOSONAR en RequestExecutor** | 11 parametros con supresion de warnings SonarQube |
| 16 | **ProductRequestParser patch comments** | Codigo documentado como "Patch" temporal que persiste en produccion |
| 17 | **No usa exception-handler lib** | Implementa su propio `ApiExceptionHandler` en lugar de la libreria compartida del ecosistema |
| 18 | **Modelos generados por Swagger Codegen** | Acoplamiento a contratos JSON que pueden desactualizarse respecto al servicio real |

### 11.4 Impacto en timeout acumulado (peor caso)

```
Request /toh/ahorroh/balance (peor caso):
  1. Customer resolution (cache miss):     600s
  2. Auth token (si v2):                   100s
  3. Gateway ahorroh call:                 100s
  ----------------------------------------
  Total maximo posible:                    800s (13 minutos!)
```

---

## 12. Referencias

### Documentacion interna

| Documento | Ubicacion |
|-----------|-----------|
| Guia tecnica AS-IS | `docs/architecture/technical-guide-as-is.md` (Seccion 5.1.1, lineas 419-458) |
| Propuesta migracion v3 | `docs/architecture/migration-proposal-v3.md` |
| us-ux-ahorroh (servicio sucesor v2) | `docs/architecture/repos/ux/us-ux-ahorroh.md` |

### Archivos clave del repositorio

| Archivo | Ruta relativa |
|---------|---------------|
| POM | `us-ux-toh/pom.xml` |
| Application config | `src/main/resources/application.properties` |
| Dev config | `src/main/resources/application-dev.properties` |
| Swagger contract gateway-foh | `src/main/resources/swagger/clients/contracts/gateway-foh.json` |
| Swagger contract core-customer | `src/main/resources/swagger/clients/contracts/core-customer.json` |
| Thymeleaf template | `src/main/resources/templates/home/index.html` |
| Controller principal | `src/main/java/.../toh/controller/TohController.java` |
| Servicio principal | `src/main/java/.../toh/business/AhorrohServiceImpl.java` |
| Cache Redis | `src/main/java/.../util/redis/CacheDataRedis.java` |
| Retrofit base config | `src/main/java/.../config/retrofit/RestClientConfig.java` |

### Servicios relacionados

| Servicio | Relacion |
|----------|----------|
| `us-ux-ahorroh` | Sucesor v2 de funcionalidad AhorroH |
| `us-gateway-foh` | Gateway principal al que delega (v1) |
| `us-gateway-auth-foh` | Proveedor de tokens auth FOH |
| `us-gateway-qproducts-toh` | Gateway de productos (via Apigee) |
| `us-gateway-qry-ahorroh` | Gateway de consultas AhorroH (v2 via Apigee) |
| `us-core-customer-service` | Core service de clientes (resolucion userId) |
