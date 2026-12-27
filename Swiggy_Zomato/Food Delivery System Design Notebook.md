# 🍔 From order to doorstep: food delivery system design (notebook edition)

> Zomato / Swiggy style. Based on the reference architecture by Saral Saxena (LinkedIn, Sep 2021); diagrams are simplified redrawings, critique and questions are added.

**Legend:** blue = service · green cylinder = data store · yellow stadium = queue/topic · grey hexagon = external · red = money path

## 1. What are we building? 🍔

A platform that connects **customers**, **restaurants** and **delivery partners**: customers discover food, order and pay online, and track the rider live.

| 🧑 Customer | 🏪 Restaurant | 🛵 Delivery partner | 🛠️ Admin |
|---|---|---|---|
| Search, browse | Onboard, upload menu | Go online, share GPS | Approve restaurants |
| Cart, order, pay | Accept orders | Accept a job | Approve catalogs |
| Track the rider | Mark food ready | Pick up, deliver | Set pricing rules |
| Rate, review | Sales reports | Get paid | Handle disputes |

**Functional:** onboarding and admin approval · search + recommendations · cart, dynamic pricing, checkout, payment · driver assignment + live tracking · notifications · reviews, support, billing, reports

**Non-functional:** 1M+ orders/day with 10× searches · search + recos < 500 ms · **no loss of transactional data** · survive peaks

**Practice estimates:** 125 orders/s (250 at spikes) · 35k reads/s · 75k GPS pings/s · 20 GB catalog

## 2. How to read the big diagram 🗺️

- 🏷️ **Labelled arrows:** every arrow names its API (`/placeOrder`, `/payment`).
- 🗄️ **Service + own DB:** each service sits on its own store; none share.
- 📦 **Engines:** related services grouped (pricing, driver finder, PCI zone).

```mermaid
flowchart TD
  aa["Admin app"]:::gw
  ra["Restaurant app"]:::gw
  ua["User app"]:::gw
  ag["Admin gateway<br/><small>admin URLs</small>"]:::svc
  rg["Restaurant gateway<br/><small>restaurant URLs</small>"]:::svc
  cg["Customer gateway<br/><small>customer URLs</small>"]:::svc
  cat["Catalog & onboarding<br/><small>segment 2</small>"]:::svc
  us["User services<br/><small>segment 3</small>"]:::svc
  ord["Order & payment<br/><small>segment 5</small>"]:::pci
  pr["Pricing engine<br/><small>segment 4</small>"]:::svc
  rec["Recommendation<br/><small>segment 9</small>"]:::svc
  df["Driver finder<br/><small>segment 6</small>"]:::svc
  noti["Notifications<br/><small>segment 8</small>"]:::svc
  trk["Live tracking<br/><small>segment 7</small>"]:::svc
  aa --> ag
  ra --> rg
  ua --> cg
  ag --> cat
  rg --> cat
  cg --> us
  cg --> ord
  pr -->|prices| cat
  us -->|activity| rec
  ord -->|allocate| df
  df -->|location| trk
  ord -->|events| noti
  classDef svc fill:#e7f0ff,stroke:#3b6fd8
  classDef db fill:#e3f6e8,stroke:#2f9e5b
  classDef q fill:#fff3c4,stroke:#d99a00
  classDef ext fill:#eef1f5,stroke:#7b8794,stroke-dasharray:5 4
  classDef gw fill:#ede7ff,stroke:#6741d9
  classDef pci fill:#ffe3e3,stroke:#e03131,stroke-width:2px
```

## 3. 🚪 Entry layer: apps, firewall and gateways

*Three kinds of user reach the system: admins, restaurants and customers. Each has its own app and its own API gateway behind a shared network firewall.*

```mermaid
flowchart TD
  aa["Admin app"]:::gw
  ra["Restaurant app"]:::gw
  ua["User app"]:::gw
  fw{{"Network firewall<br/><small>blocks bad traffic</small>"}}:::ext
  ag["Admin gateway<br/><small>approve, review</small>"]:::svc
  rg["Restaurant gateway<br/><small>catalog, products</small>"]:::svc
  cg["Customer gateway<br/><small>search, order, pay</small>"]:::svc
  s1["Restaurant service<br/><small>ApproveRestaurant</small>"]:::svc
  s2["Catalog service<br/><small>createCatalog</small>"]:::svc
  s3["Order service<br/><small>/placeOrder</small>"]:::svc
  aa --> fw
  ra --> fw
  ua --> fw
  fw --> ag
  fw --> rg
  fw --> cg
  ag -->|ApproveRestaurant| s1
  rg -->|createCatalog| s2
  cg -->|/placeOrder| s3
  classDef svc fill:#e7f0ff,stroke:#3b6fd8
  classDef db fill:#e3f6e8,stroke:#2f9e5b
  classDef q fill:#fff3c4,stroke:#d99a00
  classDef ext fill:#eef1f5,stroke:#7b8794,stroke-dasharray:5 4
  classDef gw fill:#ede7ff,stroke:#6741d9
  classDef pci fill:#ffe3e3,stroke:#e03131,stroke-width:2px
```

