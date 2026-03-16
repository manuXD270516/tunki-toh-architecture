# MongoDB Schemas & Collections — Tunki TOH v3.4
## 14 Databases, Document Schemas, Indices & Change Streams

**Fecha:** 2026-03-12 | **Version:** 1.1
**Referencia:** [`migration-proposal-v3.md`](migration-proposal-v3.md) (v3.4)
**Database Engine:** MongoDB 7.x (Replica Set, 3 nodos: 1 Primary + 2 Secondary)

---

## Indice

1. [Naming Convention](#1-naming-convention)
2. [Vista General — 14 Databases](#2-vista-general--14-databases)
3. [Schemas por MS](#3-schemas-por-ms)
4. [Indices](#4-indices)
5. [Change Streams Configuration](#5-change-streams-configuration)
6. [Replica Set Configuration](#6-replica-set-configuration)
7. [Migracion MySQL → MongoDB](#7-migracion-mysql--mongodb)

---

## 1. NAMING CONVENTION

### 1.1 Databases

```
sip_{micro}
```

| Segmento | Descripcion | Ejemplo |
|----------|-------------|---------|
| `sip` | Prefijo del producto (SIP Credit Card) | Fijo |
| `{micro}` | Nombre del microservicio (sin tipo) | `payments`, `home`, `card_cvv` |

**Regla:** 1 database por MS. No se comparten databases entre MS.

### 1.2 Collections

```
{entity}_{purpose}
```

Ejemplos: `payment_transactions`, `idempotency_keys`, `outbox_events`, `products_cache`

### 1.3 Campos

- `_id`: ObjectId (default) o String (para idempotency keys)
- `camelCase` para nombres de campos
- `createdAt` / `updatedAt`: Instant (ISO 8601)
- Embedded documents para datos que siempre se leen juntos
- Referencias (string IDs) para datos que se leen por separado

---

## 2. VISTA GENERAL — 14 DATABASES

```mermaid
graph TB
    subgraph journey ["🟡 Journey"]
        JN["jn-sip-toh-dispatcher<br/><i>Sin database</i>"]
    end

    subgraph product ["🟠 Producto (8 MS)"]
        DB_HOME[("sip_home<br/><i>products_cache<br/>banks_cache<br/>transactions_cache</i>")]
        DB_EECC[("sip_eecc<br/><i>statements_cache<br/>savings_cache</i>")]
        DB_CAMP[("sip_campaigns<br/><i>campaigns_cache<br/>eligibility_cache</i>")]
        DB_INST[("sip_installments<br/><i>installment_plans<br/>idempotency_keys</i>")]
        DB_CC[("sip_cash_credit<br/><i>credit_transactions<br/>idempotency_keys<br/>outbox_events</i>")]
        DB_CA[("sip_cash_advance<br/><i>advance_transactions<br/>idempotency_keys<br/>outbox_events</i>")]
        DB_DF[("sip_defer<br/><i>defer_transactions<br/>idempotency_keys</i>")]
        DB_CL[("sip_credit_line<br/><i>credit_line_requests<br/>idempotency_keys</i>")]
    end

    subgraph business ["🔵 Negocio (6 MS)"]
        DB_PAY[("sip_payments<br/><i>payment_transactions<br/>idempotency_keys<br/>outbox_events</i>")]
        DB_PREQ[("sip_product_requests<br/><i>product_request_transactions<br/>idempotency_keys<br/>otp_attempts</i>")]
        DB_ACT[("sip_activation<br/><i>activation_log</i>")]
        DB_PIN[("sip_card_pin<br/><i>pin_change_log<br/>pin_attempts</i>")]
        DB_CFG[("sip_card_config<br/><i>config_change_log</i>")]
        DB_CVV[("sip_card_cvv<br/><i>card_data_access_log</i>")]
    end

    style DB_HOME fill:#00684a,stroke:#004d40,color:#fff
    style DB_PAY fill:#00684a,stroke:#004d40,color:#fff
    style DB_PREQ fill:#00684a,stroke:#004d40,color:#fff
    style DB_CC fill:#00684a,stroke:#004d40,color:#fff
    style DB_CVV fill:#ff6b6b,stroke:#e03131,color:#fff
```

### Tabla Resumen

| # | Database | MS | Collections | Outbox | PCI |
|---|----------|-----|------------|--------|-----|
| — | (ninguna) | jn-sip-toh-dispatcher | 0 | No | No |
| 1 | `sip_home` | pd-sip-toh-home | 3 | No | No |
| 2 | `sip_eecc` | pd-sip-toh-eecc | 2 | No | No |
| 3 | `sip_campaigns` | pd-sip-toh-campaigns | 2 | No | No |
| 4 | `sip_installments` | pd-sip-toh-installments | 2 | No | No |
| 5 | `sip_cash_credit` | pd-sip-toh-cash-credit | 3 | **Si** | No |
| 6 | `sip_cash_advance` | pd-sip-toh-cash-advance | 3 | **Si** | No |
| 7 | `sip_defer` | pd-sip-toh-defer | 2 | No | No |
| 8 | `sip_credit_line` | pd-sip-toh-credit-line | 2 | No | No |
| 9 | `sip_payments` | bs-sip-toh-payments | 3 | **Si** | No |
| 10 | `sip_product_requests` | bs-sip-toh-product-requests | 3 | No | No |
| 11 | `sip_activation` | bs-sip-toh-activation | 1 | No | No |
| 12 | `sip_card_pin` | bs-sip-toh-card-change-pin | 2 | No | No |
| 13 | `sip_card_config` | bs-sip-toh-card-config | 1 | No | No |
| 14 | `sip_card_cvv` | bs-sip-toh-card-cvv-data | 1 | No | **Si** |
| | **TOTAL** | **14 databases** | **~30 collections** | 3 | 1 |

> Nota: El dispatcher no tiene database (stateless routing). Total 15 MS, 14 con database.

---

## 3. SCHEMAS POR MS

### 3.1 `sip_home` — pd-sip-toh-home

#### products_cache

```javascript
{
  _id: ObjectId,
  userId: "USR-123",
  catalog: {
    creditCardNumber: "****1234",
    availableBalance: NumberDecimal("5000.00"),
    totalDebt: NumberDecimal("2000.00"),
    minimumPayment: NumberDecimal("100.00"),
    paymentDueDate: ISODate("2026-04-15"),
    currency: "PEN",
    cardStatus: "ACTIVE"       // ACTIVE, BLOCKED, INACTIVE
  },
  qualification: {
    score: "A",
    eligible: true
  },
  cachedAt: ISODate("2026-03-10T10:00:00Z"),
  ttl: ISODate("2026-03-10T11:00:00Z")    // TTL index: 60min
}
```

#### banks_cache

```javascript
{
  _id: "BANKS_PEN",            // String ID: BANKS_{currency}
  type: "PEN",                 // PEN, USD
  banks: [
    { code: "002", name: "BCP", interbank: true },
    { code: "003", name: "Interbank", interbank: true },
    { code: "011", name: "BBVA", interbank: true }
  ],
  cachedAt: ISODate("2026-03-10T10:00:00Z"),
  ttl: ISODate("2026-03-11T10:00:00Z")    // TTL: 24h
}
```

#### transactions_cache

```javascript
{
  _id: ObjectId,
  userId: "USR-123",
  transactions: [
    {
      transactionId: "TXN-456",
      date: ISODate("2026-03-09"),
      description: "COMPRA WONG LIMA",
      amount: NumberDecimal("-150.00"),
      currency: "PEN",
      type: "PURCHASE",
      installments: null
    }
  ],
  cachedAt: ISODate("2026-03-10T10:00:00Z"),
  ttl: ISODate("2026-03-10T10:02:00Z")    // TTL: 2min
}
```

---

### 3.2 `sip_eecc` — pd-sip-toh-eecc

#### statements_cache

```javascript
{
  _id: ObjectId,
  userId: "USR-123",
  statementId: "STMT-789",
  billingCycle: {
    startDate: ISODate("2026-02-15"),
    endDate: ISODate("2026-03-14"),
    dueDate: ISODate("2026-04-05")
  },
  summary: {
    totalDebt: NumberDecimal("3500.00"),
    minimumPayment: NumberDecimal("175.00"),
    previousBalance: NumberDecimal("2000.00"),
    purchases: NumberDecimal("1500.00"),
    payments: NumberDecimal("0.00"),
    interest: NumberDecimal("0.00")
  },
  pdfUrl: "https://storage.../STMT-789.pdf",
  cachedAt: ISODate("2026-03-10T10:00:00Z"),
  ttl: ISODate("2026-03-10T10:30:00Z")    // TTL: 30min
}
```

#### savings_cache

```javascript
{
  _id: ObjectId,
  userId: "USR-123",
  balance: NumberDecimal("500.00"),
  currency: "PEN",
  accountNumber: "****5678",
  lastMovementDate: ISODate("2026-03-08"),
  cachedAt: ISODate("2026-03-10T10:00:00Z"),
  ttl: ISODate("2026-03-10T10:30:00Z")
}
```

---

### 3.3 `sip_campaigns` — pd-sip-toh-campaigns

#### campaigns_cache

```javascript
{
  _id: ObjectId,
  userId: "USR-123",
  campaigns: [
    {
      code: "cash-credit",
      title: "Credito Efectivo hasta S/10,000",
      description: "Solicita tu credito en minutos",
      bannerUrl: "https://cdn.../cash-credit-banner.png",
      eligible: true,
      preCalculatedAmount: NumberDecimal("10000.00"),
      subProduct: "pd-sip-toh-cash-credit",
      priority: 1,
      minAppVersion: "5.0.0"
    },
    {
      code: "cash-advance",
      title: "Maxicash disponible",
      description: "Dinero a tu cuenta al instante",
      bannerUrl: "https://cdn.../maxicash-banner.png",
      eligible: true,
      preCalculatedAmount: NumberDecimal("3000.00"),
      subProduct: "pd-sip-toh-cash-advance",
      priority: 2,
      minAppVersion: "4.5.0"
    }
  ],
  cachedAt: ISODate("2026-03-10T10:00:00Z"),
  ttl: ISODate("2026-03-10T11:00:00Z")    // TTL: 60min
}
```

#### eligibility_cache

```javascript
{
  _id: "ELIG-USR-123",
  userId: "USR-123",
  eligibility: {
    cashCredit: { eligible: true, maxAmount: NumberDecimal("10000.00") },
    cashAdvance: { eligible: true, maxAmount: NumberDecimal("3000.00") },
    defer: { eligible: false, reason: "NO_ELIGIBLE_TRANSACTIONS" },
    creditLine: { eligible: true, maxAmount: NumberDecimal("15000.00") }
  },
  cachedAt: ISODate("2026-03-10T10:00:00Z"),
  ttl: ISODate("2026-03-10T11:00:00Z")
}
```

---

### 3.4 `sip_payments` — bs-sip-toh-payments

#### payment_transactions

```javascript
{
  _id: ObjectId,
  transactionId: "PAY-20260310-001",
  userId: "USR-123",
  type: "DEBIT_CARD",              // DEBIT_CARD, AHORRAMAS, EXTERNAL_DEBIT
  amount: NumberDecimal("500.00"),
  currency: "PEN",
  sourceAccount: {
    type: "DEBIT",
    number: "****1234",
    bankCode: "002"
  },
  destinationAccount: {
    creditCardNumber: "****5678"
  },
  status: "COMPLETED",            // PENDING, COMPLETED, FAILED, REVERSED
  idempotencyKey: "idem-abc-123",
  coreReference: "FOH-TXN-789",
  otpValidated: true,
  createdAt: ISODate("2026-03-10T15:30:00Z"),
  completedAt: ISODate("2026-03-10T15:30:02Z"),
  metadata: {
    appVersion: "5.1.0",
    deviceId: "DEV-456",
    channel: "APP_MOBILE"
  }
}
```

#### idempotency_keys

```javascript
{
  _id: "idem-abc-123",            // String ID = X-Idempotency-Key header
  endpoint: "POST /debit-card",
  userId: "USR-123",
  cachedResponse: { /* serialized PaymentResponse */ },
  createdAt: ISODate("2026-03-10T15:30:00Z")
  // TTL index: expireAfterSeconds = 86400 (24h)
}
```

#### outbox_events

```javascript
{
  _id: ObjectId,
  eventType: "PaymentCompleted",
  aggregateId: "PAY-20260310-001",
  payload: {
    transactionId: "PAY-20260310-001",
    userId: "USR-123",
    amount: 500.00,
    type: "DEBIT_CARD",
    timestamp: "2026-03-10T15:30:02Z"
  },
  status: "PENDING",              // PENDING, PUBLISHED, FAILED
  createdAt: ISODate("2026-03-10T15:30:02Z"),
  publishedAt: null,
  retryCount: 0
}
```

---

### 3.5 `sip_installments` — pd-sip-toh-installments

#### installment_plans

```javascript
{
  _id: ObjectId,
  planId: "INST-20260310-001",
  userId: "USR-123",
  originalTransaction: {
    transactionId: "TXN-456",
    description: "COMPRA WONG",
    amount: NumberDecimal("1500.00"),
    date: ISODate("2026-03-05")
  },
  plan: {
    installments: 6,
    monthlyAmount: NumberDecimal("260.00"),
    totalAmount: NumberDecimal("1560.00"),
    interestRate: 0.04,
    tea: 0.48
  },
  status: "ACTIVE",              // ACTIVE, COMPLETED, CANCELLED
  idempotencyKey: "idem-inst-xyz",
  createdAt: ISODate("2026-03-10T16:00:00Z")
}
```

---

### 3.6 `sip_activation` — bs-sip-toh-activation

#### activation_log

```javascript
{
  _id: ObjectId,
  userId: "USR-123",
  cardNumber: "****5678",
  operation: "ACTIVATE",         // ACTIVATE, BLOCK
  previousStatus: "INACTIVE",
  newStatus: "ACTIVE",
  coreReference: "FOH-OP-001",
  createdAt: ISODate("2026-03-10T14:00:00Z"),
  metadata: {
    appVersion: "5.1.0",
    channel: "APP_MOBILE"
  }
}
```

---

### 3.7 `sip_card_pin` — bs-sip-toh-card-change-pin

#### pin_change_log

```javascript
{
  _id: ObjectId,
  userId: "USR-123",
  cardNumber: "****5678",
  status: "SUCCESS",             // SUCCESS, FAILED_OTP, FAILED_CORE
  otpValidated: true,
  coreReference: "FOH-PIN-001",
  createdAt: ISODate("2026-03-10T14:30:00Z")
}
```

#### pin_attempts

```javascript
{
  _id: "PIN-ATT-USR-123",
  userId: "USR-123",
  attempts: 1,
  lastAttemptAt: ISODate("2026-03-10T14:30:00Z"),
  createdAt: ISODate("2026-03-10T14:30:00Z")
  // TTL index: 24h — se resetea automaticamente
}
```

---

### 3.8 `sip_card_config` — bs-sip-toh-card-config

#### config_change_log

```javascript
{
  _id: ObjectId,
  userId: "USR-123",
  cardNumber: "****5678",
  permission: "INTERNET_PURCHASE",  // INTERNET_PURCHASE, FOREIGN, OVERDRAFT, CASH
  previousValue: false,
  newValue: true,
  createdAt: ISODate("2026-03-10T15:00:00Z")
}
```

---

### 3.9 `sip_card_cvv` — bs-sip-toh-card-cvv-data (**PCI-DSS**)

#### card_data_access_log

```javascript
{
  _id: ObjectId,
  userId: "USR-123",
  cardType: "TITULAR",           // TITULAR, ADICIONAL
  accessGranted: true,
  otpValidated: true,
  ipAddress: "10.0.0.1",        // Audit: IP del request
  userAgent: "SIP-App/5.1.0",
  createdAt: ISODate("2026-03-10T16:00:00Z")
  // NOTA: No se almacenan datos de tarjeta (PCI).
  // Solo el log de acceso. Los datos vienen del core en tiempo real.
}
```

> **PCI-DSS:** Esta database tiene encryption at-rest (KMIP), acceso restringido, y audit log habilitado. No almacena datos de tarjeta — solo logs de quien accedio y cuando.

---

### 3.10 `sip_cash_credit` — pd-sip-toh-cash-credit

#### credit_transactions

```javascript
{
  _id: ObjectId,
  requestId: "CC-20260310-001",
  userId: "USR-123",
  amount: NumberDecimal("5000.00"),
  currency: "PEN",
  destinationBank: { code: "002", name: "BCP", accountNumber: "****1234" },
  plan: { installments: 12, monthlyAmount: NumberDecimal("450.00"), tea: 0.36 },
  status: "DISBURSED",           // PENDING, APPROVED, DISBURSED, REJECTED
  campaignCode: "CC-2026-Q1",
  idempotencyKey: "idem-cc-789",
  coreReference: "FOH-CC-001",
  createdAt: ISODate("2026-03-10T17:00:00Z"),
  disbursedAt: ISODate("2026-03-10T17:00:05Z")
}
```

_(Tambien tiene `idempotency_keys` y `outbox_events` con mismo schema que payments)_

---

### 3.11 `sip_cash_advance` — pd-sip-toh-cash-advance

#### advance_transactions

```javascript
{
  _id: ObjectId,
  requestId: "CA-20260310-001",
  userId: "USR-123",
  amount: NumberDecimal("1000.00"),
  currency: "PEN",
  plan: { installments: 3, monthlyAmount: NumberDecimal("340.00"), tea: 0.24 },
  status: "COMPLETED",
  campaignCode: "MAXICASH-2026",
  idempotencyKey: "idem-ca-456",
  createdAt: ISODate("2026-03-10T18:00:00Z")
}
```

_(Tambien tiene `idempotency_keys` y `outbox_events`)_

---

### 3.12 `sip_defer` — pd-sip-toh-defer

#### defer_transactions

```javascript
{
  _id: ObjectId,
  requestId: "DF-20260310-001",
  userId: "USR-123",
  originalDebt: { amount: NumberDecimal("2000.00"), dueDate: ISODate("2026-04-05") },
  newPlan: { installments: 6, monthlyAmount: NumberDecimal("350.00"), tea: 0.30 },
  status: "RESCHEDULED",
  campaignCode: "APLAZALOH-2026",
  idempotencyKey: "idem-df-123",
  createdAt: ISODate("2026-03-10T19:00:00Z")
}
```

---

### 3.13 `sip_credit_line` — pd-sip-toh-credit-line

#### credit_line_requests

```javascript
{
  _id: ObjectId,
  requestId: "CL-20260310-001",
  userId: "USR-123",
  previousLimit: NumberDecimal("5000.00"),
  requestedLimit: NumberDecimal("10000.00"),
  approvedLimit: NumberDecimal("10000.00"),
  status: "APPROVED",            // PENDING, APPROVED, REJECTED
  campaignCode: "LINEA-2026-Q1",
  idempotencyKey: "idem-cl-789",
  createdAt: ISODate("2026-03-10T20:00:00Z")
}
```

---

### 3.14 `sip_product_requests` — bs-sip-toh-product-requests (**NUEVO v3.4**)

#### product_request_transactions

```javascript
{
  _id: ObjectId,
  requestId: "PREQ-20260310-001",
  userId: "USR-123",
  subProductCode: "cash-credit",       // cash-credit, cash-advance, defer, credit-line
  subProductMs: "pd-sip-toh-cash-credit",
  status: "EXECUTED",                   // INITIATED, OTP_SENT, OTP_VALIDATED, EXECUTED, FAILED, EXPIRED
  otpRequired: true,
  otpValidated: true,
  delegatedRequestId: "CC-20260310-001", // ID en el sub-product MS
  idempotencyKey: "idem-preq-abc-123",
  createdAt: ISODate("2026-03-10T17:00:00Z"),
  executedAt: ISODate("2026-03-10T17:00:10Z"),
  metadata: {
    appVersion: "5.1.0",
    deviceId: "DEV-456",
    platform: "SIP",
    channel: "14"
  }
}
```

#### idempotency_keys

```javascript
{
  _id: "idem-preq-abc-123",           // String ID = X-Idempotency-Key header
  endpoint: "POST /requests/execute",
  userId: "USR-123",
  cachedResponse: { /* serialized response */ },
  createdAt: ISODate("2026-03-10T17:00:00Z")
  // TTL index: expireAfterSeconds = 86400 (24h)
}
```

#### otp_attempts

```javascript
{
  _id: "OTP-ATT-USR-123-cash-credit",
  userId: "USR-123",
  subProductCode: "cash-credit",
  attempts: 2,
  maxAttempts: 3,
  lastAttemptAt: ISODate("2026-03-10T17:00:08Z"),
  createdAt: ISODate("2026-03-10T17:00:00Z")
  // TTL index: 24h — se resetea automaticamente
}
```

> **Nota:** `bs-sip-toh-product-requests` centraliza el lifecycle de solicitudes OTP para todos los sub-productos. No usa outbox pattern ya que la ejecucion real ocurre en el MS del sub-producto correspondiente.

---

## 4. INDICES

### 4.1 Indices por Collection

#### Collections de Cache (Producto)

```javascript
// sip_home.products_cache
db.products_cache.createIndex({ "userId": 1 }, { unique: true })
db.products_cache.createIndex({ "ttl": 1 }, { expireAfterSeconds: 0 })

// sip_home.banks_cache
db.banks_cache.createIndex({ "ttl": 1 }, { expireAfterSeconds: 0 })

// sip_home.transactions_cache
db.transactions_cache.createIndex({ "userId": 1 }, { unique: true })
db.transactions_cache.createIndex({ "ttl": 1 }, { expireAfterSeconds: 0 })

// sip_eecc.statements_cache
db.statements_cache.createIndex({ "userId": 1, "statementId": 1 })
db.statements_cache.createIndex({ "ttl": 1 }, { expireAfterSeconds: 0 })

// sip_campaigns.campaigns_cache
db.campaigns_cache.createIndex({ "userId": 1 }, { unique: true })
db.campaigns_cache.createIndex({ "ttl": 1 }, { expireAfterSeconds: 0 })

// sip_campaigns.eligibility_cache
db.eligibility_cache.createIndex({ "ttl": 1 }, { expireAfterSeconds: 0 })
```

#### Collections Transaccionales (Negocio + Producto)

```javascript
// sip_payments.payment_transactions
db.payment_transactions.createIndex({ "userId": 1, "createdAt": -1 })
db.payment_transactions.createIndex({ "transactionId": 1 }, { unique: true })
db.payment_transactions.createIndex({ "idempotencyKey": 1 })
db.payment_transactions.createIndex({ "status": 1, "createdAt": -1 })

// idempotency_keys (shared schema across dbs)
db.idempotency_keys.createIndex({ "createdAt": 1 }, { expireAfterSeconds: 86400 })

// outbox_events (shared schema across dbs)
db.outbox_events.createIndex({ "status": 1, "createdAt": 1 })
db.outbox_events.createIndex({ "status": 1, "retryCount": 1 })

// sip_installments.installment_plans
db.installment_plans.createIndex({ "userId": 1, "createdAt": -1 })
db.installment_plans.createIndex({ "planId": 1 }, { unique: true })

// sip_activation.activation_log
db.activation_log.createIndex({ "userId": 1, "createdAt": -1 })

// sip_card_pin.pin_attempts
db.pin_attempts.createIndex({ "createdAt": 1 }, { expireAfterSeconds: 86400 }) // 24h TTL

// sip_card_cvv.card_data_access_log
db.card_data_access_log.createIndex({ "userId": 1, "createdAt": -1 })
db.card_data_access_log.createIndex({ "createdAt": 1 }, { expireAfterSeconds: 31536000 }) // 365d retention

// sip_cash_credit.credit_transactions
db.credit_transactions.createIndex({ "userId": 1, "createdAt": -1 })
db.credit_transactions.createIndex({ "requestId": 1 }, { unique: true })

// sip_cash_advance.advance_transactions
db.advance_transactions.createIndex({ "userId": 1, "createdAt": -1 })
db.advance_transactions.createIndex({ "requestId": 1 }, { unique: true })

// sip_defer.defer_transactions
db.defer_transactions.createIndex({ "userId": 1, "createdAt": -1 })

// sip_credit_line.credit_line_requests
db.credit_line_requests.createIndex({ "userId": 1, "createdAt": -1 })

// sip_product_requests.product_request_transactions
db.product_request_transactions.createIndex({ "userId": 1, "createdAt": -1 })
db.product_request_transactions.createIndex({ "requestId": 1 }, { unique: true })
db.product_request_transactions.createIndex({ "userId": 1, "subProductCode": 1, "status": 1 })

// sip_product_requests.otp_attempts
db.otp_attempts.createIndex({ "createdAt": 1 }, { expireAfterSeconds: 86400 }) // 24h TTL
```

### 4.2 Resumen de Tipos de Indices

| Tipo | Cantidad | Proposito | Ejemplo |
|------|----------|-----------|---------|
| **TTL** | ~10 | Auto-expire de cache y keys | `idempotency_keys.createdAt` (24h) |
| **Unique** | ~8 | Garantizar unicidad | `payment_transactions.transactionId` |
| **Compound** | ~12 | Queries frecuentes | `{userId: 1, createdAt: -1}` |
| **Single** | ~5 | Filtros simples | `outbox_events.status` |

---

## 5. CHANGE STREAMS CONFIGURATION

### 5.1 MS que usan Change Streams

| MS | Database | Collection | Event Type | Pub/Sub Topic |
|----|----------|-----------|------------|---------------|
| bs-sip-toh-payments | sip_payments | outbox_events | PaymentCompleted | `sip.payments.events` |
| pd-sip-toh-cash-credit | sip_cash_credit | outbox_events | CreditDisbursed | `sip.subproduct.events` |
| pd-sip-toh-cash-advance | sip_cash_advance | outbox_events | CashAdvanceCompleted | `sip.subproduct.events` |

### 5.2 Configuracion del Change Stream

```javascript
// Cada MS abre un Change Stream en su collection outbox_events
const pipeline = [
  { $match: { "operationType": "insert" } }
];

const options = {
  fullDocument: "updateLookup",
  resumeAfter: loadedResumeToken     // Persistido en MongoDB para resiliencia
};

const changeStream = db.outbox_events.watch(pipeline, options);
```

### 5.3 Resume Token Persistence

```javascript
// Collection: _change_stream_tokens (en cada database que usa outbox)
{
  _id: "outbox_events_listener",
  resumeToken: { "_data": "..." },    // BsonDocument del ultimo evento procesado
  updatedAt: ISODate("2026-03-10T15:30:05Z")
}
```

**Resiliencia:** Si el Change Stream se desconecta, al reiniciar carga el resume token y retoma desde el ultimo evento procesado. Si el token expiro (oplog rotado), el Sweeper Job (`implementation-guide.md` Seccion 8.3) se encarga de republicar eventos PENDING.

### 5.4 Oplog Size

```yaml
# mongod.conf
replication:
  oplogSizeMB: 51200              # 50GB = ~48h de retención
  replSetName: rs0
```

---

## 6. REPLICA SET CONFIGURATION

### 6.1 Topologia

```mermaid
graph LR
    subgraph rs0 ["Replica Set: rs0"]
        PRIMARY["🟢 Primary<br/><i>mongo-0<br/>Read + Write</i>"]
        SEC1["🔵 Secondary 1<br/><i>mongo-1<br/>Read (optional)</i>"]
        SEC2["🔵 Secondary 2<br/><i>mongo-2<br/>Read (optional)</i>"]
    end

    PRIMARY -->|"Replication"| SEC1
    PRIMARY -->|"Replication"| SEC2

    style PRIMARY fill:#51cf66,stroke:#2f9e44,color:#fff
    style SEC1 fill:#339af0,stroke:#1c7ed6,color:#fff
    style SEC2 fill:#339af0,stroke:#1c7ed6,color:#fff
```

### 6.2 Write Concern & Read Preference

| Capa | Write Concern | Read Preference | Razon |
|------|--------------|-----------------|-------|
| Producto — cache (home, eecc, campaigns) | `w: 1` | `secondaryPreferred` | Cache tolera perdida — se regenera desde core |
| Producto — transaccional (installments, sub-productos) | `w: majority` | `primary` | Desembolsos y solicitudes requieren consistencia |
| Negocio (transaccional) | `w: majority` | `primary` | Transacciones financieras requieren consistencia fuerte |
| Outbox events | `w: majority` | `primary` | At-least-once delivery requiere durabilidad |

### 6.3 Configuracion

```yaml
# application.yml (MS de negocio)
spring:
  data:
    mongodb:
      uri: mongodb://mongo-0:27017,mongo-1:27017,mongo-2:27017/sip_payments?replicaSet=rs0&w=majority&readPreference=primary&retryWrites=true
```

```yaml
# application.yml (MS de producto)
spring:
  data:
    mongodb:
      uri: mongodb://mongo-0:27017,mongo-1:27017,mongo-2:27017/sip_home?replicaSet=rs0&w=1&readPreference=secondaryPreferred&retryReads=true
```

---

## 7. MIGRACION MySQL → MongoDB

### 7.1 Alcance

| Dato | Migrar? | Estrategia |
|------|---------|-----------|
| Cache de productos (ux-toh MySQL) | **Si** | Re-crear en MongoDB con TTL (se regenera desde core) |
| Datos transaccionales historicos | **No** | MySQL queda read-only 30 dias como safety net |
| Config de permisos | **No** | Se consulta en tiempo real del core |
| Flyway migrations | **No aplica** | MongoDB no usa migrations — schema validation en codigo |

### 7.2 Proceso de Migracion (Phase 0)

```mermaid
sequenceDiagram
    participant Script as Migration Script
    participant MySQL as MySQL (AS-IS)
    participant Mongo as MongoDB (TO-BE)
    participant Validate as Validation Script

    Note over Script: Phase 0 — Foundation

    Script->>Mongo: Create 14 databases
    Script->>Mongo: Create collections con schema validation
    Script->>Mongo: Create indices

    Note over Script: Solo datos activos (ultimos 90 dias)

    Script->>MySQL: SELECT cache data (products, banks)
    Script->>Mongo: INSERT into sip_home (transformed)

    Script->>Validate: Run validation
    Validate->>MySQL: COUNT + CHECKSUM
    Validate->>Mongo: COUNT + CHECKSUM
    Validate-->>Script: Match? OK / MISMATCH

    Note over Script: MySQL queda read-only como safety net
```

### 7.3 Schema Validation

```javascript
// Ejemplo: sip_payments.payment_transactions
db.createCollection("payment_transactions", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["transactionId", "userId", "type", "amount", "status", "createdAt"],
      properties: {
        transactionId: { bsonType: "string" },
        userId: { bsonType: "string" },
        type: { enum: ["DEBIT_CARD", "AHORRAMAS", "EXTERNAL_DEBIT"] },
        amount: { bsonType: "decimal" },
        status: { enum: ["PENDING", "COMPLETED", "FAILED", "REVERSED"] },
        createdAt: { bsonType: "date" }
      }
    }
  },
  validationLevel: "moderate",    // Aplica solo a inserts y updates
  validationAction: "error"       // Rechaza documentos invalidos
})
```

### 7.4 Checklist Pre-Migracion

| # | Tarea | Responsable | Criterio de exito |
|---|-------|------------|------------------|
| 1 | Crear Replica Set (3 nodos) | DBA | rs.status() muestra PRIMARY + 2 SECONDARY |
| 2 | Crear 14 databases | DBA | db.stats() para cada database |
| 3 | Crear collections con validation | DBA + Backend | Documentos invalidos son rechazados |
| 4 | Crear indices | DBA | explain() muestra uso de indice |
| 5 | Configurar oplog (50GB) | DBA | rs.printReplicationInfo() muestra >48h |
| 6 | Habilitar encryption at-rest (PCI) | DBA + InfoSec | sip_card_cvv encriptado con KMIP |
| 7 | Configurar backup (point-in-time) | DBA | Backup completo + oplog backup |
| 8 | Test de Change Streams | Backend | Evento publicado en <500ms |
| 9 | Migrar datos activos de MySQL | Script | COUNT match + sampling 5% |
| 10 | Validacion post-migracion | Script | 0 discrepancias |

---

> **Suite de Arquitectura Tunki TOH v3.4** — Ver [`as-is-repos/README.md`](as-is-repos/README.md) para el indice completo de documentacion.
