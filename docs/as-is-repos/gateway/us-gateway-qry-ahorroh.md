# us-gateway-qry-ahorroh — Documento Tecnico

> **Ultima actualizacion:** 2026-03-09
> **Fuente de verdad:** Codigo fuente del repositorio + `technical-guide-as-is.md` seccion 5.2.5

---

## 1. Identidad del Servicio

| Campo | Valor |
|-------|-------|
| **artifactId** | `us-gateway-qry-ahorroh` |
| **groupId** | `pe.indigital.tunki.gateway` |
| **version** | `1.0.0` |
| **Spring Boot** | 3.4.3 |
| **Java** | 21 |
| **Puerto** | 8080 (default) |
| **Base Path** | `/gateway/ahorroh/*` |
| **Virtual Threads** | No |
| **Circuit Breaker** | No |
| **Spring Security** | No |
| **Clase principal** | `UsGatewayQryAhorrohApplication` |
| **Package base** | `pe.indigital.tunki.gateway` |

**Perfiles disponibles:** `dev`, `qa`, `uat`, `prod` (seleccionado via `APP_ENVIRONMENT`).

---

## 2. Proposito y Contexto de Negocio

### Que hace

`us-gateway-qry-ahorroh` es un **gateway de solo lectura (query)** que actua como proxy entre la capa UX (`us-ux-ahorroh`) y la **API publica de Financiera OH (FOH)** para consultas relacionadas con la **cuenta de ahorro AhorroH**.

AhorroH es una cuenta de ahorro vinculada a la Tarjeta de Credito SIP (Tarjeta OH). Este gateway traduce las solicitudes internas del ecosistema Tunki hacia los endpoints REST de FOH que exponen informacion de la cuenta de ahorro.

### Que NO hace

- **No escribe datos** -- es estrictamente read-only (GET).
- **No utiliza foundation-toh-spring-boot-httpclient** -- usa directamente la libreria `sip` con `SipCardExecutor`.
- **No se conecta a Redis** -- no cachea tokens ni datos.
- **No tiene autenticacion propia** -- recibe el token FOH via header `X-Auth-FOH` desde la capa UX.
- **No tiene circuit breaker** -- una falla en FOH propaga directamente al llamador.

### Flujo de negocio

Soporta la funcionalidad de **AhorroH** dentro de la app Tarjeta OH, permitiendo al usuario consultar:

1. **Saldo** de la cuenta de ahorro
2. **Detalle** de la cuenta (titular, CCI, tasa de interes, estado, etc.)
3. **Movimientos** (historial de transacciones)

### Scope en migracion v3

**ELIMINADO.** En la arquitectura v3, el microservicio `pd-sip-toh-eecc` integrara directamente con `us-core-account` para obtener datos de ahorro, eliminando la necesidad de este gateway intermediario.

---

## 3. Arquitectura Interna

### Arbol de paquetes