> ✏️ Every arrow out of a gateway is labelled with the API it carries.

**Step by step**

1. A request leaves the app over HTTPS.
2. The network firewall drops malicious or malformed traffic before it touches any service.
3. The request lands on the gateway for that user type: Admin URLs, Restaurant URLs or Customer URLs.
4. The gateway checks the token, applies rate limits and role-based access (RBAC), then routes by URL to one service.
5. Each API is drawn as a labelled arrow, for example `ApproveRestaurant`, `createCatalog`, `/placeOrder`.

| Component | Store / technology | Role |
|---|---|---|
| Network firewall | External firewall | First line of defence for all traffic |
| Admin gateway | API gateway | Approvals and reviews; strictest access rules |
| Restaurant gateway | API gateway | Catalog, product and order confirmation APIs |
| Customer gateway | API gateway | Highest traffic: search, cart, order, payment |
| Load balancers | Network + service LB | URL routing to a service, then spread across its instances |

> 💡 **Key lesson:** Separate gateways per user type let you scale and secure each one independently. Customer traffic can be 100 times admin traffic, and a bug in the admin API should never expose customer endpoints.

**⚠️ What can go wrong / interview follow-ups**

- What if the customer gateway is overloaded at dinner peak? It autoscales on its own, and the admin and restaurant gateways are unaffected.
- Where do rate limits live? At the gateway, per user and per API, so a misbehaving client is stopped before reaching services.
- Why not one gateway with route rules? Possible, but you lose independent scaling and blast-radius isolation.

## 4. 🏪 Restaurant onboarding and catalog publishing

*Restaurants are approved, upload their catalog and products, and only admin-approved items are published to the search index that customers browse.*

```mermaid
flowchart TD
  ag["Admin gateway"]:::gw
  rg["Restaurant gateway"]:::gw
  rs["Restaurant service<br/><small>Postgres</small>"]:::svc
  cs["Catalog service<br/><small>Catalog DB</small>"]:::svc
  ps["Product service<br/><small>Product DB</small>"]:::svc
  pr["Pricing service<br/><small>pricing engine</small>"]:::svc
  pub["Publish catalog<br/><small>approved items only</small>"]:::svc
  nq(["Notification queue<br/><small>failed / rejected</small>"]):::q
  k(["Kafka<br/><small>approved catalog</small>"]):::q
  vn["Vendor notification<br/><small>tells the restaurant</small>"]:::svc
  es[("Elasticsearch<br/><small>search indexes</small>")]:::db
  ag -->|ApproveRestaurant| rs
  ag -->|review & approve| pub
  rg --> cs
  rg -->|uploadProduct| ps
  pr -->|price| ps
  cs --> pub
  ps -->|pull| pub
  pub -->|publish| k
  k -->|index| es
  pub -->|failed| nq
  nq --> vn
  classDef svc fill:#e7f0ff,stroke:#3b6fd8
  classDef db fill:#e3f6e8,stroke:#2f9e5b
  classDef q fill:#fff3c4,stroke:#d99a00
  classDef ext fill:#eef1f5,stroke:#7b8794,stroke-dasharray:5 4
  classDef gw fill:#ede7ff,stroke:#6741d9
  classDef pci fill:#ffe3e3,stroke:#e03131,stroke-width:2px
```

> ✏️ Only approved data reaches Elasticsearch. Failures go to a queue and back to the restaurant.

**Step by step**

1. Admin calls `ApproveRestaurant`; Restaurant service stores it in Postgres.
2. Restaurant calls `createCatalog` (Catalog service, Catalog DB) and `uploadOrAddProduct` (Product service, Product DB).
3. The Pricing engine pushes price changes into the Product service.
4. Admin reviews the catalog. Publish catalog service pulls the approved catalog and products.
5. Approved items are published through Kafka and indexed into Elasticsearch for browsing.
6. Rejected or failed items go to a notification queue. Vendor notification service reads it and tells the restaurant.

