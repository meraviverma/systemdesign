Very High Level:
--------------------
- This high-level diagram maps each core workload of a high-scale food delivery app to the specialized database best suited for it:

- Redis (In-Memory Cache): Handles ephemeral login OTPs in RAM with a 5-minute TTL (auto-delete). Fast, though too expensive for storing everything permanently.

- Elasticsearch: Powers typo-tolerant search so slight misspellings still surface the right dishes and restaurants.

- MongoDB (Document DB): Stores flexible menu items as JSON documents, letting different dishes carry different fields (e.g., spice levels for biryani, custom messages for cakes).

- PostgreSQL / MySQL (Relational DB): Guarantees ACID transactions for orders, payments, and restaurant notifications—rolling back partial changes if anything fails mid-flight.

- Cassandra (Wide-Column Store): Absorbs massive, append-heavy write traffic across distributed nodes, such as 100,000 delivery riders streaming GPS coordinates every 5 seconds.



Design decisions and Technology choices
1. Cloud platform : Hybrid cloud. AWS and native cloud (kubernetes) with direct connect between AWS and on-prim Data Centre. Cloud services used from AWS cloud are SQS, SNS, AWS Lambda, AWS ADM, VPC, etc. to support the notification system.

2. Kafka Streams : used to achieve high throughput in streaming events between read and write repositories of order management, sending real time or batch events to recommendation engine and publishing approved catalog and products(menu and foods) to elastic index.

3. RabbitMQ : To achieve transactions between distributed microservices and avoid data/transaction loss

4. Apache Spark/Beam : For running map-reduce jobs to select driver for efficient delivery and generate recommendations based on continuous streams of user activity, order activity, pricing and promo changes, etc.

5. Clickhouse DB : All the processed data will be stored in intermediate DB which can deliver good performance in high throughput(both read and write). Cassandra could have been a choice but because of its low read performance while reading the data from multiple SS tables in case of huge datasets didn’t make that a efficient candidate for the purpose. Aerospike could have been the second choice but as this is processed data and we are looking to store this in relational form to generate queries, we settled for this.

6. Aero Spike DB : To support high throughput in read and write in real time.

7. Redis Cache : To store the location and segments information of all the restaurants in the city. As this is very frequently read and non-changing data, we had chose to setup this in Redis to avoid multiple DB calls. For cart also, we will be storing all the selected items in Redis.

8. Elastic Search : Elastic indexes are used to store all published catalogs and products along with recommended items and placed order queries to achieve the targeted SLA for search and browse requests. Elastic search will also be used for indexing customer calls records and metadata for the transcription.

9. PostgresDB : To Store all transactional data. We have chosen PostgresDB to support native cloud approach but other options like public cloud managed storages can also be considered to achieve high scalability.

10. GraphQL : To achieve the targeted SLA, we have designed the system to support different repository for read and write, and have made the write repository more aligned towards domain data and read repository towards data that will be requested from UI. To do so, we have bundled all the product and order related data into their respective documents inside the elastic indexes. Now to decrease the load and send only relevant data to UI, we have used GraphQL query language to query selective data from the tree instead of complete data. Same goes for recommendation engine as well.

11. Web Sockets : Will be used to deliver the continuous update of driver location who had picked the delivery, to the customer.

12. Rest API(s) : Other the the cased specified above for web sockets and graphQL, all other request will be rest api(s).

13. MongoDB : To store review, ratings, notifications and surveys related data that doesn’t have a fixed schema and changed overtime.

14. Containers : Dockerized Spring Boot/Web flux based services.

15. Cloud Storage : for Blob and file storage storages like transcriptions, documents, reports, templates, etc.

16. NodeJS : Light weight API(s) exposed to perform quick and efficient IO operations and support scalable traffic with controlled memory. Java Reactive/Spring Webflux can also be considered as alternate

17. Map API : Map API will provide the city information and segments in which the restaurant is located. Also that can be used to determine the possible routes between restaurant from where the food is ordered and where the customer is located.

18. Config Server : For Externalization of properties/configurations.

19. API Gateway : Exposing the proxy API(s) of external systems. 3 different API gateways will be exposed with different level of security and rbac checks.