```
pe.indigital.tunki.gateway
|-- UsGatewayQryAhorrohApplication.java          # @SpringBootApplication
|-- config/
|   |-- ApplicationConfig.java                    # @ComponentScan pe.indigital.tunki.*
|   |-- WebConfig.java                            # Registra RequestHeaderInterceptor
|   |-- foundation/
|   |   |-- EncryptProperties.java                # @ConfigurationProperties AES/RSA ahorroh
|   |   |-- EncryptUtilConfig.java                # Beans RSA PKCS1 + AES CBC PKCS5
|   |   |-- FoundationConfig.java                 # HttpExecutor, SipCardExecutor, Encrypter/Decrypter
|   |-- interceptor/
|       |-- RequestHeaderInterceptor.java          # MDC con headers SIP (tracing)
|-- controller/
|   |-- BalanceController.java                    # GET /gateway/ahorroh/balance
|   |-- DetailsController.java                    # GET /gateway/ahorroh/details
|   |-- TransactionsController.java               # GET /gateway/ahorroh/movements
|   |-- parse/
|   |   |-- AhorrohRawRequestParser.java          # AhorrohRawRequest -> AhorrohRequest
|   |   |-- BalanceResponseParser.java            # AhorrohBalance -> BalanceResponse
|   |   |-- TransactionsResponseParser.java       # AhorrohTransactions -> MovementsResponse
|   |-- request/
|   |   |-- AhorrohRawRequest.java                # Query params: currency, accountType, doc
|   |-- response/
|       |-- BalanceResponse.java                  # availableBalance, retainedGuarantee, accountNumber
|       |-- MovementsResponse.java                # List<AhorrohTransaction>
|-- domain/model/
|   |-- AhorrohBalance.java                       # Modelo dominio: saldo
|   |-- AhorrohDetail.java                        # Modelo dominio: detalle cuenta (9 campos)
|   |-- AhorrohTransaction.java                   # Modelo dominio: transaccion individual (11 campos)
|   |-- AhorrohTransactions.java                  # Wrapper: List<AhorrohTransaction>
|-- repository/
|   |-- AhorrohRepository.java                    # Interface: 3 metodos (balance, detail, transactions)
|   |-- impl/
|   |   |-- AhorrohRepositoryImpl.java            # @FohResponseValidate, SipCardExecutor
|   |-- domain/
|       |-- request/
|       |   |-- AhorrohRequest.java               # Implements HasDocumentNumber, HasSecureToken, CouldEncrypt
|       |-- response/
|           |-- BaseAhorrohResponse.java          # Generica: codigo, mensaje, data<T>
|           |-- BalanceEncryptedResponse.java      # CouldDecrypt: numCuentaAhorros, saldoDisponible
|           |-- BalanceEncryptedResponseWrapper.java
|           |-- DetailAccountEncryptedResponse.java   # CouldDecrypt: 9 campos desencriptables
|           |-- DetailAccountEncryptedResponseWrapper.java
|           |-- TransactionEncryptedResponse.java     # CouldDecrypt: 6 campos por transaccion
|           |-- TransactionsEncryptedResponse.java    # CouldDecrypt: lista de productos
|           |-- TransactionsEncryptedResponseWrapper.java
|-- service/
|   |-- AhorrohService.java                       # Interface: getBalances, getDetail, getTransactions
|   |-- impl/
|   |   |-- AhorrohServiceImpl.java               # Encrypt request -> call repo -> decrypt response
|   |-- parser/
|       |-- BalanceEncryptedResponseParser.java    # BalanceEncryptedResponse -> AhorrohBalance
|       |-- DetailAccountEncryptedResponseParser.java  # DetailAccount -> AhorrohDetail
|       |-- TransactionsEncryptedResponseParser.java   # TransactionsEncrypted -> AhorrohTransactions
|-- utils/
    |-- Constants.java                             # ADDITIONAL_HEADERS lista
    |-- FohHeadersUtil.java                        # @Service: construye headers FOH (auth, channel, api-key)
```

### Resumen de clases

| Tipo | Cantidad | Clases clave |
|------|----------|-------------|
| **Controllers** | 3 | `BalanceController`, `DetailsController`, `TransactionsController` |
| **Services** (@Service) | 2 | `AhorrohServiceImpl`, `FohHeadersUtil` |
| **Repository** (@Component) | 1 | `AhorrohRepositoryImpl` |
| **Config** (@Configuration) | 4 | `ApplicationConfig`, `WebConfig`, `FoundationConfig`, `EncryptUtilConfig` |
| **Parsers** (@UtilityClass) | 6 | 3 en controller/parse + 3 en service/parser |
| **Domain models** | 4 | `AhorrohBalance`, `AhorrohDetail`, `AhorrohTransaction`, `AhorrohTransactions` |
| **Request/Response DTOs** | 10 | `AhorrohRawRequest`, `AhorrohRequest`, respuestas encriptadas + wrappers |
| **Total clases Java** | **38** | |