| Component | Store / technology | Role |
|---|---|---|
| Restaurant service | Postgres | Restaurant profile and approval status |
| Catalog service | Postgres (Catalog DB) | Menu categories and structure |
| Product service | Postgres (Product DB) | Individual dishes, prices, images |
| Publish catalog service | Reads both services | Moves approved items to the read side |
| Kafka | Topic | Carries published items to the indexer |
| Elasticsearch | Search indexes | What customers actually browse |
| Notification queue + vendor notification | MQ | Reports rejected or failed items to the restaurant |

> 💡 **Key lesson:** Write side and read side are separate. Restaurants write to Postgres; customers read from Elasticsearch. An approval step sits between them, so half-finished menus never appear in the app.

**⚠️ What can go wrong / interview follow-ups**

- Publishing fails halfway: Kafka keeps the message, so the indexer retries until Elasticsearch catches up.
- A restaurant edits a price: Pricing → Product service → publish → re-index. Expect a short delay before customers see it.
- Out-of-stock toggles need a faster path than full publishing; the original design does not show one. Mention a cache or flag that bypasses the publish step.

## 5. 🧑‍💻 User-side services

*Registration, login, search, favourites and reviews. Every user action is also captured as an event for recommendations.*

```mermaid
flowchart TD
  cg["Customer gateway"]:::gw
  us["User service<br/><small>register</small>"]:::svc
  au["Auth service<br/><small>login, token</small>"]:::svc
  ss["Search service<br/><small>GraphQL queries</small>"]:::svc
  rv["Review service<br/><small>rating, review</small>"]:::svc
  ud[("User DB<br/><small>Postgres</small>")]:::db
  ad{{"Active Directory<br/><small>credentials, roles</small>"}}:::ext
  es[("Elasticsearch<br/><small>search indexes</small>")]:::db
  md[("Rating + Review DB<br/><small>MongoDB</small>")]:::db
  ua["User activity svc<br/><small>clicks, searches</small>"]:::svc
  kt(["Kafka topic<br/><small>UserActivity</small>"]):::q
  re{{"Recommendation<br/><small>segment 9</small>"}}:::ext
  cg --> us
  cg --> au
  cg --> ss
  cg --> rv
  us --> ud
  au --> ad
  ss --> es
  rv --> md
  cg -->|activity events| ua
  ua --> kt
  kt -->|stream| re
  classDef svc fill:#e7f0ff,stroke:#3b6fd8
  classDef db fill:#e3f6e8,stroke:#2f9e5b
  classDef q fill:#fff3c4,stroke:#d99a00
  classDef ext fill:#eef1f5,stroke:#7b8794,stroke-dasharray:5 4
  classDef gw fill:#ede7ff,stroke:#6741d9
  classDef pci fill:#ffe3e3,stroke:#e03131,stroke-width:2px
```

> ✏️ One gateway fans out to small single-purpose services, each with its own store.

**Step by step**

1. `register` / `createUser` → User service → User DB.
2. `login` → Auth service checks credentials in Active Directory and returns a token used on later calls.
3. `searchRestaurants` / `searchDish` → Search service queries Elasticsearch through GraphQL, so only the needed fields come back.
4. `addFavourite` / `addReview` → Review service → Rating DB and Review DB (MongoDB).
5. User activity service sends every search, click and favourite to the Kafka `UserActivity` topic.
6. The recommendation engine consumes that stream (segment 9).

| Component | Store / technology | Role |
|---|---|---|
| User service | Postgres (User DB) | Profiles and addresses |
| Auth service | Active Directory | Login, tokens, roles |
| Search service | Elasticsearch + GraphQL | Fast, field-selective search |
| Review service | MongoDB | Ratings and reviews with a flexible schema |
| User activity service | Kafka topic | Event stream for recommendations |

> 💡 **Key lesson:** GraphQL on top of Elasticsearch lets the app ask for exactly the fields a screen needs. That cuts payload size and helps meet the search latency target.

**⚠️ What can go wrong / interview follow-ups**

- Why MongoDB for reviews? The review format changes over time (photos, tags, surveys) and does not need joins.
- Is Active Directory right for millions of consumers? It is usually used for employees. A consumer identity service with OTP and JWT is the common choice; raise this in an interview.
- Search must stay fast at 10× order volume: Elasticsearch scales horizontally with shards and replicas.

## 6. 🏷️ Pricing engine

*Delivery fees, discounts and promos are configured as rules, not code, and pushed into the catalog.*

