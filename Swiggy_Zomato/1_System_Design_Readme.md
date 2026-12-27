# 🍔 System Design: Building a Scalable Food Delivery Platform Like Swiggy

> **Learning Objective:** Understand how to design a scalable, distributed food delivery platform using microservices, databases, event-driven architecture and real-time data processing.

---

## 📌 1. Business Problem

Imagine building a food delivery platform like Swiggy or Zomato.

The platform connects four major entities:

- **Customer:** Searches restaurants and places orders.
- **Restaurant:** Manages menus and prepares food.
- **Delivery Partner:** Accepts orders and delivers food.
- **Admin:** Monitors operations, payments and performance.

### Functional Requirements

1. User registration and authentication.
2. Restaurant discovery and food search.
3. Menu management.
4. Cart and checkout.
5. Order placement and cancellation.
6. Payment processing.
7. Delivery partner allocation.
8. Real-time GPS tracking.
9. Notifications.
10. Ratings and reviews.

### Non-Functional Requirements

| Requirement | Description |
|---|---|
| Scalability | Support millions of users |
| Availability | Application should remain operational |
| Low Latency | Search and tracking should be fast |
| Consistency | Orders and payments must be reliable |
| Fault Tolerance | Failures should not bring down the entire system |
| Security | Protect customer and payment information |

---

## 🏗️ 2. High-Level System Architecture

```text
                  CUSTOMER APP
                       |
                  API GATEWAY
                       |
       +---------------+----------------+
       |               |                |
   USER SERVICE   RESTAURANT SERVICE  ORDER SERVICE
       |               |                |
       +---------------+----------------+
                       |
                EVENT STREAMING
                     KAFKA
                       |
       +---------------+----------------+
       |               |                |
   PAYMENT         DELIVERY        NOTIFICATION
   SERVICE         SERVICE           SERVICE
       |               |                |
       +---------------+----------------+
                       |
              DATABASE LAYER
                       |
    +---------+---------+---------+----------+
    |         |         |         |          |
 PostgreSQL Redis  Elasticsearch MongoDB  Cassandra
    |
    +-------------------+
                        |
                 ANALYTICS PIPELINE
                        |
                Spark / Databricks
                        |
                   ClickHouse
                        |
                  BI DASHBOARDS
```

*Note: This is a proposed reference architecture, not a representation of Swiggy's actual internal implementation.*

---

## 🧩 3. Microservices Architecture

Microservices divide a large application into smaller, independently deployable services.

| Service | Responsibility |
|---|---|
| User Service | Registration, login, profiles |
| Restaurant Service | Restaurant information |
| Menu Service | Food items and pricing |
| Search Service | Restaurant and food discovery |
| Order Service | Order lifecycle |
| Payment Service | Payments and refunds |
| Delivery Service | Rider allocation |
| Tracking Service | Real-time location |
| Notification Service | SMS, email and push notifications |
| Recommendation Service | Personalized food recommendations |

### Why Microservices?

- Independent deployment.
- Independent scaling.
- Better separation of responsibilities.
- Technology flexibility.
- Fault isolation.

**Trade-off:** Microservices introduce network failures, distributed transactions, service discovery and operational complexity.

---

## 🗄️ 4. Polyglot Persistence: Why Multiple Databases?

Polyglot Persistence means selecting different databases based on application requirements.

| Database | Purpose | Example |
|---|---|---|
| Redis | In-memory caching | OTP, sessions |
| Elasticsearch | Full-text search | Biryani search |
| MongoDB | Document storage | Flexible menus |
| PostgreSQL | Transactional data | Orders and payments |
| Cassandra | Distributed writes | GPS history |
| ClickHouse | Analytical queries | Sales reporting |

### 4.1 Redis – In-Memory Database

**Problem:** OTP verification requires fast access and automatic expiration.

```bash
SET otp:user101 483921 EX 300
```

Explanation:

- SET: Store a key-value pair.
- otp:user101: Key.
- 483921: OTP value.
- EX 300: Expire after 300 seconds.

**Use Cases:**
- OTP storage.
- Session management.
- Frequently accessed restaurant information.
- Rate limiting.

### 4.2 Elasticsearch – Search Engine

**Problem:** Customers may search using incorrect spellings.

Example:

```text
Customer searches: Chiken Biryani

Actual menu item: Chicken Biryani
```

Elasticsearch supports fuzzy matching and full-text search.

**Key Concepts:**
- Inverted Index.
- Tokenization.
- Analyzers.
- Fuzzy Search.
- Relevance Scoring.

### 4.3 MongoDB – Document Database

Different food items can have different attributes.

```json
{
  "name": "Chicken Biryani",
  "price": 250,
  "spice_level": "High",
  "serves": 1
}
```

```json
{
  "name": "Chocolate Cake",
  "price": 600,
  "eggless": true,
  "custom_message": "Happy Birthday"
}
```

MongoDB supports flexible JSON-like document structures.

### 4.4 PostgreSQL – Transactional Database

**Problem:** Orders and payments require reliable transactions.

```sql
BEGIN;

INSERT INTO orders
(order_id, customer_id, amount)
VALUES ('ORD101', 'C101', 500);

INSERT INTO payments
(order_id, payment_status)
VALUES ('ORD101', 'SUCCESS');

COMMIT;
```

If an operation fails before commit, the transaction can be rolled back.

**Important:** ACID transactions apply within the database transaction. External payment gateways require additional distributed-system patterns such as idempotency and Saga.

### 4.5 Cassandra – Distributed Database

**Problem:** Delivery partners continuously send location updates.

Assume:

- 100,000 delivery partners.
- One location update every five seconds.

Calculation:

```text
100,000 / 5 = 20,000 updates per second
```

Cassandra is designed for distributed, high-throughput workloads.

Example table:

```sql
CREATE TABLE rider_locations (
    rider_id TEXT,
    event_time TIMESTAMP,
    latitude DOUBLE,
    longitude DOUBLE,
    PRIMARY KEY (rider_id, event_time)
);
```

### 4.6 ClickHouse – Analytical Database

Used for analytical workloads such as:

- Daily revenue.
- Restaurant performance.
- Order trends.
- Delivery time analysis.
- Customer behavior.

ClickHouse is a column-oriented OLAP database.

---

## ⚡ 5. Event-Driven Architecture Using Kafka

Kafka enables asynchronous communication between microservices.

Example: Customer places an order.

```text
              ORDER SERVICE
                    |
               ORDER PLACED
                    |
                   KAFKA
                    |
        +-----------+-----------+
        |           |           |
     PAYMENT     RESTAURANT  NOTIFICATION
     SERVICE      SERVICE     SERVICE
        |           |           |
     Process     Confirm      Inform
     Payment      Order      Customer
```

### Example Kafka Event

```json
{
  "event_type": "ORDER_PLACED",
  "order_id": "ORD101",
  "customer_id": "C101",
  "restaurant_id": "R201",
  "amount": 500
}
```

### Important Kafka Concepts

| Concept | Explanation |
|---|---|
| Producer | Publishes events |
| Consumer | Reads events |
| Topic | Logical event stream |
| Partition | Divides topic data |
| Consumer Group | Distributes processing |
| Offset | Tracks consumption position |
| Replication | Maintains copies of partitions |

### Why Kafka?

- Decouples microservices.
- Supports asynchronous processing.
- Enables event replay.
- Handles high-throughput event streams.
- Supports real-time analytics.

---

## 🔄 6. CQRS – Command Query Responsibility Segregation

CQRS separates write operations from read operations.

### Write Model

Responsible for:

- Creating orders.
- Updating payments.
- Cancelling orders.
- Updating restaurant menus.

Example: PostgreSQL.

### Read Model

Responsible for:

- Searching restaurants.
- Viewing menus.
- Checking order information.
- Displaying recommendations.

Example: Elasticsearch and Redis.

### Architecture

```text
              CLIENT
                 |
          +------+------+
          |             |
        WRITE          READ
       COMMAND        QUERY
          |             |
     PostgreSQL    Elasticsearch
          |
       KAFKA
          |
     EVENT CONSUMER
          |
     UPDATE READ MODEL
```

### Example

Restaurant changes biryani price from ₹250 to ₹300.

1. PostgreSQL stores the new price.
2. An event is published to Kafka.
3. A consumer receives the event.
4. Elasticsearch updates its search document.
5. Customers see the updated price.

This introduces **eventual consistency**.

The checkout process must validate the current price from the authoritative data source.