---

## 4. Diagrama de Flujo

```mermaid
sequenceDiagram
    participant UX as us-ux-ahorroh
    participant GW as us-gateway-qry-ahorroh
    participant ENC as Encrypter/Decrypter
    participant FOH as FOH API (Financiera OH)

    UX->>GW: GET /gateway/ahorroh/{balance|details|movements}<br/>Headers: X-Auth-FOH, X-User-Id, query params

    Note over GW: RequestHeaderInterceptor<br/>extrae headers SIP -> MDC

    GW->>GW: Controller: parse AhorrohRawRequest -> AhorrohRequest
    GW->>ENC: encrypt(request)<br/>campos: documentType, documentNumber
    ENC-->>GW: request con campos encriptados + token

    GW->>FOH: POST /ahorrospublic/v2/cuenta/{saldos|detalle}<br/>POST /ahorrospublic/v3/cuenta/movimientos<br/>Headers: Authorization Bearer, codigo-canal, x-api-key

    FOH-->>GW: BaseAhorrohResponse con data encriptada

    Note over GW: @FohResponseValidate<br/>valida respuesta FOH

    GW->>ENC: decrypt(encryptedResponse)<br/>campos segun CouldDecrypt
    ENC-->>GW: response con campos en claro

    GW->>GW: Service parser: EncryptedResponse -> Domain model
    GW->>GW: Controller parser: Domain model -> Response DTO

    GW-->>UX: 200 OK + BalanceResponse / AhorrohDetail / MovementsResponse
```

### Nota sobre el flujo de encriptacion

Todos los requests hacia FOH pasan por un ciclo de **encrypt/decrypt**:

1. **Request:** Se encriptan `documentType` y `documentNumber` usando RSA + AES (via `CouldEncrypt`)
2. **Response:** Se desencriptan los campos definidos en `CouldDecrypt` de cada modelo de respuesta
3. Los tokens de encriptacion (`token`) viajan en ambas direcciones como parte del protocolo SIP

---

## 5. Endpoints REST

| # | Metodo | Path | Controller | Descripcion | Headers requeridos |
|---|--------|------|-----------|-------------|-------------------|
| 1 | `GET` | `/gateway/ahorroh/balance` | `BalanceController` | Consulta saldo cuenta de ahorro | `X-Auth-FOH` (obligatorio) |
| 2 | `GET` | `/gateway/ahorroh/details` | `DetailsController` | Consulta detalle cuenta de ahorro | `X-Auth-FOH` (obligatorio) |
| 3 | `GET` | `/gateway/ahorroh/movements` | `TransactionsController` | Consulta movimientos cuenta de ahorro | `X-Auth-FOH` (obligatorio) |

### Query Parameters (comunes a los 3 endpoints)

| Parametro | Tipo | Descripcion |
|-----------|------|-------------|
| `currency` | String | Moneda (ej: PEN, USD) |
| `accountType` | String | Tipo de cuenta |
| `documentType` | String | Tipo de documento (ej: 1 = DNI) |
| `documentNumber` | String | Numero de documento del titular |

### Respuestas

**Balance (`BalanceResponse`):**

| Campo | Tipo | Descripcion |
|-------|------|-------------|
| `availableBalance` | BigDecimal | Saldo disponible |
| `retainedGuaranteeBalance` | BigDecimal | Saldo retenido como garantia |
| `savingsAccountNumber` | String | Numero de cuenta de ahorros |

**Details (`AhorrohDetail`):**

| Campo | Tipo | Descripcion |
|-------|------|-------------|
| `interestRate` | String | Tasa de interes |
| `cciNumber` | String | Codigo de cuenta interbancario |
| `accountState` | String | Estado de la cuenta |
| `openingDate` | String | Fecha de apertura |
| `accountId` | String | Identificador de cuenta |
| `holderName` | String | Nombre del titular |
| `currency` | String | Moneda |
| `accountType` | String | Tipo de cuenta |
| `accountCreationDate` | String | Fecha de creacion |