```mermaid
flowchart TD
  ag["Admin gateway<br/><small>pricing rules</small>"]:::gw
  ps["Pricing service<br/><small>fees, promos</small>"]:::svc
  dr[("Discount rules<br/><small>config</small>")]:::db
  pd[("Pricing DB<br/><small>Postgres</small>")]:::db
  pr["Product service<br/><small>price updated</small>"]:::svc
  pub["Publish catalog"]:::svc
  es[("Elasticsearch<br/><small>new price shown</small>")]:::db
  ag -->|edit rules| ps
  ps --> dr
  ps --> pd
  ps -->|update price| pr
  pr --> pub
  pub --> es
  classDef svc fill:#e7f0ff,stroke:#3b6fd8
  classDef db fill:#e3f6e8,stroke:#2f9e5b
  classDef q fill:#fff3c4,stroke:#d99a00
  classDef ext fill:#eef1f5,stroke:#7b8794,stroke-dasharray:5 4
  classDef gw fill:#ede7ff,stroke:#6741d9
  classDef pci fill:#ffe3e3,stroke:#e03131,stroke-width:2px
```

> ✏️ Business teams change rules; developers do not redeploy.

**Step by step**

1. An admin edits a discount or fee rule.
2. Pricing service stores rules and configuration, and prices in the Pricing DB.
3. It sends updated prices to the Product service.
4. The product is re-published and re-indexed, so customers see the new price.

| Component | Store / technology | Role |
|---|---|---|
| Pricing service | Service | Evaluates rules into prices |
| Discount rules + config | Rule engine | Promos, coupons, surge, delivery fee rules |
| Pricing DB | Postgres | Current and historical prices |

> 💡 **Key lesson:** Pricing changes daily and is owned by business teams. A rule engine separates that change rate from the catalog code.

**⚠️ What can go wrong / interview follow-ups**

- Price shown versus price charged: always recompute the final price at checkout, because the index can be slightly stale.
- Surge pricing during rain or peaks would be another rule fed by live demand data.
- Keep rule versions so an order can be audited against the rule that priced it.

## 7. 💳 Order, cart and payment

*The core money path: build a cart, place an order, confirm with the restaurant, take payment, and handle failure.*

```mermaid
flowchart TD
  cg["Customer gateway"]:::gw
  ca["Cart service<br/><small>add / edit items</small>"]:::svc
  os["Order service<br/><small>writes orders</small>"]:::pci
  oq["Order query svc<br/><small>reads orders</small>"]:::svc
  pa["Payment service<br/><small>PCI-DSS zone</small>"]:::pci
  rc[("Redis + Cart DB<br/><small>fast + durable</small>")]:::db
  od[("Order DB<br/><small>Postgres</small>")]:::db
  oi[("Order indexes<br/><small>Elasticsearch</small>")]:::db
  vp{{"Visa / PayPal<br/><small>Postgres for records</small>"}}:::ext
  rs["Restaurant service<br/><small>checkOrder</small>"]:::svc
  mq(["Order creation queue<br/><small>MQ</small>"]):::q
  kf(["Kafka<br/><small>OrderCreation topic</small>"]):::q
  nv["Notify vendor<br/><small>confirm order</small>"]:::svc
  dl["Delivery service<br/><small>segment 6</small>"]:::svc
  ns["Notification svc<br/><small>segment 8</small>"]:::svc
  cg -->|/cart| ca
  cg --> os
  cg --> oq
  cg -->|/payment| pa
  ca --> rc
  os --> od
  oq -->|read| oi
  pa -->|charge| vp
  os --> rs
  os --> mq
  os --> kf
  kf -->|index| oi
  mq -->|failed order| pa
  rs --> nv
  mq --> dl
  kf --> ns
  classDef svc fill:#e7f0ff,stroke:#3b6fd8
  classDef db fill:#e3f6e8,stroke:#2f9e5b
  classDef q fill:#fff3c4,stroke:#d99a00
  classDef ext fill:#eef1f5,stroke:#7b8794,stroke-dasharray:5 4
  classDef gw fill:#ede7ff,stroke:#6741d9
  classDef pci fill:#ffe3e3,stroke:#e03131,stroke-width:2px
```

> ✏️ Red lines are the money path. Writes go to Postgres; order reads come from Elasticsearch (CQRS).

**Step by step**

