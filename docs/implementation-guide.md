# Guia de Implementacion — Tunki TOH v3.4
## Patrones de Codigo, Scaffolding y Shared Libraries

**Fecha:** 2026-03-12 | **Version:** 1.1
**Referencia:** [`migration-proposal-v3.md`](migration-proposal-v3.md) (v3.4)
**Stack:** Java 25 LTS, Spring Boot 4.0, MongoDB 7.x, Redis Cluster 7.x, Resilience4j 2.x

---

## Indice

1. [Maven Archetype & Project Scaffolding](#1-maven-archetype--project-scaffolding)
2. [Package Structure](#2-package-structure)
3. [@EndpointTimeout — Per-Endpoint Timeouts](#3-endpointtimeout--per-endpoint-timeouts)
4. [Idempotency Key](#4-idempotency-key)
5. [Distributed Lock](#5-distributed-lock)
6. [Circuit Breaker (Resilience4j)](#6-circuit-breaker-resilience4j)
7. [Multi-Level Cache](#7-multi-level-cache)
8. [Outbox Pattern (MongoDB Change Streams)](#8-outbox-pattern-mongodb-change-streams)
9. [Core Service Client](#9-core-service-client)
10. [Error Handling](#10-error-handling)
11. [Health & Actuator](#11-health--actuator)
12. [Shared Libraries](#12-shared-libraries)
13. [Testing Strategy](#13-testing-strategy)

---

## 1. MAVEN ARCHETYPE & PROJECT SCAFFOLDING

### 1.1 Archetype Command

```bash
mvn archetype:generate \
  -DarchetypeGroupId=pe.oh.sip \
  -DarchetypeArtifactId=sip-toh-archetype \
  -DarchetypeVersion=1.0.0 \
  -DgroupId=pe.oh.sip \
  -DartifactId=bs-sip-toh-payments \
  -Dtype=bs \
  -Dmicro=payments \
  -DjavaVersion=25
```

### 1.2 Archetype Genera

```
{artifactId}/
├── pom.xml
├── Dockerfile
├── helm/
│   ├── Chart.yaml
│   └── values.yaml
├── src/
│   ├── main/
│   │   ├── java/pe/oh/sip/{tipo}/{micro}/
│   │   │   ├── SipToh{Micro}Application.java
│   │   │   ├── api/                    # Controllers
│   │   │   ├── domain/                 # Services + Models
│   │   │   ├── infrastructure/         # Adapters (MongoDB, Redis, Core Clients)
│   │   │   └── config/                 # Spring Configuration
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-local.yml
│   │       └── application-prod.yml
│   └── test/
│       └── java/pe/oh/sip/{tipo}/{micro}/
│           ├── api/                    # Controller tests
│           ├── domain/                 # Service tests
│           └── infrastructure/         # Integration tests
└── .azure-pipelines.yml
```

### 1.3 pom.xml Base (Parent)

```xml
<parent>
    <groupId>pe.oh.sip</groupId>
    <artifactId>sip-toh-parent</artifactId>
    <version>1.0.0</version>
</parent>

<properties>
    <java.version>25</java.version>
    <spring-boot.version>4.0.0</spring-boot.version>
    <resilience4j.version>2.3.0</resilience4j.version>
    <sip-common.version>2.0.0</sip-common.version>
</properties>

<dependencies>
    <!-- Spring Boot 4.0 + MVC + Virtual Threads -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- MongoDB -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-mongodb</artifactId>
    </dependency>

    <!-- Redis -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-redis</artifactId>
    </dependency>

    <!-- Resilience4j -->
    <dependency>
        <groupId>io.github.resilience4j</groupId>
        <artifactId>resilience4j-spring-boot3</artifactId>
    </dependency>

    <!-- SIP Shared Libs -->
    <dependency>
        <groupId>pe.oh.sip</groupId>
        <artifactId>sip-core-client</artifactId>
        <version>${sip-common.version}</version>
    </dependency>
    <dependency>
        <groupId>pe.oh.sip</groupId>
        <artifactId>sip-exception-handler</artifactId>
        <version>${sip-common.version}</version>
    </dependency>

    <!-- Actuator + Micrometer -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
    <dependency>
        <groupId>io.micrometer</groupId>
        <artifactId>micrometer-registry-prometheus</artifactId>
    </dependency>
</dependencies>
```

### 1.4 application.yml Base

```yaml
spring:
  application:
    name: ${TIPO}-sip-toh-${MICRO}
  threads:
    virtual:
      enabled: true        # Virtual Threads para todos los MS (excepto dispatcher)

  data:
    mongodb:
      uri: mongodb://${MONGO_HOST}:27017/sip_${MICRO}?replicaSet=rs0
      auto-index-creation: false   # Indices se crean via scripts

    redis:
      cluster:
        nodes: ${REDIS_NODES}    # redis-0:6379,redis-1:6379,...
      timeout: 2000ms
      lettuce:
        pool:
          max-active: 20
          max-idle: 10

management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,metrics
  endpoint:
    health:
      show-details: always
      probes:
        enabled: true

server:
  port: 8080
  shutdown: graceful
  servlet:
    context-path: /${TIPO}-sip-toh-${MICRO}

logging:
  pattern:
    console: "%d{ISO8601} [%thread] %-5level %logger{36} - %X{traceId:-} %X{spanId:-} - %msg%n"
```

---

## 2. PACKAGE STRUCTURE

### 2.1 Estructura Hexagonal (Ports & Adapters)

```
pe.oh.sip.bs.payments/
│
├── SipTohPaymentsApplication.java
│
├── api/                              # INPUT ADAPTERS (REST Controllers)
│   ├── DebitCardPaymentController.java
│   ├── AhorramasPaymentController.java
│   ├── ExternalDebitController.java
│   ├── AccountsController.java
│   ├── ValidationController.java
│   ├── ConfirmationController.java
│   └── dto/
│       ├── request/
│       │   ├── PaymentRequest.java
│       │   └── ValidationRequest.java
│       └── response/
│           ├── PaymentResponse.java
│           └── AccountsResponse.java
│
├── domain/                           # DOMAIN CORE (business logic)
│   ├── model/
│   │   ├── PaymentTransaction.java   # MongoDB document
│   │   ├── IdempotencyKey.java       # MongoDB document (TTL)
│   │   └── OutboxEvent.java          # MongoDB document
│   ├── service/
│   │   ├── PaymentService.java       # Orchestrator principal
│   │   ├── ValidationService.java
│   │   └── AccountService.java
│   └── port/
│       ├── out/                      # OUTPUT PORTS (interfaces)
│       │   ├── CoreAccountPort.java
│       │   ├── CoreOperationPort.java
│       │   ├── CoreUserPort.java
│       │   ├── NotificationPort.java
│       │   ├── PaymentRepository.java
│       │   └── OutboxRepository.java
│       └── in/                       # INPUT PORTS (interfaces)
│           └── PaymentUseCase.java
│
├── infrastructure/                   # OUTPUT ADAPTERS
│   ├── adapter/
│   │   ├── CoreAccountAdapter.java   # Implements CoreAccountPort
│   │   ├── CoreOperationAdapter.java
│   │   ├── CoreUserAdapter.java
│   │   └── NotificationAdapter.java
│   ├── persistence/
│   │   ├── MongoPaymentRepository.java
│   │   └── MongoOutboxRepository.java
│   ├── lock/
│   │   └── RedisDistributedLock.java
│   └── cache/
│       └── RedisCacheAdapter.java
│
└── config/
    ├── MongoConfig.java
    ├── RedisConfig.java
    ├── Resilience4jConfig.java
    ├── WebConfig.java
    └── SecurityConfig.java
```

### 2.2 Reglas de Dependencia

```
api/ → domain/ → (ports only)
infrastructure/ → domain/ (implements ports)
domain/ NUNCA importa de api/ ni infrastructure/
```

---

## 3. @EndpointTimeout — PER-ENDPOINT TIMEOUTS

### 3.1 Annotation

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface EndpointTimeout {
    int value();            // timeout en milisegundos
    Tier tier() default Tier.TIER_2;

    enum Tier {
        TIER_1(3000),    // Cache-backed reads
        TIER_2(5000),    // Direct reads
        TIER_3(10000),   // Transactional writes
        TIER_4(15000);   // Multi-step operations

        public final int defaultMs;
        Tier(int ms) { this.defaultMs = ms; }
    }
}
```

### 3.2 Aspecto AOP

```java
@Aspect
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class EndpointTimeoutAspect {

    @Around("@annotation(timeout)")
    public Object enforceTimeout(ProceedingJoinPoint pjp, EndpointTimeout timeout) throws Throwable {
        int timeoutMs = timeout.value() > 0 ? timeout.value() : timeout.tier().defaultMs;

        try {
            return CompletableFuture.supplyAsync(() -> {
                try {
                    return pjp.proceed();
                } catch (Throwable e) {
                    throw new CompletionException(e);
                }
            }).get(timeoutMs, TimeUnit.MILLISECONDS);
        } catch (TimeoutException e) {
            throw new EndpointTimeoutException(
                "Timeout after %dms on %s".formatted(timeoutMs, pjp.getSignature().getName())
            );
        }
    }
}
```

### 3.3 Uso en Controller

```java
@RestController
@RequestMapping("/v1")
public class DebitCardPaymentController {

    @PostMapping("/debit-card")
    @EndpointTimeout(tier = EndpointTimeout.Tier.TIER_3)    // 10s
    public ResponseEntity<PaymentResponse> executePayment(
            @RequestHeader("X-Idempotency-Key") String idempotencyKey,
            @Valid @RequestBody PaymentRequest request) {
        return ResponseEntity.ok(paymentService.executeDebitCard(request, idempotencyKey));
    }
}
```

### 3.4 Asignacion por Endpoint

| Tier | Timeout | Tipo de endpoint | Ejemplos |
|------|---------|-----------------|----------|
| **1** | 3s | Cache-backed GETs | GET /catalog, GET /banks, GET /permissions/check |
| **2** | 5s | Direct reads (no cache) | GET /transactions, GET /campaigns, GET /customers |
| **3** | 10s | Transactional writes | POST /debit-card, POST /changes (PIN), POST /requests |
| **4** | 15s | Multi-step operations | GET /statements/{id}/pdf, POST /cash-advance/requests |

---

## 4. IDEMPOTENCY KEY

### 4.1 MongoDB Document

```java
@Document(collection = "idempotency_keys")
public record IdempotencyKey(
    @Id String key,                    // X-Idempotency-Key header value
    String endpoint,                   // e.g., "POST /debit-card"
    String userId,
    Object cachedResponse,             // Serialized response body
    @Indexed(expireAfter = "24h")
    Instant createdAt
) {}
```

### 4.2 Filter (Servlet Filter)

```java
@Component
@Order(1)
public class IdempotencyFilter implements Filter {

    private final MongoTemplate mongoTemplate;

    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
            throws IOException, ServletException {

        HttpServletRequest request = (HttpServletRequest) req;
        String key = request.getHeader("X-Idempotency-Key");

        // Solo aplicar a POST/PUT/PATCH
        if (key == null || "GET".equals(request.getMethod())) {
            chain.doFilter(req, res);
            return;
        }

        // Check si ya existe
        IdempotencyKey existing = mongoTemplate.findById(key, IdempotencyKey.class);
        if (existing != null) {
            // Return cached response sin ejecutar
            HttpServletResponse response = (HttpServletResponse) res;
            response.setStatus(200);
            response.setContentType("application/json");
            response.getWriter().write(objectMapper.writeValueAsString(existing.cachedResponse()));
            return;
        }

        // Ejecutar y almacenar
        ContentCachingResponseWrapper wrappedResponse =
            new ContentCachingResponseWrapper((HttpServletResponse) res);
        chain.doFilter(req, wrappedResponse);

        if (wrappedResponse.getStatus() >= 200 && wrappedResponse.getStatus() < 300) {
            mongoTemplate.insert(new IdempotencyKey(
                key,
                request.getMethod() + " " + request.getRequestURI(),
                request.getHeader("X-User-Id"),
                objectMapper.readTree(wrappedResponse.getContentAsByteArray()),
                Instant.now()
            ));
        }

        wrappedResponse.copyBodyToResponse();
    }
}
```

### 4.3 Aplicabilidad

| MS | Necesita Idempotency | Razon |
|----|---------------------|-------|
| bs-sip-toh-payments | **Si** (obligatorio) | Pagos financieros — double-charge critico |
| bs-sip-toh-product-requests | **Si** (obligatorio) | OTP centralizado — ejecucion de sub-productos |
| bs-sip-toh-card-change-pin | **Si** | Cambio de PIN — brute-force protection |
| pd-sip-toh-cash-credit | **Si** | Desembolso de credito |
| pd-sip-toh-cash-advance | **Si** | Avance de efectivo |
| pd-sip-toh-defer | **Si** | Reprogramacion de deuda |
| pd-sip-toh-credit-line | **Si** | Incremento de linea |
| pd-sip-toh-installments | **Si** | Creacion de plan de cuotas |
| bs-sip-toh-activation | Opcional | Activacion es idempotente por naturaleza |
| pd-sip-toh-home, eecc, campaigns | No | Solo lectura |

---

## 5. DISTRIBUTED LOCK

### 5.1 Service

```java
@Service
public class DistributedLockService {

    private final StringRedisTemplate redisTemplate;
    private static final Duration DEFAULT_TTL = Duration.ofSeconds(30);

    public boolean acquireLock(String key, Duration ttl) {
        Boolean acquired = redisTemplate.opsForValue()
            .setIfAbsent("lock:" + key, UUID.randomUUID().toString(), ttl);
        return Boolean.TRUE.equals(acquired);
    }

    public void releaseLock(String key) {
        redisTemplate.delete("lock:" + key);
    }

    /**
     * Execute action with distributed lock.
     * @throws LockNotAcquiredException si no se puede adquirir el lock (429)
     */
    public <T> T executeWithLock(String lockKey, Supplier<T> action) {
        if (!acquireLock(lockKey, DEFAULT_TTL)) {
            throw new LockNotAcquiredException(
                "Operation in progress for key: " + lockKey
            );
        }
        try {
            return action.get();
        } finally {
            releaseLock(lockKey);
        }
    }
}
```

### 5.2 Uso en PaymentService

```java
@Service
public class PaymentService {

    public PaymentResponse executeDebitCard(PaymentRequest request, String idempotencyKey) {
        String lockKey = "payment:" + request.userId();

        return lockService.executeWithLock(lockKey, () -> {
            // 1. Validate OTP
            coreUserPort.validateOtp(request.userId(), request.otpCode());

            // 2. Execute payment
            var result = coreAccountPort.executePayment(request);

            // 3. Persist (MongoDB ACID transaction)
            mongoTemplate.execute(session -> {
                session.startTransaction();
                paymentRepo.save(toTransaction(request, result));
                outboxRepo.save(new OutboxEvent("PaymentCompleted", result.transactionId(), request));
                session.commitTransaction();
                return null;
            });

            // 4. Notify
            notificationPort.sendConfirmation(request.userId(), result);

            return toResponse(result);
        });
    }
}
```

### 5.3 Lock Keys por MS

| MS | Lock Key Pattern | TTL | Proposito |
|----|-----------------|-----|-----------|
| bs-sip-toh-payments | `lock:payment:{userId}` | 30s | Un pago a la vez por usuario |
| bs-sip-toh-product-requests | `lock:product-request:{userId}:{subProductCode}` | 30s | Una solicitud OTP a la vez por sub-producto |
| bs-sip-toh-card-change-pin | `lock:pin:{userId}` | 30s | Un cambio de PIN a la vez |
| pd-sip-toh-cash-credit | `lock:cash-credit:{userId}` | 30s | Una solicitud a la vez |
| pd-sip-toh-cash-advance | `lock:cash-advance:{userId}` | 30s | Un avance a la vez |

---

## 6. CIRCUIT BREAKER (Resilience4j)

### 6.1 Configuracion por Core Service Client

```yaml
# application.yml
resilience4j:
  circuitbreaker:
    configs:
      default:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 3
        slowCallDurationThreshold: 5s
        slowCallRateThreshold: 80
    instances:
      coreAccount:
        baseConfig: default
      coreOperation:
        baseConfig: default
        waitDurationInOpenState: 60s      # Mas conservador para operaciones
      coreUser:
        baseConfig: default
        failureRateThreshold: 30          # Mas sensible para OTP

  retry:
    configs:
      default:
        maxAttempts: 3
        waitDuration: 500ms
        exponentialBackoffMultiplier: 2
        retryExceptions:
          - java.net.SocketTimeoutException
          - java.net.ConnectException
    instances:
      coreAccount:
        baseConfig: default
      coreOperation:
        baseConfig: default
        maxAttempts: 2                    # Solo 2 reintentos para writes

  timelimiter:
    configs:
      default:
        timeoutDuration: 5s
    instances:
      coreAccount:
        timeoutDuration: 5s
      coreOperation:
        timeoutDuration: 10s
```

### 6.2 Anotacion en Core Client

```java
@Component
public class CoreAccountAdapter implements CoreAccountPort {

    private final RestClient restClient;

    @Override
    @CircuitBreaker(name = "coreAccount", fallbackMethod = "getAccountsFallback")
    @Retry(name = "coreAccount")
    @TimeLimiter(name = "coreAccount")
    public List<Account> getAccounts(String userId) {
        return restClient.get()
            .uri("/us-core-account/v1/accounts?userId={id}", userId)
            .retrieve()
            .body(new ParameterizedTypeReference<>() {});
    }

    private List<Account> getAccountsFallback(String userId, Throwable t) {
        log.warn("Circuit breaker fallback for getAccounts userId={}: {}", userId, t.getMessage());
        return List.of(); // Graceful degradation
    }
}
```

### 6.3 Matriz de Resilience4j por Capa

| Capa | Circuit Breaker | Retry | TimeLimiter | Bulkhead |
|------|----------------|-------|-------------|----------|
| Producto | Si | Si (3x) | 5s | No (read-only) |
| Negocio | Si | Si (2x para writes) | 10s | Si (max 20 concurrent) |
| Sub-Producto | Si | Si (2x) | 10s | Si (max 10 concurrent) |

---

## 7. MULTI-LEVEL CACHE

> Aplica **solo** a capa Producto (pd-sip-toh-home, pd-sip-toh-eecc, pd-sip-toh-campaigns).

### 7.1 Configuracion Caffeine (L1) + Redis (L2)

```java
@Configuration
@EnableCaching
public class MultiLevelCacheConfig {

    @Bean
    public CacheManager cacheManager(RedisConnectionFactory redisFactory) {
        // L1: Caffeine (local, in-memory)
        CaffeineCacheManager caffeineManager = new CaffeineCacheManager();
        caffeineManager.setCaffeine(Caffeine.newBuilder()
            .maximumSize(500)
            .expireAfterWrite(Duration.ofMinutes(2))
            .recordStats()
        );

        // L2: Redis (distributed)
        RedisCacheConfiguration redisConfig = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(30))
            .serializeValuesWith(
                RedisSerializationContext.SerializationPair
                    .fromSerializer(new GenericJackson2JsonRedisSerializer())
            );

        RedisCacheManager redisManager = RedisCacheManager.builder(redisFactory)
            .cacheDefaults(redisConfig)
            .withCacheConfiguration("catalog", redisConfig.entryTtl(Duration.ofHours(1)))
            .withCacheConfiguration("banks", redisConfig.entryTtl(Duration.ofHours(24)))
            .withCacheConfiguration("campaigns", redisConfig.entryTtl(Duration.ofHours(1)))
            .withCacheConfiguration("statements", redisConfig.entryTtl(Duration.ofMinutes(30)))
            .build();

        return new MultiLevelCacheManager(caffeineManager, redisManager);
    }
}
```

### 7.2 TTLs por Tipo de Dato

| Cache Key | L1 (Caffeine) | L2 (Redis) | MS | Justificacion |
|-----------|---------------|------------|-----|--------------|
| `catalog:{userId}` | 10min | 60min | pd-home | Datos de producto cambian poco |
| `banks` | 24h | 24h | pd-home | Bancos no cambian |
| `transactions:{userId}` | 2min | — | pd-home | Movimientos recientes, debe ser fresco |
| `campaigns:{userId}` | 5min | 60min | pd-campaigns | Campanas cambian max 1x/dia |
| `statements:{userId}` | — | 30min | pd-eecc | Docs pesados, cambio en cierre ciclo |

### 7.3 Regla: Capa Negocio y Sub-Producto NO usan cache L1

Los MS de Negocio y Sub-Producto **nunca cachean datos de negocio** — solo usan Redis para distributed locks e idempotency. La razon: datos transaccionales deben ser siempre frescos del core.

---

## 8. OUTBOX PATTERN (MongoDB Change Streams)

### 8.1 OutboxEvent Document

```java
@Document(collection = "outbox_events")
public record OutboxEvent(
    @Id ObjectId id,
    String eventType,              // "PaymentCompleted", "CreditDisbursed"
    String aggregateId,            // Transaction ID
    Map<String, Object> payload,
    EventStatus status,            // PENDING, PUBLISHED, FAILED
    Instant createdAt,
    Instant publishedAt,
    int retryCount
) {
    public enum EventStatus { PENDING, PUBLISHED, FAILED }
}
```

### 8.2 Change Stream Listener

```java
@Component
public class OutboxChangeStreamListener {

    private final MongoTemplate mongoTemplate;
    private final PubSubPublisher pubSubPublisher;
    private String resumeToken;

    @PostConstruct
    public void startListening() {
        // Load resume token from MongoDB (persistent)
        this.resumeToken = loadResumeToken();

        Thread.ofVirtual().name("outbox-listener").start(() -> {
            var pipeline = Aggregation.newAggregation(
                Aggregation.match(Criteria.where("operationType").is("insert"))
            );

            ChangeStreamOptions options = ChangeStreamOptions.builder()
                .filter(pipeline)
                .resumeAfter(resumeToken != null ? BsonDocument.parse(resumeToken) : null)
                .build();

            mongoTemplate.changeStream("outbox_events", options, OutboxEvent.class)
                .doOnNext(this::processEvent)
                .doOnError(e -> log.error("Change stream error", e))
                .subscribe();
        });
    }

    private void processEvent(ChangeStreamDocument<OutboxEvent> change) {
        OutboxEvent event = change.getFullDocument();
        try {
            pubSubPublisher.publish(event.eventType(), event.payload());

            // Mark as published
            mongoTemplate.updateFirst(
                Query.query(Criteria.where("_id").is(event.id())),
                Update.update("status", EventStatus.PUBLISHED)
                      .set("publishedAt", Instant.now()),
                OutboxEvent.class
            );

            // Save resume token
            saveResumeToken(change.getResumeToken().toJson());
        } catch (Exception e) {
            log.error("Failed to publish outbox event {}", event.id(), e);
            incrementRetryCount(event.id());
        }
    }
}
```

### 8.3 Sweeper Job (Fallback)

```java
@Component
public class OutboxSweeperJob {

    @Scheduled(fixedRate = 5, timeUnit = TimeUnit.MINUTES)
    public void sweepPendingEvents() {
        Instant threshold = Instant.now().minus(2, ChronoUnit.MINUTES);

        List<OutboxEvent> pending = mongoTemplate.find(
            Query.query(Criteria.where("status").is(EventStatus.PENDING)
                               .and("createdAt").lt(threshold)
                               .and("retryCount").lt(3)),
            OutboxEvent.class
        );

        for (OutboxEvent event : pending) {
            try {
                pubSubPublisher.publish(event.eventType(), event.payload());
                markPublished(event.id());
            } catch (Exception e) {
                incrementRetryCount(event.id());
                if (event.retryCount() >= 2) {
                    markFailed(event.id());
                    alertService.send("Outbox event failed 3x: " + event.id());
                }
            }
        }
    }
}
```

### 8.4 MS que usan Outbox

| MS | Event Types | Frecuencia estimada |
|----|-------------|-------------------|
| bs-sip-toh-payments | PaymentCompleted, PaymentFailed | ~100-500/dia |
| pd-sip-toh-cash-credit | CreditDisbursed | ~50-200/dia |
| pd-sip-toh-cash-advance | CashAdvanceCompleted | ~30-100/dia |

---

## 9. CORE SERVICE CLIENT

### 9.1 RestClient Base (Spring Boot 4.0)

```java
@Configuration
public class CoreClientConfig {

    @Bean
    public RestClient coreAccountClient(RestClient.Builder builder) {
        return builder
            .baseUrl("${core.services.account.url}")
            .defaultHeader("Content-Type", "application/json")
            .requestInterceptor(new HeaderPropagationInterceptor())
            .requestInterceptor(new LoggingInterceptor())
            .build();
    }

    @Bean
    public RestClient coreOperationClient(RestClient.Builder builder) {
        return builder
            .baseUrl("${core.services.operation.url}")
            .defaultHeader("Content-Type", "application/json")
            .requestInterceptor(new HeaderPropagationInterceptor())
            .build();
    }

    @Bean
    public RestClient coreUserClient(RestClient.Builder builder) {
        return builder
            .baseUrl("${core.services.user.url}")
            .defaultHeader("Content-Type", "application/json")
            .requestInterceptor(new HeaderPropagationInterceptor())
            .build();
    }
}
```

### 9.2 Header Propagation

```java
public class HeaderPropagationInterceptor implements ClientHttpRequestInterceptor {

    // Multi-canal: se propagan todos los headers del ecosistema
    private static final List<String> PROPAGATED_HEADERS = List.of(
        "X-User-Id", "X-Request-Id", "X-Trace-Id", "Authorization",
        // Multi-canal headers (v3.4)
        "X-Platform", "X-App-Config", "X-App-Version",
        "X-Device-Id", "X-Device-UUID", "X-Device-Ip", "X-Model", "X-Channel"
    );

    @Override
    public ClientHttpResponse intercept(HttpRequest request, byte[] body,
            ClientHttpRequestExecution execution) throws IOException {

        ServletRequestAttributes attrs =
            (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();

        if (attrs != null) {
            HttpServletRequest servletRequest = attrs.getRequest();
            for (String header : PROPAGATED_HEADERS) {
                String value = servletRequest.getHeader(header);
                if (value != null) {
                    request.getHeaders().set(header, value);
                }
            }
        }

        return execution.execute(request, body);
    }
}
```

### 9.3 Mapa de Core Services por MS

| Core Service | URL Config Key | MS que lo usan |
|-------------|---------------|---------------|
| `us-core-customer` | `core.services.customer.url` | pd-home, bs-activation, bs-card-config, bs-card-cvv-data |
| `us-core-account` | `core.services.account.url` | pd-eecc, pd-campaigns, pd-installments, pd-cash-credit, pd-cash-advance, pd-defer, pd-credit-line, bs-payments, bs-product-requests, bs-activation, bs-card-cvv-data |
| `us-core-operation` | `core.services.operation.url` | pd-eecc, pd-installments, pd-cash-credit, pd-cash-advance, pd-defer, pd-credit-line, bs-payments |
| `us-core-user` | `core.services.user.url` | bs-payments, bs-product-requests, bs-card-change-pin, bs-card-cvv-data |
| `us-component-notification` | `core.services.notification.url` | bs-payments, bs-product-requests, bs-activation, pd-cash-credit, pd-cash-advance |
| `us-component-cache` | `core.services.cache.url` | pd-home, pd-campaigns, bs-card-config, bs-card-change-pin |

---

## 10. ERROR HANDLING

### 10.1 Global Exception Handler

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(EndpointTimeoutException.class)
    public ResponseEntity<ErrorResponse> handleTimeout(EndpointTimeoutException e) {
        return ResponseEntity.status(504).body(new ErrorResponse(
            "TIMEOUT", e.getMessage(), Instant.now()
        ));
    }

    @ExceptionHandler(LockNotAcquiredException.class)
    public ResponseEntity<ErrorResponse> handleLock(LockNotAcquiredException e) {
        return ResponseEntity.status(429).body(new ErrorResponse(
            "OPERATION_IN_PROGRESS", "Another operation is in progress. Try again later.", Instant.now()
        ));
    }

    @ExceptionHandler(IdempotencyConflictException.class)
    public ResponseEntity<ErrorResponse> handleIdempotency(IdempotencyConflictException e) {
        return ResponseEntity.status(409).body(new ErrorResponse(
            "IDEMPOTENCY_CONFLICT", e.getMessage(), Instant.now()
        ));
    }

    @ExceptionHandler(CoreServiceException.class)
    public ResponseEntity<ErrorResponse> handleCoreError(CoreServiceException e) {
        return ResponseEntity.status(502).body(new ErrorResponse(
            "CORE_SERVICE_ERROR", "Upstream service error: " + e.getServiceName(), Instant.now()
        ));
    }

    @ExceptionHandler(CallNotPermittedException.class)
    public ResponseEntity<ErrorResponse> handleCircuitOpen(CallNotPermittedException e) {
        return ResponseEntity.status(503).body(new ErrorResponse(
            "SERVICE_UNAVAILABLE", "Service temporarily unavailable. Please retry.", Instant.now()
        ));
    }

    @ExceptionHandler(ConstraintViolationException.class)
    public ResponseEntity<ErrorResponse> handleValidation(ConstraintViolationException e) {
        return ResponseEntity.status(400).body(new ErrorResponse(
            "VALIDATION_ERROR", e.getMessage(), Instant.now()
        ));
    }
}
```

### 10.2 ErrorResponse Standard

```java
public record ErrorResponse(
    String code,
    String message,
    Instant timestamp,
    String traceId      // Propagated from X-Trace-Id
) {
    public ErrorResponse(String code, String message, Instant timestamp) {
        this(code, message, timestamp, MDC.get("traceId"));
    }
}
```

### 10.3 HTTP Status Codes

| Status | Cuando | Ejemplo |
|--------|--------|---------|
| **200** | Operacion exitosa | Pago ejecutado, datos consultados |
| **400** | Validacion fallida | Monto invalido, campo faltante |
| **401** | OTP invalido o expirado | Codigo OTP incorrecto |
| **404** | Recurso no encontrado | Transaccion no existe |
| **409** | Conflicto de idempotency | Key ya usada con diferente payload |
| **429** | Lock activo o rate limit | Pago en proceso para este usuario |
| **502** | Error de core service | us-core-account retorno error |
| **503** | Circuit breaker open | Core service no disponible |
| **504** | Timeout del endpoint | Supero tier de timeout |

---

## 11. HEALTH & ACTUATOR

### 11.1 Custom Health Indicators

```java
@Component
public class CoreServicesHealthIndicator implements HealthIndicator {

    private final RestClient coreAccountClient;
    private final RestClient coreUserClient;

    @Override
    public Health health() {
        Map<String, String> details = new LinkedHashMap<>();
        boolean allHealthy = true;

        allHealthy &= checkService("coreAccount", coreAccountClient, details);
        allHealthy &= checkService("coreUser", coreUserClient, details);

        return allHealthy
            ? Health.up().withDetails(details).build()
            : Health.down().withDetails(details).build();
    }

    private boolean checkService(String name, RestClient client, Map<String, String> details) {
        try {
            client.get().uri("/actuator/health").retrieve().toBodilessEntity();
            details.put(name, "UP");
            return true;
        } catch (Exception e) {
            details.put(name, "DOWN: " + e.getMessage());
            return false;
        }
    }
}
```

### 11.2 Endpoints Actuator Habilitados

| Endpoint | Ruta | Proposito |
|----------|------|-----------|
| Health | `/actuator/health` | Liveness + readiness probes (K8s) |
| Prometheus | `/actuator/prometheus` | Metricas para Grafana |
| Info | `/actuator/info` | Version, build time, git commit |
| Metrics | `/actuator/metrics` | JVM, HTTP, custom metrics |

### 11.3 Kubernetes Probes

```yaml
# helm/values.yaml
livenessProbe:
  httpGet:
    path: /{ms-name}/actuator/health/liveness
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /{ms-name}/actuator/health/readiness
    port: 8080
  initialDelaySeconds: 15
  periodSeconds: 5
```

---

## 12. SHARED LIBRARIES

### 12.1 Inventario v3.4

| Library | Version | Proposito | MS que la usan |
|---------|---------|-----------|---------------|
| `sip-toh-parent` | 1.0.0 | Parent POM con dependencias unificadas | Todos (15) |
| `sip-core-client` | 2.0.0 | RestClient wrappers + header propagation (multi-canal) + circuit breaker | Todos (14, excepto dispatcher) |
| `sip-exception-handler` | 2.0.0 | GlobalExceptionHandler + ErrorResponse | Todos (15) |
| `sip-encrypt-util` | 3.0.0 | RSA+AES encryption para datos PCI | bs-card-cvv-data, bs-card-change-pin |
| `sip-idempotency` | 1.0.0 | IdempotencyFilter + IdempotencyKey document | MS transaccionales (8) |
| `sip-distributed-lock` | 1.0.0 | DistributedLockService + Redis SETNX | MS transaccionales (5, incl. product-requests) |
| `sip-outbox` | 1.0.0 | OutboxEvent + ChangeStreamListener + SweeperJob | payments, pd-cash-credit, pd-cash-advance |
| `sip-cache` | 1.0.0 | MultiLevelCacheManager + Caffeine + Redis | pd-home, pd-eecc, pd-campaigns |

### 12.2 Reduccion respecto a AS-IS

| AS-IS | TO-BE | Mejora |
|-------|-------|--------|
| 3 variantes de foundation (foundation-toh, lib-foundation-toh, sip) | 1 parent POM + modulos | Eliminacion de fragmentacion |
| 12 librerias con versiones inconsistentes | 8 librerias versionadas juntas | Release coordinado |
| HTTP client con interceptors custom por repo | `sip-core-client` unificado | 1 implementacion, 14 consumidores |

---

## 13. TESTING STRATEGY

### 13.1 Piramide de Tests

```
         /‾‾‾‾‾‾‾‾‾‾‾‾\
        /   E2E Tests    \        ← 5%  (smoke tests post-deploy)
       /   (Apigee → MS)  \
      /‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾\
     / Integration Tests     \    ← 25% (MongoDB, Redis, Core mocks)
    /   (Spring Boot Test)    \
   /‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾\
  /   Unit Tests               \  ← 70% (domain logic, services)
 /   (JUnit 5 + Mockito)       \
/________________________________\
```

### 13.2 Convenciones

```java
// Unit test (domain/service)
@ExtendWith(MockitoExtension.class)
class PaymentServiceTest {
    @Mock CoreAccountPort coreAccountPort;
    @Mock DistributedLockService lockService;
    @InjectMocks PaymentService paymentService;

    @Test
    void executeDebitCard_shouldSucceed_whenValidRequest() { ... }

    @Test
    void executeDebitCard_shouldThrow429_whenLockNotAcquired() { ... }
}

// Integration test (infrastructure)
@SpringBootTest
@Testcontainers
class MongoPaymentRepositoryIT {
    @Container
    static MongoDBContainer mongo = new MongoDBContainer("mongo:7.0");

    @Test
    void save_shouldPersistTransaction() { ... }
}

// Controller test (API layer)
@WebMvcTest(DebitCardPaymentController.class)
class DebitCardPaymentControllerTest {
    @MockBean PaymentService paymentService;

    @Test
    void post_shouldReturn200_whenValidPayment() { ... }

    @Test
    void post_shouldReturn429_whenLockActive() { ... }
}
```

### 13.3 Coverage Targets

| Capa | Target | Herramientas |
|------|--------|-------------|
| Domain (services) | > 80% | JUnit 5 + Mockito |
| Infrastructure (adapters) | > 60% | Testcontainers (MongoDB, Redis) |
| API (controllers) | > 70% | @WebMvcTest + MockMvc |
| Overall por MS | > 65% | JaCoCo en CI pipeline |

---

> **Suite de Arquitectura Tunki TOH v3.4** — Ver [`as-is-repos/README.md`](as-is-repos/README.md) para el indice completo de documentacion.