**Movements (`MovementsResponse`):**

| Campo | Tipo | Descripcion |
|-------|------|-------------|
| `movements` | List | Lista de transacciones |
| `movements[].shortDate` | String | Fecha corta |
| `movements[].amount` | String | Monto |
| `movements[].color` | String | Color (indicador visual) |
| `movements[].imageUrl` | String | URL de imagen |
| `movements[].operationId` | String | ID de operacion |
| `movements[].gloss` | String | Glosa de la transaccion |
| `movements[].title` | String | Titulo |
| `movements[].reason` | String | Motivo |
| `movements[].dateDetail` | String | Fecha con detalle |
| `movements[].hour` | String | Hora |
| `movements[].namesBeneficiary` | String | Nombres del beneficiario |

### Mapeo interno a FOH API

| Endpoint gateway | Metodo FOH | Path FOH | Version |
|-----------------|------------|----------|---------|
| `/gateway/ahorroh/balance` | POST | `/ahorrospublic/v2/cuenta/saldos` | v2 |
| `/gateway/ahorroh/details` | POST | `/ahorrospublic/v2/cuenta/detalle` | v2 |
| `/gateway/ahorroh/movements` | POST | `/ahorrospublic/v3/cuenta/movimientos` | v3 |

> **Nota:** Aunque el gateway expone endpoints GET, internamente realiza llamadas POST a FOH ya que envía el body encriptado con los datos del documento.

---

## 6. Dependencias Maven

### Dependencias internas (Tunki/TOH)

| Dependencia | GroupId | Version | Proposito |
|-------------|---------|---------|-----------|
| `sip` | `pe.indigital.toh.foundation` | 3.3.0 | SipCardExecutor para llamadas HTTP a FOH |
| `encryption` | `pe.indigital.toh.foundation` | 3.3.0 | Encriptar/desencriptar request/response (RSA + AES) |
| `foh-response-validator` | `pe.indigital.toh.spring.utils` | 3.17.0 | `@FohResponseValidate` para validar respuestas FOH |
| `tunki-common` | `pe.indigital.tunki.common` | 1.5.0 | Utilidades comunes del ecosistema Tunki |

### Dependencias externas

| Dependencia | Version | Proposito |
|-------------|---------|-----------|
| `spring-boot-starter-web` | (parent 3.4.3) | Framework web MVC |
| `spring-boot-starter-validation` | (parent) | Jakarta Bean Validation |
| `spring-boot-starter-actuator` | (parent) | Health check y metricas |
| `retrofit` | 2.5.0 | HTTP client (usado indirectamente via sip lib) |
| `gson` | 2.12.1 | Serializacion JSON para Retrofit |
| `lombok` | 1.18.30 | Reduccion de boilerplate |

### Dependencias de test

| Dependencia | Version |
|-------------|---------|
| `spring-boot-starter-test` | (parent) |
| `mockito-core` | 5.2.0 |

### Plugins

| Plugin | Proposito |
|--------|-----------|
| `spring-boot-maven-plugin` | Empaquetado fat JAR |
| `maven-compiler-plugin` | Compilacion con Lombok annotation processor |
| `jacoco-maven-plugin` v0.8.11 | Cobertura de codigo (excluye: MainApplication, config, request, response, constants) |

### Repositorio Maven

Azure DevOps Artifacts: `BackendArtifactsInDigitalpePro@Local`

---

## 7. Integraciones

### FOH API (Financiera OH) -- unica integracion

| Campo | Valor |
|-------|-------|
| **Base URL (dev)** | `https://apis-saas-qas.financieraoh.local` |
| **Protocolo** | HTTPS + encriptacion SIP (RSA/AES) |
| **Autenticacion** | Bearer token via `X-Auth-FOH` + `x-api-key` |
| **Canal** | `codigo-canal: 14` |
| **Connect timeout** | **100s** |
| **Read timeout** | **100s** |
| **Write timeout** | **100s** |
| **Max requests** | 100 |
| **HTTP Client TTL** | 10s |
| **Log habilitado** | Si (`logEnabled=true`) |