20. Kubernetes (Hosted on Public Cloud or On-Prim) : Kubernetes cluster will be deployed in On-prim system or over public cloud and all the container services will be hosted on the cluster. For Infra, terraform is preferred for inter portability of infra services and components between different clouds. Containers are docker based.

21. Service Mesh : for Inter service communication, certificate management, service discovery, version management and rate limiting (if required).

22. Load Balancer (Network and Service) : Network load balancer will be doing using the URL based routing to a service and service load balancer will be redirecting the network traffic to deployed service instances according to the configured mode(round robin or load based).

23. Network Firewall : External firewall placed in top of API gateway to secure internal infrastructure.

24. Active Directory : Will be storing all registered user credential and RBAC to manage authentication and authorization.

25. DevOps Tools : Terraform (infrastructure management), Vault (Secret Management), Jenkins (CI/CD), Docker, Kubernetes, AWS, Datadog and Prometheus (Monitoring and metrices), ELK/Splunk (logging)

26. Amazon Athena/Hive: To query the logs and transcriptions stored in the blob/cloud storage.

27. CDN : Akamai/ Amazon CDN for static content and cache

28. Rule Engine : For configuring pricing and transcription rules.


# 🍔 Food Delivery Platform
## System Design — Architecture & Technology Decisions

**Architecture style:** Microservices + Event-Driven Architecture + CQRS  
**Deployment model:** Hybrid Cloud (AWS + On-Premises Kubernetes)  
**Primary objective:** High availability, scalability, low latency, fault tolerance, and real-time user experience.

---

# 1. Architecture Overview

The food delivery platform is designed using independently deployable microservices. Each service owns a specific business capability, while different databases and messaging systems support different workloads.

The architecture follows these principles:

- **Microservices:** Decompose business capabilities into independently deployable services.
- **Event-Driven Architecture:** Use asynchronous events to communicate between services.
- **CQRS:** Separate write operations from read-optimized repositories.
- **Polyglot Persistence:** Select databases based on workload characteristics.
- **Cloud Agnostic Infrastructure:** Use Kubernetes and Terraform to support hybrid-cloud deployment.
- **Real-Time Processing:** Process order, customer activity, pricing, and delivery-location events.
- **Scalability:** Scale individual services according to their traffic and resource requirements.

### High-Level Architecture

```text
                 ┌──────────────────────────┐
                 │       Web / Mobile       │
                 │      Customer App        │
                 └────────────┬─────────────┘
                              │
                    ┌─────────▼─────────┐
                    │    CDN / WAF      │
                    └─────────┬─────────┘
                              │
                    ┌─────────▼─────────┐
                    │    API Gateway    │
                    └─────────┬─────────┘
                              │
              ┌───────────────┼────────────────┐
              │               │                │
        ┌─────▼─────┐   ┌─────▼─────┐    ┌─────▼─────┐
        │ User      │   │ Restaurant│    │ Order     │
        │ Service   │   │ Service   │    │ Service   │
        └───────────┘   └───────────┘    └─────┬─────┘
                                              │
                                    ┌─────────▼─────────┐
                                    │  Event Messaging  │
                                    │  Kafka / RabbitMQ │
                                    └─────────┬─────────┘
                                              │
                ┌─────────────────────────────┼──────────────────┐
                │                             │                  │
          ┌─────▼─────┐                ┌──────▼─────┐     ┌──────▼─────┐
          │ Payment   │                │ Delivery   │     │ Notification│
          │ Service   │                │ Service    │     │ Service    │
          └───────────┘                └──────┬─────┘     └────────────┘
                                             │
                                      ┌──────▼──────┐
                                      │ Location    │
                                      │ Service     │
                                      └─────────────┘

       ┌────────────────────────────────────────────────────┐
       │                 Data & Analytics                   │
       │ PostgreSQL | Redis | MongoDB | Cassandra |         │
       │ Elasticsearch | ClickHouse | Aerospike             │
       └────────────────────────────────────────────────────┘

       ┌────────────────────────────────────────────────────┐
       │       Spark / Beam / Recommendation Engine         │
       └────────────────────────────────────────────────────┘
```

