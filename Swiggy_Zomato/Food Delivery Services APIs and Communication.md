# 🍔 Food Delivery System: Detailed Design of Services, APIs & Communication

> Zomato / Swiggy style. Continues the blueprint and the notebook: every service, what it owns, its APIs (with request/response), the events it publishes and consumes, and how services talk to each other.

---

## Contents

1. [Service map](#1-service-map)
2. [Communication rules (sync vs async)](#2-communication-rules)
3. [API conventions](#3-api-conventions)
4. [Service-by-service design](#4-service-by-service-design)
5. [Event catalog (Kafka topics & schemas)](#5-event-catalog)
6. [Key flows as sequence diagrams](#6-key-flows)
7. [Resilience: timeouts, retries, saga, outbox](#7-resilience)
8. [Communication matrix](#8-communication-matrix)
9. [Interview checklist](#9-interview-checklist)

---

## 1. Service map

```mermaid
flowchart LR
  subgraph Clients
    CA[📱 Customer app]
    RA[🏪 Restaurant app]
    DA[🛵 Partner app]
    AA[🛠️ Admin console]
  end

  subgraph Edge
    GW[🚪 API gateways<br/>auth · rate limit · routing]
  end

  subgraph Core["Core services"]
    US[👤 User]
    AU[🔐 Auth]
    RS[🏪 Restaurant]
    CS[📋 Catalog]
    SS[🔍 Search]
    CT[🛒 Cart]
    PR[🏷️ Pricing]
    OS[🧾 Order]
    PS[💳 Payment]
    DS[🛵 Dispatch]
    LS[📍 Location]
    TS[📡 Tracking]
    NS[🔔 Notification]
    RV[⭐ Review]
    RC[✨ Recommendation]
  end

  K[(📨 Kafka)]

  CA & RA & DA & AA --> GW
  GW --> US & AU & RS & CS & SS & CT & OS & PS & DS & LS & TS & RV & RC
  CT -- gRPC quote --> PR
  OS -- gRPC validate --> CS
  OS -- gRPC quote --> PR
  OS -- gRPC charge --> PS
  OS & PS & CS & DS & LS --> K
  K --> DS & NS & TS & SS & RC & RV

  classDef core fill:#e8f1ff,stroke:#4a7fd6
  classDef bus fill:#fff1cc,stroke:#d99a00
  class US,AU,RS,CS,SS,CT,PR,OS,PS,DS,LS,TS,NS,RV,RC core
  class K bus
```

**Reading the map:** solid arrows from the gateway are client calls (REST). Labelled arrows between services are **synchronous gRPC** calls, used only where the caller cannot continue without the answer. Everything else goes through **Kafka**.

### Service ownership at a glance

| # | Service | Owns (database) | Main job | Talks sync to | Publishes | Consumes |
|---|---|---|---|---|---|---|
| 1 | 🔐 Auth | Redis (OTP, sessions) | OTP login, JWT issue/refresh | User | `user.logged_in` | — |
| 2 | 👤 User | Postgres `users`, `addresses` | Profiles, addresses, preferences | — | `user.created` | — |
| 3 | 🏪 Restaurant | Postgres `restaurants` | Onboarding, KYC, timings, open/closed | — | `restaurant.approved`, `restaurant.status_changed` | — |
| 4 | 📋 Catalog | Postgres `menu_items`; Redis stock | Menus, items, stock, approval | Pricing | `menu.changed` (CDC), `stock.changed` | `price.changed` |
| 5 | 🔍 Search | Elasticsearch; Redis H3 cells | Feed, search, autocomplete | — | — | `menu.changed`, `restaurant.*` |
| 6 | 🛒 Cart | Redis (24 h TTL) | Cart CRUD, live total | Pricing, Catalog | — | — |
| 7 | 🏷️ Pricing | Postgres rules (versioned) | Fees, surge, coupons, taxes | — | `price.changed` | `weather.alert`, `demand.surge` |
| 8 | 🧾 Order | Postgres `orders`, `outbox` | Order state machine, saga owner | Catalog, Pricing, Payment | `order.*` | `payment.*`, `dispatch.*`, `delivery.*` |
| 9 | 💳 Payment | Postgres (PCI zone) | Charge, refund, PSP webhooks | PSP (external) | `payment.succeeded/failed/refunded` | `order.cancelled` |
| 10 | 🛵 Dispatch | Postgres `assignments` | Match riders to orders | Location (read) | `dispatch.assigned`, `dispatch.failed` | `order.accepted` |
| 11 | 📍 Location | Redis GEO + heartbeat TTL | Ingest GPS, nearby search | — | `location.ping`, `partner.offline` | — |
| 12 | 📡 Tracking | none (stateless) + Redis pub/sub | WebSocket push to customers | — | — | `location.ping`, `order.*` |
| 13 | 🔔 Notification | Cassandra log | Push, SMS, email, OTP | Providers (external) | — | almost every topic |
| 14 | ⭐ Review | MongoDB | Ratings, reviews | — | `review.created` | `order.delivered` |
| 15 | ✨ Recommendation | ClickHouse + Elasticsearch | Personalised feed | — | — | `user.activity`, `order.delivered` |

> 💡 **Rule:** a service only reads and writes **its own** database. If it needs another service's data, it either calls that service's API or keeps a local copy built from that service's events.

---

## 2. Communication rules

```mermaid
flowchart TD
  Q{Does the caller need<br/>the answer right now<br/>to continue?}
  Q -- Yes --> S{Is it client-facing<br/>or service-to-service?}
  S -- Client → backend --> REST[REST/JSON over HTTPS<br/>via API gateway]
  S -- Service → service --> GRPC[gRPC + protobuf<br/>timeout + retry + circuit breaker]
  Q -- No --> A{Does one consumer do it once,<br/>or do many consumers react?}
  A -- One task, once --> MQ[Task queue: RabbitMQ / SQS<br/>refunds, emails, retries]
  A -- Many react / replay --> KF[Kafka topic<br/>order events, GPS, CDC]
  Q -- Server must push --> WS[WebSocket<br/>live tracking, new-order alert]
```

| Style | Used for | Why | Examples |
|---|---|---|---|
| **REST/JSON** | Apps → gateway → services | Universal, cacheable, easy to debug | `GET /feed`, `POST /orders` |
| **gRPC** | Service → service on the critical path | Fast binary format, strict contracts, streaming | Order → Pricing `Quote()`, Order → Payment `Charge()` |
| **Kafka** | Domain events, high-volume streams | Durable, replayable, many independent consumers | `order.paid`, `location.ping`, `menu.changed` |
| **Task queue (SQS/RabbitMQ)** | One-off jobs with retries + dead-letter queue | Exactly one worker, per-message retry | send SMS, process refund, PSP webhook retry |
| **WebSocket** | Server → client push | Instant, one connection instead of polling | rider location, "new order" on restaurant tablet |
| **Webhook (inbound)** | External system → us | PSP tells us the payment result | `POST /webhooks/psp` |

**Golden rules**
1. **Keep sync chains short:** at most 2 hops on any user request (gateway → Order → Payment). Longer chains multiply latency and failure.
2. **Commands are sync, facts are async.** "Charge ₹450" is a command (gRPC). "Order paid" is a fact (Kafka event).
3. **Every async consumer is idempotent:** it may see the same event twice.
4. **Events are past tense** (`order.paid`, never `pay.order`).

---

## 3. API conventions

| Concern | Convention |
|---|---|
| Base URL | `https://api.example.com/v1/...` (version in the path) |
| Auth | `Authorization: Bearer <JWT>`; the gateway verifies it and forwards `X-User-Id`, `X-Role` |
| Idempotency | `Idempotency-Key: <uuid>` **required** on `POST /orders`, `POST /payments`, `POST /refunds` |
| Tracing | `X-Request-Id` generated at the gateway, passed through every call and event |
| Money | Integer **paise** (`24900` = ₹249.00), plus `currency: "INR"` |
| Time | ISO-8601 UTC: `2026-12-27T14:05:00Z` |
| Pagination | Cursor based: `?limit=20&cursor=eyJpZCI6...`, response has `next_cursor` |
| Errors | One shape everywhere (below), proper HTTP codes |
| Rate limits | `429 Too Many Requests` + `Retry-After` header |

**Standard error body**
```json
{
  "error": {
    "code": "ITEM_OUT_OF_STOCK",
    "message": "Butter Chicken is no longer available",
    "details": {"item_id": "I123"},
    "request_id": "req_9f2c1a"
  }
}
```

| HTTP | When |
|---|---|
| 200 / 201 | Success / created |
| 400 | Bad input |
| 401 / 403 | Not logged in / not allowed |
| 404 | Not found |
| 409 | Conflict: price changed, item out of stock, order already cancelled |
| 422 | Valid JSON but breaks a rule (e.g. coupon not applicable) |
| 429 | Rate limited |
| 503 | Dependency down; client may retry with backoff |

---

## 4. Service-by-service design

Each service below has: **responsibility · data · APIs · events · dependencies · scaling notes**.

### 4.1 🔐 Auth service

**Responsibility:** phone + OTP login, issue short-lived access tokens (15 min) and refresh tokens (30 days).
**Data:** Redis `otp:{phone}` (TTL 5 min, max 5 attempts), `refresh:{token_id}`.

| Method | Path | Purpose |
|---|---|---|
| POST | `/v1/auth/otp` | Send OTP |
| POST | `/v1/auth/verify` | Verify OTP, get tokens |
| POST | `/v1/auth/refresh` | New access token |
| POST | `/v1/auth/logout` | Revoke refresh token |

```http
POST /v1/auth/verify
{ "phone": "+919876543210", "otp": "482913" }

200 OK
{ "access_token": "eyJ...", "expires_in": 900, "refresh_token": "rt_7Hk...", "user_id": "U1001", "is_new_user": false }
```
**Calls:** User (create user if new) · Notification via urgent queue (send OTP).
**Scaling:** stateless; Redis holds state. Rate-limit OTP to 3 per phone per 10 min to stop SMS abuse.

---

### 4.2 👤 User service

**Data (Postgres):**
```sql
users(id PK, phone UNIQUE, name, email, created_at)
addresses(id PK, user_id FK, label, line1, lat, lon, h3_cell, is_default)
```

| Method | Path | Purpose |
|---|---|---|
| GET | `/v1/users/me` | Profile |
| PATCH | `/v1/users/me` | Update profile |
| GET / POST | `/v1/users/me/addresses` | List / add address |
| PUT | `/v1/users/me/preferences` | Notification opt-outs, veg-only |

**Publishes:** `user.created`. **Scaling:** read-heavy; cache profile in Redis for 10 min.

---

### 4.3 🏪 Restaurant service

**Responsibility:** onboarding, KYC documents (FSSAI, GST), admin approval, timings, open / closed / busy.

```sql
restaurants(id PK, owner_id, name, lat, lon, h3_cell, cuisines[], delivery_radius_km,
            avg_prep_min, status /* PENDING|APPROVED|LIVE|SUSPENDED */, is_open, updated_at)
```

| Method | Path | Who | Purpose |
|---|---|---|---|
| POST | `/v1/restaurants` | owner | Register |
| POST | `/v1/restaurants/{id}/documents` | owner | Upload KYC |
| POST | `/v1/admin/restaurants/{id}/approve` | admin | Approve |
| PATCH | `/v1/restaurants/{id}/status` | owner | `{"is_open": false}` or `{"busy": true}` |
| GET | `/v1/restaurants/{id}` | anyone | Details |

**Publishes:** `restaurant.approved`, `restaurant.status_changed` (Search drops closed restaurants from the feed within seconds).

---

### 4.4 📋 Catalog service

**Responsibility:** menus, items, prices shown, stock; approval before publishing.

```sql
menu_items(id PK, restaurant_id FK, category, name, description, price_paise,
           is_veg, image_url, approval /* DRAFT|APPROVED|REJECTED */, version, updated_at)
```
Redis: `stock:{restaurant_id}` → hash of `item_id → 0/1` (instant out-of-stock).

| Method | Path | Purpose |
|---|---|---|
| GET | `/v1/restaurants/{id}/menu` | Menu (served from Redis cache, version key) |
| POST | `/v1/restaurants/{id}/items` | Add item (DRAFT) |
| PUT | `/v1/items/{item_id}` | Edit item |
| PATCH | `/v1/items/{item_id}/stock` | `{"in_stock": false}` → Redis instantly + DB |
| POST | `/v1/admin/items/{item_id}/approve` | Approve |

**gRPC (internal)**
```protobuf
service Catalog {
  rpc ValidateItems(ValidateRequest) returns (ValidateResponse); // used by Order at checkout
}
message ValidateRequest { string restaurant_id = 1; repeated LineItem items = 2; }
message ValidateResponse { bool ok = 1; repeated string out_of_stock = 2; repeated PriceLine prices = 3; }
```
**Publishes:** `menu.changed` via **CDC (Debezium)** from Postgres, `stock.changed`. **Consumes:** `price.changed`.

---

### 4.5 🔍 Search & feed service

**Responsibility:** home feed, search, autocomplete. Read-only; built entirely from other services' events.

| Method | Path | Purpose |
|---|---|---|
| GET | `/v1/feed?lat=28.57&lon=77.32&cursor=` | Personalised home feed |
| GET | `/v1/search?q=biryani&lat=&lon=` | Restaurants + dishes (typo tolerant) |
| GET | `/v1/search/suggest?prefix=bir` | Autocomplete |

```json
GET /v1/search?q=biryni&lat=28.57&lon=77.32
{
  "results": [
    {"type": "restaurant", "id": "R12", "name": "Biryani Blues", "eta_min": 28, "rating": 4.3, "is_open": true},
    {"type": "dish", "id": "I88", "name": "Chicken Biryani", "restaurant_id": "R12", "price_paise": 29900}
  ],
  "next_cursor": null
}
```
**Flow:** user location → H3 cell → Redis candidate set → live filter (open, in stock) → ranker (Recommendation) → top 20.
**Consumes:** `menu.changed`, `stock.changed`, `restaurant.status_changed`, `price.changed`.
**Scaling:** the biggest read load (~35k/s at peak). Elasticsearch replicas + Redis cache; fall back to "popular in this cell" if the ranker is slow.

---

### 4.6 🛒 Cart service

**Data:** Redis `cart:{user_id}`, TTL 24 h. A cart holds items from **one restaurant only**.
```json
{ "restaurant_id": "R12", "items": [{"item_id": "I88", "qty": 2}], "coupon": "FEAST50", "updated_at": "..." }
```

| Method | Path | Purpose |
|---|---|---|
| GET | `/v1/cart` | Cart + live bill |
| POST | `/v1/cart/items` | Add `{item_id, qty}` (409 if from another restaurant) |
| PATCH | `/v1/cart/items/{item_id}` | Change qty |
| POST | `/v1/cart/coupon` | Apply coupon |
| DELETE | `/v1/cart` | Clear |

**Calls (gRPC):** Pricing `Quote()` for the bill; Catalog `ValidateItems()` on add.
**Response bill:**
```json
{ "items_total": 59800, "packaging": 2000, "delivery_fee": 3000, "surge": 2000,
  "discount": -10000, "gst": 3690, "payable": 60490, "quote_id": "Q77", "quote_expires_at": "...+10min" }
```

---

### 4.7 🏷️ Pricing service

**Responsibility:** turn rules into a bill. Rules are versioned so every order can be audited.

```json
{ "rule_id": "RAIN_SURGE", "when": {"weather": "rain", "zone": "noida-62"},
  "then": {"delivery_fee_add": 2000}, "priority": 10, "version": 7, "active": true }
```

**gRPC**
```protobuf
service Pricing {
  rpc Quote(QuoteRequest) returns (Quote);       // Cart, Order
  rpc ValidateCoupon(CouponRequest) returns (CouponResult);
}
message Quote { string quote_id = 1; int64 payable_paise = 2; repeated Line lines = 3; int32 rule_version = 4; int64 expires_at = 5; }
```
| Method | Path | Who | Purpose |
|---|---|---|---|
| PUT | `/v1/admin/pricing-rules/{id}` | admin | Create / edit rule (new version) |
| GET | `/v1/coupons?restaurant_id=` | customer | Offers |

**Consumes:** `weather.alert`, `demand.surge`. **Publishes:** `price.changed`.
**Scaling:** rules cached in memory, refreshed on change; `Quote()` must answer in < 20 ms.

---

### 4.8 🧾 Order service (saga owner)

**Responsibility:** the order state machine. It **owns the saga** that coordinates Catalog, Pricing, Payment, Restaurant and Dispatch.

```sql
orders(id PK, user_id, restaurant_id, status, payable_paise, quote_id, rule_version,
       address_id, idempotency_key UNIQUE, version, created_at, updated_at)
order_items(order_id FK, item_id, name, qty, price_paise)
order_events(order_id, from_status, to_status, at, reason)          -- audit trail
outbox(id PK, aggregate_id, event_type, payload JSONB, created_at, published_at)
```

**State machine**
```mermaid
stateDiagram-v2
  [*] --> CREATED: POST /orders
  CREATED --> PAYMENT_PENDING: quote locked
  PAYMENT_PENDING --> PAID: payment.succeeded
  PAYMENT_PENDING --> CANCELLED: payment.failed / timeout 15 min
  PAID --> ACCEPTED: restaurant accepts
  PAID --> CANCELLED: restaurant rejects → refund
  ACCEPTED --> PREPARING
  PREPARING --> READY: food ready
  ACCEPTED --> RIDER_ASSIGNED: dispatch.assigned
  READY --> PICKED_UP: rider picks up
  RIDER_ASSIGNED --> PICKED_UP
  PICKED_UP --> DELIVERED: OTP / photo proof
  DELIVERED --> [*]
  CANCELLED --> [*]
```

| Method | Path | Who | Purpose |
|---|---|---|---|
| POST | `/v1/orders` | customer | Place order (**Idempotency-Key required**) |
| GET | `/v1/orders/{id}` | customer | Status (served from read model) |
| GET | `/v1/orders?cursor=` | customer | History |
| POST | `/v1/orders/{id}/cancel` | customer | Cancel (allowed before PREPARING) |
| POST | `/v1/restaurant/orders/{id}/accept` | restaurant | Accept + prep time |
| POST | `/v1/restaurant/orders/{id}/reject` | restaurant | Reject with reason |
| POST | `/v1/restaurant/orders/{id}/ready` | restaurant | Food ready |
| POST | `/v1/partner/orders/{id}/pickup` | rider | Picked up (checks assignment version) |
| POST | `/v1/partner/orders/{id}/deliver` | rider | Delivered with customer OTP |

```http
POST /v1/orders
Idempotency-Key: 7d2f6c1e-8b9a-4f1e-a3b2-5c0d9e8f7a61
{ "cart_snapshot_id": "C55", "address_id": "A9", "quote_id": "Q77", "payment_method": "UPI" }

201 Created
{ "order_id": "O981", "status": "PAYMENT_PENDING", "payable_paise": 60490,
  "payment": {"payment_id": "P501", "upi_intent": "upi://pay?pa=...", "expires_at": "...+15min"} }
```
**Same key sent again → same `201` body, no new order.**

**Calls (gRPC):** Catalog `ValidateItems` → Pricing `Quote` (check `quote_id` still valid) → Payment `CreatePayment`.
**Publishes (via outbox):** `order.created`, `order.paid`, `order.accepted`, `order.ready`, `order.picked_up`, `order.delivered`, `order.cancelled`.
**Consumes:** `payment.succeeded`, `payment.failed`, `payment.refunded`, `dispatch.assigned`, `dispatch.failed`.
**Scaling:** shard Postgres by city; reads go to Elasticsearch via the `order.*` stream (CQRS).

---

### 4.9 💳 Payment service (PCI-DSS zone)

**Responsibility:** create payment intents, take PSP webhooks, refunds. Never stores raw card numbers (the PSP tokenises them).

```sql
payments(id PK, order_id UNIQUE, amount_paise, method, status /* CREATED|AUTHORIZED|SUCCEEDED|FAILED|REFUNDED */,
         psp, psp_ref, idempotency_key UNIQUE, created_at)
refunds(id PK, payment_id FK, amount_paise, status, psp_ref, reason)
```

**gRPC**
```protobuf
service Payment {
  rpc CreatePayment(CreatePaymentRequest) returns (PaymentIntent);  // called by Order
  rpc Refund(RefundRequest) returns (RefundResult);
}
```
| Method | Path | Purpose |
|---|---|---|
| POST | `/v1/webhooks/psp` | PSP result (signature verified, idempotent on `psp_ref`) |
| GET | `/v1/payments/{id}` | Status (app polls if the webhook is late) |

**Publishes:** `payment.succeeded`, `payment.failed`, `payment.refunded`. **Consumes:** `order.cancelled` → refund if already paid.
**Safety:** a reconciliation job compares our `payments` table with the PSP's settlement report every hour and fixes mismatches.

---

### 4.10 📍 Location service

**Responsibility:** ingest rider GPS (~75k/s), answer "free riders near X".

| Method | Path | Purpose |
|---|---|---|
| POST | `/v1/partner/location` | Batch of pings (app buffers when offline) |
| POST | `/v1/partner/status` | `{"online": true}` |

```json
POST /v1/partner/location
{ "pings": [ {"lat": 28.5701, "lon": 77.3204, "speed": 6.2, "ts": "2026-12-27T14:05:01Z"},
             {"lat": 28.5706, "lon": 77.3211, "speed": 6.0, "ts": "2026-12-27T14:05:05Z"} ] }
```
**Writes:** Redis `GEOADD riders:free <lon> <lat> D42`, `SET alive:D42 1 EX 30` (heartbeat).
**gRPC:** `NearbyRiders(lat, lon, radius_km, limit)` → used by Dispatch.
**Publishes:** `location.ping` (keyed by rider id), `partner.offline` (heartbeat expired).
**Scaling:** stateless ingest pods behind the gateway; Kafka partitions by rider id; Redis cluster sharded by city.

---

### 4.11 🛵 Dispatch service

**Responsibility:** assign the best rider. Runs a **matching round every 10–30 s per zone**.

```sql
assignments(id PK, order_id, rider_id, version, status /* OFFERED|ACCEPTED|EXPIRED|CANCELLED */, offered_at, accepted_at)
```

| Method | Path | Who | Purpose |
|---|---|---|---|
| POST | `/v1/partner/jobs/{id}/accept` | rider | Accept offer (30 s to respond) |
| POST | `/v1/partner/jobs/{id}/decline` | rider | Decline → back to next round |
| GET | `/v1/partner/jobs/current` | rider | Active job |

**Round:** collect waiting orders → `NearbyRiders()` → cost = ETA model (rider → restaurant) vs food-ready time → Hungarian matching → offer.
**Consumes:** `order.accepted` (start looking when the restaurant accepts), `partner.offline` (reassign if needed).
**Publishes:** `dispatch.assigned` `{order_id, rider_id, version}`, `dispatch.failed` (no rider after N rounds → Order cancels + refunds).
**Fencing:** every assignment has a `version`; pickup/deliver calls with an old version get `409`.

---

### 4.12 📡 Tracking service

**Responsibility:** push live rider location and order status to the customer.

| Method | Path | Purpose |
|---|---|---|
| WS | `/v1/orders/{id}/track` | Live stream (JWT checked on connect) |

**Server → client messages**
```json
{"type": "location", "lat": 28.5706, "lon": 77.3211, "heading": 90, "ts": "..."}
{"type": "status", "status": "PICKED_UP", "eta_min": 12}
{"type": "stale", "last_seen_sec": 95}
```
**How:** consumes `location.ping` + `order.*` → publishes to Redis channel `order:{id}` → the WebSocket pod holding that customer's connection pushes it. Pods are stateless; on reconnect the client first gets the latest position.

---

### 4.13 🔔 Notification service

**Responsibility:** turn events into messages on the right channel and lane.

| Event consumed | Who gets it | Channel | Lane |
|---|---|---|---|
| OTP request | customer | SMS | ⚡ urgent (direct) |
| `order.paid` | restaurant | push to tablet + ring | urgent |
| `order.accepted` | customer | push | normal |
| `dispatch.assigned` | customer, rider | push | normal |
| `order.delivered` | customer | push + email invoice | normal |
| `payment.refunded` | customer | push + SMS | normal |
| promo campaign | customers | push | 🐢 bulk |

**Internal API:** `POST /internal/notify {user_id, template, data, priority}`.
**Data:** Cassandra `notifications(user_id, sent_at, template, channel, status, provider_ref)`.
**Reliability:** separate queues per lane, 3 retries with backoff, then dead-letter queue; de-duplicate by `event_id`; check user opt-outs before sending.

---

### 4.14 ⭐ Review service

| Method | Path | Purpose |
|---|---|---|
| POST | `/v1/orders/{id}/review` | Rate food + rider (only after `DELIVERED`) |
| GET | `/v1/restaurants/{id}/reviews?cursor=` | List |

**Data (MongoDB):** `{order_id, user_id, restaurant_id, food_rating, rider_rating, text, photos[], tags[]}`.
**Consumes:** `order.delivered` (unlocks review, schedules a reminder). **Publishes:** `review.created` (updates restaurant rating in Search).

---

### 4.15 ✨ Recommendation service

| Method | Path | Purpose |
|---|---|---|
| gRPC | `Rank(user_id, candidate_ids[])` | Called by Search for the feed |
| GET | `/v1/recos/similar?item_id=` | "You may also like" |

**Consumes:** `user.activity`, `order.delivered`, `review.created` → Spark pipeline → ClickHouse (history) + Elasticsearch (precomputed results).
**Fallback:** if `Rank()` takes > 50 ms, Search uses "popular in this cell".

---

## 5. Event catalog

**Topic naming:** `<domain>.<event>` in past tense. **Partition key:** the entity id (so events for one order stay in order).

| Topic | Key | Producer | Consumers | Partitions* |
|---|---|---|---|---|
| `order.events` (`order.created/paid/accepted/ready/picked_up/delivered/cancelled`) | `order_id` | Order (outbox) | Dispatch, Notification, Tracking, Search (read model), Review, Recommendation, Analytics | 48 |
| `payment.events` | `order_id` | Payment | Order, Notification, Analytics | 24 |
| `dispatch.events` (`assigned`, `failed`) | `order_id` | Dispatch | Order, Notification, Tracking | 24 |
| `location.ping` | `rider_id` | Location | Tracking, ETA features, data lake | 96 |
| `partner.status` (`online`, `offline`) | `rider_id` | Location | Dispatch | 12 |
| `menu.changed` (CDC) | `restaurant_id` | Debezium | Search, Cart cache, Recommendation | 24 |
| `stock.changed` | `restaurant_id` | Catalog | Search | 12 |
| `restaurant.events` | `restaurant_id` | Restaurant | Search, Notification | 12 |
| `price.changed` | `restaurant_id` | Pricing | Catalog, Search | 12 |
| `user.activity` | `user_id` | Gateway / apps | Recommendation, data lake | 48 |

\* Practice sizing: partitions ≥ peak consumer pods; `location.ping` gets the most because it carries ~75k msgs/s.

**Standard event envelope**
```json
{
  "event_id": "evt_01HQ8Z...",
  "event_type": "order.paid",
  "occurred_at": "2026-12-27T14:05:09Z",
  "producer": "order-service",
  "schema_version": 2,
  "trace_id": "req_9f2c1a",
  "key": "O981",
  "data": {
    "order_id": "O981",
    "user_id": "U1001",
    "restaurant_id": "R12",
    "payable_paise": 60490,
    "items": [{"item_id": "I88", "qty": 2}],
    "delivery": {"lat": 28.5812, "lon": 77.3301}
  }
}
```
- **Schema registry** (Avro/Protobuf): new fields must be optional, so old consumers keep working.
- **Retention:** 7 days for business events (replay a broken consumer), 24 h for `location.ping` (history goes to the data lake).
- **Delivery:** at-least-once. Consumers store processed `event_id`s (or use the order `version`) to ignore duplicates.

---

## 6. Key flows

### 6.1 Place order and pay

```mermaid
sequenceDiagram
  autonumber
  participant App as 📱 Customer app
  participant GW as 🚪 Gateway
  participant O as 🧾 Order
  participant C as 📋 Catalog
  participant P as 🏷️ Pricing
  participant Pay as 💳 Payment
  participant PSP as 🏦 PSP
  participant K as 📨 Kafka

  App->>GW: POST /orders (Idempotency-Key)
  GW->>O: forward + X-User-Id
  O->>O: key seen before? → return saved response
  O->>C: gRPC ValidateItems
  C-->>O: ok (all in stock)
  O->>P: gRPC Quote(quote_id)
  P-->>O: still valid, ₹604.90
  O->>O: TX: insert order PAYMENT_PENDING + outbox row
  O->>Pay: gRPC CreatePayment(order_id, amount, key)
  Pay->>PSP: create intent
  PSP-->>Pay: intent + UPI link
  Pay-->>O: payment_id, upi_intent
  O-->>App: 201 {order_id, upi_intent}
  App->>PSP: user approves in UPI app
  PSP->>Pay: webhook SUCCESS (signed)
  Pay->>K: payment.succeeded
  K->>O: consume
  O->>O: TX: status PAID + outbox order.paid
  O->>K: relay publishes order.paid
  K-->>App: (via Notification/Tracking) "Order placed!"
```

**Why this order of steps?** Validation and pricing happen *before* writing, so we never create an order we can't fulfil. The order row and the outbox row are written in **one transaction**, so the event can never be lost. Payment success arrives **asynchronously** (webhook), because UPI approval can take a minute.

### 6.2 Restaurant accepts → rider assigned

```mermaid
sequenceDiagram
  autonumber
  participant K as 📨 Kafka
  participant N as 🔔 Notification
  participant R as 🏪 Restaurant tablet
  participant O as 🧾 Order
  participant D as 🛵 Dispatch
  participant L as 📍 Location
  participant Rider as 🛵 Rider app

  K->>N: order.paid
  N->>R: push + ring "New order O981"
  R->>O: POST /restaurant/orders/O981/accept {prep_min: 15}
  O->>K: order.accepted (outbox)
  K->>D: consume → add to zone queue
  loop every 10–30 s per zone
    D->>L: gRPC NearbyRiders(restaurant, 3 km)
    L-->>D: free riders + positions
    D->>D: cost matrix (ETA vs food-ready) → Hungarian match
  end
  D->>Rider: offer job (version 1, 30 s to accept)
  Rider->>D: POST /partner/jobs/J7/accept
  D->>K: dispatch.assigned {order, rider, version 1}
  K->>O: status RIDER_ASSIGNED
  K->>N: notify customer "Rahul is on the way"
```

### 6.3 Live tracking

```mermaid
sequenceDiagram
  participant Rider as 🛵 Rider app
  participant L as 📍 Location
  participant K as 📨 Kafka
  participant T as 📡 Tracking
  participant RP as ⚡ Redis pub/sub
  participant WS as 🔌 WebSocket pod
  participant App as 📱 Customer app

  App->>WS: WS connect /orders/O981/track (JWT)
  WS->>RP: SUBSCRIBE order:O981
  loop every 4 s
    Rider->>L: POST /partner/location
    L->>L: GEOADD + refresh heartbeat
    L->>K: location.ping (key D42)
    K->>T: consume (active orders only)
    T->>RP: PUBLISH order:O981 {lat, lon, eta}
    RP->>WS: message
    WS->>App: push location
  end
```

### 6.4 Failure: no rider found → cancel and refund (saga compensation)

```mermaid
sequenceDiagram
  autonumber
  participant D as 🛵 Dispatch
  participant K as 📨 Kafka
  participant O as 🧾 Order
  participant Pay as 💳 Payment
  participant PSP as 🏦 PSP
  participant N as 🔔 Notification

  D->>D: 6 rounds (≈3 min), no rider
  D->>K: dispatch.failed {order_id, reason: NO_RIDER}
  K->>O: consume
  O->>O: TX: status CANCELLED + outbox order.cancelled
  O->>K: order.cancelled
  K->>Pay: consume → Refund(order_id) (idempotent)
  Pay->>PSP: refund
  PSP-->>Pay: refund accepted
  Pay->>K: payment.refunded
  K->>N: notify customer "Refund of ₹604.90 started"
  K->>N: notify restaurant "Order O981 cancelled"
```

---

## 7. Resilience

| Technique | Where | Setting (practice values) |
|---|---|---|
| **Timeouts** | every gRPC call | Pricing 50 ms, Catalog 100 ms, Payment 2 s |
| **Retries + jitter** | idempotent calls only | 2 retries, exponential backoff 100 → 400 ms |
| **Circuit breaker** | Order → Pricing / Catalog, Search → Ranker | open after 50% errors in 10 s; half-open after 30 s |
| **Bulkheads** | separate thread/connection pools per dependency | one slow dependency can't starve the others |
| **Idempotency keys** | `POST /orders`, `/payments`, refunds, webhooks | stored 24 h with the saved response |
| **Transactional outbox** | Order, Payment | relay polls `outbox` (or CDC) → Kafka; marks `published_at` |
| **Saga (orchestrated)** | Order owns it | compensations: cancel → refund → release stock → notify |
| **Dead-letter queues** | every consumer | after 5 failures; alert + manual replay |
| **Fallbacks** | Search, ETA, Pricing | popular-in-cell, distance/speed ETA, last cached rules |
| **Rate limits** | gateway | per user + per API; stricter on OTP and order creation |
| **Load shedding** | gateway at peak | drop recommendations/analytics calls before orders |

**Outbox relay in one picture**
```mermaid
flowchart LR
  A[🧾 Order service] -- "one DB transaction" --> B[(orders + outbox)]
  B -- "relay polls every 100 ms<br/>or Debezium CDC" --> C[📨 Kafka order.events]
  C --> D[Consumers<br/>dedupe by event_id]
```

---

## 8. Communication matrix

Who talks to whom, and how. (**R** = REST from apps via gateway, **G** = gRPC, **K** = Kafka, **Q** = task queue, **W** = WebSocket, **H** = inbound webhook)

| From ↓ / To → | Catalog | Pricing | Order | Payment | Dispatch | Location | Tracking | Notification | Search |
|---|---|---|---|---|---|---|---|---|---|
| **Apps** | R | — | R | R (status) | R (rider) | R (rider) | W | — | R |
| **Cart** | G | G | — | — | — | — | — | — | — |
| **Order** | G | G | — | G | — | — | K | K | K |
| **Payment** | — | — | K | — | — | — | — | K | — |
| **PSP** | — | — | — | H | — | — | — | — | — |
| **Dispatch** | — | — | K | — | — | G | K | K | — |
| **Location** | — | — | — | — | K | — | K | — | — |
| **Catalog** | — | — | — | — | — | — | — | — | K (CDC) |
| **Notification** | — | — | — | — | — | — | — | Q (lanes) | — |

**Latency budget for `POST /orders` (p99 target 800 ms)**

| Step | Budget |
|---|---|
| Gateway auth + routing | 20 ms |
| Idempotency lookup (Redis) | 5 ms |
| Catalog `ValidateItems` | 60 ms |
| Pricing `Quote` | 30 ms |
| Postgres transaction (order + outbox) | 40 ms |
| Payment `CreatePayment` → PSP | 500 ms |
| Network + serialisation | ~100 ms |

---

## 9. Interview checklist

- [ ] Each service owns **one** database; no shared tables.
- [ ] Sync only where the answer is needed now (**commands**); events for **facts**.
- [ ] Sync chain ≤ 2 hops on the request path.
- [ ] `Idempotency-Key` on order, payment and refund APIs.
- [ ] Order + outbox row in **one transaction**; relay publishes to Kafka.
- [ ] Saga with explicit **compensations** (refund, release stock, notify).
- [ ] Kafka keys chosen so one entity's events stay in order.
- [ ] Consumers are **idempotent** (dedupe on `event_id` / `version`).
- [ ] Timeouts, retries with jitter, circuit breakers, fallbacks named.
- [ ] Fencing token (`version`) on rider assignments.
- [ ] WebSocket for live tracking; heartbeat + "stale" state when a rider goes quiet.

> 🎯 **One-line summary for the interviewer:** *"Clients talk REST to per-role gateways; services make short gRPC calls only on the checkout path; everything else is an event on Kafka, written through an outbox and handled by idempotent consumers, with Order running the saga and its compensations."*