1. `/cart` → Cart service keeps the cart in Redis for speed and in Cart DB for durability.
2. `/placeOrder` → Order service writes the order to Order DB (Postgres).
3. `checkOrder` → Restaurant service → notify the vendor to confirm the order.
4. `/payment` → Payment service in the PCI-DSS zone charges through Visa or PayPal and stores records in Postgres.
5. Order events go to the order creation queue and to the Kafka `OrderCreation` topic.
6. Kafka feeds Elasticsearch order indexes; Order query service serves `GetOrderDetailInfo` from there.
7. Payment service listens to the queue for failed orders and reverses the payment.
8. Confirmed orders move to the Delivery service (segment 6) and trigger notifications (segment 8).

| Component | Store / technology | Role |
|---|---|---|
| Cart service | Redis + Cart DB | Fast cart edits, durable backup |
| Order service | Postgres (Order DB) | Source of truth for orders |
| Order query service | Elasticsearch order indexes | All order reads, history, status |
| Payment service | Postgres, PCI-DSS zone | Charges, refunds, payment records |
| Order creation queue | MQ (RabbitMQ) | Failed-order handling, delivery hand-off |
| Kafka OrderCreation | Topic | Feeds indexes and analytics |

> 💡 **Key lesson:** CQRS: the write model (Postgres) and the read model (Elasticsearch) are separate. Millions of "where is my order?" checks never load the order database.

**⚠️ What can go wrong / interview follow-ups**

- Double charge on retry: the client should send an idempotency key and the payment service should store it.
- Order saved but event lost (crash between DB write and publish): the article relies on MQ; a transactional outbox is the safer pattern.
- Payment fails after the restaurant confirmed: compensate in order (cancel, release, notify). This is a saga.
- Why isolate payments? PCI-DSS audits cover only that zone, not the whole system.

## 8. 🛵 Driver finder engine

*Find an available driver near the restaurant, assign them, or cancel and refund if nobody is free.*

```mermaid
flowchart TD
  dl["Delivery service<br/><small>order ready</small>"]:::svc
  df["Driver finder svc<br/><small>builds the request</small>"]:::svc
  ka(["Kafka<br/><small>allocateDriver topic</small>"]):::q
  sd[("Shipment DB<br/><small>Postgres</small>")]:::db
  rl["Restaurant location<br/><small>segment lookup</small>"]:::svc
  sp["Spark pipeline jobs<br/><small>match drivers</small>"]:::svc
  ae[("Aerospike<br/><small>driver location</small>")]:::db
  mp{{"Map service<br/><small>Map API, S2 cells</small>"}}:::ext
  rd[("Redis + segment DB<br/><small>restaurant segments</small>")]:::db
  ds["Driver service<br/><small>driver found</small>"]:::svc
  kp(["Kafka<br/><small>driver pings</small>"]):::q
  dd[("Driver delivery DB<br/><small>Postgres</small>")]:::db
  da{{"Driver apps<br/><small>send location</small>"}}:::ext
  cq(["CancelOrderQueue<br/><small>no driver found</small>"]):::q
  nt["Notification svc<br/><small>tell customer</small>"]:::svc
  or["Order service<br/><small>cancel + refund</small>"]:::pci
  dl --> df
  dl --> sd
  df -->|where?| rl
  rl --> rd
  mp -->|segments| rd
  df --> ka
  ka --> sp
  sp -->|pull| ae
  sp -->|found| ds
  ds --> dd
  da --> kp
  kp -->|store| ae
  sp -->|no driver| cq
  cq --> nt
  cq --> or
  classDef svc fill:#e7f0ff,stroke:#3b6fd8
  classDef db fill:#e3f6e8,stroke:#2f9e5b
  classDef q fill:#fff3c4,stroke:#d99a00
  classDef ext fill:#eef1f5,stroke:#7b8794,stroke-dasharray:5 4
  classDef gw fill:#ede7ff,stroke:#6741d9
  classDef pci fill:#ffe3e3,stroke:#e03131,stroke-width:2px
```

> ✏️ The "no driver" path has its own queue, which ends in a cancel and refund.

**Step by step**

1. Delivery service records the shipment and hands the order to the Driver finder service.
2. Driver finder asks Restaurant location service for the restaurant's coordinates and city segment (cached in Redis).
3. It puts an `allocateDriver` event on Kafka with the customer location and restaurant segment.
4. Drivers' apps send location regularly through Kafka; it is stored in Aerospike with availability flags.
5. Spark pipeline jobs read the event and pull nearby available drivers from Aerospike.
6. Driver found: Driver service records the assignment in the Driver delivery DB and tells the driver.
7. No driver found: a message goes to CancelOrderQueue. Notification service informs the customer and Order service cancels and refunds.
8. Map service (Map API, S2 cells) provides city segments and routes.