*Note: This is a conceptual architecture. Actual deployment boundaries and integrations depend on workload, operational requirements, and service ownership.*

---

# 2. Cloud Platform & Infrastructure

## 2.1 Hybrid Cloud — AWS + On-Premises

**Technology:** AWS, Kubernetes, AWS VPC, Direct Connect

A hybrid-cloud model is selected to support workloads running across AWS and the organization's on-premises data centre.

AWS services can support notification and integration workloads, while Kubernetes provides a common container orchestration layer.

**AWS services considered:**

| Service | Purpose |
|---|---|
| AWS SQS | Asynchronous message queues |
| AWS SNS | Notification fan-out and pub/sub |
| AWS Lambda | Event-driven serverless execution |
| AWS VPC | Network isolation and private connectivity |
| AWS Direct Connect | Dedicated connectivity between on-premises and AWS |

**Why hybrid cloud?**

- Flexibility to host workloads across environments.
- Gradual migration from on-premises infrastructure.
- Integration with existing enterprise systems.
- Ability to use managed cloud services where appropriate.

**Design consideration:** Hybrid-cloud networking introduces latency, connectivity dependencies, and operational complexity. Services should avoid synchronous cross-cloud calls in critical transaction paths wherever possible.

## 2.2 Kubernetes

**Technology:** Kubernetes (public cloud or on-premises)

Kubernetes is responsible for deploying, managing, and scaling containerized microservices.

**Responsibilities:**

- Container orchestration.
- Horizontal pod autoscaling.
- Service discovery.
- Rolling deployments.
- Self-healing and workload rescheduling.
- Resource management.

**Infrastructure as Code:** Terraform is used to provision infrastructure consistently across cloud environments.

## 2.3 Docker Containers

**Technology:** Docker, Spring Boot, Spring WebFlux

Microservices are packaged as Docker containers to ensure consistency across development, testing, and production environments.

Spring Boot and Spring WebFlux can be used for Java-based services, particularly where reactive and non-blocking I/O is beneficial.

## 2.4 Service Mesh

**Technology:** Istio / Linkerd (candidate implementations)

A service mesh manages communication between microservices.

**Responsibilities:**

- Service-to-service communication.
- Mutual TLS and certificate management.
- Service discovery.
- Traffic routing and version management.
- Retries, timeouts, and circuit breaking.
- Rate limiting and observability integrations.

**Why?**

It centralizes common networking concerns instead of implementing them independently in every microservice.

## 2.5 Load Balancers

**Types:**

1. Network Load Balancer
2. Application / Service Load Balancer

**Responsibilities:**

- Distribute incoming traffic.
- Route requests to healthy service instances.
- Support health checks.
- Improve availability and scalability.

**Note:** URL-based routing is generally an Application Load Balancer (Layer 7) responsibility. A Network Load Balancer primarily operates at Layer 4.

## 2.6 Network Firewall

An external firewall is placed at the network perimeter to protect internal infrastructure.

**Responsibilities:**

- Restrict unauthorized traffic.
- Apply network access policies.
- Protect internal services.
- Integrate with WAF and security monitoring.

## 2.7 API Gateway

The API Gateway acts as the central entry point for external clients and selected external integrations.

**Responsibilities:**

- Request routing.
- Authentication and authorization enforcement.
- Rate limiting.
- Request validation.
- API versioning.
- Logging and monitoring.

Three logical gateway entry points can be exposed with different security and RBAC policies for different client and integration categories.

---

# 3. Microservices Communication & Messaging

## 3.1 Apache Kafka / Kafka Streams

**Technology:** Apache Kafka, Kafka Streams

Kafka is used as the distributed event backbone for high-throughput event processing.

Kafka Streams provides stream-processing capabilities on top of Kafka topics.

**Primary use cases:**

1. Synchronizing write-side changes with read-optimized repositories.
2. Publishing approved restaurant catalogs and menu updates to Elasticsearch.
3. Sending order and customer activity events to the recommendation engine.
4. Processing pricing, promotion, and user activity changes.
5. Supporting real-time and near-real-time analytics.

