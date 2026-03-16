# us-gateway-qproducts-toh -- Documentacion Tecnica

> **Generado:** 2026-03-09 | **Fuente:** Analisis de codigo fuente + technical-guide-as-is.md
> **Estado v3:** ELIMINADO -- La funcionalidad se absorbe en `pd-sip-toh-home`

---

## 1. Identidad del Servicio

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-gateway-qproducts-toh` |
| **groupId** | `pe.indigital.tunki.ux` |
| **Version** | `1.0.0` |
| **Spring Boot** | 3.4.2 |
| **Java** | 21 |
| **Puerto** | 8080 (configurable via `APP_PORT`) |
| **Base Path** | `/gateway/qproducts/v1` |
| **Virtual Threads** | No |
| **Circuit Breaker** | No |
| **Complejidad** | Baja (1 controller, 3 @Service, 2 endpoints) |
| **Spring Security** | No (seguridad delegada a Apigee) |

---

## 2. Proposito y Contexto de Negocio

`us-gateway-qproducts-toh` es un **gateway de consulta de productos** de tarjeta de credito SIP. Sirve como proxy entre la capa UX (`us-ux-toh`) y la API de FOH (Financiera OH), encapsulando:

1. **Encriptacion/desencriptacion** de datos sensibles (documento del cliente) usando RSA + AES.
2. **Cache Redis** del catalogo de productos por cliente (TTL: 60 minutos).
3. **Transformacion** de la respuesta FOH al formato esperado por la capa UX.

- **Feature SIP:** #01 -- Consulta de productos de tarjeta.
- **Flujo:** Alimenta la vista principal de producto con el catalogo de tarjetas del cliente.
- **Consumidor unico:** `us-ux-toh` (legado).
- **API FOH destino:** `POST /productospublic/v3/cuenta/productos`.

**Estado v3: ELIMINADO.** En la arquitectura v3, `pd-sip-toh-home` integra directamente con los core services (`us-core-customer`, `us-core-account`) usando cache multi-nivel (Caffeine L1 + Redis L2), eliminando la necesidad de este gateway intermediario.

---

## 3. Arquitectura Interna

### Arbol de Paquetes

```
pe.indigital.tunki.gateway/
|-- MainApplication.java                          # @SpringBootApplication
|-- config/
|   |-- ApplicationConfig.java                    # @ComponentScan("pe.indigital.tunki.*")
|   |-- EncryptConfig.java                        # Beans RSA (PKCS1) + AES (CBC/PKCS5) + EncryptUtil
|   |-- RedisConfig.java                          # @EnableCaching, CacheManager con TTL configurable
|   |-- WebConfig.java                            # WebMvcConfigurer - Registro de interceptor
|   |-- foh/ProductFohCredentials.java            # @ConfigurationProperties("app.client.foh")
|   |-- foundation/FoundationConfig.java          # HttpExecutor + SipCardExecutor con SSL
|   |-- interceptor/
|       |-- RequestHeaderInterceptor.java         # HandlerInterceptor + OkHttp Interceptor (MDC)
|       |-- RequestHeadersEnum.java               # Enum: 10 headers trazabilidad
|-- controller/
|   |-- ProductController.java                    # @RestController - 2 endpoints (POST, DELETE)
|   |-- parser/ProductFohParser.java              # @Component - Desencripta y transforma respuesta FOH
|-- domain/
|   |-- request/
|   |   |-- ProductDataFohRequest.java            # DTO entrada: documentNumber + documentType
|   |   |-- ProductFohRequest.java                # DTO encriptado: token + tipoDocumento + numeroDocumento
|   |-- response/
|       |-- ProductDetailResponse.java            # productId, productDescription, productStatus, paymentAccountId
|       |-- ProductFohResponse.java               # Wrapper FOH: codigo, mensaje, resultado
|       |-- ProductListFohResponse.java           # Lista de productos + token desencriptacion
|-- repository/
|   |-- ProductFohRepository.java                 # Interface
|   |-- impl/ProductFohRepositoryImpl.java        # @Repository - Invoca FOH via SipCardExecutor
|-- service/
|   |-- ProductFohService.java                    # Interface: getProducts(), evictProductsCache()
|   |-- EncryptProductFohService.java             # Interface: encryptProductRequest()
|   |-- impl/
|       |-- ProductFohServiceImpl.java            # @Service - Orquesta cache + encriptacion + FOH
|       |-- EncryptProductFohServiceImpl.java     # @Service - Encripta request con RSA+AES
|-- utils/
    |-- BuildRequest.java                         # @Service - Construye SipCardHttpRequest con headers
    |-- Constants.java                            # CACHE_PRODUCTS, ADDITIONAL_HEADERS
    |-- EncryptUtil.java                          # RSA encrypt/decrypt + AES encrypt/decrypt
    |-- HeaderConstants.java                      # AUTH_FOH, CHANNEL_CODE, KEY_TOKEN, API_KEY
    |-- RequestContextUtil.java                   # HttpServletRequest del contexto actual
    |-- exception/
        |-- ApiException.java                     # RuntimeException con GeneralError
        |-- ApiExceptionHandler.java              # @ControllerAdvice
        |-- ApiResponseError.java                 # DTO error: code + message
        |-- ExceptionHandlerUtils.java            # Parseo de errores FOH (codigo/mensaje)
        |-- GeneralError.java                     # Enum: 400, 401, 403, 404, 422, 500