| Component | Store / technology | Role |
|---|---|---|
| Driver finder service | Service | Builds the allocation request |
| Restaurant location service | Redis + segment DB | Restaurant coordinates and segment |
| Aerospike | Key-value store | Live driver location, very high read/write rate |
| Spark pipeline jobs | Apache Spark | Matching drivers to orders |
| Driver service | Postgres | Assignments and delivery records |
| CancelOrderQueue | MQ | Triggers cancel, refund and notification |
| Map service | Map API, S2 | Segments and routing |

> 💡 **Key lesson:** Dividing the city into segments (S2 cells) turns "find drivers near X" into "look up drivers in segment X and its neighbours", which is fast at scale.

**⚠️ What can go wrong / interview follow-ups**

- Spark is batch-oriented. Live assignment needs decisions within seconds, so a streaming or in-memory matcher is the usual choice. Expect to defend this.
- Two orders grab the same driver: use an atomic availability flag or a versioned assignment.
- The driver rejects the job: put the order back for the next matching round.
- Why Aerospike and not Redis? Both work; Aerospike keeps data on SSD at large scale. Justify any extra database you add.

## 9. 📍 Live tracking

*Show the customer the driver moving on the map after pickup.*

```mermaid
flowchart TD
  da{{"Driver app<br/><small>GPS every few s</small>"}}:::ext
  kf(["Kafka<br/><small>driver location</small>"]):::q
  ts["Tracking service<br/><small>Node.js, WebSocket</small>"]:::svc
  ua["User app<br/><small>map on screen</small>"]:::gw
  dv["Driver service<br/><small>name, phone</small>"]:::svc
  dd[("Driver delivery DB<br/><small>Postgres</small>")]:::db
  ms{{"Map service<br/><small>route for the map</small>"}}:::ext
  da --> kf
  kf -->|consume| ts
  ts -->|WebSocket| ua
  ua -->|getDriverDetails| dv
  dv --> dd
  ms --> ts
  classDef svc fill:#e7f0ff,stroke:#3b6fd8
  classDef db fill:#e3f6e8,stroke:#2f9e5b
  classDef q fill:#fff3c4,stroke:#d99a00
  classDef ext fill:#eef1f5,stroke:#7b8794,stroke-dasharray:5 4
  classDef gw fill:#ede7ff,stroke:#6741d9
  classDef pci fill:#ffe3e3,stroke:#e03131,stroke-width:2px
```

> ✏️ Locations flow from the driver's phone through Kafka to the customer's screen over a WebSocket.

**Step by step**

1. The driver app sends its location every few seconds to Kafka.
2. Delivery tracking service (Node.js) consumes the location events for active orders.
3. It pushes each update to the customer's app over an open WebSocket connection.
4. `getDriverDetails` returns the driver's name and phone from Driver service.
5. Map service supplies the route drawn on the map.

| Component | Store / technology | Role |
|---|---|---|
| Driver app | Mobile client | Sends GPS updates |
| Kafka | Topic | Buffers the high-rate location stream |
| Delivery tracking service | Node.js + WebSocket | Pushes live locations to customers |
| Driver service | Postgres | Driver details for the order |

> 💡 **Key lesson:** WebSocket pushes updates as they happen. Polling every few seconds from millions of phones would waste far more requests.

**⚠️ What can go wrong / interview follow-ups**

- Driver loses network: show "last updated", buffer pings on the phone and upload them on reconnect.
- Customer's WebSocket drops: the app reconnects and fetches the latest position first.
- Node.js suits this because it holds many idle connections cheaply.

## 10. 🔔 Notifications on AWS

*Tell customers, restaurants and drivers about every event, by SMS, push or email, without urgent messages waiting behind bulk ones.*