**Example event flow:**

```text
Order Service
     |
     | OrderCreated
     ▼
   Kafka
     |
     ├──────────► Read Model Updater
     |
     ├──────────► Recommendation Engine
     |
     ├──────────► Analytics Pipeline
     |
     └──────────► Notification Service
```

**Why Kafka?**

- High-throughput event ingestion.
- Durable event retention.
- Partition-based scalability.
- Replay and reprocessing capabilities.
- Decoupling between producers and consumers.

**Important:** Kafka does not automatically make two databases transactionally consistent. Use the transactional outbox pattern and idempotent consumers to manage reliable event publication and processing.

## 3.2 RabbitMQ

**Technology:** RabbitMQ

RabbitMQ is used for asynchronous task distribution and command-oriented messaging between distributed services.

**Potential use cases:**

- Background task processing.
- Payment workflow commands.
- Notification dispatch.
- Retryable business operations.
- Work queues and task distribution.

**Why RabbitMQ?**

- Flexible routing and exchanges.
- Message acknowledgements.
- Dead-letter queues.
- Work queue patterns.
- Flexible message delivery controls.

**Important design clarification:** RabbitMQ does not guarantee atomic transactions across independent microservices or external databases. Distributed transactions should be managed using Saga workflows, idempotency, and compensating actions.

## 3.3 REST APIs

REST APIs are the default communication mechanism for synchronous service interactions.

**Use cases:**

- User profile retrieval.
- Restaurant details.
- Menu management.
- Cart operations.
- Order creation.
- Payment initiation.

REST is appropriate when the caller needs an immediate response.

**Design rule:** Keep synchronous dependencies limited in critical request paths. Use asynchronous messaging for operations that do not require an immediate response.

---

# 4. Data Storage & Database Technology Choices

The platform follows **Polyglot Persistence**, where different databases are selected based on the access patterns and performance requirements of individual workloads.

## 4.1 PostgreSQL — Transactional Database

**Technology:** PostgreSQL

PostgreSQL is the primary relational database for transactional business data.

**Data stored:**

- Customer and account records.
- Restaurant information.
- Orders and order items.
- Payment transaction references.
- Business transaction history.

**Why PostgreSQL?**

- ACID transactions.
- Referential integrity.
- Relational querying.
- Strong consistency.
- JSONB support for semi-structured attributes.
- Open-source and portable across deployment environments.

**Example:**

```sql
CREATE TABLE orders (
    order_id UUID PRIMARY KEY,
    customer_id UUID NOT NULL,
    restaurant_id UUID NOT NULL,
    total_amount NUMERIC(12,2),
    order_status VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Design principle:** PostgreSQL remains the authoritative source for critical transactional records. Read replicas and separate read models can be introduced when needed.

## 4.2 Redis — In-Memory Cache

**Technology:** Redis

Redis is used for frequently accessed and short-lived data.

**Use cases:**

- Shopping cart storage.
- Restaurant location and serviceability information.
- Frequently accessed restaurant segments.
- User session data.
- Temporary tokens and OTPs.
- Caching frequently requested information.

**Why Redis?**

- In-memory access.
- Low latency.
- TTL support.
- Data structures such as hashes, sets, sorted sets, and GEO indexes.

**Example:**

```text
Customer selects food items
          |
          ▼
       Cart API
          |
          ▼
         Redis
          |
          ▼
   Checkout Validation
          |
          ▼
      Order Service
```

**Important:** Redis should not be the sole source of truth for confirmed orders or payments. Validate menu prices, availability, and other critical information before checkout.

## 4.3 Elasticsearch — Search & Indexing

**Technology:** Elasticsearch

Elasticsearch is used to support fast search, filtering, and discovery.

**Data indexed:**

- Published restaurant catalogs.
- Food products and menu items.
- Restaurant recommendations.
- Searchable order information where appropriate.
- Customer call metadata and transcription text.

**Why Elasticsearch?**

- Full-text search.
- Fuzzy matching.
- Typo tolerance.
- Filters and aggregations.
- Distributed indexing and search.

**Example:**

A customer searches for:

```text
"chiken biryani"
```

Elasticsearch can return matching results for:

```text
"Chicken Biryani"
```

**Data flow:**

```text
Menu Service
     |
     ▼
 PostgreSQL
     |
     ▼
 Kafka Event
     |
     ▼
 Elasticsearch Indexer
     |
     ▼
 Elasticsearch
     |
     ▼
 Search API