### Headers enviados a FOH

Construidos por `FohHeadersUtil`:

| Header | Fuente |
|--------|--------|
| `Authorization` | `Bearer` + token de `X-Auth-FOH` |
| `codigo-canal` | Property `foh.channel-code` (= 14) |
| `x-api-key` | Property `foh.public-client-id` |
| `Content-Type` | `application/json` |
| `X-Transactional-Id` | Propagado del request entrante |
| `x-platform` / `X-Plataform` | Propagado + renombrado |
| `x-app-version` / `X-Version` | Propagado + renombrado |
| `X-App-Config` | Propagado del request entrante |

### Servicios NO utilizados

| Servicio | Razon |
|----------|-------|
| Redis | No hay cache de ningun tipo |
| us-core-customer | No resuelve customer ID |
| us-gateway-auth-foh | Token viene pre-obtenido en `X-Auth-FOH` |
| Base de datos | No tiene persistencia |

---

## 8. Configuracion

### application.properties

```properties
# Identidad
appName=us-gateway-qry-ahorroh
spring.application.name=us-gateway-qry-ahorroh

# Deployment
environment=${APP_ENVIRONMENT}
image.tag=${AZURE_DEVOPS_BUILD_VERSION:0}
server.port=${APP_PORT:8080}
spring.profiles.active=${APP_ENVIRONMENT}
version=release-${APP_RELEASE:0}

# Foundation lib
foundation.httpclient.ttl=${HTTP_CLIENT_TTL:10}

# Logging y Actuator
logging.level.ROOT=INFO
management.endpoints.web.exposure.include=health, info, metrics
```

### application-dev.properties

```properties
# Encriptacion AhorroH (RSA + AES)
app.encrypt.ahorroh.aes-password=${ENCRYPT_AES_PASSWORD:<default>}
app.encrypt.ahorroh.rsa-public-key=${ENCRYPT_RSA_PUBLIC_KEY:<base64>}
app.encrypt.ahorroh.rsa-private-key=${ENCRYPT_RSA_PRIVATE_KEY:<base64>}
app.encrypt.ahorroh.rsa-private-key-password=${ENCRYPT_RSA_PRIVATE_KEY_PASSWORD:<default>}

# FOH connection
services-api.gateway.foh.base-url=${FOH_URL:https://apis-saas-qas.financieraoh.local}
services-api.gateway.foh.connect-timeout=100
services-api.gateway.foh.read-timeout=100
services-api.gateway.foh.write-timeout=100
services-api.gateway.foh.max-request=100
services-api.gateway-auth.logEnabled=true

# FOH auth
foh.public-client-id=${CLIENT_TOH:<api-key>}
foh.channel-code=14
```

### Variables de entorno requeridas

| Variable | Default | Descripcion |
|----------|---------|-------------|
| `APP_ENVIRONMENT` | -- | Perfil activo (dev/qa/uat/prod) |
| `APP_PORT` | 8080 | Puerto del servidor |
| `HTTP_CLIENT_TTL` | 10 | TTL del HTTP client en segundos |
| `FOH_URL` | (por perfil) | Base URL de FOH API |
| `CLIENT_TOH` | (por perfil) | API key para FOH |
| `ENCRYPT_AES_PASSWORD` | (default dev) | Password AES para encriptacion |
| `ENCRYPT_RSA_PUBLIC_KEY` | (default dev) | Llave publica RSA (Base64) |
| `ENCRYPT_RSA_PRIVATE_KEY` | (default dev) | Llave privada RSA (Base64) |
| `ENCRYPT_RSA_PRIVATE_KEY_PASSWORD` | (default dev) | Password de la llave privada RSA |

---

## 9. Patrones y Librerias