```mermaid
flowchart TD
  ns["Notification svc<br/><small>any order event</small>"]:::svc
  sn(["AWS SNS<br/><small>fan-out</small>"]):::q
  fl(["SNS topic filter<br/><small>route by type</small>"]):::q
  la["Lambda<br/><small>urgent: OTP</small>"]:::svc
  sq(["SMS queue<br/><small>SQS</small>"]):::q
  pq(["Push queue<br/><small>SQS</small>"]):::q
  em(["Email<br/><small>SQS</small>"]):::q
  dq[("Dead-letter queue<br/><small>after N retries</small>")]:::db
  fb{{"Firebase<br/><small>SMS / push delivery</small>"}}:::ext
  se{{"Amazon SES<br/><small>email delivery</small>"}}:::ext
  mc["Mobile client"]:::gw
  ns --> sn
  sn --> fl
  fl --> la
  fl --> sq
  fl --> pq
  fl --> em
  la -->|fails| dq
  sq --> fb
  pq --> fb
  em --> se
  fb --> mc
  classDef svc fill:#e7f0ff,stroke:#3b6fd8
  classDef db fill:#e3f6e8,stroke:#2f9e5b
  classDef q fill:#fff3c4,stroke:#d99a00
  classDef ext fill:#eef1f5,stroke:#7b8794,stroke-dasharray:5 4
  classDef gw fill:#ede7ff,stroke:#6741d9
  classDef pci fill:#ffe3e3,stroke:#e03131,stroke-width:2px
```

> ✏️ Urgent messages such as OTP skip the queues through Lambda.

**Step by step**

1. Any service sends an event to Notification service.
2. It publishes to AWS SNS, which fans out to subscribers.
3. SNS topic filtering routes each message by type.
4. Urgent messages (OTP) go to a Lambda function for immediate delivery.
5. Others go to an SMS queue, a push queue or an email queue (SQS).
6. Firebase delivers SMS and push; Amazon SES delivers email.
7. Messages that keep failing go to a dead-letter queue after the configured number of retries.

| Component | Store / technology | Role |
|---|---|---|
| Notification service | Service + Notification DB | Templates and send history |
| SNS + topic filtering | AWS SNS | Fan-out and routing by type |
| Lambda | AWS Lambda | Urgent, low-latency messages |
| SMS / push / email queues | AWS SQS | Smooth out bursts, retries |
| Firebase, SES | External providers | Actual delivery to the device or inbox |
| Dead-letter queue | SQS | Parks messages for inspection |

> 💡 **Key lesson:** Priority lanes: one slow channel or a marketing burst never delays an OTP or an order update.

**⚠️ What can go wrong / interview follow-ups**

- A provider is down: messages wait in SQS and retry; the dead-letter queue catches the rest.
- Duplicate sends after a retry: store a message id and skip repeats.
- User preferences (no marketing SMS) should be checked before queueing.

## 11. ✨ Recommendation engine

*Turn user activity and orders into personalised suggestions on the home screen.*

```mermaid
flowchart TD
  ua["User activity svc"]:::svc
  os["Order service"]:::svc
  k1(["Kafka<br/><small>UserActivity topic</small>"]):::q
  k2(["Kafka<br/><small>OrderCreation topic</small>"]):::q
  sub["Activity subscriber<br/><small>captures events</small>"]:::svc
  ks(["Kafka Streams<br/><small>real-time stream</small>"]):::q
  ch[("ClickHouse<br/><small>processed history</small>")]:::db
  sp["Spark pipeline<br/><small>build recos</small>"]:::svc
  es[("Elasticsearch<br/><small>recos for fast reads</small>")]:::db
  rs["Recommendation svc<br/><small>Node.js + GraphQL</small>"]:::svc
  ui["User app<br/><small>home screen</small>"]:::gw
  ua --> k1
  os --> k2
  k1 --> sub
  k2 --> sub
  sub --> ks
  ks -->|batches| sp
  sp -->|store| ch
  sp -->|index| es
  es -->|read| rs
  rs --> ui
  classDef svc fill:#e7f0ff,stroke:#3b6fd8
  classDef db fill:#e3f6e8,stroke:#2f9e5b
  classDef q fill:#fff3c4,stroke:#d99a00
  classDef ext fill:#eef1f5,stroke:#7b8794,stroke-dasharray:5 4
  classDef gw fill:#ede7ff,stroke:#6741d9
  classDef pci fill:#ffe3e3,stroke:#e03131,stroke-width:2px
```

> ✏️ Heavy processing happens offline; the app reads precomputed results from Elasticsearch.

**Step by step**

1. User activity and order events arrive on Kafka topics.
2. Activity event subscriber service captures them.
3. Kafka Streams carries the real-time stream to the data pipeline.
4. Spark pipeline jobs transform the data in batches and build recommendations.
5. Processed data is stored in ClickHouse for analytics and queries.
6. Recommendations are indexed into Elasticsearch for fast reads.
7. Recommendation service (Node.js APIs with GraphQL) serves the app's home screen.