```

**Total:** 32 archivos Java. Clases clave:

| Capa | Clase | Responsabilidad |
|------|-------|----------------|
| Controller | `ProductController` | Recibe requests, delega a servicio |
| Parser | `ProductFohParser` | Desencripta y transforma respuesta FOH |
| Service | `ProductFohServiceImpl` | Orquesta: cache miss -> encriptar -> llamar FOH -> parsear |
| Service | `EncryptProductFohServiceImpl` | Encripta documentNumber/documentType con AES, token con RSA |
| Repository | `ProductFohRepositoryImpl` | Construye request SIP y ejecuta via SipCardExecutor |
| Utils | `BuildRequest` | Construye SipCardHttpRequest con headers FOH |
| Utils | `EncryptUtil` | Operaciones criptograficas RSA + AES bidireccionales |

---

## 4. Diagrama de Flujo

```mermaid
sequenceDiagram
    participant UX as us-ux-toh
    participant GW as us-gateway-qproducts-toh
    participant Redis as Redis Cache
    participant FOH as FOH API (Financiera OH)

    UX->>GW: POST /gateway/qproducts/v1<br/>{documentNumber, documentType}<br/>Header: X-Auth-FOH

    GW->>Redis: @Cacheable lookup<br/>key: "documentType:documentNumber"

    alt Cache HIT
        Redis-->>GW: List ProductDetailResponse
        GW-->>UX: 200 OK (desde cache)
    else Cache MISS
        Redis-->>GW: null
        Note over GW: EncryptProductFohServiceImpl
        GW->>GW: 1. Generar token AES aleatorio
        GW->>GW: 2. Encriptar token con RSA (clave publica FOH)
        GW->>GW: 3. Encriptar documentNumber y documentType con AES
        GW->>FOH: POST /productospublic/v3/cuenta/productos<br/>{token, tipoDocumento, numeroDocumento}
        FOH-->>GW: ProductFohResponse {codigo, mensaje, resultado}
        Note over GW: ProductFohParser
        GW->>GW: 4. Desencriptar token RSA (clave privada)
        GW->>GW: 5. Desencriptar campos AES con token
        GW->>Redis: Almacenar en cache (TTL: 60 min)
        GW-->>UX: 200 OK - Lista de productos
    end