### SIP Foundation Library (`sip` 3.3.0)

Este servicio usa la libreria `sip` de forma **directa** (no via `foundation-toh-spring-boot-httpclient`):

- **`SipCardExecutor`:** Ejecutor HTTP que encapsula la llamada a FOH. Se instancia en `FoundationConfig` con `SipCardExecutor(null, null, httpExecutor())` -- sin OAuth service ni customer service (pasa `null` en ambos).
- **`SipCardHttpRequest`:** Builder para construir requests con `baseUrl`, `path`, `body`, `method`, `headers` e `ignorePrivateToken=true`.
- **`Headers` enum:** Proporciona nombres de headers SIP estandar para tracing.

### Encryption Library (`encryption` 3.3.0)

Sistema de encriptacion bidireccional para comunicacion segura con FOH:

- **Algoritmos:** RSA/ECB/PKCS1Padding (asimetrico) + AES/CBC/PKCS5Padding (simetrico)
- **`Encrypter`:** Encripta campos marcados con `CouldEncrypt.encryptFields()` en el request
- **`Decrypter`:** Desencripta campos marcados con `CouldDecrypt.decryptFields()` en el response
- **Campos encriptados en request:** `documentType`, `documentNumber`
- **Campos desencriptados en response:** varian por tipo (3 para balance, 9 para detail, 6 por transaccion)

### FOH Response Validator (`foh-response-validator` 3.17.0)

- **`@FohResponseValidate`:** Anotacion a nivel de clase en `AhorrohRepositoryImpl`
- Valida automaticamente las respuestas de FOH (codigos de error, estructura)
- Patron tipo exception handler con respuesta `SIMPLE` (no UX)

### Request Header Interceptor

- Registrado globalmente via `WebConfig` para todos los paths (`/**`)
- Extrae headers SIP del request entrante y los coloca en **MDC** (Mapped Diagnostic Context)
- Permite trazabilidad en logs con `X-Transactional-Id`, `X-User-Id`, etc.
- Limpia MDC en `afterCompletion`

### @CrossOrigin

Todos los controllers tienen `@CrossOrigin(origins = "*", methods = {RequestMethod.GET})`, permitiendo CORS desde cualquier origen pero solo para metodo GET.

---

## 10. Mapeo a Migracion v3

### Estado: ELIMINADO

En la arquitectura v3, `us-gateway-qry-ahorroh` sera **completamente eliminado**. La justificacion es:

| Aspecto | AS-IS (actual) | TO-BE (v3) |
|---------|---------------|------------|
| **Servicio** | us-gateway-qry-ahorroh | No existe |
| **Quien consume** | us-ux-ahorroh | ux-eecc |
| **Datos de ahorro** | FOH API (ahorrospublic) | us-core-account (directo) |
| **Encriptacion** | RSA/AES via sip lib | No necesaria (servicio interno) |
| **Capa** | Gateway intermedia | Eliminada |

### Razon de eliminacion

1. **Intermediario innecesario:** Este gateway solo traduce requests y maneja encriptacion. En v3, `pd-sip-toh-eecc` integra directamente con `us-core-account`.
2. **Simplificacion de flujo:** Se elimina un salto de red completo (UX -> Gateway -> FOH se convierte en UX -> Core).
3. **Encriptacion SIP eliminada:** Los core services son internos y no requieren el protocolo de encriptacion FOH.
4. **Menos superficie de falla:** Se remueve un punto de timeout de 100s.

### Fase de migracion

Fase 1 (Foundation) o Fase 2 (Producto), dependiendo de la priorizacion de AhorroH dentro del scope de `pd-sip-toh-eecc`.

---

## 11. Deuda Tecnica

### Problemas criticos