| Component | Store / technology | Role |
|---|---|---|
| Activity event subscriber | Service | Collects activity and order events |
| Kafka Streams | Stream processing | Real-time event flow |
| Spark pipeline | Apache Spark | Transforms data, builds recommendations |
| ClickHouse | Columnar DB | Fast analytical queries on processed data |
| Elasticsearch | Index | Low-latency reads of results |
| Recommendation service | Node.js + GraphQL | Serves selected fields to the UI |

> 💡 **Key lesson:** Precompute, then serve. Expensive model work runs in the pipeline; the request path is just an index lookup, so the home screen stays fast.

**⚠️ What can go wrong / interview follow-ups**

- A new user has no history (cold start): fall back to popular items in their area.
- Recommendations are hours old: add real-time features (what is open, what is in stock) at serving time.
- Why ClickHouse over Cassandra? The author found Cassandra slow for large read scans; ClickHouse is built for them.

## 12. 🧠 Patterns to remember

| Pattern | Why it matters | Where |
|---|---|---|
| One gateway per user type | Independent scaling and security | Section 1 |
| CQRS: separate write DB and read index | Fast reads without loading the write DB | Sections 2, 5 |
| Event-driven via Kafka and queues | Services do not call each other in long chains | All |
| Every failure has a queue | Failed publish, failed order, no driver, failed send | Sections 2, 5, 6, 8 |
| Isolate sensitive parts | PCI-DSS zone for payments | Section 5 |
| Precompute heavy work | Recommendations served from an index | Section 9 |

## 13. 🔍 Critique and alternatives

| Area | In the original | Concern | Better option |
|---|---|---|---|
| Cross-service transactions | RabbitMQ to avoid transaction loss | A queue is not a transaction | Saga + transactional outbox, idempotency keys |
| Driver matching | Spark pipeline jobs | Batch latency is too high for live assignment | In-memory matcher in short windows (e.g. 10–30 s) |
| Live driver location | Aerospike | Another database to operate | Redis GEO, unless scale needs SSD-backed storage |
| Consumer login | Active Directory | Built for employees | Consumer identity service with OTP + JWT |
| Number of databases | Postgres, Mongo, Aerospike, ClickHouse, Redis, ES | High operational cost | Justify each; merge where possible |
| Fast stock changes | Not shown | Publishing path is slow | Direct cache flag for out-of-stock |
| Numbers | None given | Interviewers expect estimates | Add QPS, storage and peak estimates |

## 14. 📝 Practice questions

1. **A customer taps "Place order" twice because the app froze. How does the design avoid two orders and two charges?**

   <details><summary>Answer</summary>The app sends the same idempotency key with both requests. Order service and Payment service store the key; the second request returns the first result instead of creating a new order or charge.</details>

2. **Elasticsearch is down. Which features break, and which keep working?**

   <details><summary>Answer</summary>Search, browsing, order history (Order query service) and recommendations degrade, because they read from Elasticsearch. Placing orders, payments, driver finding and tracking keep working because they use Postgres, Redis, Aerospike and Kafka.</details>

3. **Why does the design use both a message queue (MQ) and Kafka?**

   <details><summary>Answer</summary>The MQ handles task-style messages that one consumer must process once, such as failed orders and cancellations. Kafka handles high-volume streams that several consumers read and may replay, such as order events, activity and driver locations.</details>

4. **No driver is found for 10 minutes. Walk through what happens.**

   <details><summary>Answer</summary>Spark jobs fail to match, a message goes to CancelOrderQueue, Notification service tells the customer, and Order service cancels the order and triggers the refund in Payment service.</details>

5. **An OTP SMS arrives 3 minutes late during a sale. Which part of the notification design should prevent this?**

   <details><summary>Answer</summary>Topic filtering should route OTPs to the Lambda path, which skips the SMS queue. If OTPs were going through the bulk SMS queue, that routing rule is the bug.</details>

> 🏠 **Homework (answer in chat):** trace *"user taps Place order" → "driver assigned"*: each service and queue in order, the store each writes to, and what happens if payment fails.

## 15. ⏱️ Your 45-minute game plan

| Time | Step | What to cover |
|---|---|---|
| 5 min | Requirements | Users, features, scale, what's out of scope |
| 5 min | Estimates | Orders/s, reads/s, GPS pings/s, storage |
| 10 min | High-level design | Apps → gateways → engines → stores → Kafka |
| 15 min | Deep dives | Order + payment, driver matching, tracking |
| 5 min | Trade-offs | SQL vs NoSQL, Kafka vs MQ, batch vs real-time |
| 5 min | Failures + wrap-up | No driver, payment fails, peak load, monitoring |

> "Clarify, estimate, draw, dive, trade off. Then wrap up."
