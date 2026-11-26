# Розділ 2. Проєктування архітектури системи

## 2.1. Контекстне та контейнерне моделювання системи (C4 Model)

### C4 Level 1 — System Context Diagram

```mermaid
C4Context
title System Context Diagram — Інтелектуальна система складського обліку

Person(owner, "Власник підприємства", "Керує каталогом, переглядає звіти, отримує сповіщення")
Person(worker, "Працівник (оператор)", "Завантажує накладні, підтверджує розпізнані дані")

System(sys, "Система складського обліку", "Веб-платформа розпізнавання накладних та обліку залишків")

System_Ext(llm, "LLM / Vision API", "Зовнішній сервіс розпізнавання та структурування тексту накладної")
System_Ext(tgApi, "Telegram Bot API", "Канал доставки сповіщень про мінімальні залишки")

Rel(owner, sys, "Переглядає звіти, керує каталогом", "HTTPS")
Rel(worker, sys, "Завантажує накладні, підтверджує дані", "HTTPS")
Rel(sys, llm, "Надсилає зображення/PDF, отримує структурований JSON", "HTTPS/REST")
Rel(sys, tgApi, "Надсилає повідомлення про залишки", "HTTPS")
```

### C4 Level 2 — Container Diagram

```mermaid
C4Container
title Container Diagram — Система складського обліку

Person(owner, "Власник підприємства")
Person(worker, "Працівник (оператор)")

System_Boundary(sys, "Система складського обліку") {
  Container(proxy, "Reverse Proxy / Gateway", "Nginx", "TLS-термінація, Rate Limiting (SRS-NFR-SEC-04)")
  Container(spa, "Web SPA", "React / TypeScript", "Інтерфейс каталогу, підтвердження, звітів")
  Container(api, "API Service", "FastAPI / Python", "REST API, бізнес-логіка, JWT (OAuth2/OIDC)")
  Container(worker_c, "Worker", "Celery / Python", "OCR+LLM, гібридне зіставлення, Circuit Breaker до LLM API")
  Container(bot, "Telegram Bot Service", "aiogram / Python", "Сповіщення власнику")
  ContainerDb(db, "PostgreSQL + pgvector", "PostgreSQL 16", "Каталог, залишки, журнал операцій, ембедінги")
  ContainerDb(cache, "Redis", "Redis", "Кеш сесій, результати Celery")
  ContainerQueue(mq, "RabbitMQ", "RabbitMQ", "Брокер задач, DLQ (SRS-NFR-REL-03)")
  ContainerDb(s3, "MinIO", "S3-сумісне сховище", "Оригінали накладних")
  Container(obs, "Observability Stack", "OTel Collector + Prometheus + Grafana", "Трасування, метрики, логи")
}

System_Ext(llm, "LLM / Vision API")
System_Ext(tgApi, "Telegram Bot API")

Rel(owner, proxy, "HTTPS-запити", "HTTPS")
Rel(worker, proxy, "HTTPS-запити", "HTTPS")
Rel(proxy, spa, "Віддає статичні ресурси", "HTTPS")
Rel(proxy, api, "Проксує API-запити", "REST/HTTPS")
Rel(api, db, "Читає/записує", "SQL/TCP")
Rel(api, cache, "Кешує сесії", "Redis Protocol/TCP")
Rel(api, mq, "Публікує задачу розпізнавання", "AMQP")
Rel(api, s3, "Генерує presigned URL", "S3 API/HTTPS")
Rel(api, obs, "трасування/метрики", "OTLP/HTTPS")
Rel(worker_c, mq, "Споживає задачі", "AMQP")
Rel(worker_c, db, "Записує результати", "SQL/TCP")
Rel(worker_c, s3, "Завантажує оригінал", "S3 API/HTTPS")
Rel(worker_c, llm, "Зображення → JSON", "HTTPS/REST")
Rel(worker_c, mq, "Публікує подію", "AMQP")
Rel(worker_c, obs, "трасування/метрики", "OTLP/HTTPS")
Rel(bot, mq, "Споживає подію", "AMQP")
Rel(bot, tgApi, "Надсилає повідомлення", "HTTPS")
```

**Трасування вимог в архітектуру (Container):**