```

**Flujo de invalidacion (DELETE /cache):** Ejecuta `@CacheEvict` y luego re-invoca `getProducts()` para repoblar cache con datos frescos de FOH.

---

## 5. Endpoints REST

| # | Metodo | Path | Descripcion | Cache |
|---|--------|------|-------------|-------|
| 1 | `POST` | `/gateway/qproducts/v1` | Consultar productos de tarjeta | `@Cacheable` (TTL: 60 min) |
| 2 | `DELETE` | `/gateway/qproducts/v1/cache` | Invalidar cache y re-consultar | `@CacheEvict` + re-query |

**Headers requeridos:**

| Header | Obligatorio | Descripcion |
|--------|-------------|-------------|
| `X-Auth-FOH` | Si | Token OAuth2 de FOH (de `us-gateway-auth-foh`) |
| `X-Transactional-Id` | Si | ID de transaccion para trazabilidad |
| `X-User-Id` | Si | ID del usuario |
| `X-Platform` | No | Plataforma del dispositivo |
| `X-App-Version` | No | Version de la aplicacion |

**Request Body:** `{ "documentNumber": "12345678", "documentType": "1" }`

**Response (200):** `[{ "descProducto": "...", "estProducto": 1, "idProducto": 101, "uidCuentaPay": "..." }]`

**Cache key format:** `products::{documentType}:{documentNumber}`

---

## 6. Dependencias Maven

### Produccion

| Artefacto | Version | Proposito |
|-----------|---------|-----------|
| `spring-boot-starter-web` | 3.4.2 (parent) | Servidor web embebido (Tomcat) |
| `spring-boot-starter-actuator` | 3.4.2 (parent) | Health checks, metricas |
| `spring-boot-starter-validation` | 3.4.2 (parent) | Jakarta Bean Validation |
| `spring-boot-starter-data-redis` | 3.4.2 (parent) | Spring Data Redis + Lettuce |
| **`sip`** | **3.3.0** | SipCardExecutor, SipCardHttpRequest, headers SIP |
| **`tunki-encrypt-util`** | **2.1.1** | RSA + AES encriptacion bidireccional |
| `tunki-common` | 1.5.0 | Utilidades comunes Tunki |
| `exception-handler` | 3.18.0 | Manejo global de excepciones |
| `lombok` | 1.18.30 | Reduccion de boilerplate |
| `logstash-logback-encoder` | 7.4 | Logging JSON estructurado |

### Test y Plugins

- `spring-boot-starter-test` 3.2.5, `mockito-inline` 2.28.2
- Plugins: `spring-boot-maven-plugin`, `maven-resources-plugin` 3.1.0, `jacoco-maven-plugin` 0.8.11

**Nota:** No usa `foundation-toh-spring-boot-httpclient` (a diferencia de otros gateways). No usa `foh-response-validator` -- el parseo de errores FOH se implementa manualmente con Gson en `ExceptionHandlerUtils`.

---

## 7. Integraciones

### FOH API (Downstream)

| Campo | Valor |
|-------|-------|
| **Base URL** | `https://apis-saas-qas.financieraoh.local` (dev) |
| **Endpoint** | `POST /productospublic/v3/cuenta/productos` |
| **HTTP Client** | `SipCardExecutor` via `sip` library con SSL |
| **HTTP Client TTL** | 5 segundos |
| **Channel Code** | `14` |
| **Autenticacion** | Bearer token FOH + `x-api-key` (client-id) |

**Headers propagados a FOH:** `Authorization` (Bearer), `codigo-canal` (14), `x-api-key`, `key-token` (RSA-encrypted), `X-Transactional-Id`, `x-platform`/`X-Plataform`, `x-app-version`/`X-Version`, `X-App-Config`, `Content-Type: application/json`.

### Consumidor Upstream

| Consumidor | Descripcion |
|------------|-------------|
| `us-ux-toh` | Unico caller conocido -- gateway legado de consulta de productos |

### Encriptacion Bidireccional con FOH

**Request (encrypt):** Se genera token AES aleatorio -> se encripta con RSA/ECB/PKCS1 (clave publica FOH) -> `documentNumber` y `documentType` se encriptan con AES/CBC/PKCS5.

**Response (decrypt):** Token de respuesta se desencripta con RSA (clave privada) -> `productDescription` y `paymentAccountId` se desencriptan con AES. Los campos `productId` y `productStatus` son numericos y no van encriptados.

---

## 8. Configuracion

### application.properties (Base)

| Propiedad | Default | Descripcion |
|-----------|---------|-------------|
| `server.port` | 8080 | Puerto del servidor |
| `foundation.httpclient.ttl` | 5 | TTL HTTP client en segundos |
| `spring.data.redis.host` | localhost | Host de Redis |
| `spring.data.redis.port` | 6379 | Puerto de Redis |
| `cache.products.ttl-min` | 60 | TTL cache de productos en minutos |
| `logging.level.ROOT` | INFO | Nivel de logging |
| `management.endpoints.web.exposure.include` | health, info, metrics | Endpoints Actuator |

### application-dev.properties (Encriptacion + FOH)