---

## 📡 7. Real-Time Delivery Tracking

Delivery partners continuously send GPS coordinates.

```text
DELIVERY PARTNER MOBILE APP
           |
       GPS LOCATION
           |
      TRACKING SERVICE
           |
         REDIS
           |
       WEBSOCKET
           |
      CUSTOMER APP
           |
      LIVE MAP UPDATE
```

Technologies:

- Redis GEO: Location lookup.
- WebSockets: Real-time communication.
- Kafka: Location event streaming.
- Cassandra: Historical location storage.

---

## 📊 8. Real-Time Analytics Architecture

This is where Data Engineering becomes important.

```text
CUSTOMER ACTIVITIES
        |
       KAFKA
        |
  SPARK STRUCTURED
     STREAMING
        |
   TRANSFORMATIONS
        |
    CLICKHOUSE
        |
   BI DASHBOARDS
```

### Example Business Questions

- Which restaurant receives the most orders?
- What is the average delivery time?
- Which area has the highest demand?
- Which dishes are trending?
- Which promotional campaign performs best?

### Sample SQL

```sql
SELECT
    restaurant_id,
    COUNT(*) AS total_orders,
    SUM(amount) AS revenue
FROM orders
GROUP BY restaurant_id
ORDER BY revenue DESC;
```

---

## 🛡️ 9. Scalability and Reliability

| Challenge | Solution |
|---|---|
| High request volume | Load balancing |
| Repeated database queries | Redis caching |
| Database bottlenecks | Read replicas |
| High write volume | Partitioning and sharding |
| Service failure | Circuit breakers |
| Duplicate payments | Idempotency keys |
| Event processing failures | Retry and dead-letter queues |
| Traffic spikes | Autoscaling |
| Distributed transaction | Saga pattern |

### Important Concepts

1. Horizontal Scaling.
2. Vertical Scaling.
3. Database Replication.
4. Database Sharding.
5. Consistent Hashing.
6. Eventual Consistency.
7. Circuit Breaker.
8. Rate Limiting.
9. Distributed Locking.
10. Idempotency.

---

## 🤖 10. AI-Powered Food Delivery Platform

We can extend the architecture using AI and Machine Learning.

| AI Use Case | Business Value |
|---|---|
| Delivery ETA Prediction | Better delivery estimates |
| Demand Forecasting | Better resource allocation |
| Recommendation Engine | Personalized food suggestions |
| Dynamic Pricing | Demand-based pricing |
| Fraud Detection | Identify suspicious transactions |
| Customer Support Agent | Automated query resolution |

### Example AI Architecture

```text
ORDER EVENTS
     |
    KAFKA
     |
 SPARK STREAMING
     |
 FEATURE ENGINEERING
     |
 ML MODEL
     |
 ETA PREDICTION
     |
 DELIVERY SERVICE
```

---

## 🎯 11. System Design Interview Preparation

Focus on understanding the following concepts:

| Topic | Priority |
|---|---|
| Client-Server Architecture | High |
| API Gateway | High |
| Load Balancing | High |
| SQL vs NoSQL | High |
| Redis and Caching | High |
| Kafka | Very High |
| Microservices | Very High |
| CQRS | Very High |
| Database Sharding | Very High |
| Eventual Consistency | Very High |
| Saga Pattern | High |
| Kubernetes | Medium |
| GraphQL | Medium |
| WebSockets | High |

---

## 📝 12. Practical Learning Assignment

Design a food delivery system that supports:

1. Restaurant discovery.
2. Food search.
3. Order placement.
4. Payment processing.
5. Delivery partner allocation.
6. Real-time tracking.
7. Analytics.

Answer these questions:

- Why do we need multiple databases?
- Why should we use Kafka?
- How would you prevent duplicate payments?
- How would you handle millions of search requests?
- How would you ensure the latest restaurant prices are used during checkout?
- What happens if a Kafka consumer goes down?
- How would you scale delivery location updates?

---

## 🚀 Final Takeaway

System Design is not about knowing the maximum number of technologies.

It is about understanding:

- What problem are we solving?
- What are the system requirements?
- What architectural approach should we choose?
- Why is a particular technology suitable?
- What happens when a component fails?
- How will the system scale?

**Think like an engineer who designs systems, not just someone who writes code.**