- Контейнер `Reverse Proxy / Gateway` [C4 Container](#c4-level-2--container-diagram) реалізує нефункціональну вимогу безпеки [SRS-NFR-SEC-04](./srs.md#srs-nfr-sec-04) (Rate Limiting) та базується на рішенні щодо термінації TLS на вхідному шарі.
- Контейнер `API Service` [C4 Container](#c4-level-2--container-diagram) реалізує функціональні вимоги [SRS-FUN-01](./srs.md#srs-fun-01), [SRS-FUN-06](./srs.md#srs-fun-06), [SRS-FUN-08](./srs.md#srs-fun-08) та нефункціональні вимоги безпеки [SRS-NFR-SEC-01](./srs.md#srs-nfr-sec-01), [SRS-NFR-SEC-02](./srs.md#srs-nfr-sec-02) щодо JWT-автентифікації та RBAC.
- Контейнер `Worker` реалізує функціональні вимоги [SRS-FUN-02](./srs.md#srs-fun-02), [SRS-FUN-03](./srs.md#srs-fun-03), [SRS-FUN-04](./srs.md#srs-fun-04) та нефункціональну вимогу надійності [SRS-NFR-REL-02](./srs.md#srs-nfr-rel-02) (Circuit Breaker), а також базується на рішенні [ADR-001](./adr/0001-choice-of-technology.md) щодо зберігання векторних ембедінгів у `PostgreSQL + pgvector`.
- Контейнер `Telegram Bot Service` реалізує функціональну вимогу [SRS-FUN-07](./srs.md#srs-fun-07).
- Контейнер `RabbitMQ` реалізує нефункціональну вимогу надійності [SRS-NFR-REL-03](./srs.md#srs-nfr-rel-03) (Dead Letter Queue) та масштабованості [SRS-NFR-SCALE-01](./srs.md#srs-nfr-scale-01).
- Контейнер `Observability Stack` підтримує моніторинг виконання нефункціональних вимог продуктивності [SRS-NFR-PERF-01](./srs.md#srs-nfr-perf-01), [SRS-NFR-PERF-02](./srs.md#srs-nfr-perf-02).

## 2.2. Компонентне моделювання критичного сервісу (Worker)

```mermaid
C4Component
title Component Diagram — Worker Service (розпізнавання накладних)

Container_Boundary(worker, "Worker Service") {
  Component(consumer, "Task Consumer", "Celery Task", "Приймає задачу розпізнавання з RabbitMQ")
  Component(guard, "TaskSignatureGuard", "Middleware", "Перевіряє HMAC-підпис вхідного повідомлення")
  Component(validator, "TaskValidationMiddleware", "Middleware/DTO", "Валідує схему payload задачі")
  Component(errorHandler, "GlobalErrorHandler", "Middleware", "Перехоплює винятки, формує DLQ-повідомлення")
  Component(orchestrator, "RecognitionOrchestrator", "Python Service", "Координує конвеєр обробки накладної")
  Component(visionPort, "IVisionRecognitionPort", "Interface", "Абстракція розпізнавання (Strategy)")
  Component(matchingRepoPort, "IMatchingRepository", "Interface", "Абстракція доступу до каталогу")
  Component(invoiceRepoPort, "IInvoiceRepository", "Interface", "Абстракція запису результатів")
  Component(matching, "HybridMatchingService", "Python Service", "pg_trgm + pgvector, ранжування кандидатів")
  Component(circuitBreaker, "CircuitBreakerAdapter", "Middleware", "Circuit Breaker + Retry")
  Component(llmClient, "LLMVisionApiClient", "HTTP Client", "Реалізація IVisionRecognitionPort")
  Component(invoiceRepo, "PostgresInvoiceRepository", "SQLAlchemy", "Реалізація IInvoiceRepository")
  Component(catalogRepo, "PostgresCatalogRepository", "SQLAlchemy", "Реалізація IMatchingRepository")
  Component(s3Client, "S3FileClient", "boto3", "Завантаження оригіналу з MinIO")
  Component(publisher, "EventPublisher", "Pika/AMQP", "Публікує подію завершення")
  Component(tracer, "TracingInterceptor", "OpenTelemetry SDK", "Наскрізне трасування")
}

ContainerDb_Ext(db, "PostgreSQL + pgvector")
ContainerDb_Ext(s3, "MinIO")
ContainerQueue_Ext(mq, "RabbitMQ")
System_Ext(llm, "LLM / Vision API")
Container_Ext(obs, "Observability Stack")

Rel(consumer, guard, "Перевірка підпису", "in-process")
Rel(guard, validator, "Валідація схеми", "in-process")
Rel(validator, orchestrator, "Передає задачу", "in-process")
Rel(orchestrator, errorHandler, "Перехоплення винятків", "in-process")
Rel(errorHandler, mq, "Форвардить у DLQ", "AMQP")
Rel(orchestrator, s3Client, "Отримує файл", "in-process")
Rel(s3Client, s3, "Завантажує об'єкт", "S3 API/HTTPS")
Rel(orchestrator, visionPort, "Запитує розпізнавання", "interface call")
Rel(circuitBreaker, visionPort, "Реалізує", "implements")
Rel(llmClient, circuitBreaker, "Обгорнутий", "wraps")
Rel(circuitBreaker, llm, "Надсилає зображення", "HTTPS/REST")
Rel(orchestrator, matching, "Запитує зіставлення", "in-process")
Rel(matching, matchingRepoPort, "Шукає кандидатів", "interface call")
Rel(catalogRepo, matchingRepoPort, "Реалізує", "implements")
Rel(catalogRepo, db, "SELECT з pgvector", "SQL/TCP")
Rel(orchestrator, invoiceRepoPort, "Зберігає результат", "interface call")
Rel(invoiceRepo, invoiceRepoPort, "Реалізує", "implements")
Rel(invoiceRepo, db, "INSERT/UPDATE", "SQL/TCP")
Rel(orchestrator, publisher, "Публікує подію", "in-process")
Rel(publisher, mq, "Публікує повідомлення", "AMQP")
Rel(orchestrator, tracer, "Інструментує виклики", "in-process")
Rel(tracer, obs, "Надсилає спани/метрики", "OTLP/HTTPS")
```

**Трасування вимог в архітектуру (Component):**

- `CircuitBreakerAdapter` реалізує [SRS-NFR-REL-02](./srs.md#srs-nfr-rel-02) та базується на рішенні [ADR-001](./adr/0001-choice-of-technology.md) щодо незалежності доменного ядра від конкретного провайдера розпізнавання (Dependency Inversion).
- `GlobalErrorHandler` реалізує [SRS-NFR-REL-03](./srs.md#srs-nfr-rel-03) (форвард необроблених задач у DLQ).
- `HybridMatchingService` + `PostgresCatalogRepository` реалізують [SRS-FUN-04](./srs.md#srs-fun-04) на основі рішення [ADR-001](./adr/0001-choice-of-technology.md) (pgvector замість виділеної векторної БД).
- `TracingInterceptor` підтримує моніторинг [SRS-NFR-PERF-01](./srs.md#srs-nfr-perf-01), [SRS-NFR-PERF-02](./srs.md#srs-nfr-perf-02).

## 2.3. Документування архітектурних рішень (ADR)

- [ADR-001: Вибір сховища для векторних ембедінгів найменувань товарів](./adr/0001-choice-of-technology.md) — **Approved**.

## 2.4. Проєктування та документування моделей даних

СУБД: **PostgreSQL 16** (розширення `pgvector`, `pg_trgm`), відповідно до [ADR-001](./adr/0001-choice-of-technology.md).

```mermaid
erDiagram
    USERS ||--o{ INVOICES : uploads
    SUPPLIERS ||--o{ INVOICES : issues
    SUPPLIERS ||--o{ PRODUCT_ALIASES : "has aliases"
    PRODUCTS ||--o{ PRODUCT_ALIASES : "known as"
    PRODUCTS ||--o{ INVOICE_ITEMS : "matched to"
    INVOICES ||--|{ INVOICE_ITEMS : contains
    INVOICES ||--o{ INVOICE_STATUS_LOG : "status history"
    USERS ||--o{ INVOICE_STATUS_LOG : performs
    PRODUCTS ||--o{ STOCK_MOVEMENTS : affects
    INVOICE_ITEMS ||--o| STOCK_MOVEMENTS : triggers

    USERS {
        int id PK
        string email
        string password_hash
        string role
        datetime created_at
        datetime deleted_at
    }

    SUPPLIERS {
        int id PK
        string name
        datetime created_at
        datetime deleted_at
    }

    PRODUCTS {
        int id PK
        string sku
        string name
        vector_1536 embedding
        int version
        datetime created_at
        datetime updated_at
        datetime deleted_at
    }

    PRODUCT_ALIASES {
        int id PK
        int product_id FK
        int supplier_id FK
        string raw_name
        datetime created_at
    }

    INVOICES {
        int id PK
        int supplier_id FK
        int uploaded_by_user_id FK
        string file_url
        enum status
        datetime created_at
        datetime processed_at
    }

    INVOICE_ITEMS {
        int id PK
        int invoice_id FK
        int matched_product_id FK
        string raw_name
        int quantity
        decimal_10_2 price
        numeric_3_2 confidence
        datetime created_at
    }

    INVOICE_STATUS_LOG {
        int id PK
        int invoice_id FK
        int changed_by_user_id FK
        enum old_status
        enum new_status
        datetime created_at
    }

    STOCK_MOVEMENTS {
        int id PK
        int product_id FK
        int invoice_item_id FK
        int quantity_delta
        enum movement_type
        string idempotency_key
        datetime created_at
    }
```

**Специфікація полів та індексів:**

| Таблиця | Поле | Тип | Обмеження / Індекс | Опис |
|---|---|---|---|---|
| PRODUCTS | id | INT | PK, identity | Первинний ключ |
| PRODUCTS | embedding | VECTOR(1536) | HNSW-індекс (pgvector) | Ембедінг назви для семантичного зіставлення ([SRS-FUN-04](./srs.md#srs-fun-04)) |
| PRODUCTS | name | TEXT | GIN-індекс (pg_trgm) | Назва товару, нечіткий пошук |
| PRODUCTS | version | INT | NOT NULL, DEFAULT 0 | Optimistic locking при конкурентному оновленні залишку |
| PRODUCTS | deleted_at | TIMESTAMPTZ | NULLABLE | Soft Delete — зберігає історію рухів товару |
| INVOICES | status | ENUM | pending/processing/review/confirmed/rejected | Контрольований набір станів документа |
| INVOICE_ITEMS | price | DECIMAL(10,2) | NOT NULL | Грошова величина — без похибок округлення FLOAT |
| INVOICE_ITEMS | confidence | NUMERIC(3,2) | CHECK (0 ≤ x ≤ 1) | Впевненість розпізнавання ([SRS-FUN-03](./srs.md#srs-fun-03)) |
| INVOICE_STATUS_LOG | — | — | B-Tree на invoice_id | Аудит-лог зміни статусів (Human-in-the-loop) |
| STOCK_MOVEMENTS | movement_type | ENUM | receipt/sale/writeoff/correction | Тип операції append-only журналу |
| STOCK_MOVEMENTS | idempotency_key | TEXT | UNIQUE | Запобігає дублю руху товару при повторній обробці задачі Celery |
| STOCK_MOVEMENTS | product_id | INT | B-Tree FK-індекс | Прискорення агрегації залишку |

**Трасування вимог:** `PRODUCTS.embedding` + HNSW-індекс реалізує [SRS-FUN-04](./srs.md#srs-fun-04) та рішення [ADR-001](./adr/0001-choice-of-technology.md); `STOCK_MOVEMENTS` як append-only журнал з `idempotency_key` реалізує [SRS-FUN-06](./srs.md#srs-fun-06) та патерн Idempotent Consumer; `INVOICE_STATUS_LOG` реалізує Human-in-the-loop перевірку [SRS-FUN-05](./srs.md#srs-fun-05).

## 2.5. Специфікація міжсервісних контрактів (API)

Інтерфейс реалізовано між контейнерами `Web SPA` → `API Service` (C4 Container, підрозділ 2.1) у форматі **OpenAPI 3.0 (YAML)**: завантаження накладної → перегляд розпізнаних позицій → підтвердження (Human-in-the-loop). Деталізовану специфікацію ендпоінтів у форматі OpenAPI 3.0 зафіксовано у файлі [openapi.yaml](./api/openapi.yaml).

Ключові операції:
- `POST /api/v1/invoices` — реалізує [SRS-FUN-02](./srs.md#srs-fun-02).
- `GET /api/v1/invoices/{invoice_id}` та `POST /api/v1/invoices/{invoice_id}/confirm` — реалізують [SRS-FUN-03](./srs.md#srs-fun-03) та [SRS-FUN-05](./srs.md#srs-fun-05).
- Схема безпеки `bearerAuth` (JWT, OAuth2/OIDC) реалізує [SRS-NFR-SEC-01](./srs.md#srs-nfr-sec-01) / [SRS-NFR-SEC-02](./srs.md#srs-nfr-sec-02); відповідь `429` відповідає [SRS-NFR-SEC-04](./srs.md#srs-nfr-sec-04).

## 2.6. Моделювання логіки критичних вузлів системи

### Алгоритм 1: Гібридне зіставлення найменувань (HybridMatchingService)

1. **Вхід:** `RawName`, `SupplierId`.
2. `AliasMatch := SELECT FROM PRODUCT_ALIASES WHERE raw_name = RawName AND supplier_id = SupplierId`
3. **Якщо** `AliasMatch ≠ NULL`: `ProductId := AliasMatch.product_id`; `Confidence := 1.0`; → Кінець.
4. **Інакше:** для кожного товару `i` в `Products[1..N]`: `FuzzyScore[i] := trigram_similarity(RawName, Products[i].name)`; `VectorScore[i] := cosine_similarity(embed(RawName), Products[i].embedding)`; `CombinedScore[i] := 0.4 × FuzzyScore[i] + 0.6 × VectorScore[i]`
5. `BestIndex := argmax(CombinedScore[i])`, `N > 0`
6. **Якщо** `N = 0` **OR** `CombinedScore[BestIndex] < Threshold_low` (= 0.5): `MatchedProductId := NULL` **AND** `Confidence := 0`; позначити "unmatched" → Кінець.
7. **Інакше якщо** `CombinedScore[BestIndex] ≥ Threshold_high` (= 0.85) **AND** `BestIndex ≠ NULL`: `MatchedProductId := Products[BestIndex].id`; auto-прив'язка → Кінець.
8. **Інакше:** `MatchedProductId := Products[BestIndex].id`; позначити "потребує ручної перевірки" → Кінець.

```mermaid
graph TD
    A([Початок]) --> B[/Вхід: RawName, SupplierId/]
    B --> C["AliasMatch := SELECT PRODUCT_ALIASES WHERE raw_name = RawName AND supplier_id = SupplierId"]
    C --> D{AliasMatch ≠ NULL?}
    D -->|Так| E["ProductId := AliasMatch.product_id; Confidence := 1.0"]
    E --> Z([Кінець])
    D -->|Ні| F["FuzzyScore[i] := trigram(RawName, Products[i].name); VectorScore[i] := cosine(embed(RawName), Products[i].embedding); CombinedScore[i] := 0.4×FuzzyScore[i] + 0.6×VectorScore[i]"]
    F --> G["BestIndex := argmax(CombinedScore[i])"]
    G --> H{"N = 0 OR CombinedScore[BestIndex] < 0.5?"}
    H -->|Так| I["MatchedProductId := NULL AND Confidence := 0"]
    I --> Z
    H -->|Ні| J{"CombinedScore[BestIndex] ≥ 0.85?"}
    J -->|Так| K["MatchedProductId := Products[BestIndex].id (auto)"]
    K --> Z
    J -->|Ні| L["MatchedProductId := Products[BestIndex].id (manual review)"]
    L --> Z
```

### Алгоритм 2: Circuit Breaker для LLM Vision API

1. **Вхід:** `Request`. Стан: `State ∈ {CLOSED, OPEN, HALF_OPEN}`, `FailureCount := 0`, `MaxFailures := 5`, `CooldownPeriod := 30s`.
2. **Якщо** `State = OPEN` **AND** `(Now() - LastFailureTime) < CooldownPeriod`: відхилити запит негайно (fail fast) → Кінець.
3. **Якщо** `State = OPEN` **AND** `(Now() - LastFailureTime) ≥ CooldownPeriod`: `State := HALF_OPEN`.
4. `Response := CallLLMApi(Request, Timeout = 10s)`.
5. **Якщо** `Response.success = TRUE`: `FailureCount := 0` **AND** `State := CLOSED`; повернути `Response` → Кінець.
6. **Інакше:** `FailureCount := FailureCount + 1`.
7. **Якщо** `FailureCount ≥ MaxFailures` **OR** `State = HALF_OPEN`: `State := OPEN` **AND** `LastFailureTime := Now()`; повернути помилку → Кінець.
8. **Інакше:** `State` залишається `CLOSED`; повернути помилку → Кінець.

```mermaid
graph TD
    A([Початок]) --> B[/Вхід: Request/]
    B --> C{"State = OPEN AND (Now - LastFailureTime) < CooldownPeriod?"}
    C -->|Так| D["Відхилити запит (fail fast)"]
    D --> Z([Кінець])
    C -->|Ні| E{"State = OPEN AND (Now - LastFailureTime) ≥ CooldownPeriod?"}
    E -->|Так| F["State := HALF_OPEN"]
    F --> G
    E -->|Ні| G["Response := CallLLMApi(Request, Timeout=10s)"]
    G --> H{Response.success = TRUE?}
    H -->|Так| I["FailureCount := 0 AND State := CLOSED"]
    I --> Z
    H -->|Ні| J["FailureCount := FailureCount + 1"]
    J --> K{"FailureCount ≥ MaxFailures OR State = HALF_OPEN?"}
    K -->|Так| L["State := OPEN AND LastFailureTime := Now()"]
    L --> Z
    K -->|Ні| M["Повернути помилку, State := CLOSED"]
    M --> Z
```

### Алгоритм 3: Ідемпотентне застосування руху товару (Idempotent Stock Application)

1. **Вхід:** `Task` (`IdempotencyKey`, `ProductId`, `InvoiceItemId`, `QuantityDelta`, `MovementType`). `RetryCount := 0`, `MaxRetries := 3`.
2. `Existing := SELECT FROM STOCK_MOVEMENTS WHERE idempotency_key = Task.IdempotencyKey`.
3. **Якщо** `Existing ≠ NULL`: повернути `Existing` (задача вже оброблена) → Кінець.
4. `CurrentVersion := Products[Task.ProductId].version`.
5. `RowsAffected := UPDATE Products SET current_stock := current_stock + Task.QuantityDelta, version := CurrentVersion + 1 WHERE id = Task.ProductId AND version = CurrentVersion` **AND** `INSERT INTO STOCK_MOVEMENTS(product_id, invoice_item_id, quantity_delta, movement_type, idempotency_key) VALUES (Task.ProductId, Task.InvoiceItemId, Task.QuantityDelta, Task.MovementType, Task.IdempotencyKey)` в одній транзакції.
6. **Якщо** `RowsAffected = 1`: `COMMIT`; повернути новий запис → Кінець.
7. **Інакше:** `ROLLBACK` **AND** `RetryCount := RetryCount + 1`.
8. **Якщо** `RetryCount < MaxRetries`: повернутися до кроку 4.
9. **Інакше:** повернути помилку `409 Conflict` → Кінець.

```mermaid
graph TD
    A([Початок]) --> B[/Вхід: Task/]
    B --> C["Existing := SELECT STOCK_MOVEMENTS WHERE idempotency_key = Task.IdempotencyKey"]
    C --> D{Existing ≠ NULL?}
    D -->|Так| E["Повернути Existing"]
    E --> Z([Кінець])
    D -->|Ні| F["CurrentVersion := Products[Task.ProductId].version"]
    F --> G["RowsAffected := UPDATE Products SET current_stock..., INSERT STOCK_MOVEMENTS(product_id, invoice_item_id, ...)"]
    G --> H{RowsAffected = 1?}
    H -->|Так| I["COMMIT; повернути новий STOCK_MOVEMENTS"]
    I --> Z
    H -->|Ні| J["ROLLBACK AND RetryCount := RetryCount + 1"]
    J --> K{RetryCount < MaxRetries?}
    K -->|Так| F
    K -->|Ні| L["Повернути помилку 409 Conflict"]
    L --> Z
```

**Трасування вимог:** Алгоритм 1 реалізує [SRS-FUN-04](./srs.md#srs-fun-04); Алгоритм 2 реалізує [SRS-NFR-REL-02](./srs.md#srs-nfr-rel-02) та компонент `CircuitBreakerAdapter` (підрозділ 2.2); Алгоритм 3 реалізує [SRS-FUN-06](./srs.md#srs-fun-06) та патерн Idempotent Consumer, узгоджено з полем `idempotency_key` схеми `STOCK_MOVEMENTS` (підрозділ 2.4).

## 2.7. Інтеграційний аудит та верифікація цілісності доменів

**Production Readiness Report:**

| Перевірка | Статус |
|---|---|
| Типи даних API ↔ БД узгоджені | ✅ |
| Enum-набори API ↔ БД ідентичні (status) | ✅ |
| Трасування Алгоритм 3 → STOCK_MOVEMENTS.invoice_item_id | ✅ (виправлено — додано InvoiceItemId у Task) |
| Security schemes API ↔ NFR вимоги | ✅ (bearerAuth ↔ SRS-NFR-SEC-01/02) |
| Ідемпотентність алгоритму ↔ поле idempotency_key схеми | ✅ |
| Циклічні залежності в ERD | Відсутні |

**Висновок:** після усунення єдиного виявленого показстоппера (відсутність `InvoiceItemId` у вхідних даних Алгоритму 3) специфікації Розділу 2 (моделі даних, API-контракт, алгоритми) повністю узгоджені між собою та з SRS. Архітектура готова до передачі в розробку (Розділ 3).