| # | Hallazgo | Severidad | Detalle |
|---|----------|-----------|---------|
| 1 | **Timeouts de 100s** | CRITICA | Connect/Read/Write timeout de 100 segundos cada uno. Un FOH lento bloquea el thread por hasta 100s sin ningun mecanismo de proteccion |
| 2 | **Sin circuit breaker** | CRITICA | Ninguna proteccion contra fallos cascada. Si FOH no responde, todos los requests quedan bloqueados hasta timeout |
| 3 | **Sin virtual threads** | MEDIA | Spring Boot 3.4.3 soporta virtual threads pero no estan habilitados. Con timeouts de 100s, cada request ocupa un thread de plataforma |
| 4 | **Spring Boot 3.4.3** | BAJA | Version atrasada respecto al ecosistema (otros servicios en 3.5.7). No es critico pero genera inconsistencia |

### Problemas de codigo

| # | Hallazgo | Ubicacion | Detalle |
|---|----------|-----------|---------|
| 5 | **Log de datos sensibles** | `AhorrohServiceImpl` | Se loguean request y response completos incluyendo datos de documento antes y despues de encriptar/desencriptar |
| 6 | **Credenciales en defaults** | `application-dev.properties` | AES password y llaves RSA hardcodeadas como valores default en las properties |
| 7 | **Copy-paste en logs** | `DetailsController`, `TransactionsController` | Log dice "getBalances" en los 3 controllers (copiado del BalanceController sin actualizar) |
| 8 | **@Autowired + @AllArgsConstructor** | Controllers | Import de `@Autowired` innecesario: ya usan constructor injection via Lombok `@AllArgsConstructor` |
| 9 | **CORS permisivo** | Controllers | `@CrossOrigin(origins = "*")` en produccion permite cualquier origen |
| 10 | **Strings en domain models** | `AhorrohDetail`, `AhorrohTransaction` | Todos los campos son `String` incluyendo montos y fechas que deberian ser `BigDecimal` / `LocalDate` |

### Metricas de complejidad

| Metrica | Valor |
|---------|-------|
| Controllers | 3 |
| Endpoints | 3 |
| @Service classes | 2 |
| Total clases | 38 |
| Complejidad general | **Baja** |
| Lineas de logica de negocio | ~50 (encrypt -> call -> decrypt -> parse) |

---

## 12. Referencias

### Documentacion relacionada

| Documento | Seccion | Contenido |
|-----------|---------|-----------|
| `technical-guide-as-is.md` | 5.2.5 | Ficha tecnica del servicio |
| `technical-guide-as-is.md` | 7.3 | Patron de encriptacion SIP |
| `technical-guide-as-is.md` | 7.4 | Problema critico de timeouts (100s) |
| `technical-guide-as-is.md` | 8.1 | Deuda tecnica general (#2 timeouts, #3 circuit breaker) |
| `technical-guide-as-is.md` | 8.2 | Tabla de complejidad: 3 controllers, 2 services, 3 endpoints |
| `technical-guide-as-is.md` | 8.4 | Inventario de foundation libs (sip 3.3.0, encryption 3.3.0, foh-response-validator 3.17.0) |
| `migration-proposal-v3.md` | -- | Eliminacion de gateways intermedios en v3 |

### Servicios relacionados en el ecosistema

| Servicio | Relacion |
|----------|----------|
| `us-ux-ahorroh` | **Upstream** -- unico consumidor de este gateway |
| `us-ux-toh` | Tambien llama a este gateway (timeout 100s configurado) |
| FOH API (`financieraoh.local`) | **Downstream** -- proveedor de datos de ahorro |
| `us-gateway-auth-foh` | Indirecto -- provee el token que llega via `X-Auth-FOH` |

### Endpoints FOH consumidos

| Path FOH | Version | Proposito |
|----------|---------|-----------|
| `/ahorrospublic/v2/cuenta/saldos` | v2 | Saldos de cuenta |
| `/ahorrospublic/v2/cuenta/detalle` | v2 | Detalle de cuenta |
| `/ahorrospublic/v3/cuenta/movimientos` | v3 | Movimientos de cuenta |