```

**Important:** Elasticsearch is a derived search index, not the authoritative source for menu prices or inventory. Search results must be revalidated against the owning service during checkout.

## 4.4 MongoDB — Flexible Document Storage

**Technology:** MongoDB

MongoDB is considered for data with flexible or evolving document structures.

**Potential data:**

- Customer reviews.
- Ratings.
- Surveys.
- Notification metadata.
- Flexible feedback documents.

**Why MongoDB?**

- Flexible document schema.
- JSON-like data representation.
- Support for evolving attributes.
- Convenient document-oriented access patterns.

**Design consideration:** Notifications may have delivery status and audit requirements that fit a relational model. Choose MongoDB only where document flexibility provides a real advantage.

## 4.5 Cassandra — High-Volume Time-Series / Location Data

**Technology:** Apache Cassandra (candidate)

Cassandra can be considered for high-volume, distributed writes, especially when storing historical GPS location updates.

**Potential use cases:**

- Rider location history.
- High-volume time-series events.
- Historical tracking records.

**Why Cassandra?**

- Distributed architecture.
- High write throughput.
- Horizontal scalability.
- Partition-based data access.

**Trade-off:** Cassandra performs best when queries are designed around known partition keys. Queries across multiple unrelated tables are not inherently efficient.

For the latest rider location, Redis may be more appropriate than querying historical Cassandra records.

## 4.6 Aerospike — Low-Latency Operational Data

**Technology:** Aerospike

Aerospike is considered for use cases that require predictable low-latency reads and writes at high throughput.

**Potential use cases:**

- Real-time recommendation lookups.
- Low-latency customer or restaurant feature retrieval.
- High-volume operational key-value workloads.

**Why Aerospike?**

- High-performance key-value access.
- Distributed storage.
- Low-latency read/write operations.
- Horizontal scaling.

**Design consideration:** Select Aerospike only when its performance and operational characteristics justify the additional infrastructure. Redis or other distributed stores may be sufficient for simpler workloads.

## 4.7 ClickHouse — Analytical Database

**Technology:** ClickHouse

ClickHouse is used for analytical workloads that require fast aggregation and large-scale querying.

**Potential data:**

- Processed order events.
- Customer activity.
- Pricing and promotion history.
- Delivery performance.
- Recommendation features.
- Operational metrics.

**Why ClickHouse?**

- Column-oriented storage.
- High-speed analytical queries.
- Efficient compression.
- Fast aggregations over large datasets.
- Good performance for OLAP workloads.

**Why not Cassandra for this use case?**

Cassandra is optimized for distributed operational access patterns, whereas ClickHouse is designed for analytical queries involving filtering, grouping, and aggregation across large datasets.

**Important:** ClickHouse is not a general-purpose transactional database. It should complement PostgreSQL rather than replace it.

---

# 5. CQRS — Command Query Responsibility Segregation

CQRS separates write operations from read operations.

The write model is optimized for business transactions and data consistency, while the read model is optimized for query performance and UI requirements.

### Write Model

- PostgreSQL stores authoritative business records.
- Domain services validate business rules.
- Successful transactions produce domain events.
- Events are published to Kafka.

### Read Model

- Kafka consumers process events.
- Read-optimized documents are created.
- Elasticsearch supports search and browse queries.
- ClickHouse supports analytical queries.
- Redis supports frequently accessed information.

### Architecture

```text
                WRITE SIDE
                    |
              Customer Request
                    |
                    ▼
                Order API
                    |
                    ▼
                PostgreSQL
                    |
                    ▼
              Domain Event
                    |
                    ▼
                  Kafka
                    |
          ┌─────────┼──────────┐
          │         │          │
          ▼         ▼          ▼
      