| Propiedad | Variable de Entorno | Descripcion |
|-----------|-------------------|-------------|
| `app.rsa.key.public.output` | `RSA_KEY_PUBLIC_OUTPUT` | Clave publica RSA (certificado Base64) |
| `app.rsa.key.public.output-not.client` | `NOT_CLIENT_RSA_KEY_PUBLIC_OUTPUT` | Clave publica RSA not-client |
| `app.rsa.key.private.input` | `NOT_CLIENT_RSA_KEY_PRIVATE_INPUT` | Clave privada RSA |
| `app.aes.key.password` | `AES_KEY_PASSWORD` | Password AES 128-bit |
| `app.aes.key.private.password` | `RSA_KEY_PRIVATE_INPUT_PASSWORD` | Password clave privada RSA |
| `app.client.foh.client-id` | `FOH_CLIENT_ID` | Client ID FOH |
| `app.client.foh.client-secret` | `FOH_CLIENT_SECRET` | Client Secret FOH |
| `services-api.gateway.foh.base-url` | `FOH_URL` | Base URL API FOH |
| `services-api.gateway.foh.channel-code` | (hardcoded) | `14` |

### Redis Cache (RedisConfig.java)

| Aspecto | Detalle |
|---------|---------|
| **Cache name** | `products` |
| **TTL** | 60 minutos (configurable) |
| **Key serializer** | `StringRedisSerializer` |
| **Value serializer** | `GenericJackson2JsonRedisSerializer` con `LaissezFaireSubTypeValidator` |
| **Null values** | Deshabilitado |
| **Cache key** | `products::{documentType}:{documentNumber}` |

---

## 9. Patrones y Librerias

### 9.1 Encriptacion Hibrida RSA + AES

| Componente | Algoritmo | Uso |
|------------|-----------|-----|
| `AsymmetricEncryptionUtility` | RSA/ECB/PKCS1Padding | Encriptar/desencriptar tokens de sesion |
| `SymmetricEncryptionUtility` | AES/CBC/PKCS5Padding | Encriptar/desencriptar datos de negocio |
| `SymmetricTokenGenerator` | AES Key Generator | Token AES aleatorio por request |
| `AsymmetricKeyUtility` | X.509 / PKCS8 | Parsear claves desde Base64 |

### 9.2 Spring Data Redis

`@Cacheable` en `getProducts()` con key `documentType:documentNumber`. `@CacheEvict` en `evictProductsCache()`. Serializacion JSON, TTL 60 min, null values no cacheados.

### 9.3 SipCardExecutor (Foundation SIP)

`Factory.createHttpClientWithSsl(httpClientTTL, true)` crea OkHttpClient con SSL. `SipCardExecutor` se instancia con `null` para auth/customer resolvers (no usa auto-auth de foundation). `BuildRequest` construye `SipCardHttpRequest` con headers SIP + token encriptado.

### 9.4 Interceptor Dual

`RequestHeaderInterceptor` implementa `HandlerInterceptor` (Spring MVC) y `Interceptor` (OkHttp). Captura headers entrantes en MDC para logging estructurado y los propaga a requests salientes, permitiendo trazabilidad end-to-end del `X-Transactional-Id`.

### 9.5 Exception Handling

`ApiExceptionHandler` (@ControllerAdvice) captura `ApiException` y retorna `ApiResponseError`. `ExceptionHandlerUtils` parsea errores FOH (`codigo`/`mensaje`) con Gson. `GeneralError` enum define 6 errores estandar (400-500).

---

## 10. Mapeo a Migracion v3

### Estado: ELIMINADO

`us-gateway-qproducts-toh` **no tiene servicio sucesor directo**. Su funcionalidad se absorbe en `pd-sip-toh-home`.

| Aspecto AS-IS | Problema | Solucion v3 |
|---------------|----------|-------------|
| Gateway intermediario a FOH | Latencia + punto de fallo adicional | `pd-sip-toh-home` integra directo con core services |
| Cache Redis single-level | Round-trip a Redis por cada pod | Cache multi-nivel: Caffeine L1 + Redis L2 |
| Encriptacion RSA+AES con FOH | Complejidad innecesaria internamente | mTLS entre servicios internos |
| Dependencia de `us-gateway-auth-foh` | Token OAuth2 previo requerido | Autenticacion directa con core services |
| Infraestructura completa para 2 endpoints | Overhead de microservicio | 2-3 metodos dentro de `pd-sip-toh-home` |

### Mapeo de Endpoints

| Endpoint AS-IS | Destino v3 |
|----------------|------------|
| `POST /gateway/qproducts/v1` | `GET /pd-sip-toh-home/v1/products` |
| `DELETE /gateway/qproducts/v1/cache` | `DELETE /pd-sip-toh-home/v1/products/cache` |

**Se preserva:** Logica de cache (mejorada con multi-nivel), consulta de catalogo (Feature SIP #01), invalidacion de cache.

**Se elimina:** Encriptacion RSA+AES, SipCardExecutor, `BuildRequest`, headers FOH, libreria `sip` v3.3.0.

---

## 11. Deuda Tecnica

### DT-01: Credenciales en Configuracion con Defaults en Claro (CRITICA)

Claves de encriptacion con valores por defecto en texto plano en `application-dev.properties`: `app.aes.key.password` (default: `drowssapdrowssap`), `app.aes.key.private.password` (default: `1xw2gY6c5RRde457u`), certificado RSA publico hardcoded completo. **Recomendacion:** Migrar a Azure Key Vault / Kubernetes Secrets.

### DT-02: Sin Circuit Breaker (ALTA)

No hay circuit breaker para la llamada a FOH. Si FOH esta lento o caido, el servicio agotara recursos. Solo 1/18 servicios del ecosistema tiene circuit breaker. **Impacto:** Cascading failures hacia la capa UX.

### DT-03: Log de Credenciales en ProductFohRepositoryImpl (ALTA)

Linea 28 expone el token de autorizacion y credenciales FOH (`clientId`, `clientSecret`) en logs de produccion:
```java
log.info("... Authorization: {} Credentials: {}", authorization, productFohCredentials);
```

### DT-04: Virtual Threads No Habilitados (MEDIA)

Llamadas HTTP bloqueantes a FOH sin virtual threads. Inconsistente con los 7 servicios que si los tienen habilitados.

### DT-05: LaissezFaireSubTypeValidator en Redis (MEDIA)

`RedisConfig` usa `LaissezFaireSubTypeValidator` que no restringe tipos durante deserializacion. Riesgo de ataques de deserializacion. **Recomendacion:** Usar `PolymorphicTypeValidator` con whitelist.

### DT-06: Spring Boot 3.4.2 Desactualizado (BAJA)

Mayoria del ecosistema usa SB 3.4.3 o 3.5.x. Falta de actualizacion uniforme.

### DT-07: Dependencia de Test Desactualizada (BAJA)

`spring-boot-starter-test` en 3.2.5 vs parent 3.4.2. Posibles incompatibilidades.

### DT-08: Gson Duplicado con Jackson (BAJA)

`ExceptionHandlerUtils` usa Gson para parsear errores FOH mientras el resto usa Jackson. Dependencia transitiva innecesaria.

---

## 12. Referencias

### Documentacion

| Documento | Ubicacion |
|-----------|-----------|
| Guia Tecnica AS-IS (Sec. 5.2.4) | `docs/architecture/technical-guide-as-is.md` |
| Propuesta Migracion v3 | `docs/architecture/migration-proposal-v3.md` |
| Patrones Comunes (Sec. 7) | `docs/architecture/technical-guide-as-is.md` |
| Hallazgos Criticos (Sec. 8) | `docs/architecture/technical-guide-as-is.md` |

### Repositorios Relacionados

| Repositorio | Relacion |
|-------------|----------|
| `us-ux-toh` | Consumidor upstream (unico caller) |
| `us-gateway-auth-foh` | Provee token OAuth2 pasado como `X-Auth-FOH` |
| `us-gateway-qry-ahorroh` | Patron similar: gateway directo a FOH con encriptacion SIP |

### Librerias Internas

| Libreria | Version | Repositorio |
|----------|---------|-------------|
| `sip` | 3.3.0 | Azure DevOps (`BackendArtifactsInDigitalpePro`) |
| `tunki-encrypt-util` | 2.1.1 | Azure DevOps |
| `tunki-common` | 1.5.0 | Azure DevOps |
| `exception-handler` | 3.18.0 | Azure DevOps |
