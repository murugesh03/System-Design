# System Design: Complete Guide — Beginner to Advanced

> **A comprehensive, end-to-end reference covering every major topic in modern system design.**

---

## Table of Contents

1. [Introduction to System Design](#1-introduction-to-system-design)
2. [Core Concepts & Fundamentals](#2-core-concepts--fundamentals)
3. [Networking Basics](#3-networking-basics)
4. [APIs & Communication Protocols](#4-apis--communication-protocols)
5. [Databases](#5-databases)
6. [Caching](#6-caching)
7. [Message Queues & Event-Driven Architecture](#7-message-queues--event-driven-architecture)
8. [Load Balancing](#8-load-balancing)
9. [Scalability](#9-scalability)
10. [High Availability & Fault Tolerance](#10-high-availability--fault-tolerance)
11. [Content Delivery Networks (CDN)](#11-content-delivery-networks-cdn)
12. [Storage Systems](#12-storage-systems)
13. [Microservices Architecture](#13-microservices-architecture)
14. [Security in System Design](#14-security-in-system-design)
15. [Observability: Monitoring, Logging & Tracing](#15-observability-monitoring-logging--tracing)
16. [Rate Limiting & Throttling](#16-rate-limiting--throttling)
17. [Search Systems](#17-search-systems)
18. [Real-Time Systems](#18-real-time-systems)
19. [Distributed Systems Deep Dive](#19-distributed-systems-deep-dive)
20. [Data Pipelines & Stream Processing](#20-data-pipelines--stream-processing)
21. [Design Patterns for Large-Scale Systems](#21-design-patterns-for-large-scale-systems)
22. [Cloud & Infrastructure](#22-cloud--infrastructure)
23. [Case Studies: Classic System Designs](#23-case-studies-classic-system-designs)
24. [System Design Interview Framework](#24-system-design-interview-framework)
25. [NewSQL: Globally Distributed Relational Databases](#25-newsql-globally-distributed-relational-databases)
26. [Multi-Tenancy Patterns](#26-multi-tenancy-patterns)
27. [API Design Best Practices & Idempotency](#27-api-design-best-practices--idempotency)
28. [Timeout, Deadline Propagation & Backpressure](#28-timeout-deadline-propagation--backpressure)
29. [Feature Flags & Progressive Delivery](#29-feature-flags--progressive-delivery)
30. [Machine Learning System Design](#30-machine-learning-system-design)
31. [Distributed Transactions: 2PC and 3PC](#31-distributed-transactions-2pc-and-3pc)
32. [CRDTs: Conflict-Free Replicated Data Types](#32-crdts-conflict-free-replicated-data-types)
33. [Bloom Filters & Probabilistic Data Structures](#33-bloom-filters--probabilistic-data-structures)
34. [Compliance: GDPR, HIPAA, and PCI-DSS](#34-compliance-gdpr-hipaa-and-pci-dss)
35. [FinOps: Cloud Cost Optimization](#35-finops-cloud-cost-optimization)
36. [Incident Management & On-Call](#36-incident-management--on-call)
37. [Serverless Architecture Deep Dive](#37-serverless-architecture-deep-dive)
38. [Low-Level Design (LLD) Patterns](#38-low-level-design-lld-patterns)
39. [Extended Case Studies](#39-extended-case-studies)
40. [System Design Interview: Advanced Frameworks](#40-system-design-interview-advanced-frameworks)

---

## 1. Introduction to System Design

### What is System Design?

System design is the process of defining the architecture, components, modules, interfaces, and data flow of a system to satisfy a set of requirements. It bridges the gap between a problem statement and a working, scalable solution.

### Why System Design Matters

- Real-world software serves millions (or billions) of users
- Poor design leads to outages, data loss, and poor user experience
- Good design enables a system to scale, evolve, and stay reliable
- It is a critical skill for senior software engineers and architects

### Types of System Design

**High-Level Design (HLD)** — Architecture overview: components, services, data flow, and technology choices.

**Low-Level Design (LLD)** — Detailed design: class diagrams, API contracts, database schemas, and algorithms.

### Key Goals of Any System

- **Reliability** — The system works correctly even when things fail
- **Scalability** — The system handles growth gracefully
- **Availability** — The system is accessible when users need it
- **Performance** — The system responds within acceptable latency bounds
- **Maintainability** — The system is easy to change and operate
- **Security** — The system protects data and prevents abuse
- **Cost-effectiveness** — The system operates within budget

---

## 2. Core Concepts & Fundamentals

### Latency vs. Throughput

**Latency** is the time it takes to complete a single operation (e.g., responding to one HTTP request). It is measured in milliseconds.

**Throughput** is the number of operations completed per unit of time (e.g., requests per second — RPS). A system can have high throughput but also high latency if many operations are batched.

Typical latency benchmarks to remember:

| Operation | Approximate Latency |
|-----------|-------------------|
| L1 cache reference | 0.5 ns |
| L2 cache reference | 7 ns |
| RAM reference | 100 ns |
| SSD random read | 150 µs |
| HDD seek | 10 ms |
| Network round-trip (same DC) | 0.5 ms |
| Network round-trip (cross-continent) | 150 ms |

### Reliability

Reliability means a system does what it is supposed to do, even in the face of hardware failures, software bugs, or human error.

Key reliability patterns include: replication, redundancy, graceful degradation, and retry logic with exponential backoff.

### Availability

Availability is expressed as a percentage of uptime over a given period.

| Availability | Downtime per Year | Downtime per Month |
|---|---|---|
| 99% ("two nines") | ~3.65 days | ~7.3 hours |
| 99.9% ("three nines") | ~8.77 hours | ~43.8 minutes |
| 99.99% ("four nines") | ~52.6 minutes | ~4.4 minutes |
| 99.999% ("five nines") | ~5.26 minutes | ~26 seconds |

### CAP Theorem

The CAP theorem states that in a distributed system, you can only guarantee **two** of the following three properties simultaneously:

- **Consistency (C)** — Every read receives the most recent write or an error
- **Availability (A)** — Every request receives a response (not necessarily the latest data)
- **Partition Tolerance (P)** — The system continues to operate despite network partitions

Since network partitions are unavoidable in real distributed systems, designers must choose between **CP** (consistency + partition tolerance) and **AP** (availability + partition tolerance).

Examples:
- **CP systems**: HBase, Zookeeper, MongoDB (in certain configurations)
- **AP systems**: Cassandra, DynamoDB, CouchDB

### PACELC Theorem

An extension of CAP that also considers **latency vs. consistency** when the network is working normally:

- If there is a **Partition (P)**, choose between Availability (A) or Consistency (C).
- **Else (E)**, even without partition, choose between Latency (L) and Consistency (C).

### Consistency Models

**Strong consistency** — After a write completes, all subsequent reads return that value. Example: relational databases with serializable transactions.

**Eventual consistency** — If no new updates are made, all replicas will eventually converge to the same value. Example: DNS propagation, Amazon S3.

**Read-your-own-writes consistency** — A user always sees their own writes, even if other users may see stale data.

**Causal consistency** — Operations that are causally related are seen in the correct order by all nodes.

**Monotonic read consistency** — Once a user reads a value, they never see an older value in future reads.

### SLA, SLO, and SLI

**SLI (Service Level Indicator)** — A quantitative measure of service behavior. Example: request latency, error rate.

**SLO (Service Level Objective)** — A target value for an SLI. Example: "99th percentile latency < 200ms."

**SLA (Service Level Agreement)** — A contract with the customer specifying consequences if SLOs are not met.

---

## 3. Networking Basics

### OSI Model

The Open Systems Interconnection model has 7 layers:

| Layer | Name | Examples |
|---|---|---|
| 7 | Application | HTTP, HTTPS, FTP, DNS, SMTP |
| 6 | Presentation | TLS/SSL, JPEG, MPEG |
| 5 | Session | NetBIOS, RPC |
| 4 | Transport | TCP, UDP |
| 3 | Network | IP, ICMP, OSPF |
| 2 | Data Link | Ethernet, Wi-Fi (802.11), ARP |
| 1 | Physical | Cables, fiber, radio signals |

### TCP vs. UDP

**TCP (Transmission Control Protocol)**:
- Connection-oriented (three-way handshake: SYN, SYN-ACK, ACK)
- Reliable delivery with ordered packets and retransmission
- Slower due to overhead
- Use cases: HTTP/HTTPS, email, file transfer, databases

**UDP (User Datagram Protocol)**:
- Connectionless, no guarantee of delivery or ordering
- Faster with lower overhead
- Use cases: video streaming, gaming, DNS, VoIP, WebRTC

### HTTP Versions

**HTTP/1.1** — Text-based, one request per TCP connection (or persistent connections with pipelining). Head-of-line blocking is a major drawback.

**HTTP/2** — Binary protocol, multiplexed streams over a single TCP connection, header compression (HPACK), server push. Significantly faster than HTTP/1.1.

**HTTP/3** — Built on QUIC (UDP-based), eliminates TCP head-of-line blocking, faster connection establishment, better performance on lossy networks.

### DNS (Domain Name System)

DNS translates human-readable domain names (e.g., `google.com`) into IP addresses. DNS resolution involves:

1. Browser cache
2. OS cache
3. Recursive resolver (your ISP or public DNS like 8.8.8.8)
4. Root nameserver → TLD nameserver → Authoritative nameserver

**Record types**: A (IPv4), AAAA (IPv6), CNAME (alias), MX (mail), NS (nameserver), TXT (verification), SRV (service location).

**DNS TTL** — Time to live controls how long records are cached. Lower TTL = faster propagation but more DNS queries.

### IP Addresses & Subnetting

**IPv4**: 32-bit addresses (e.g., 192.168.1.1), ~4.3 billion total.

**IPv6**: 128-bit addresses (e.g., 2001:0db8::1), virtually unlimited.

**Private IP ranges**: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16.

**CIDR notation**: 192.168.1.0/24 means 256 addresses (first 24 bits fixed).

### Proxies

**Forward proxy** — Sits in front of clients. The server doesn't know who the real client is. Used for anonymity, content filtering, and caching. Example: corporate web proxies.

**Reverse proxy** — Sits in front of servers. The client doesn't know which server responded. Used for load balancing, SSL termination, caching, and security. Examples: Nginx, HAProxy, Cloudflare.

---

## 4. APIs & Communication Protocols

### REST (Representational State Transfer)

REST is an architectural style for building APIs over HTTP. Key constraints:

- **Stateless** — Each request contains all the information needed; the server stores no client session
- **Client-server separation** — Decoupled frontend and backend
- **Uniform interface** — Standard HTTP methods (GET, POST, PUT, PATCH, DELETE)
- **Cacheable** — Responses can be cached
- **Resource-based** — Everything is a resource identified by a URL

**HTTP Status Codes**:
- 2xx: Success (200 OK, 201 Created, 204 No Content)
- 3xx: Redirection (301 Moved Permanently, 304 Not Modified)
- 4xx: Client errors (400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many Requests)
- 5xx: Server errors (500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable)

### GraphQL

GraphQL is a query language for APIs that lets clients request exactly the data they need.

**Advantages**: No over-fetching or under-fetching, strongly typed schema, introspection, single endpoint.

**Disadvantages**: Complex caching (queries vary), potential for expensive queries (query complexity limiting needed), higher learning curve.

**Use cases**: Mobile apps with bandwidth constraints, flexible frontends, BFF (Backend for Frontend) pattern.

### gRPC

gRPC is a high-performance RPC framework using Protocol Buffers (binary serialization) and HTTP/2.

**Advantages**: Strongly typed contracts, fast binary encoding (~5–10x smaller than JSON), bidirectional streaming, code generation for multiple languages.

**Disadvantages**: Not human-readable, limited browser support (requires gRPC-Web), more complex setup.

**Use cases**: Internal microservice communication, real-time streaming, high-throughput systems.

### WebSockets

WebSockets provide full-duplex communication over a single persistent TCP connection. After an HTTP upgrade handshake, both client and server can send messages at any time.

**Use cases**: Chat applications, live sports scores, collaborative editing, real-time dashboards, gaming.

### Server-Sent Events (SSE)

SSE is a one-way channel from server to client over HTTP. Simpler than WebSockets for cases where only the server pushes data.

**Use cases**: Live feeds, notifications, progress updates.

### Webhooks

Webhooks are HTTP callbacks where a server sends an HTTP POST to a pre-configured URL when an event occurs. This is a push model — the receiving server doesn't need to poll.

**Challenges**: Delivery guarantees (retry logic needed), security (validate signatures), idempotency (handle duplicate deliveries).

### API Versioning Strategies

- **URL versioning**: `/api/v1/users`, `/api/v2/users` — most common, clear but requires routing
- **Header versioning**: `Accept: application/vnd.myapp.v2+json` — cleaner URLs but less discoverable
- **Query parameter**: `/api/users?version=2` — simple but pollutes query string
- **Semantic versioning**: Deprecation policies and backward compatibility windows

---

## 5. Databases

### Relational Databases (RDBMS)

Relational databases store data in structured tables with predefined schemas. They use SQL for querying and provide ACID guarantees.

**ACID Properties**:
- **Atomicity** — A transaction either fully completes or fully rolls back; no partial updates
- **Consistency** — The database transitions from one valid state to another
- **Isolation** — Concurrent transactions don't interfere with each other
- **Durability** — Committed transactions survive system failures

**Popular RDBMS**: PostgreSQL, MySQL, Microsoft SQL Server, Oracle, SQLite.

**When to use**: Financial systems, e-commerce orders, user data with complex relationships, any use case requiring complex joins and transactions.

### Indexing

An index is a data structure (usually a B-tree or hash) that speeds up read queries at the cost of slower writes and additional storage.

**Types of indexes**:
- **Primary index** — On the primary key, automatically created
- **Secondary index** — On non-primary columns
- **Composite index** — On multiple columns; order matters (leftmost prefix rule)
- **Unique index** — Enforces uniqueness
- **Partial index** — On a subset of rows matching a condition
- **Full-text index** — Optimized for text search (GIN in PostgreSQL)
- **Covering index** — Contains all columns needed to satisfy a query without hitting the main table

**B-tree** — Default index type; efficient for equality and range queries, sorted order traversal.

**Hash index** — Faster for exact equality lookups; does not support range queries.

**When NOT to index**: Columns with low cardinality (e.g., boolean), frequently updated columns, small tables.

### Query Optimization

- Use `EXPLAIN` / `EXPLAIN ANALYZE` to understand query plans
- Avoid `SELECT *` — fetch only needed columns
- Avoid functions on indexed columns in WHERE clauses (prevents index use)
- Use pagination (`LIMIT`/`OFFSET` or cursor-based)
- Batch inserts instead of individual inserts
- Avoid N+1 query problems — use JOINs or eager loading

### Database Normalization

**1NF** — Eliminate repeating groups; each column holds atomic values.

**2NF** — 1NF + no partial dependencies on a composite primary key.

**3NF** — 2NF + no transitive dependencies (non-key column depending on another non-key column).

**BCNF** — Stricter form of 3NF; every determinant is a candidate key.

**Denormalization** — Intentionally introducing redundancy for read performance. Common in read-heavy systems and data warehouses.

### Database Transactions & Isolation Levels

**Read phenomena**:
- **Dirty read** — Reading uncommitted data from another transaction
- **Non-repeatable read** — Reading the same row twice gets different values (another transaction updated it)
- **Phantom read** — A query returns different rows on repeated execution (another transaction inserted/deleted rows)

**Isolation levels** (weakest to strongest):
- **Read Uncommitted** — All phenomena possible; fastest
- **Read Committed** — Prevents dirty reads (PostgreSQL default)
- **Repeatable Read** — Prevents dirty and non-repeatable reads (MySQL default)
- **Serializable** — Full isolation; prevents all phenomena; slowest

### NoSQL Databases

NoSQL databases trade some ACID guarantees for scalability, flexibility, and performance in specific use cases.

**Document Stores** — Store JSON-like documents. Schema-flexible. Good for hierarchical data.
Examples: MongoDB, CouchDB, Firestore.
Use cases: User profiles, product catalogs, content management.

**Key-Value Stores** — Simple map of key → value. Extremely fast.
Examples: Redis, DynamoDB, Memcached.
Use cases: Caching, sessions, leaderboards, shopping carts.

**Wide-Column Stores** — Tables with dynamic columns per row. Designed for very high write throughput.
Examples: Apache Cassandra, HBase, Google Bigtable.
Use cases: Time series data, IoT sensor data, audit logs, analytics.

**Graph Databases** — Nodes and edges representing relationships. Efficient graph traversals.
Examples: Neo4j, Amazon Neptune, ArangoDB.
Use cases: Social networks, recommendation engines, fraud detection, knowledge graphs.

**Time-Series Databases** — Optimized for time-stamped data with sequential reads/writes and efficient aggregation.
Examples: InfluxDB, TimescaleDB, Prometheus.
Use cases: Metrics, monitoring, financial tick data, IoT.

### Database Scaling

**Vertical Scaling (Scale Up)** — Add more CPU/RAM/storage to a single server. Simple but has a hard limit and creates a single point of failure.

**Horizontal Scaling (Scale Out)** — Distribute data across multiple servers.

**Read Replicas** — Primary handles writes; replicas serve reads. Lag can cause stale reads. Good for read-heavy workloads (e.g., 80/20 read/write split).

**Sharding (Horizontal Partitioning)** — Split data across multiple databases based on a shard key.

Sharding strategies:
- **Range-based** — Shard by value range (e.g., users A–M on shard 1). Simple but can create hotspots.
- **Hash-based** — Apply hash function to shard key. Uniform distribution but range queries are difficult.
- **Directory-based** — A lookup service maps keys to shards. Flexible but adds complexity and a single point of failure.
- **Geographic** — Data stored near users. Reduces latency.

**Sharding challenges**: Cross-shard joins, distributed transactions, rebalancing when adding shards, hotspot keys.

**Connection Pooling** — Reuse database connections instead of creating new ones per request. Tools: PgBouncer (PostgreSQL), HikariCP (Java).

### OLTP vs. OLAP

**OLTP (Online Transaction Processing)** — Optimized for many concurrent short transactions (INSERT, UPDATE, DELETE). High write throughput. Normalized schema. Examples: Banking, e-commerce.

**OLAP (Online Analytical Processing)** — Optimized for complex analytical queries over large datasets. Read-heavy, aggregation-heavy. Denormalized or columnar schema. Examples: Business intelligence, reporting.

**Columnar Storage** — Stores data column-by-column rather than row-by-row. Extremely efficient for aggregations (SUM, AVG, COUNT) over specific columns. Examples: Amazon Redshift, BigQuery, ClickHouse, Apache Parquet.

---

## 6. Caching

### Why Cache?

Caching stores copies of frequently accessed data in a fast-access layer to reduce latency, database load, and computation cost.

Rule of thumb: A well-implemented cache can reduce database load by 80–95%.

### Caching Levels

**Client-side caching** — Browser cache, service workers. Controlled by HTTP headers (`Cache-Control`, `ETag`, `Expires`).

**CDN caching** — Static assets (images, JS, CSS) cached at edge locations globally.

**Application-level caching** — In-memory caching within the application process (e.g., Guava Cache, Caffeine).

**Distributed caching** — Shared cache across multiple application servers. Examples: Redis, Memcached.

**Database query cache** — Cache query results at the database level (largely deprecated in MySQL 8.0+; Redis preferred).

### Caching Strategies

**Cache-aside (Lazy Loading)**:
1. Application checks cache first
2. On miss: read from database, store in cache, return data
3. On hit: return cached data

Pros: Cache contains only requested data; cache failures don't break the system.
Cons: Cache miss causes three round trips; stale data risk.

**Write-through**:
Write to cache and database simultaneously. Cache is always consistent with the database.

Pros: No stale data; good for read-heavy workloads.
Cons: Write latency increases; cache may store rarely-read data.

**Write-behind (Write-back)**:
Write to cache immediately; asynchronously flush to database later.

Pros: Very fast writes; reduces database load.
Cons: Risk of data loss if cache fails before flushing; complex implementation.

**Refresh-ahead (Read-ahead)**:
Proactively refresh cache entries before they expire, based on access patterns.

Pros: Low latency for frequently accessed keys.
Cons: May cache data that is never used; complex to implement.

### Cache Eviction Policies

**LRU (Least Recently Used)** — Evict the item that was accessed least recently. Most common general-purpose policy.

**LFU (Least Frequently Used)** — Evict the item accessed least often. Better for workloads with popularity patterns.

**FIFO (First In, First Out)** — Evict the oldest item regardless of access frequency.

**TTL (Time to Live)** — Automatically expire items after a set duration.

**Random Replacement** — Evict a random item. Simple but unpredictable.

### Cache Invalidation Strategies

**TTL-based** — Set an expiry time. Simple but can serve stale data up to TTL duration.

**Event-driven invalidation** — Invalidate cache entries when the underlying data changes (e.g., publish cache invalidation events via message queue).

**Write-through invalidation** — Update cache on every database write.

**Versioned cache keys** — Include a version or timestamp in the key; deploy new key when data changes.

Cache invalidation is famously described as one of the two hard problems in computer science.

### Cache Pitfalls

**Cache stampede (Thundering Herd)** — Many requests simultaneously miss the cache and hammer the database. Mitigations: mutex/lock on cache miss, probabilistic early expiration, background refresh.

**Cache penetration** — Repeated queries for non-existent keys bypass the cache. Mitigation: cache null/empty results, use Bloom filters.

**Cache avalanche** — Many cache keys expire simultaneously, flooding the database. Mitigation: add jitter to TTL values, pre-warming the cache.

**Hot keys** — A single cache key receives disproportionate traffic. Mitigation: replicate hot keys, add local in-process caches.

### Redis Deep Dive

Redis is an in-memory data structure store that supports strings, lists, sets, sorted sets, hashes, streams, bitmaps, HyperLogLog, and geospatial indexes.

Key features:
- **Persistence**: RDB snapshots and AOF (Append-Only File) logs
- **Replication**: Master-replica with asynchronous replication
- **Clustering**: Hash-slot-based sharding across nodes
- **Pub/Sub**: Simple message publishing and subscription
- **Lua scripting**: Atomic multi-command operations
- **Transactions**: MULTI/EXEC for atomic command batches

Common Redis patterns:
- **Rate limiting**: INCR + EXPIRE or sorted sets with sliding windows
- **Session storage**: SETEX with TTL
- **Leaderboards**: Sorted sets (ZADD, ZRANK, ZRANGE)
- **Distributed locks**: SET NX EX (or Redlock algorithm for multi-node)
- **Job queues**: Lists (LPUSH/BRPOP) or dedicated tools like Sidekiq

---

## 7. Message Queues & Event-Driven Architecture

### Why Message Queues?

Message queues decouple producers and consumers, enabling:
- **Asynchronous processing** — Producer doesn't wait for consumer
- **Load leveling** — Buffer bursts of traffic
- **Fault tolerance** — Messages persist even if consumer is down
- **Fan-out** — One message delivered to many consumers

### Message Queue Concepts

**Producer** — Sends messages to the queue.

**Consumer** — Reads and processes messages from the queue.

**Queue** — A buffer that holds messages until consumed.

**Topic** — A named channel that producers publish to and consumers subscribe to (pub/sub model).

**Consumer group** — Multiple consumers sharing the work of processing a topic's messages (each message delivered to one consumer in the group).

**Dead Letter Queue (DLQ)** — Messages that fail processing after a maximum number of retries are moved here for later inspection.

**Acknowledgment (ACK)** — Consumer signals successful processing; the message is removed from the queue. Without ACK, unprocessed messages can be redelivered.

### Message Delivery Semantics

**At-most-once** — Message may be lost; never delivered twice. Fastest but no guarantees.

**At-least-once** — Message is never lost but may be delivered more than once. Consumers must be idempotent.

**Exactly-once** — Message delivered exactly once. Hardest to achieve; requires coordination between producer, broker, and consumer (e.g., Kafka transactions).

### Apache Kafka

Kafka is a distributed event streaming platform designed for high-throughput, fault-tolerant, and real-time data pipelines.

**Core concepts**:
- **Topic** — A category/feed for records
- **Partition** — Topics are divided into partitions for parallelism; each partition is an ordered, immutable log
- **Offset** — Each message in a partition has a unique sequential ID
- **Broker** — A Kafka server; a cluster has multiple brokers
- **Leader/Follower** — Each partition has one leader and zero or more follower replicas
- **Consumer group** — Partitions are assigned to consumers in a group; one partition → one consumer
- **Replication factor** — Number of copies of each partition
- **Retention** — Messages are retained for a configurable time (not deleted after consumption)

**Kafka guarantees**:
- Messages within a partition are ordered
- Messages are replicated for durability
- Consumers can replay messages by resetting offsets

**Use cases**: Activity tracking, metrics ingestion, log aggregation, event sourcing, stream processing.

### RabbitMQ

RabbitMQ is a traditional message broker using the AMQP protocol.

**Core concepts**:
- **Exchange** — Receives messages from producers and routes them to queues based on routing rules
- **Binding** — Rules connecting exchanges to queues
- **Exchange types**: Direct (exact routing key match), Topic (wildcard matching), Fanout (broadcast), Headers (header-based routing)
- **Message TTL** — Messages can expire
- **Priority queues** — Messages with higher priority processed first

**When to choose RabbitMQ over Kafka**: Need complex routing logic, per-message ACK, short-lived messages, traditional task queue patterns.

### Other Message Systems

**Amazon SQS** — Fully managed, serverless queue service. Standard queues (at-least-once) and FIFO queues (exactly-once, ordered).

**Amazon SNS** — Pub/sub notification service. Fan-out to SQS, Lambda, HTTP, email, SMS.

**Google Pub/Sub** — Managed pub/sub with global delivery.

**Redis Streams** — Append-only log structure with consumer groups; lighter-weight alternative to Kafka.

**NATS** — High-performance, cloud-native messaging. Very low latency.

### Event-Driven Architecture

In event-driven architecture, services communicate by producing and consuming events rather than direct API calls.

**Event sourcing** — Instead of storing only current state, store the full history of events that led to the current state. Enables replay, audit trails, and temporal queries.

**CQRS (Command Query Responsibility Segregation)** — Separate the write model (commands) from the read model (queries). Enables independent scaling and optimization of reads and writes.

**Saga pattern** — Manage distributed transactions as a sequence of local transactions, each publishing an event for the next step. If a step fails, compensating transactions undo previous steps.
- **Choreography saga** — Services react to each other's events; no central coordinator
- **Orchestration saga** — A central orchestrator directs each participant

---

## 8. Load Balancing

### What is Load Balancing?

A load balancer distributes incoming network traffic across multiple servers to ensure no single server is overwhelmed, improving availability and scalability.

### Load Balancing Algorithms

**Round Robin** — Requests distributed evenly in cyclic order. Simple but ignores server capacity or current load.

**Weighted Round Robin** — Servers assigned weights proportional to their capacity. Useful for heterogeneous servers.

**Least Connections** — Route to the server with the fewest active connections. Better for long-lived connections.

**Weighted Least Connections** — Least connections adjusted for server capacity weights.

**IP Hash (Sticky Sessions)** — Hash the client's IP to always route to the same server. Useful for stateful sessions.

**Least Response Time** — Route to the server with the lowest current response time and fewest connections.

**Random** — Route to a randomly selected server. Simple; works well with many healthy servers.

**Resource-Based** — Route based on actual server resource utilization (CPU, memory). Requires health agents on servers.

### Layer 4 vs. Layer 7 Load Balancing

**Layer 4 (Transport Layer)** — Makes routing decisions based on IP address and TCP/UDP port. Does not inspect packet content. Very fast.

**Layer 7 (Application Layer)** — Makes routing decisions based on HTTP headers, URLs, cookies, or request body. Enables content-based routing, SSL termination, and sticky sessions. More feature-rich but slightly slower.

### Health Checks

Load balancers continuously probe backend servers to detect failures and automatically route traffic away from unhealthy instances.

**Active health checks** — Load balancer probes servers at regular intervals (e.g., HTTP GET to `/health`).

**Passive health checks** — Load balancer monitors actual traffic for errors and timeouts.

Health check response should indicate service readiness — not just that the process is alive, but that it can serve traffic (database connected, dependencies available).

### Common Load Balancers

**Software**:
- **Nginx** — High-performance web server and reverse proxy with load balancing
- **HAProxy** — Dedicated, battle-tested load balancer with advanced features
- **Traefik** — Cloud-native, auto-discovers services in Kubernetes/Docker
- **Envoy** — High-performance proxy used as sidecar in service meshes

**Cloud-managed**:
- AWS: Application Load Balancer (L7), Network Load Balancer (L4), Classic LB
- GCP: Cloud Load Balancing (global, anycast)
- Azure: Azure Load Balancer, Application Gateway

### Global Load Balancing

For geographically distributed systems, DNS-based global load balancing routes users to the nearest data center using:
- **GeoDNS** — Return different IP addresses based on requester's geographic location
- **Anycast** — Multiple servers share the same IP address; routing protocols direct traffic to the nearest one (used by CDNs and Cloudflare)

---

## 9. Scalability

### Vertical vs. Horizontal Scaling

**Vertical scaling (Scale up)**: Upgrade to a larger machine (more CPU, RAM, faster storage). Limited by hardware ceilings, costly, single point of failure.

**Horizontal scaling (Scale out)**: Add more machines. Theoretically unlimited; requires stateless services and distributed state management.

### Stateless Services

A stateless service does not store session data locally. Any instance can handle any request. Enables horizontal scaling and simplifies deployment.

To make services stateless:
- Move session data to distributed cache (Redis)
- Move file uploads to object storage (S3)
- Use JWTs for authentication (token carries state)
- Use distributed configuration (etcd, Consul)

### Amdahl's Law

Amdahl's Law predicts the theoretical maximum speedup from parallelization:

`Speedup = 1 / (S + (1 - S) / N)`

Where S is the fraction of work that must be done serially, and N is the number of processors. Even with infinite processors, maximum speedup is `1/S`.

This law highlights the importance of identifying and minimizing serial bottlenecks.

### Database Scaling Patterns

**Read replicas** — Offload read traffic to replica databases. Accept eventual consistency on reads.

**Connection pooling** — Reuse expensive database connections; pool size tuned to database capacity.

**CQRS** — Separate read and write paths, each optimized independently.

**Materialized views** — Pre-compute expensive query results and store them as tables. Refresh periodically or on data change.

**Data partitioning (Sharding)** — Covered in the Databases section.

### Auto-Scaling

Automatically adjust the number of running instances based on load metrics.

**Reactive auto-scaling** — Scale based on current metrics (CPU > 70% → add instances). Includes a lag; may not react fast enough to sudden spikes.

**Predictive auto-scaling** — Use ML to forecast traffic and pre-scale before demand arrives. More proactive.

**Scheduled scaling** — Scale up at known busy times (e.g., every day at 9 AM).

### Microservices Scaling

Each service scales independently based on its own load, allowing efficient resource utilization. A checkout service can scale to 100 instances while a user profile service runs on 2.

---

## 10. High Availability & Fault Tolerance

### Single Point of Failure (SPOF)

A SPOF is any component whose failure would bring down the entire system. Eliminate SPOFs by adding redundancy at every layer: application servers, load balancers, databases, network links, and data centers.

### Redundancy Patterns

**Active-Active** — Multiple instances handle traffic simultaneously. Immediate failover; resources always in use. More complex consistency management.

**Active-Passive (Hot Standby)** — One active instance handles traffic; one or more passive instances are ready to take over. Simpler but wastes resources on standby.

**N+1 redundancy** — Run N+1 instances where N can handle full load. One instance can fail without impact.

### Failover Strategies

**Automatic failover** — Load balancer or orchestrator detects failure and redirects traffic automatically. Requires health checks and fast detection.

**Manual failover** — Human intervention required. Slower but avoids automated failover from misconfigured health checks.

**Circuit Breaker** — When a downstream service fails repeatedly, "open" the circuit and fail fast (return a default or error immediately) rather than waiting for timeouts. After a cooldown, allow a limited number of requests to test if service has recovered. Implemented in libraries like Hystrix, Resilience4j.

Circuit states:
- **Closed** — Normal operation; requests pass through
- **Open** — Failing; all requests rejected immediately
- **Half-Open** — Testing recovery; a few requests allowed through

### Bulkhead Pattern

Isolate components so a failure in one doesn't cascade to others. Named after the watertight compartments in ships. Implemented via separate thread pools, connection pools, or service instances per downstream dependency.

### Retry Logic

Automatically retry failed operations. Best practices:
- **Exponential backoff** — Increase wait time between retries exponentially (1s, 2s, 4s, 8s…)
- **Jitter** — Add randomness to retry intervals to prevent synchronized retries (thundering herd)
- **Max retries** — Limit total attempts
- **Idempotency** — Only retry safe and idempotent operations

### Graceful Degradation

When a non-critical service fails, return a degraded response rather than an error. Examples:
- Show cached product recommendations if the recommendation engine is down
- Show a static search page if the search autocomplete service fails
- Return empty list if social features are down

### Chaos Engineering

Deliberately inject failures into production (or staging) to test system resilience. The goal is to discover weaknesses before they cause real outages.

Chaos Monkey (Netflix) randomly terminates instances. Gremlin, Chaos Toolkit, and LitmusChaos are dedicated tools.

Principles: Hypothesize about steady state, introduce failure, observe, fix weaknesses.

### Disaster Recovery

**RTO (Recovery Time Objective)** — Maximum acceptable time to restore service after a disaster.

**RPO (Recovery Point Objective)** — Maximum acceptable data loss measured in time (e.g., can lose up to 1 hour of data).

**DR Strategies** (ordered by cost/complexity):
- **Backup & Restore** — Periodic backups restored manually. High RTO/RPO.
- **Pilot Light** — Minimal core systems running; scale up when needed.
- **Warm Standby** — Scaled-down but functional replica in another region.
- **Multi-site Active-Active** — Full capacity in multiple regions simultaneously. Lowest RTO/RPO; highest cost.

---

## 11. Content Delivery Networks (CDN)

### What is a CDN?

A CDN is a globally distributed network of servers (called Points of Presence — PoPs or edge nodes) that caches and delivers content from locations geographically close to end users.

### How CDNs Work

1. User requests `https://cdn.example.com/image.jpg`
2. DNS resolves to the nearest CDN edge node (via Anycast or GeoDNS)
3. Edge node checks its cache
4. **Cache hit**: Respond directly — low latency
5. **Cache miss**: Fetch from origin, cache it, respond to user

### CDN Benefits

- Reduced latency (files served from nearby PoPs)
- Offloads traffic from origin servers
- Protection against DDoS attacks (absorbs traffic at edge)
- Automatic failover if origin is down (serve stale content)
- SSL/TLS termination at edge
- Global redundancy

### CDN Cache Control

Controlled via HTTP headers:
- `Cache-Control: max-age=86400` — Cache for 1 day
- `Cache-Control: no-cache` — Must revalidate with origin before serving
- `Cache-Control: no-store` — Never cache
- `ETag` — Version identifier; browser sends back to check freshness
- `Vary: Accept-Encoding` — Cache separate versions for different encodings

**Cache busting** — Append a hash or version to asset filenames (e.g., `app.a3f2b1.js`) so new deployments invalidate cached assets without waiting for TTL expiry.

### CDN Use Cases

- Static asset delivery (images, CSS, JavaScript)
- Video streaming (HLS/DASH segments cached at edge)
- API acceleration (edge caching of GET responses)
- Edge computing (run code at PoPs to reduce round trips)
- WebSocket proxying and acceleration

### Popular CDN Providers

Cloudflare, Amazon CloudFront, Akamai, Fastly, Google Cloud CDN, Azure CDN.

---

## 12. Storage Systems

### Block Storage

Block storage stores data as fixed-size blocks. The OS sees it as a raw disk and manages the filesystem.

Examples: AWS EBS, Google Persistent Disk, Azure Disk Storage.

Use cases: OS volumes, databases (PostgreSQL, MySQL), high-IOPS workloads.

### Object Storage

Object storage stores data as objects (data + metadata + unique ID) in a flat namespace. Highly scalable, durable, and accessible via HTTP APIs.

Examples: Amazon S3, Google Cloud Storage, Azure Blob Storage, MinIO (self-hosted).

Characteristics: Eventual consistency (though S3 is now strongly consistent), high durability (11 nines in S3), no filesystem operations, versioning support.

Use cases: Images, videos, backups, data lakes, static website hosting, log archives.

### File Storage (NAS)

Shared file system accessible over a network (NFS, SMB). Multiple servers can mount and access the same directory.

Examples: AWS EFS, Google Filestore, Azure Files.

Use cases: Shared configuration files, content management systems, home directories.

### Data Warehouses

Optimized for large-scale analytical queries over structured data.

Examples: Amazon Redshift, Google BigQuery, Snowflake, Azure Synapse, ClickHouse.

Characteristics: Columnar storage, MPP (Massively Parallel Processing), petabyte scale, SQL interface, separation of storage and compute (modern warehouses).

**ELT vs. ETL**:
- **ETL** (Extract, Transform, Load) — Transform data before loading. Appropriate when warehouse cannot handle raw data.
- **ELT** (Extract, Load, Transform) — Load raw data then transform in-warehouse. Modern approach; warehouses are powerful enough to transform at scale.

### Data Lakes

Store raw data in its native format (structured, semi-structured, unstructured) at any scale. Transform data on read as needed ("schema on read").

Examples: AWS S3 + Glue, Azure Data Lake Storage, Google Cloud Storage + Dataproc, Databricks Delta Lake.

**Data Lakehouse** — Combines data lake flexibility with data warehouse reliability. ACID transactions on object storage. Examples: Delta Lake, Apache Iceberg, Apache Hudi.

---

## 13. Microservices Architecture

### Monolith vs. Microservices

**Monolith** — Single deployable unit containing all functionality. Simple to develop initially, difficult to scale independently, hard to adopt new technologies per component, deployment risk increases as size grows.

**Microservices** — System decomposed into small, independently deployable services each responsible for a specific business capability.

Microservices advantages: Independent scaling, independent deployments, technology diversity, team autonomy, fault isolation.

Microservices disadvantages: Distributed systems complexity, network latency, data consistency challenges, operational overhead, harder debugging.

### Service Decomposition Strategies

**By business capability** — Each service maps to a business function (OrderService, PaymentService, UserService).

**By subdomain (Domain-Driven Design)** — Align services with bounded contexts in the domain model.

**Strangler Fig Pattern** — Incrementally migrate a monolith to microservices. Route specific functionality to new services while the monolith handles the rest. Gradually "strangle" the monolith.

### Service Communication

**Synchronous (REST, gRPC)** — Caller waits for response. Simple but creates tight coupling and cascading failures risk.

**Asynchronous (Message Queues, Events)** — Caller fires and forgets. Decoupled but harder to trace and debug.

**Service Mesh** — Infrastructure layer that handles service-to-service communication, including load balancing, observability, security (mTLS), and circuit breaking. Examples: Istio, Linkerd, Consul Connect.

### API Gateway

A single entry point for all client requests. The gateway handles:
- Request routing to appropriate services
- Authentication and authorization
- Rate limiting
- Request/response transformation
- SSL termination
- Caching
- Logging and analytics

Examples: AWS API Gateway, Kong, Apigee, Nginx, Envoy.

**Backend for Frontend (BFF)** — Create a dedicated API gateway per client type (mobile BFF, web BFF) to serve data in the optimal format for each.

### Service Discovery

As services scale and move, clients need to find service instances dynamically.

**Client-side discovery** — Client queries a service registry, gets instance addresses, and performs load balancing itself. Examples: Eureka + Ribbon.

**Server-side discovery** — Client makes request to load balancer/router; it queries the registry and routes the request. Examples: AWS ALB + ECS, Kubernetes Services.

**Service registries**: Consul, etcd, ZooKeeper, Eureka, Kubernetes etcd.

### Distributed Tracing

Track requests as they flow through multiple services. Each request gets a unique trace ID; each service operation is a span.

Examples: Jaeger, Zipkin, AWS X-Ray, Datadog APM, Tempo.

Follows OpenTelemetry standards for instrumentation.

### Containers & Kubernetes

**Containers (Docker)** — Package applications with their dependencies into portable, isolated units. Consistent environment from development to production.

**Kubernetes** — Container orchestration platform for deploying, scaling, and managing containerized applications.

Key Kubernetes concepts:
- **Pod** — Smallest deployable unit; one or more containers
- **Deployment** — Manages replica sets; handles rolling updates
- **Service** — Stable DNS name and IP for a set of pods
- **Ingress** — HTTP routing rules from outside the cluster
- **ConfigMap/Secret** — Externalize configuration from container images
- **HPA (Horizontal Pod Autoscaler)** — Scale pods based on CPU/memory/custom metrics
- **PersistentVolume** — Storage abstraction for stateful workloads

---

## 14. Security in System Design

### Authentication vs. Authorization

**Authentication (AuthN)** — Verify who you are. "Are you who you claim to be?"

**Authorization (AuthZ)** — Verify what you can do. "Are you allowed to do this?"

### Authentication Mechanisms

**Username/Password** — Passwords must be hashed using bcrypt, scrypt, or Argon2 (never MD5 or SHA-1). Add salt to prevent rainbow table attacks.

**Multi-Factor Authentication (MFA)** — Combine something you know (password) with something you have (TOTP code) or something you are (biometrics).

**OAuth 2.0** — Authorization framework that allows third-party applications to access a user's resources without exposing credentials. Flows: Authorization Code (for web apps), PKCE (for mobile/SPA), Client Credentials (for machine-to-machine), Device Code (for TVs/CLIs).

**OpenID Connect (OIDC)** — Identity layer on top of OAuth 2.0 for authentication. Provides an ID token (JWT) with user information.

**JWT (JSON Web Token)** — Compact, self-contained tokens with three Base64URL-encoded parts: header, payload, signature. Validated using the signing key — no database lookup required. Risk: cannot be revoked before expiry; use short expiry + refresh tokens.

**Session tokens** — Server-side sessions stored in a database or Redis; session ID sent to client as a cookie. More revocable than JWT but requires server-side storage.

### Authorization Models

**RBAC (Role-Based Access Control)** — Users assigned to roles; roles granted permissions. Simple and widely used.

**ABAC (Attribute-Based Access Control)** — Access decisions based on attributes of user, resource, and environment. More flexible and fine-grained.

**PBAC (Policy-Based Access Control)** — Centralized policies define access rules (e.g., AWS IAM, OPA).

**ACL (Access Control Lists)** — Per-resource list of who can do what.

### Transport Security

**TLS (Transport Layer Security)** — Encrypts data in transit. Always use TLS 1.2+ (TLS 1.3 preferred).

**mTLS (Mutual TLS)** — Both client and server authenticate each other with certificates. Used for service-to-service communication in microservices (service mesh).

**HTTPS Everywhere** — All external and internal traffic should use HTTPS.

**Certificate Pinning** — Mobile apps reject certificates not matching a known value, preventing MITM with rogue CAs.

### Common Vulnerabilities (OWASP Top 10)

- **Injection** (SQL, NoSQL, LDAP) — Sanitize and parameterize all inputs; use prepared statements
- **Broken Authentication** — Implement strong session management, MFA, secure password storage
- **Sensitive Data Exposure** — Encrypt data at rest and in transit; minimize exposure
- **Broken Access Control** — Enforce authorization server-side; deny by default
- **Security Misconfiguration** — Harden all components; disable default credentials; disable directory listing
- **XSS (Cross-Site Scripting)** — Encode output; use Content Security Policy (CSP)
- **Insecure Deserialization** — Validate and sanitize serialized data; use safe serialization libraries
- **SSRF (Server-Side Request Forgery)** — Validate and allowlist outbound URLs; block internal IP ranges
- **Vulnerable Dependencies** — Regularly scan and update dependencies (Dependabot, Snyk)

### Encryption

**Symmetric encryption** — Same key for encryption and decryption (AES-256). Fast; key distribution is the challenge.

**Asymmetric encryption** — Public key encrypts; private key decrypts (RSA, ECC). Slower; solves key distribution. Used for TLS handshake.

**Hashing** — One-way transformation; used for password storage (bcrypt), data integrity (SHA-256), and digital signatures.

**Envelope encryption** — Encrypt data with a data encryption key (DEK); encrypt the DEK with a key encryption key (KEK) managed by a KMS (AWS KMS, HashiCorp Vault). Efficient and secure key management.

### Security at Scale

**WAF (Web Application Firewall)** — Filters malicious HTTP traffic. Blocks common attacks (SQLi, XSS, CSRF).

**DDoS Protection** — Rate limiting, CAPTCHAs, CDN absorption, scrubbing centers, Anycast diffusion.

**Secrets Management** — Never hardcode secrets. Use HashiCorp Vault, AWS Secrets Manager, or environment-based secret injection in Kubernetes.

**Zero Trust Architecture** — "Never trust, always verify." Every request is authenticated and authorized regardless of network location. Implements least-privilege access, microsegmentation, and continuous validation.

---

## 15. Observability: Monitoring, Logging & Tracing

### The Three Pillars of Observability

**Metrics** — Quantitative measurements over time. Examples: request rate, error rate, latency percentiles, CPU utilization.

**Logs** — Discrete, timestamped records of events. Examples: error messages, request/response details, audit trails.

**Traces** — End-to-end records of a request's journey through distributed services.

### Metrics & Monitoring

**Key metrics to track** (RED method):
- **Rate** — Requests per second
- **Errors** — Error rate (5xx responses)
- **Duration** — Request latency (p50, p95, p99)

**USE method** for infrastructure:
- **Utilization** — % time resource is busy
- **Saturation** — Amount of work queued
- **Errors** — Error count

**Tools**: Prometheus (metrics collection and alerting), Grafana (dashboards), Datadog, New Relic, CloudWatch.

**Prometheus** uses a pull model — it scrapes metrics endpoints. Metrics are stored in a time-series database with labels for multi-dimensional querying.

### Alerting

Well-designed alerts should be:
- **Actionable** — Alert only when human action is needed
- **Low noise** — Avoid alert fatigue from false positives
- **SLO-based** — Alert on user-facing impact (error rate > 1%), not just symptoms (CPU > 80%)

Alert channels: PagerDuty, OpsGenie, Slack, email.

### Logging

**Structured logging** — Log in JSON format with consistent fields (timestamp, level, service, trace_id, message, context). Machine-parseable and queryable.

**Log levels**: DEBUG → INFO → WARN → ERROR → FATAL. Use appropriate levels; don't log sensitive data.

**Centralized logging** — Ship logs to a centralized system. Log pipeline: Application → Fluentd/Filebeat → Elasticsearch → Kibana (ELK stack), or Loki → Grafana.

**Log retention** — Balance cost vs. compliance and debugging needs. Compress and archive older logs to cold storage.

### Distributed Tracing

A trace is composed of spans. Each span represents a unit of work (e.g., an HTTP call, database query) with start/end time, tags, and logs.

**Propagation**: Trace context (trace ID, span ID) is passed between services via HTTP headers (W3C TraceContext standard, `traceparent` header).

**Tools**: Jaeger, Zipkin, AWS X-Ray, Honeycomb, Datadog APM.

**OpenTelemetry** — Vendor-neutral standard for instrumentation. One SDK for metrics, logs, and traces; export to any backend.

### Health Checks & Readiness Probes

**Liveness probe** — Is the process alive? If not, restart the container.

**Readiness probe** — Is the service ready to receive traffic? If not, remove from load balancer rotation.

**Startup probe** — Has the service finished initializing? Prevents premature liveness failures during slow startups.

Health endpoints should check: database connectivity, cache connectivity, external dependency availability.

---

## 16. Rate Limiting & Throttling

### Why Rate Limit?

Rate limiting protects APIs and services from abuse, ensures fair usage, and prevents one client from starving others.

### Rate Limiting Algorithms

**Fixed Window Counter** — Count requests in fixed time windows (e.g., 100 requests per minute). Simple but allows burst at window boundaries (up to 2× the limit).

**Sliding Window Log** — Store timestamp of every request; count requests in the last window duration. Accurate but memory-intensive for high traffic.

**Sliding Window Counter** — Approximate sliding window using two fixed windows and weighted averaging. Good balance of accuracy and memory efficiency.

**Token Bucket** — A bucket fills with tokens at a steady rate (one per interval). Each request consumes a token. Allows short bursts (use saved tokens). Most natural model.

**Leaky Bucket** — Requests enter a queue (bucket); processed at a constant rate. Smooths out bursts but doesn't allow short bursts. Guarantees steady output rate.

### Where to Apply Rate Limiting

- At the API gateway (global enforcement)
- Per user/client ID
- Per IP address
- Per endpoint
- Per tenant in multi-tenant systems

### Distributed Rate Limiting

In distributed systems, rate limiting state must be shared. Options:

**Centralized store (Redis)** — Use Redis atomic operations (INCR + EXPIRE, or Lua scripts) to count requests across all application nodes. Accurate but adds network hop.

**Sticky sessions** — Route a client to the same application node, which applies local rate limiting. Less accurate if nodes restart.

**Approximate algorithms** — Accept small inaccuracies in exchange for higher performance.

### Response to Rate-Limited Requests

Return `HTTP 429 Too Many Requests` with headers:
- `Retry-After: 30` — Seconds until client can retry
- `X-RateLimit-Limit: 100` — Maximum requests per window
- `X-RateLimit-Remaining: 0` — Requests remaining in current window
- `X-RateLimit-Reset: 1714000000` — Unix timestamp when window resets

---

## 17. Search Systems

### Full-Text Search Concepts

**Inverted Index** — Maps each word to the list of documents containing it. The core data structure of text search. Enables fast text lookup independent of corpus size.

**Tokenization** — Split text into tokens (words). Handle punctuation, whitespace, and special characters.

**Normalization** — Lowercase, remove accents, expand abbreviations.

**Stemming** — Reduce words to root form (e.g., "running" → "run"). Less precise.

**Lemmatization** — Reduce to dictionary form using language knowledge (e.g., "better" → "good"). More accurate but slower.

**Stop words** — Remove common words (the, a, is) that add noise to search.

**TF-IDF (Term Frequency–Inverse Document Frequency)** — Score relevance by balancing how often a term appears in a document (TF) vs. how rare it is across all documents (IDF). Rare terms that appear frequently in a document get high scores.

### Elasticsearch

Elasticsearch is a distributed, RESTful search and analytics engine built on Apache Lucene.

Core concepts:
- **Index** — Collection of documents (analogous to a database)
- **Document** — JSON object stored in an index
- **Shard** — A single Lucene instance; indexes are split into primary shards for distribution
- **Replica** — Copy of a shard for redundancy and read scaling
- **Mapping** — Schema definition for document fields and their types
- **Analyzer** — Pipeline of tokenizer + token filters applied to text

Query types:
- **Match** — Full-text search on analyzed text
- **Term** — Exact keyword matching (not analyzed)
- **Range** — Numeric or date range queries
- **Bool** — Combine must/should/must_not clauses
- **Nested** — Query inside nested objects
- **Geo** — Geographic distance/bounding box queries

**Relevance scoring** — BM25 algorithm (default in Elasticsearch 5+). Considers term frequency, inverse document frequency, and field length normalization.

### Search Architecture

For large-scale systems, search is typically a separate service:
1. Data changes in the primary database generate events (via CDC or application-level events)
2. Events flow to a search indexer (often via Kafka)
3. Indexer writes to Elasticsearch
4. Applications query the search service via API

This means the search index may be slightly stale — an acceptable trade-off for performance.

### Vector Search & Semantic Search

Traditional keyword search fails when users express intent in different words than the indexed content. Vector search addresses this.

**Embeddings** — Convert text (or images, audio) into dense numerical vectors using ML models. Semantically similar content has vectors close together in high-dimensional space.

**Approximate Nearest Neighbor (ANN)** — Efficient algorithms to find the most similar vectors without exhaustive comparison. Algorithms: HNSW, IVF, ScaNN.

**Vector databases**: Pinecone, Weaviate, Qdrant, Milvus, pgvector (PostgreSQL extension).

**Hybrid search** — Combine keyword search (BM25) with vector search and re-rank results. Captures both exact matches and semantic similarity.

---

## 18. Real-Time Systems

### WebSocket Architecture at Scale

WebSockets maintain persistent connections. This poses challenges:
- Connection state is on a specific server (sticky routing or shared state needed)
- Many idle connections consume server resources
- Horizontal scaling requires connection tracking

**Solutions**:
- Use a message broker (Redis Pub/Sub, Kafka) to fan out messages to all servers
- Maintain a mapping of user → server in Redis; route messages to the correct server
- Use a dedicated WebSocket gateway (e.g., Socket.IO with Redis adapter)

### Presence System

A presence system tracks online/offline status of users. Approach:
1. On connect, set key `presence:{userId}` in Redis with TTL
2. Client sends heartbeats to refresh TTL
3. On disconnect or TTL expiry, user is marked offline
4. Subscribers receive presence change events via Pub/Sub

### Notification System

Push notifications inform users of events even when they're not actively using the app.

**Mobile push**: APNS (iOS), FCM (Android). Store device tokens; send via platform APIs.

**Web push**: Push API + Service Workers. Uses VAPID keys.

**In-app notifications**: Delivered via WebSocket or SSE when user is online; stored for delivery when they reconnect.

**Architecture**: Event (e.g., someone liked your post) → message queue → notification service → fan-out to appropriate delivery channel → delivery to devices.

### Live Streaming Architecture

**Video ingestion**: Streamer sends RTMP stream to ingest server.

**Transcoding**: Convert to multiple quality levels (360p, 720p, 1080p) for adaptive bitrate streaming.

**Packaging**: Segment video into HLS (.m3u8 + .ts segments) or DASH chunks.

**Distribution**: Upload segments to object storage (S3) and distribute via CDN.

**Playback**: Client downloads manifest, selects appropriate quality, fetches segments from CDN.

**Low-latency streaming**: LL-HLS and LL-DASH reduce latency from 20–30s to 2–5s.

### Collaborative Editing

Real-time collaborative editing (like Google Docs) requires handling concurrent edits.

**Operational Transformation (OT)** — Transform operations so that concurrent edits produce a consistent result when applied in any order.

**Conflict-free Replicated Data Types (CRDTs)** — Data structures that automatically merge concurrent updates without conflicts. More robust than OT for distributed systems.

**Implementation**: Each edit is an operation (insert character at position N); operations are broadcast via WebSocket; clients apply remote operations using OT/CRDT.

---

## 19. Distributed Systems Deep Dive

### Consensus Algorithms

Consensus is the problem of getting distributed nodes to agree on a single value despite failures.

**Paxos** — Classic consensus algorithm. Notoriously complex to implement correctly. Two phases: Prepare/Promise and Accept/Accepted.

**Raft** — Designed for understandability. Same guarantees as Paxos but more practical. Used by etcd, CockroachDB, Consul. Three roles: Leader, Follower, Candidate.

Raft process:
1. **Leader election** — Candidates request votes after election timeout
2. **Log replication** — Leader appends entries, replicates to followers, commits when majority acknowledges
3. **Safety** — Committed entries are never overwritten; leader has most complete log

### Distributed Locking

Distributed locks coordinate access to shared resources across nodes.

**Redis SET NX EX** — Set key only if not exists with expiration. Simple but single Redis node is a SPOF.

**Redlock algorithm** — Lock acquired from majority of N Redis nodes (typically 5). More fault-tolerant but still has edge cases under certain failure scenarios.

**ZooKeeper** — Provides strong consistency for distributed coordination. More reliable but more complex.

**etcd** — Strongly consistent key-value store; `lease` feature enables distributed locks with TTL.

### Vector Clocks

Vector clocks track causality in distributed systems without synchronized clocks. Each node maintains a counter per node in the cluster; incremented on send and merged (take max) on receive.

Allows detection of: concurrent events, causal relationships (A happened before B), and conflict detection in optimistic replication.

### Gossip Protocol

Nodes periodically exchange state information with a random subset of peers. Information propagates through the cluster like a rumor. Eventually all nodes converge to the same state.

Properties: No central coordinator, resilient to node failures, O(log N) propagation time.

Used by: Cassandra (ring topology), DynamoDB, Amazon S3, Consul.

### Consistent Hashing

Consistent hashing minimizes remapping when nodes are added or removed from a cluster.

**Virtual nodes** — Each physical node is represented by multiple points on the ring. Ensures even distribution even with heterogeneous nodes and prevents hot spots when a node is removed.

Used by: DynamoDB, Cassandra, Memcached (ketama), CDN edge routing.

### Replication Strategies

**Single-leader replication** — All writes go to the leader; replicated to followers. Strong consistency for writes. Leader is a bottleneck.

**Multi-leader replication** — Multiple leaders accept writes; asynchronously replicate to each other. Higher write availability; conflict resolution required.

**Leaderless replication (Dynamo-style)** — Any node can accept writes; quorum-based reads and writes. `W + R > N` for consistency (W=write quorum, R=read quorum, N=replication factor). Used by Cassandra, DynamoDB, Riak.

**Quorum reads/writes**: With N=3, W=2, R=2:
- Write succeeds if 2/3 nodes acknowledge
- Read returns latest value if 2/3 nodes are read and the latest is identified
- Allows one node failure without impact

### Clock Synchronization

Wall clocks across distributed nodes can drift. NTP reduces drift to milliseconds but doesn't eliminate it.

**Logical clocks (Lamport timestamps)** — Integer counter that provides a partial ordering of events without physical time.

**Hybrid Logical Clocks (HLC)** — Combine physical time with logical clocks. Used by CockroachDB.

**Google TrueTime** — GPS + atomic clocks + uncertainty bound. Spanner uses this for globally distributed transactions.

---

## 20. Data Pipelines & Stream Processing

### Batch vs. Stream Processing

**Batch processing** — Process large volumes of accumulated data at scheduled intervals. High throughput, high latency. Example: Nightly ETL jobs.

**Stream processing** — Process data continuously as it arrives. Low latency, real-time insights. Example: Fraud detection on transactions.

**Lambda architecture** — Combine batch (accurate, high latency) and stream (approximate, low latency) processing layers. Queries merge results from both.

**Kappa architecture** — Process everything as streams; reprocess by replaying event log. Simpler than Lambda; requires a fast replay capability.

### Apache Kafka Streams & ksqlDB

**Kafka Streams** — Java library for building stream processing applications on top of Kafka. Stateful operations (joins, aggregations) with local RocksDB state stores.

**ksqlDB** — SQL-like interface for stream processing on Kafka. Define queries over topics; results materialized into new topics.

### Apache Flink

Flink is a distributed stream processing framework with exactly-once semantics, low latency, and high throughput.

Key features:
- **Stateful computations** — State stored in distributed fashion; checkpointed for fault tolerance
- **Event time processing** — Process events in event time order, not arrival time; handles out-of-order data
- **Watermarks** — Estimate how far behind event time the system is; trigger windows when watermark passes window boundary
- **Windowing** — Tumbling windows (fixed, non-overlapping), sliding windows (fixed size, overlapping), session windows (gap-based)

### Apache Spark

Spark is a unified analytics engine for large-scale data processing. Processes data as in-memory RDDs (Resilient Distributed Datasets) or DataFrames.

**Spark Streaming / Structured Streaming** — Micro-batch processing (near real-time). Treats streams as a series of small DataFrames.

Use cases: ETL, machine learning at scale (MLlib), graph processing (GraphX), SQL analytics (Spark SQL).

### Change Data Capture (CDC)

CDC captures row-level changes in a database and publishes them as events. This enables:
- Keeping search indexes up to date
- Replicating data between databases
- Building event-driven pipelines without changing application code
- Maintaining materialized views

**Methods**:
- **Log-based CDC** — Read database transaction logs (WAL in PostgreSQL, binlog in MySQL). Non-invasive, low latency. Tools: Debezium, AWS DMS.
- **Query-based CDC** — Poll database for rows modified after a timestamp. Higher latency; may miss deletes.
- **Trigger-based CDC** — Database triggers write changes to a staging table. High overhead.

---

## 21. Design Patterns for Large-Scale Systems

### Sidecar Pattern

Deploy a helper container alongside the main application container in the same pod/host. The sidecar handles cross-cutting concerns (logging, metrics, proxying, TLS) independently of the application.

Examples: Envoy proxy as a sidecar in a service mesh, logging agents, secrets injection.

### Ambassador Pattern

A proxy that handles network communication on behalf of the service. The service interacts with the ambassador as if it were a local resource.

Use cases: Translating protocols, adding retry logic, circuit breaking transparently.

### Strangler Fig Pattern

Incrementally replace a monolith with microservices. Route specific paths to new services; monolith handles the rest. Gradually "strangle" the old system.

### Outbox Pattern

Solves the dual-write problem: atomically write to both a database and a message queue.

Approach: Write to the database AND an "outbox" table in the same transaction. A background process reads the outbox and publishes to the message queue. Ensures events are published if and only if the database write succeeded.

### Saga Pattern

Manage distributed transactions as a series of local transactions with compensating rollbacks.

### CQRS (Command Query Responsibility Segregation)

Separate the write model (commands that change state) from the read model (queries that read state). Enables independent scaling and optimization.

### Event Sourcing

Store all changes as a sequence of events rather than just current state. Reconstruct current state by replaying events. Enables full audit trail, temporal queries, and event-driven architectures.

### Bulkhead

Isolate resources so failures in one component don't cascade. Use separate thread pools, connection pools, or service instances per dependency.

### Back-Pressure

In stream processing, back-pressure allows a slow consumer to signal a fast producer to slow down. Prevents memory exhaustion and cascading failures. Implemented in Reactive Streams (Project Reactor, RxJava).

### Two-Phase Commit (2PC)

A distributed transaction protocol ensuring atomicity across multiple databases.

Phase 1 (Prepare): Coordinator asks all participants if they can commit.
Phase 2 (Commit/Abort): If all say yes, coordinator sends commit; otherwise sends abort.

**Limitations**: Blocking protocol (coordinator crash can leave participants stuck), performance overhead. Generally avoided in microservices — use Sagas instead.

---

## 22. Cloud & Infrastructure

### Infrastructure as Code (IaC)

Manage infrastructure through code rather than manual configuration.

**Terraform** — Declarative IaC for multi-cloud. Define desired state; Terraform calculates and applies the diff.

**AWS CloudFormation / CDK** — AWS-native IaC. CDK allows defining infrastructure in TypeScript/Python/Java.

**Ansible** — Agentless configuration management over SSH. Good for provisioning and configuration.

**Pulumi** — IaC using general-purpose programming languages.

### CI/CD (Continuous Integration / Continuous Delivery)

**Continuous Integration (CI)** — Developers frequently merge code to a main branch; automated builds and tests run on every merge. Catches integration issues early.

**Continuous Delivery (CD)** — Every passing build is automatically deployed to staging. Deployment to production is triggered manually.

**Continuous Deployment** — Every passing build is automatically deployed to production.

**Deployment strategies**:
- **Blue-Green** — Two identical environments; switch traffic from blue (old) to green (new) instantly; easy rollback
- **Canary** — Route a small percentage of traffic to the new version; gradually increase; rollback if metrics degrade
- **Rolling** — Replace instances one by one; no downtime; mixed versions exist temporarily
- **Feature flags** — Deploy code with features toggled off; enable for specific users or percentages

**Tools**: GitHub Actions, GitLab CI, Jenkins, CircleCI, ArgoCD (GitOps for Kubernetes).

### Service Mesh

A service mesh provides infrastructure-level networking capabilities for microservices:
- **Traffic management** — Load balancing, retries, circuit breaking, traffic splitting
- **Security** — Automatic mTLS between services, certificate management
- **Observability** — Metrics, traces, and logs for all service-to-service communication

Examples: Istio, Linkerd, Consul Connect, AWS App Mesh.

### Serverless Architecture

Serverless allows deploying functions without managing servers. The cloud provider handles scaling, availability, and infrastructure.

**Function-as-a-Service (FaaS)**: AWS Lambda, Google Cloud Functions, Azure Functions.

Characteristics: Scales to zero (no cost when idle), scales to millions of requests, pay-per-invocation, cold start latency, stateless, maximum execution time limits.

Use cases: Event-driven processing, API backends, scheduled tasks, image/video processing.

**Limitations**: Cold starts, limited runtime duration, stateless (need external state stores), vendor lock-in, debugging complexity.

### Multi-Region Architecture

Deploy services across multiple geographic regions for:
- Lower latency (serve users from nearby region)
- Higher availability (region failure doesn't bring down the service)
- Disaster recovery

**Challenges**: Data synchronization, consistency across regions, increased operational complexity, higher cost.

**Active-Active multi-region**: Both regions serve traffic. Requires conflict resolution for writes. DynamoDB Global Tables, CockroachDB.

**Active-Passive multi-region**: Primary region serves traffic; secondary on standby. Simpler but failover takes time.

---

## 23. Case Studies: Classic System Designs

### URL Shortener (like bit.ly)

**Core features**: Create short URL from long URL, redirect short URL to long URL, analytics.

**Key design decisions**:
- **ID generation**: Use a base62 encoding of a unique numeric ID. Use a distributed ID generator (Snowflake, database sequence, Redis INCR) to avoid collisions.
- **Storage**: Store mappings in a database (id, short_code, long_url, created_at, user_id, click_count). Index on short_code.
- **Caching**: Cache short_code → long_url in Redis (extremely high read:write ratio). TTL-based eviction.
- **Redirect**: HTTP 301 (permanent, client caches) vs. 302 (temporary, every request tracked — use for analytics).
- **Analytics**: Track clicks asynchronously via Kafka to avoid slowing redirects.
- **Custom aliases**: Allow users to specify custom codes; check for conflicts.
- **Scale**: ~100M URLs stored; ~10B redirects/day → ~115K RPS. Cache handles most traffic.

### Design a Chat System (like WhatsApp)

**Core features**: 1:1 messaging, group chats, read receipts, online presence, media sharing.

**Key design decisions**:
- **Connection**: WebSocket for real-time bidirectional communication. One WebSocket server per group of connections.
- **Message routing**: User → WebSocket server → message service → Kafka → recipient WebSocket server → recipient. For offline users: store message, deliver on reconnect.
- **Storage**: Cassandra for messages (high write throughput, time-series access pattern; partition by conversation_id, sort by timestamp). Store media in S3.
- **Presence**: Redis with TTL per user; heartbeat mechanism.
- **Fan-out for groups**: For large groups, use async fan-out via Kafka. Deliver to each online member's WebSocket server.
- **Message ordering**: Use logical timestamps; last-write-wins within a conversation.
- **End-to-end encryption**: Keys generated on device; server stores encrypted messages it cannot read.

### Design a Social Media Feed (like Twitter/Instagram)

**Core features**: Post content, follow users, view feed (posts from followed users in reverse chronological order).

**Feed generation approaches**:

**Push model (Fan-out on write)**: When user A posts, push the post to the feeds of all A's followers. Fast reads (feed pre-computed), slow writes (fan-out to millions of followers for celebrities).

**Pull model (Fan-out on read)**: When user B loads feed, fetch recent posts from each followed user and merge. Slow reads, fast writes. Doesn't scale well for users following thousands of people.

**Hybrid**: Push for users with few followers; pull for celebrities (>N followers). Combine pre-computed feed with real-time celebrity posts at read time.

**Storage**: Redis sorted sets for user feeds (post ID as score → timestamp). Trim to last 1000 posts per feed. Cassandra or DynamoDB for post storage.

### Design a Ride-Sharing System (like Uber)

**Core features**: Request ride, match with driver, real-time location tracking, pricing, payment.

**Key design decisions**:
- **Location service**: Drivers send location updates every few seconds via WebSocket/HTTP. Store latest location in Redis (geospatial indexes — `GEOADD`, `GEORADIUS`).
- **Matching service**: When rider requests, query Redis for nearby drivers (< N km). Score candidates by proximity, rating, estimated arrival.
- **Geohashing**: Divide the world into grid cells. Group drivers by geohash cell. Efficient proximity queries.
- **Pricing**: Surge pricing based on supply/demand ratio per region.
- **Trip tracking**: Real-time location streamed to rider via WebSocket/SSE.
- **Consistency**: Optimistic locking on driver availability; driver atomically claimed via Redis when matched.
- **Scale**: ~10M drivers sending 4 updates/minute → 667K writes/second to location service.

### Design a Video Streaming Platform (like YouTube/Netflix)

**Core features**: Upload video, transcode, store, stream to users, recommendations.

**Key design decisions**:
- **Upload**: Direct upload from client to object storage (S3 pre-signed URLs). Split large videos into chunks and upload in parallel.
- **Transcoding**: Event-driven pipeline. Upload completion triggers transcoding jobs (AWS Elastic Transcoder, FFmpeg workers). Produce multiple quality levels (240p, 480p, 720p, 1080p, 4K).
- **Storage**: Processed video segments stored in S3. Metadata in PostgreSQL.
- **Streaming protocol**: HLS or DASH for adaptive bitrate streaming. Client selects quality based on bandwidth.
- **CDN**: Distribute video segments to CDN edge nodes closest to viewers.
- **Recommendations**: User behavior (views, watch time, likes) → batch ML model training → serve recommendations from pre-computed lists stored in Redis/DynamoDB.
- **Thumbnail generation**: Extract frames, generate thumbnails, run A/B tests on click-through rate.

### Design a Distributed Key-Value Store

**Core features**: GET, PUT, DELETE operations; high availability; scalability.

**Key design decisions**:
- **Consistent hashing**: Distribute keys across nodes. Virtual nodes for even distribution.
- **Replication**: Replicate each key to N successor nodes on the ring (e.g., N=3).
- **Quorum**: W=2, R=2 for strong consistency; W=1, R=1 for availability.
- **Conflict resolution**: Vector clocks to detect concurrent writes; last-write-wins or client-side resolution.
- **Gossip protocol**: Nodes share state (membership, failures) through gossip.
- **Failure detection**: Heartbeat + timeout; phi accrual failure detector for adaptive detection.
- **Compaction (LSM trees)**: Writes go to in-memory memtable; flushed to SSTable files; compaction merges files. Used by Cassandra, RocksDB.

---

## 24. System Design Interview Framework

### The RESHADED Framework

A structured approach to system design interviews:

**R — Requirements**: Clarify functional and non-functional requirements. Ask about scale, consistency needs, latency targets, and which features are in scope.

**E — Estimation**: Back-of-envelope calculations for QPS, storage, bandwidth, and memory needs.

**S — Scale & API**: Define the API endpoints and data models at a high level.

**H — High-Level Design**: Draw the core components and data flow. Start simple.

**A — Algorithms & Key Components**: Deep dive into the most critical or interesting parts.

**D — Deep Dive**: Discuss trade-offs, edge cases, and potential failure scenarios.

**E — Evolution**: How does the system evolve with 10× or 100× growth?

**D — Discuss Trade-offs**: Compare alternatives; justify decisions.

### Estimation Cheat Sheet

**Powers of 10**:
- 10^3 = 1 Thousand (1 KB)
- 10^6 = 1 Million (1 MB)
- 10^9 = 1 Billion (1 GB)
- 10^12 = 1 Trillion (1 TB)
- 10^15 = 1 Quadrillion (1 PB)

**Throughput estimation**:
- 1M requests/day ≈ 12 RPS
- 100M requests/day ≈ 1,200 RPS
- 1B requests/day ≈ 12,000 RPS

**Storage estimation example** (Twitter):
- 500M tweets/day
- Average tweet = 280 chars = ~300 bytes (with metadata) ≈ 1 KB
- Daily: 500M × 1 KB = 500 GB/day
- 5-year storage: 500 GB × 365 × 5 ≈ 900 TB

**Common request sizes**: API request ≈ 1 KB, image ≈ 300 KB, video minute ≈ 50 MB.

### Key Questions to Always Ask

- What is the expected scale? (users, QPS, data volume)
- What are the read:write ratios?
- What consistency model is acceptable? (strong vs. eventual)
- What are the latency requirements? (p50, p99)
- Is the system global or regional?
- What happens during partial failures?
- What are the most critical features for the MVP?
- Are there regulatory requirements? (GDPR, PCI-DSS, HIPAA)

### Common Trade-offs to Discuss

| Trade-off | Considerations |
|---|---|
| Consistency vs. Availability | CAP theorem; business requirements |
| Latency vs. Consistency | Strong reads vs. eventual reads from cache |
| Performance vs. Cost | Over-provisioning vs. right-sizing |
| Simplicity vs. Flexibility | Monolith vs. microservices |
| Build vs. Buy | Custom solution vs. managed service |
| Sync vs. Async | User experience vs. decoupling |
| Normalization vs. Denormalization | Data integrity vs. query performance |

---

## Appendix: Quick Reference

### Technology Selection Guide

| Need | Options |
|---|---|
| Relational data + ACID | PostgreSQL, MySQL |
| Key-value caching | Redis, Memcached |
| Document storage | MongoDB, Firestore |
| Wide-column / high write | Cassandra, HBase |
| Time-series data | InfluxDB, TimescaleDB |
| Full-text search | Elasticsearch, OpenSearch |
| Vector search | Pinecone, Weaviate, pgvector |
| Message queue | Kafka, RabbitMQ, SQS |
| Object storage | S3, GCS, Azure Blob |
| CDN | Cloudflare, CloudFront, Fastly |
| Container orchestration | Kubernetes, ECS |
| Service mesh | Istio, Linkerd |
| Metrics & monitoring | Prometheus + Grafana, Datadog |
| Distributed tracing | Jaeger, Zipkin, Tempo |
| Secrets management | HashiCorp Vault, AWS Secrets Manager |
| API gateway | Kong, AWS API Gateway, Nginx |

### Golden Rules of System Design

1. Keep it simple — add complexity only when needed
2. Design for failure — assume everything will eventually fail
3. Make services stateless — store state in distributed stores
4. Prefer asynchronous communication where possible
5. Cache aggressively — compute once, read many
6. Use the right database for the right job
7. Monitor everything — you can't improve what you can't measure
8. Design for horizontal scaling from the start
9. Test your assumptions with back-of-envelope math
10. Always discuss trade-offs — there are no perfect solutions

---

*This guide covers the breadth of system design from foundational networking and databases through advanced distributed systems concepts and real-world case studies. Use it as a living reference — the field evolves constantly.*

---

## 25. NewSQL: Globally Distributed Relational Databases

### What is NewSQL?

NewSQL databases combine the ACID guarantees and familiar SQL interface of traditional relational databases with the horizontal scalability of NoSQL systems. They are designed for globally distributed workloads that require strong consistency at massive scale.

Traditional RDBMS could not scale horizontally without sacrificing ACID. NoSQL sacrificed consistency for scale. NewSQL systems solve this by using distributed consensus protocols (Raft/Paxos) under the hood while still exposing SQL.

### Google Spanner

Google Spanner is a globally distributed, strongly consistent, SQL-compliant database. It runs across multiple data centers and regions, providing external consistency (a stronger guarantee than serializability — all transactions appear to occur in a real-time total order).

**Key innovations**:
- **TrueTime API** — Uses atomic clocks and GPS receivers to assign globally meaningful timestamps. Two timestamps are guaranteed not to conflict if their uncertainty intervals do not overlap. This enables globally consistent snapshots without cross-shard coordination.
- **Paxos groups** — Each shard (tablet) is managed by a Paxos group. Writes require a quorum from the group. Reads can be served from a local replica if the replica's lease is valid.
- **Split and merge** — Tablets split automatically as data grows and merge when data shrinks.
- **Interleaved tables** — Child rows are co-located with parent rows on disk for efficient JOIN performance.

**Use cases**: Google Ads backend, F1 (Google's ads database), global financial ledgers, multi-region e-commerce inventory.

**Managed offering**: Cloud Spanner on Google Cloud.

### CockroachDB

CockroachDB is an open-source distributed SQL database inspired by Google Spanner, without requiring specialized hardware.

**Architecture**:
- Data divided into **ranges** (default 512 MB). Each range is replicated across 3+ nodes using Raft.
- A **leaseholder** replica serves reads and coordinates writes for each range.
- The **distributed SQL layer** pushes query processing down to data nodes, minimizing data movement.
- Uses **MVCC (Multi-Version Concurrency Control)** for isolation without locking reads.
- **Serializable isolation** by default — the strongest isolation level, preventing all anomalies.

**Key features**:
- Automatic rebalancing — ranges move between nodes to balance load.
- Geo-partitioning — pin rows to specific regions for data residency compliance.
- Follower reads — read slightly stale data from nearby replicas with dramatically lower latency.
- Automatic schema migration with online schema changes.

**CockroachDB vs Spanner**:
| | CockroachDB | Google Spanner |
|---|---|---|
| Clock source | NTP (HLC) | Atomic clocks + GPS (TrueTime) |
| Open source | Yes | No |
| Self-hosted | Yes | No (managed only) |
| Max clock uncertainty | ~7ms | ~7ms (bounded by TrueTime) |
| SQL compatibility | PostgreSQL wire protocol | ANSI SQL + proprietary |

### PlanetScale (Vitess)

Vitess is a horizontal sharding solution built on top of MySQL, originally created at YouTube. PlanetScale is a managed offering on top of Vitess.

**Key concepts**:
- **Keyspace** — A logical database, potentially sharded.
- **VSchema** — Schema describing how rows are distributed across shards.
- **VTGate** — A stateless proxy that routes queries to the correct shard.
- **Non-blocking schema changes** — Schema migrations do not lock tables; uses shadow tables internally.

**Trade-off**: Does not support cross-shard distributed transactions. Cross-shard operations must be handled at the application layer with eventual consistency patterns.

### TiDB

TiDB is an open-source NewSQL database compatible with MySQL, designed for Hybrid Transactional and Analytical Processing (HTAP).

**Architecture**:
- **TiDB nodes** — Stateless SQL layer (MySQL-compatible).
- **TiKV nodes** — Distributed key-value storage using Raft for replication.
- **TiFlash nodes** — Columnar storage replicas for analytical queries.
- **PD (Placement Driver)** — Cluster metadata and scheduling.

HTAP allows running OLTP workloads on TiKV rows and OLAP queries on TiFlash columns within the same database, eliminating the need to ETL data into a separate data warehouse for many use cases.

### When to Choose NewSQL

Choose NewSQL when you need:
- SQL and ACID transactions (cannot sacrifice consistency)
- Global distribution across regions
- More than ~10 TB of data, beyond what a single RDBMS can handle
- Avoiding the complexity of manual sharding and cross-shard transactions

Avoid NewSQL when:
- Your data fits on a single node (PostgreSQL will outperform any distributed database)
- You need the absolute lowest write latency (consensus adds overhead)
- Your team lacks expertise to operate distributed databases

---

## 26. Multi-Tenancy Patterns

### What is Multi-Tenancy?

Multi-tenancy is an architecture where a single instance of software serves multiple customers (tenants), with each tenant's data isolated from others. It is the foundation of most SaaS products.

The key challenge is balancing isolation (security, performance predictability), cost efficiency (shared infrastructure), and operational simplicity.

### Multi-Tenancy Models

**Silo (Dedicated per tenant)**:
Each tenant gets their own database (and possibly their own application stack).

Pros: Maximum isolation, no noisy neighbor problem, easy compliance (data never co-mingled), simple per-tenant backup/restore.
Cons: High infrastructure cost, hard to manage at scale (1000 tenants = 1000 databases), slow onboarding.

Best for: Enterprise SaaS with strict compliance requirements (HIPAA, financial data), tenants with large data volumes.

**Pool (Shared database, shared schema)**:
All tenants share the same tables. Every row has a `tenant_id` column.

Pros: Lowest cost, simplest to operate, efficient resource usage.
Cons: Risk of data leaks (missing WHERE tenant_id = ?), noisy neighbors, complex query optimization, harder compliance.

Best for: Small tenants, high-volume low-tier SaaS, early-stage products.

**Bridge (Shared database, separate schemas)**:
All tenants in the same database server, but each tenant has their own schema (namespace).

Pros: Good isolation at the schema level, shared infrastructure cost, easier backup per tenant than silo.
Cons: Schema migrations must run across all tenant schemas, connection pool complexity, operational overhead at scale.

Best for: Mid-market SaaS, PostgreSQL-based products (schemas are first-class).

### Implementation Patterns

**Row-level security (RLS)**:
Database-enforced isolation where the database engine automatically filters rows based on the current session's tenant context. Prevents application-level bugs from leaking data.

```sql
-- PostgreSQL row-level security
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON orders
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
```

**Tenant context propagation**:
The tenant identifier must flow through every layer of the stack. Inject it at the authentication layer and propagate it via:
- HTTP headers (X-Tenant-ID)
- Thread-local storage / request context
- Database session variables

**Tenant routing**:
For silo and bridge models, a tenant router maps tenant identifiers to the correct database connection. This lookup is often cached in Redis (tenant_id → connection string).

### Noisy Neighbor Problem

In pool models, one tenant running expensive queries can degrade performance for all others. Mitigations:
- **Query timeout limits** per tenant
- **Rate limiting** queries per tenant
- **Resource quotas** using PostgreSQL's resource groups or database-level connection limits
- **Tenant tiers** — premium tenants get dedicated resources; free tier is pooled
- **Async offloading** — expensive reports run in background queues, not the main database

### Data Isolation Testing

Testing multi-tenancy isolation is critical. Use automated tests that:
1. Create data for tenant A
2. Authenticate as tenant B
3. Attempt to access tenant A's data
4. Assert that all attempts return 403 or empty results

This is a **security regression test** that should run on every deployment.

### Tenant Onboarding & Offboarding

**Onboarding**: Automate schema creation, seeding reference data, provisioning connections, and setting up monitoring per tenant. Target sub-second onboarding for pool models, minutes for silo.

**Offboarding**: Provide tenant data export (GDPR right to portability), then purge all tenant data securely. In pool models, a bulk DELETE WHERE tenant_id = ? must be carefully batched to avoid locking the entire table.

---

## 27. API Design Best Practices & Idempotency

### Principles of Good API Design

A well-designed API is the public contract between services. Breaking changes in APIs cause cascading failures. Design APIs to be:
- **Consistent** — naming conventions, error formats, and pagination patterns are uniform across all endpoints
- **Backward compatible** — add fields, never remove or rename them without versioning
- **Self-describing** — clear resource names, standard HTTP verbs, descriptive error messages
- **Secure by default** — require authentication, use HTTPS only, validate all inputs

### RESTful Resource Naming

Use nouns, not verbs. Use plural resource names. Nest sub-resources logically.

```
GET    /users                  # list users
POST   /users                  # create user
GET    /users/{id}             # get user
PUT    /users/{id}             # replace user
PATCH  /users/{id}             # partial update
DELETE /users/{id}             # delete user

GET    /users/{id}/orders      # list user's orders
POST   /users/{id}/orders      # create order for user
```

Avoid verbs in resource paths: `/createUser` is wrong; `POST /users` is correct.
Exception: use verbs for actions that don't map to CRUD: `POST /payments/{id}/refund`.

### Idempotency

An operation is idempotent if performing it multiple times produces the same result as performing it once.

**Why idempotency matters**: Networks are unreliable. Clients retry requests. Without idempotency, a retry can create duplicate orders, double charges, or duplicate records.

**HTTP verb idempotency**:
- `GET`, `HEAD`, `OPTIONS` — always safe and idempotent
- `PUT`, `DELETE` — idempotent (same result on repeat)
- `POST` — NOT idempotent by default (creates new resource each time)
- `PATCH` — NOT idempotent unless designed to be

**Idempotency keys**:
For non-idempotent operations (POST), clients generate a unique key per logical operation and send it in a header:
```
POST /payments
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
```

The server stores (idempotency_key, tenant_id) → response in a durable store (Redis or database) with a TTL (e.g., 24 hours). On retry with the same key, return the cached response without re-executing the operation.

**Implementation**:
1. Client generates a UUID per business operation (not per retry)
2. Server checks if idempotency key exists in store
3. If exists and status is complete → return cached response
4. If exists and status is in-progress → return 409 Conflict (request in flight)
5. If not exists → execute, store result, return response

### Pagination Patterns

**Offset pagination**:
```
GET /posts?page=3&limit=20
```
Simple to implement. Problems: slow for large offsets (database must skip N rows), unstable cursor (if rows are inserted/deleted between pages, items are skipped or duplicated).

**Cursor-based (Keyset) pagination**:
```
GET /posts?after=post_id_xyz&limit=20
```
The cursor is the last seen record's unique identifier (or a composite of sort key + ID). The server queries `WHERE id > cursor ORDER BY id LIMIT 20`. Fast at any depth, stable (no skips/duplicates), but cannot jump to arbitrary pages.

**Time-based cursor**:
```
GET /events?after=2024-01-15T10:30:00Z&limit=100
```
Use for time-series data. Add a tiebreaker (ID) when multiple records share the same timestamp.

**Response format** (consistent across all APIs):
```json
{
  "data": [...],
  "pagination": {
    "next_cursor": "cursor_abc123",
    "has_more": true,
    "total": 10482
  }
}
```

### API Error Design

Return structured, machine-readable errors:
```json
{
  "error": {
    "code": "PAYMENT_DECLINED",
    "message": "Your card was declined by the issuing bank.",
    "details": {
      "decline_code": "insufficient_funds",
      "param": "card_number"
    },
    "request_id": "req_abc123"
  }
}
```

Always include a `request_id` for debuggability. Use problem detail format (RFC 7807) for interoperability.

### Long-Polling, SSE, and WebSocket Comparison

**Long polling**: Client makes a request; server holds it open until data is available (or timeout). Client immediately re-polls. Simple to implement, works everywhere, but high overhead (new HTTP connection per message).

```
Client → POST /messages/poll (holds open)
Server → responds when message arrives
Client → immediately POST /messages/poll again
```

Best for: Simple notification systems, environments where WebSockets are blocked.

**Server-Sent Events (SSE)**: One persistent HTTP connection from server to client. Server pushes events as `text/event-stream`. Auto-reconnect built into browser EventSource API. One-directional (server → client only).

```
Client → GET /events (persistent)
Server → data: {"type":"message","body":"hello"}\n\n
Server → data: {"type":"message","body":"world"}\n\n
```

Best for: Live feeds, dashboards, notifications where client doesn't need to send back.

**WebSockets**: Full duplex over a single TCP connection after HTTP upgrade. Both sides can send at any time. No built-in auto-reconnect (implement in application layer).

Best for: Chat, collaborative editing, gaming, anything requiring low-latency bidirectional communication.

| | Long Polling | SSE | WebSocket |
|---|---|---|---|
| Direction | Bidirectional | Server → Client | Bidirectional |
| Protocol | HTTP | HTTP | WS |
| Auto-reconnect | Manual | Built-in | Manual |
| Overhead | High (new conn per msg) | Low | Low |
| Proxy/firewall support | Excellent | Good | Sometimes blocked |
| Browser support | Universal | Universal | Universal |

---

## 28. Timeout, Deadline Propagation & Backpressure

### Why Timeouts Matter

In distributed systems, slow downstream services can exhaust resources and cause cascading failures. Without timeouts, a single slow dependency can cause all threads/connections to block, bringing down the entire service.

**Types of timeouts**:
- **Connection timeout** — Time to establish a TCP connection (typically 1–5 seconds)
- **Read timeout** — Time to receive the first byte after the connection is established
- **Request timeout** — Total time allowed for the entire request-response cycle
- **Idle timeout** — Time before an idle connection is closed

### Deadline Propagation

A deadline is an absolute point in time by which a request must complete. Deadlines are superior to timeouts because they account for cumulative latency across multiple service hops.

**How it works**:
1. Client sets a deadline: "This request must complete by T+500ms"
2. Service A receives the request at T+50ms, has 450ms remaining
3. Service A calls Service B, propagating the remaining deadline (450ms)
4. Service B calls Service C, propagating the remaining deadline (400ms)
5. Any service that detects the deadline has passed cancels its work immediately

**gRPC deadline propagation**: gRPC natively supports deadline propagation through context. The deadline flows automatically from caller to callee.

**HTTP header approach**: Pass a `X-Request-Deadline` or `X-Request-Timeout-Remaining` header at each hop. Services must subtract their processing time before forwarding.

**Why this prevents cascading failures**: Without deadline propagation, a downstream service may still be working long after the upstream client has given up and the user has received a timeout error. This wastes resources and can overload the system.

### The Thundering Herd on Timeout

When a service experiences latency, clients timeout and retry. If many clients retry simultaneously, the downstream service receives a surge of retries on top of the original load. Combined with exponential backoff and jitter (see section 10), this can be managed.

**Hedged requests**: Send the same request to two replicas after a short delay. Use whichever responds first, cancel the other. Reduces tail latency at the cost of extra load.

### Backpressure

Backpressure is a mechanism by which a consumer signals to a producer to slow down because it cannot keep up with the rate of incoming data.

**Why it matters**: Without backpressure, a fast producer and slow consumer creates an unbounded buffer that eventually exhausts memory (OOM) or causes massive latency.

**Backpressure strategies**:

**Drop**: Reject new requests when the queue is full (return HTTP 429 or 503). Simple but causes client errors.

**Block**: Make the producer wait (block the call) until the consumer is ready. Works in single-machine scenarios; can cause deadlocks in distributed systems.

**Buffer with limits**: Accept requests up to a bounded queue size; reject beyond the limit. Combines some buffering with overflow protection.

**Rate limiting / token bucket**: Limit ingress rate to match processing capacity.

**In Kafka**: Producers can be slowed by reducing `max.in.flight.requests.per.connection` and using `acks=all`. Consumers control their own pace (pull model — consumers poll, they are never pushed to).

**In gRPC**: Flow control is built into HTTP/2. Each stream has a receive window. If the consumer stops reading, the window fills up and the sender blocks.

**Reactive Streams / Project Reactor**: Libraries like RxJava, Project Reactor, and Akka Streams implement backpressure as a first-class primitive. Subscribers request N items; publishers only send N.

### Queue Depth Monitoring

Queue depth (number of messages waiting to be processed) is the primary signal for backpressure. Monitor:
- Kafka consumer lag per consumer group and partition
- SQS approximate number of messages not visible
- Thread pool queue depth in application servers

Alert when queue depth grows beyond expected bounds — it signals consumers are falling behind.

---

## 29. Feature Flags & Progressive Delivery

### What are Feature Flags?

Feature flags (also called feature toggles or feature switches) are conditional branches in code that enable or disable functionality at runtime without deploying new code.

```python
if feature_flags.is_enabled("new_checkout_flow", user_id):
    return new_checkout()
else:
    return old_checkout()
```

### Types of Feature Flags

**Release flags** — Toggle a new feature on/off during deployment. Remove once fully rolled out. Short-lived.

**Experiment flags (A/B tests)** — Route a percentage of users to variant A vs variant B. Measure impact on key metrics before full rollout. Remove after decision.

**Ops flags (Kill switches)** — Disable non-critical functionality under load (e.g., "disable recommendations to reduce DB load"). Long-lived.

**Permission flags** — Enable features only for specific users, tenants, or plans (e.g., "beta features for enterprise only"). Long-lived.

### Gradual Rollouts (Canary Releases via Flags)

Feature flags enable progressive delivery: incrementally expose a feature to larger populations.

1. Enable for internal employees (0.1%)
2. Enable for beta users (1%)
3. Enable for 10% of all users
4. Enable for 50%
5. Full rollout (100%)

At each stage, monitor error rates, latency, and business metrics. Roll back instantly by toggling the flag off — no deployment needed.

**Rollout targeting strategies**:
- Percentage rollout (random N% of users)
- User segment (by country, plan tier, cohort)
- Sticky sessions (same user always gets the same variant — critical for consistency)

### Feature Flag Architecture

**Simple approach**: Flags stored in a database or config file, read at startup. Works for low-flag-count, low-traffic systems. Requires restart to update.

**Real-time evaluation**: Flags stored in a central service (Redis, etcd, or dedicated flag service). Application fetches flags per request or caches with short TTL. Updates propagate within seconds.

**SDK model** (LaunchDarkly, Unleash, Flagsmith): SDK running in the application receives a stream of flag configurations from the service. Evaluations happen locally (in-process) — zero latency, no external call per request.

**Flag evaluation**:
```
1. Receive flag key + evaluation context (user_id, email, country, plan)
2. Find flag configuration
3. Evaluate targeting rules (is user in segment?)
4. Apply rollout percentage (hash(user_id + flag_key) % 100 < rollout_pct?)
5. Return variant
```

Hashing the user ID ensures the same user always gets the same variant (stickiness).

### Technical Debt of Feature Flags

Flags accumulate rapidly. Stale flags are a major source of dead code and complexity. Best practices:
- Add a planned removal date when creating a flag
- Lint for old flags in CI (block merges if flag is past TTL)
- Review flags in sprint retrospectives
- Never leave a flag in for more than 3 months unless it's a permanent ops or permission flag

### Flags and Testing

Test all combinations of major flags in CI. For N flags, the matrix is 2^N — manage this with **flag contracts**: document which flags can coexist and test only valid combinations.

---

## 30. Machine Learning System Design

### ML Systems vs Traditional Systems

Traditional software systems execute deterministic logic written by engineers. ML systems learn logic from data. This introduces unique design challenges: data quality, model freshness, prediction latency, training infrastructure, and feedback loops.

### Components of an ML System

**Data ingestion pipeline**: Collect raw data from application events, user interactions, and external sources. Store in a data lake (raw) and data warehouse (processed).

**Feature engineering**: Transform raw data into numerical features suitable for model training. Features must be:
- Consistently computed at training time and serving time (training-serving skew is a major bug source)
- Available at low latency at serving time
- Properly normalized and encoded

**Feature store**: A centralized system for storing, versioning, and serving ML features. Solves the problem of the same feature being computed differently across teams.

| | Offline store | Online store |
|---|---|---|
| Purpose | Model training | Real-time serving |
| Storage | Data warehouse / Parquet | Redis / DynamoDB |
| Latency | Hours | Milliseconds |
| Examples | Feast, Tecton, Databricks FS | Redis, DynamoDB |

**Model training**: Run on GPUs or distributed CPU clusters. Frameworks: PyTorch, TensorFlow, XGBoost. Orchestration: Kubeflow, MLflow, SageMaker.

**Model registry**: Version-controlled store of trained model artifacts with metadata (accuracy metrics, training dataset version, hyperparameters). Tools: MLflow Model Registry, SageMaker Model Registry, Weights & Biases.

**Model serving**: Deploy models as microservices that accept feature vectors and return predictions.

**Serving patterns**:
- **Batch (offline) scoring**: Run predictions on a dataset overnight; write results to a database. Low latency at read time (just a database lookup), but predictions can be stale.
- **Online (real-time) scoring**: Call the model synchronously during the request. Fresh predictions, but adds latency.
- **Near-real-time**: Consume from a stream (Kafka), score, write to serving store. Balances freshness and performance.

**Model monitoring**: Unlike traditional services, ML models degrade silently. Monitor:
- **Data drift** — Input feature distributions shift over time
- **Concept drift** — The relationship between features and the target changes
- **Prediction drift** — Output distribution changes
- **Business metrics** — CTR, conversion rate, revenue per prediction

### Recommendation System Design

Recommendation is one of the most common ML system design problems.

**Two-stage approach**:

**Stage 1 — Candidate generation (retrieval)**: From millions of items, retrieve ~hundreds of candidates quickly. Techniques:
- Matrix factorization — embed users and items in the same vector space; retrieve nearest neighbors
- ANN search (Approximate Nearest Neighbor) using FAISS, ScaNN, or Pinecone

**Stage 2 — Ranking (scoring)**: Rank the ~hundreds of candidates using a more expensive model (gradient boosted trees, deep neural network). Returns top K items.

**Feedback loop**: User interactions (clicks, purchases, watch time) are logged and fed back into training pipelines. Negative feedback loops (recommending popular items → less diversity) must be countered with exploration strategies (epsilon-greedy, multi-armed bandits).

### A/B Testing ML Models

Deploy new model to 5% of traffic. Compare conversion rate, CTR, or revenue per user between control and treatment groups. Use statistical significance testing (p-value < 0.05) before declaring a winner. Shadow mode: run both models, log new model's predictions but only serve the old model — useful for catching bugs before they affect users.

---

## 31. Distributed Transactions: 2PC and 3PC

### The Problem

In a microservices architecture, a single business operation often spans multiple services and databases. Example: placing an order requires debiting inventory (InventoryService) and creating a payment (PaymentService). Both must succeed or both must fail — atomically.

You cannot use a single database transaction across two separate databases. Distributed transactions solve this.

### Two-Phase Commit (2PC)

2PC is a protocol that coordinates all participants in a distributed transaction to either all commit or all abort.

**Participants**:
- **Coordinator** — Manages the protocol (typically the initiating service or a transaction manager)
- **Participants** — Databases or services involved in the transaction

**Phase 1 — Prepare**:
1. Coordinator sends `PREPARE` to all participants
2. Each participant acquires locks, writes to its undo/redo log, and replies `VOTE_COMMIT` or `VOTE_ABORT`
3. If any participant votes abort, the coordinator will abort

**Phase 2 — Commit or Abort**:
1. If all voted commit → coordinator sends `COMMIT` to all participants
2. Each participant commits, releases locks, acknowledges
3. If any voted abort → coordinator sends `ABORT` to all; each rolls back

**Problems with 2PC**:
- **Blocking protocol** — If the coordinator crashes after sending PREPARE but before COMMIT, participants are stuck holding locks indefinitely (blocked). This is the fundamental problem.
- **Single point of failure** — The coordinator is a bottleneck and SPOF.
- **Latency** — Two round trips add significant overhead.
- **Not partition-tolerant** — A network partition during phase 2 leaves the system in an uncertain state.

2PC is used in some databases (PostgreSQL distributed transactions via postgres_fdw, XA transactions in Java EE) but is generally avoided in microservices in favor of sagas.

### Three-Phase Commit (3PC)

3PC adds a third phase (pre-commit) to eliminate the blocking problem of 2PC.

**Phases**: CanCommit → PreCommit → DoCommit

The key insight: participants can safely commit even if the coordinator crashes during DoCommit, because the PreCommit phase establishes that all participants agreed. This removes the indeterminate state.

**Problems with 3PC**:
- Three round trips instead of two — higher latency
- Still vulnerable to network partitions in an asynchronous network
- Rarely used in practice due to complexity; Saga pattern is preferred

### Saga Pattern (Preferred Alternative)

As covered in section 7, Sagas replace distributed transactions with a sequence of local transactions and compensating transactions. Each step is atomic locally; global atomicity is achieved through compensation.

**Choreography-based Saga**: Each service publishes events and listens to events from other services. No central coordinator.

**Orchestration-based Saga**: A central orchestrator (Saga Execution Coordinator) sends commands to each service and tracks state.

Sagas provide **eventual consistency** rather than strong consistency. Compensating transactions must be designed carefully to be idempotent and to handle business semantics correctly (a "refund" is not always a simple undo).

---

## 32. CRDTs: Conflict-Free Replicated Data Types

### The Problem CRDTs Solve

In distributed systems with multiple replicas accepting writes concurrently (active-active, offline-capable mobile apps, collaborative editors), the same logical object can be modified differently on different replicas. When replicas sync, conflicts arise.

CRDTs are data structures that can be merged automatically without conflicts, because their merge operation is designed to be commutative, associative, and idempotent.

### Types of CRDTs

**State-based CRDTs (CvRDTs)**:
Replicas periodically exchange their full state. The merge function combines two states into one. Every replica will eventually converge if they keep exchanging states.

**Operation-based CRDTs (CmRDTs)**:
Replicas broadcast operations (mutations) to each other. Operations are designed to be commutative — applying them in any order yields the same result. Requires exactly-once reliable broadcast.

### Common CRDT Data Structures

**G-Counter (Grow-only counter)**:
Each node maintains its own counter. The global value is the sum of all node counters. Increments are local; merges take the max of each node's counter.

```
Node A: [5, 0, 0]
Node B: [0, 3, 0]
Merge:  [5, 3, 0]  → value = 8
```

**PN-Counter (Positive-Negative Counter)**:
Two G-Counters: one for increments, one for decrements. The value is P - N. Supports both increment and decrement.

**G-Set (Grow-only set)**:
Items can only be added, never removed. Merge is set union. Simple and commonly used for tags.

**2P-Set (Two-Phase Set)**:
Two G-Sets: add-set and remove-set. An element is in the set if it's in add-set and not in remove-set. Elements cannot be re-added after removal.

**OR-Set (Observed-Remove Set)**:
Each addition is tagged with a unique ID. Removal removes specific tagged additions. Allows re-adding elements after removal. Used in Amazon's shopping cart.

**LWW-Element-Set (Last-Write-Wins Set)**:
Each element has a timestamp. On conflict, the higher timestamp wins.

**RGA (Replicated Growable Array)**:
Used for collaborative text editing. Each character has a unique identifier based on the node and timestamp that created it. Characters are ordered by their identifiers. Deletions are tombstones. Used by Figma, Atom's Teletype.

**LSeq**:
Alternative to RGA; uses a position-based identifier with a tree structure to minimize identifier size over time.

### CRDTs in Practice

**Redis CRDTs**: Redis Enterprise supports CRDT-based data structures for active-active geo-distribution. The same key can be written in multiple regions simultaneously and will converge.

**Riak**: Riak uses CRDTs (counters, sets, maps, flags, registers) as its data model. All writes are allowed on any node.

**Automerge / Yjs**: JavaScript CRDT libraries used for real-time collaborative applications. Yjs is widely used in editors like TipTap, Quill with collaborative plugins, and Monaco Editor.

**When to use CRDTs vs OT (Operational Transformation)**:
CRDTs are simpler to reason about, do not require a central server for ordering, and are better suited for peer-to-peer architectures. OT requires a central server to order operations but has a longer track record (Google Docs uses OT).

---

## 33. Bloom Filters & Probabilistic Data Structures

### Bloom Filters

A Bloom filter is a space-efficient probabilistic data structure that answers "is this element in the set?" with two possible answers: "definitely not" or "probably yes."

**False positives** are possible (says "yes" when the answer is "no"). **False negatives** are impossible (never says "no" when the answer is "yes").

**How it works**:
- An array of M bits, all initialized to 0
- K independent hash functions
- **Insert(x)**: compute k hash values, set those k bit positions to 1
- **Query(x)**: compute k hash values, check if all k positions are 1. If any is 0, x is definitely not in the set. If all are 1, x is probably in the set.

**False positive rate**: Approximately (1 - e^(-kn/m))^k where n is the number of inserted elements.

**Space efficiency**: A Bloom filter with 1% false positive rate requires only about 10 bits per element, compared to a hash set requiring ~40–100 bytes per element.

**Use cases in system design**:
- **Cache penetration prevention** — Before querying the database for a key that might not exist, check the Bloom filter. If "definitely not", skip the database entirely.
- **Cassandra SSTable lookups** — Each SSTable has a Bloom filter to avoid disk reads for keys not in that SSTable.
- **HBase / BigTable** — Similar SSTable Bloom filters.
- **Google Chrome Safe Browsing** — Bloom filter of malicious URLs stored client-side. Check locally first; only call the server if "probably yes."
- **Distributed deduplication** — Check if a message/event has been seen before, with bounded memory.

**Counting Bloom filter**: Each position stores a count instead of a bit, allowing deletions (decrement instead of clear). Higher memory usage.

**Cuckoo filter**: Supports deletion with better space efficiency than counting Bloom filters. Slightly worse worst-case insertion performance.

### HyperLogLog

HyperLogLog estimates the cardinality of a set (number of unique elements) with very low memory (~1.5 KB for 0.81% error, regardless of set size).

**Use cases**: Counting unique visitors, unique IPs, distinct query terms. Redis has native `PFADD` and `PFCOUNT` commands for HyperLogLog.

### Count-Min Sketch

Count-Min Sketch estimates the frequency of elements in a stream. It is like a Bloom filter but for counting.

**Use cases**: Top-K heavy hitters, tracking the most frequent items in a stream (trending topics, most-searched queries), per-IP traffic estimation for DDoS detection.

### MinHash & Locality-Sensitive Hashing (LSH)

MinHash estimates the Jaccard similarity between two sets (what fraction of elements are shared) without comparing the full sets.

LSH maps similar items to the same hash bucket with high probability, enabling approximate nearest neighbor search at scale.

**Use cases**: Duplicate document detection, plagiarism detection, near-duplicate product detection in e-commerce.

---

## 34. Compliance: GDPR, HIPAA, and PCI-DSS

### Why Compliance Matters in System Design

Regulatory requirements fundamentally shape architectural decisions. Non-compliance can result in massive fines (GDPR fines up to 4% of global annual revenue), loss of the right to operate, and reputational damage.

### GDPR (General Data Protection Regulation)

Applies to any organization that processes personal data of EU residents, regardless of where the organization is located.

**Key principles with design implications**:

**Data minimization**: Only collect data you need. Design forms and APIs to collect the minimum necessary fields. Avoid logging personally identifiable information (PII) by default.

**Purpose limitation**: Data collected for one purpose cannot be used for another. Design data pipelines with purpose tagging. Avoid throwing all data into a single data lake.

**Right to erasure (Right to be forgotten)**: Users can request deletion of all their personal data. Design implications:
- Use a centralized identity system with a user ID. Deleting user records cascades across services.
- Store PII in one place; reference by user ID everywhere else.
- In event logs and analytics, pseudonymize PII at ingestion.
- Hard-delete vs soft-delete: GDPR requires actual deletion, not just marking as deleted.
- Backup retention: GDPR allows backup copies to expire naturally by TTL, rather than requiring immediate backup deletion.

**Right to portability**: Users can request a machine-readable export of their data. Build a data export pipeline.

**Data residency**: Some EU member states require data about their citizens to remain within the EU (or the specific country). Design for geo-pinning of data using database geo-partitioning (CockroachDB, Spanner) or region-specific deployments.

**Consent management**: Track and store explicit consent for each data processing purpose. Design a consent store that is queried before processing data.

**Data processing agreements**: Any third-party service that processes personal data on your behalf must sign a DPA. Maintain a registry of sub-processors.

### HIPAA (Health Insurance Portability and Accountability Act)

Applies to healthcare providers, health plans, and their business associates handling Protected Health Information (PHI) in the US.

**Technical safeguards** with design implications:
- **Encryption at rest and in transit** — All PHI must be encrypted. AES-256 at rest; TLS 1.2+ in transit.
- **Access controls** — Role-based access, minimum necessary access, unique user IDs (no shared logins), automatic logoff.
- **Audit controls** — Log all access to PHI. Immutable audit logs with user, timestamp, resource, and action. Retain for 6 years.
- **Integrity controls** — Detect unauthorized alteration of PHI (checksums, digital signatures).
- **Transmission security** — No PHI in URLs (use POST body or headers). No PHI in server logs.

**Business Associate Agreement (BAA)**: Any vendor who processes PHI must sign a BAA. AWS, Google Cloud, and Azure all offer BAA-covered services with specific configurations.

**Infrastructure implications**: Use dedicated environments for PHI data. Separate PHI databases from non-PHI. Implement VPC with no public exposure for PHI stores.

### PCI-DSS (Payment Card Industry Data Security Standard)

Applies to any organization that stores, processes, or transmits cardholder data (credit card numbers, CVVs, PINs).

**Cardinal rule: Never store the CVV**. Never store raw PANs (Primary Account Numbers) if you can avoid it.

**Best practice — Tokenization**: When a user enters card details, pass them directly to a payment processor (Stripe, Braintree) via their SDK. The processor returns a token. Store only the token. Never let card data touch your servers. This removes you from PCI scope almost entirely.

**If you must handle card data**:
- **Scope reduction** — Minimize systems that touch card data. Use network segmentation to isolate the cardholder data environment (CDE) from other systems.
- **Encryption** — Encrypt PANs at rest. Use point-to-point encryption (P2PE) for card readers.
- **Access control** — Minimum necessary access. No shared accounts. Two-factor authentication for all access to CDE.
- **Logging** — Log all access attempts and changes to cardholder data.
- **Vulnerability scanning** — Quarterly external vulnerability scans, annual penetration testing.
- **Patch management** — Apply security patches within 30 days.

### Supply Chain Security & SBOM

**Software Bill of Materials (SBOM)**: A machine-readable inventory of all software components, libraries, and their versions in an application. Analogous to a nutrition label for software.

**Why it matters**: The SolarWinds and Log4Shell vulnerabilities demonstrated that supply chain attacks can compromise thousands of organizations through a single dependency. Organizations need to know what's in their software to respond quickly to new vulnerabilities.

**SBOM formats**: SPDX (Linux Foundation), CycloneDX (OWASP). Most package managers can generate SBOMs automatically.

**Container image scanning**: Scan container images for known vulnerabilities (CVEs) in OS packages and application dependencies. Tools: Trivy, Snyk, Clair, Amazon Inspector.

**Dependency pinning**: Pin all dependencies to specific versions (lock files: `package-lock.json`, `Pipfile.lock`, `go.sum`). Review and update dependencies regularly with automated tools (Dependabot, Renovate).

**Signed artifacts**: Sign container images and build artifacts with cryptographic signatures (Sigstore/Cosign). Verify signatures before deployment.

**Private package registries**: Mirror public packages in a private registry. Prevents dependency confusion attacks (where an attacker publishes a malicious package with the same name as your internal package on a public registry).

---

## 35. FinOps: Cloud Cost Optimization

### Cloud Cost Principles

Cloud costs can scale quadratically with growth if not managed actively. FinOps is the practice of bringing financial accountability to cloud spending by creating shared responsibility for cloud costs across engineering, finance, and product teams.

**Unit economics**: Track cost per unit of business value. Examples:
- Cost per active user per month
- Cost per API call
- Cost per GB of data processed
- Cost per deployment

This enables data-driven decisions about optimization vs engineering investment.

### Compute Optimization

**Right-sizing**: Over-provisioned instances waste money. Use cloud provider tools (AWS Compute Optimizer, GCP Recommender) to identify undersized and oversized instances.

**Reserved instances / Committed use discounts**: Commit to 1 or 3 years of usage in exchange for 30–72% discount over on-demand pricing. Best for stable, predictable baseline workloads.

**Savings Plans (AWS)**: More flexible than reserved instances — commit to a dollar amount of compute per hour (e.g., $10/hour) rather than a specific instance type. Applies automatically across instance families and regions.

**Spot / Preemptible instances**: Use spare cloud capacity at 60–90% discount. Can be terminated with short notice (2 minutes on AWS Spot, 30 seconds on GCP Preemptible). Suitable for:
- Batch processing, ML training, CI/CD jobs
- Stateless web tier with graceful shutdown handling
- Any workload that can tolerate interruption

**Auto-scaling**: Scale down during off-hours. A service running at 10% utilization at 3am is pure waste.

**ARM/Graviton instances**: AWS Graviton, AWS Graviton2/3 (ARM-based) offer 20–40% better price/performance than x86 equivalents. Many workloads are drop-in compatible.

### Storage & Data Transfer Optimization

**Data transfer costs**: Often overlooked. Moving data between regions, from cloud to internet, or between availability zones all incur charges. Design to minimize cross-region traffic.

**S3 storage classes**:
- **S3 Standard** — Frequently accessed data
- **S3 Intelligent-Tiering** — Automatically moves data between tiers based on access patterns
- **S3 Standard-IA (Infrequent Access)** — Less frequent access, retrieval fee applies
- **S3 Glacier Instant Retrieval** — Archive with millisecond retrieval
- **S3 Glacier Deep Archive** — Cheapest, 12-hour retrieval

**Lifecycle policies**: Automatically transition objects to cheaper storage classes or delete them after a retention period.

**Compression**: Compress data before storing in S3 (Snappy, Zstd, Gzip). Can reduce storage costs and data transfer costs by 60–90%.

**Columnar formats (Parquet, ORC)**: Store analytical data in columnar formats. Queries read only the columns they need, reducing S3 bytes scanned and Athena/BigQuery query costs.

### Database Cost Optimization

**Aurora Serverless**: Automatically scales capacity based on usage. Scales to zero when idle. Cost-effective for intermittent workloads.

**Read replicas**: Offload read traffic to cheaper read replicas instead of over-provisioning the primary.

**Connection pooling (RDS Proxy)**: Reduces number of database connections, allowing smaller (cheaper) instance sizes.

**Data archival**: Move old data from expensive OLTP databases to cheap object storage (S3) + query engines (Athena). This can reduce database size (and cost) by 80% for older data.

### Cost Visibility

**Tagging**: Tag all cloud resources with team, environment, product, and cost-center. This enables cost allocation by business unit.

**Cost anomaly detection**: Set up alerts for unexpected cost spikes (AWS Cost Anomaly Detection, GCP Budget Alerts).

**Showback / Chargeback**: Show teams their share of cloud costs (showback) or bill them internally (chargeback). Creates accountability.

---

## 36. Incident Management & On-Call

### What is Incident Management?

An incident is an unplanned interruption or degradation of a service. Incident management is the process of detecting, responding to, resolving, and learning from incidents.

Effective incident management minimizes Mean Time to Detect (MTTD) and Mean Time to Resolve (MTTR).

### Severity Levels

Define standard severity levels with clear criteria and expected response times:

| Severity | Criteria | Response time | Example |
|---|---|---|---|
| SEV-1 (Critical) | Total outage, all users affected | Immediate, 24/7 | Site down, data loss |
| SEV-2 (Major) | Significant degradation, large user impact | < 15 minutes | Checkout broken, login failing |
| SEV-3 (Minor) | Partial degradation, workaround exists | < 1 hour | Slow page load, search degraded |
| SEV-4 (Low) | Minor issues, no user impact | Business hours | Minor UI bug, warning alerts |

### On-Call Rotations

**On-call engineer**: An engineer responsible for responding to alerts and incidents during their rotation (typically a week). Must be reachable 24/7.

**Rotation design**:
- At least 2 engineers on-call simultaneously (primary + secondary)
- Follow-the-sun rotations for global teams (minimize night-time pages by rotating across timezones)
- Define escalation paths: primary → secondary → team lead → management
- Limit rotation size to avoid knowledge gaps (no more than 6–8 engineers per rotation)

**On-call hygiene**:
- Actionable alerts only — every alert must require and trigger an action
- Alert fatigue is a serious safety issue; engineers who are paged constantly will burn out and miss critical alerts
- Track pages per engineer per week; target < 5 actionable pages per on-call shift
- Compensate engineers for on-call burden (extra pay, time off, rotation limits)

### Incident Response Process

**Detection**: Alert fires (monitoring system), user reports (support tickets, social media), or internal discovery.

**Triage**: Determine severity. Mobilize responders. Declare the incident.

**Incident Commander (IC)**: One person leads the incident. They do not debug; they coordinate. Responsibilities:
- Keep the incident channel organized
- Assign tasks to responders
- Communicate status to stakeholders
- Track timeline of actions taken

**Communication**: Update a dedicated incident channel (Slack). Post status updates every 15–30 minutes to keep stakeholders informed, even if there's no new information.

**Mitigation first, fix later**: The priority is to restore service, not find the root cause. Acceptable mitigations: rollback, feature flag disable, traffic reroute, increased capacity, restart.

**Resolution**: Service restored to normal. Declare incident resolved.

### Post-Incident Review (Postmortem / PIR)

A blameless postmortem is a structured review written within 48–72 hours of a resolved incident.

**Contents**:
1. **Summary** — One paragraph describing what happened and impact
2. **Timeline** — Chronological log of events (detection, actions taken, resolution)
3. **Root cause analysis** — What was the technical root cause?
4. **Contributing factors** — What conditions allowed this to happen?
5. **Impact** — Duration, affected users, revenue impact, SLO impact
6. **Action items** — Specific, assigned, time-bound improvements to prevent recurrence
7. **Lessons learned** — What went well? What could be better?

**Blameless culture**: Postmortems focus on systems and processes, not individuals. People take risks and make mistakes in good faith. Systems should be designed to make mistakes impossible or detectable, not to shame engineers.

**Five Whys**: A technique to drill down to root cause. Ask "Why?" five times, each time answering with the cause of the previous answer, to find the systemic root cause rather than the proximate cause.

### Runbooks & Playbooks

**Runbook**: Step-by-step instructions for performing a specific operational task (e.g., "How to restart the payment service," "How to failover the database"). Should be detailed enough for an on-call engineer who has never touched the system.

**Playbook**: Higher-level guide for responding to a specific type of incident (e.g., "What to do when the checkout error rate spikes"). References runbooks for specific steps.

Keep runbooks in a searchable location (Confluence, Notion, GitHub wiki). Test them regularly — a runbook that hasn't been tested is a runbook that won't work at 3am.

---

## 37. Serverless Architecture Deep Dive

### What is Serverless?

Serverless computing abstracts away server management entirely. Developers deploy functions or containers; the cloud provider handles provisioning, scaling (to zero and beyond), patching, and operations.

"Serverless" is a misnomer — servers exist, but you don't manage them.

### Function as a Service (FaaS)

FaaS is the most common serverless model. Functions are small, single-purpose units of code triggered by events.

**Providers**: AWS Lambda, Google Cloud Functions, Azure Functions, Cloudflare Workers.

**Execution model**:
- Function is invoked by an event (HTTP request, S3 file upload, SQS message, DynamoDB stream, cron schedule)
- Cloud provider allocates compute, runs the function, returns result
- Billing: per invocation + per GB-second of compute time
- Idle cost: zero (scales to zero when no invocations)

**Cold starts**: When a function has not been invoked recently, the cloud provider must initialize a new execution environment (download code, start runtime, run initialization code). This adds 100ms–2s of latency on first invocation.

**Mitigation strategies**:
- **Provisioned concurrency (AWS Lambda)**: Pre-warm N instances. Pay for idle capacity to eliminate cold starts.
- **Keep functions warm**: Ping functions on a schedule to prevent them from cooling down. Hacky but effective.
- **Reduce package size**: Smaller deployment packages initialize faster.
- **Use lightweight runtimes**: Node.js and Python have faster cold starts than JVM-based runtimes.
- **Snapstart (AWS Lambda for Java)**: Takes a snapshot of the initialized execution environment; restores from snapshot on cold start.

### Lambda Architecture Patterns

**Event-driven processing**: S3 file upload → Lambda → process file → write results to DynamoDB. Fully serverless, no infrastructure to manage.

**API Gateway + Lambda**: All HTTP requests → API Gateway → Lambda. Entire backend serverless. Cost-effective at low and spiky traffic volumes; can become expensive at very high steady-state traffic compared to containers.

**Fan-out**: SNS → multiple Lambda functions. Each subscriber independently processes the event.

**Stream processing**: Kinesis Data Streams or DynamoDB Streams → Lambda. Process records in micro-batches.

### Serverless Limitations

**Maximum execution time**: AWS Lambda: 15 minutes. Not suitable for long-running jobs (use ECS Fargate or batch instead).

**No persistent state**: Lambda functions are stateless. State must be externalized to DynamoDB, Redis, S3, etc.

**Concurrency limits**: Default soft limit of 1000 concurrent Lambda executions per region. Can be increased but requires planning for high-throughput systems.

**No persistent connections**: Lambda cannot maintain long-lived connections to databases efficiently. Use RDS Proxy or DynamoDB (which has HTTP-based API, not persistent connections).

**Debugging complexity**: Distributed traces across many short-lived Lambda invocations are harder to debug than a monolith. Use AWS X-Ray or OpenTelemetry.

**Vendor lock-in**: Lambda functions are tightly coupled to AWS event sources (API Gateway, S3, SQS). Migrating to another cloud or containers requires rewriting event handler logic.

### Serverless Containers

**AWS Fargate**: Run containers without managing EC2 instances. Fargate handles cluster capacity. You specify CPU and memory per task. Longer cold starts than Lambda but no execution time limit and no concurrency constraints.

**Google Cloud Run**: Run containers that scale to zero. HTTP-triggered. Better cold start than Fargate for many use cases. Closer to Lambda in model but with full container flexibility.

**Use Fargate/Cloud Run over Lambda when**: Function runs longer than 15 minutes, needs more than 10 GB memory, has stateful in-process connections, or benefits from full container control.

---

## 38. Low-Level Design (LLD) Patterns

### What is Low-Level Design?

LLD focuses on the detailed design within a single service or component: class structure, data models, API contracts, algorithms, and design patterns. It bridges the gap between system architecture and working code.

### SOLID Principles

**Single Responsibility Principle (SRP)**: A class should have only one reason to change. Do not mix business logic with persistence logic with HTTP handling in the same class.

**Open/Closed Principle (OCP)**: Open for extension, closed for modification. Add new behavior by adding new code (subclasses, decorators) rather than modifying existing code.

**Liskov Substitution Principle (LSP)**: Subtypes must be substitutable for their base types. If your code works with a `Shape`, it must work with a `Circle` or `Rectangle` without knowing which it is.

**Interface Segregation Principle (ISP)**: Many small, specific interfaces are better than one large general-purpose interface. Clients should not be forced to depend on methods they don't use.

**Dependency Inversion Principle (DIP)**: High-level modules should not depend on low-level modules. Both should depend on abstractions (interfaces). Enables mocking in tests and swapping implementations.

### Common Design Patterns

**Creational**:
- **Factory Method** — Defines an interface for creating an object; subclasses decide which class to instantiate. Use when the creation logic is complex or varies by type.
- **Builder** — Constructs complex objects step by step. Use when an object has many optional parameters.
- **Singleton** — Ensures only one instance of a class exists. Use sparingly; makes testing harder.

**Structural**:
- **Adapter** — Wraps an incompatible interface to make it compatible. Useful when integrating third-party libraries.
- **Decorator** — Adds behavior to an object dynamically without subclassing. Example: adding logging, retry logic, or caching around a service call.
- **Facade** — Provides a simplified interface over a complex subsystem.
- **Proxy** — A placeholder that controls access to another object (lazy initialization, access control, logging).

**Behavioral**:
- **Strategy** — Defines a family of algorithms, encapsulates each, and makes them interchangeable. Example: different sorting algorithms, different payment processors.
- **Observer** — Objects subscribe to events from a subject. Decouples event producers from consumers.
- **Command** — Encapsulates a request as an object. Enables queuing, logging, and undo operations.
- **Chain of Responsibility** — Passes a request along a chain of handlers; each handler decides to process or pass it on. Example: middleware pipelines, HTTP filter chains.
- **State** — Allows an object to change behavior based on its internal state. Avoids large conditional blocks.

### Designing for Testability

**Dependency injection**: Pass dependencies (database, HTTP client, external service) to a class rather than instantiating them inside. Enables mocking in tests.

**Hexagonal architecture (Ports and Adapters)**: The core business logic (domain) has no dependencies on external systems. Adapters (HTTP handler, database repository, message queue consumer) implement ports (interfaces defined by the domain). The domain is fully testable without starting a database or HTTP server.

**Test pyramid**: Many unit tests (fast, isolated), fewer integration tests (slower, test real DB/queue), few end-to-end tests (slowest, test full stack). Do not invert the pyramid.

---

## 39. Extended Case Studies

### Design a Distributed Task Scheduler (like Airflow / Celery)

**Requirements**: Schedule tasks with cron expressions and dependencies, execute them on worker nodes, handle failures with retries, provide a UI for monitoring.

**Key design decisions**:
- **Task store**: PostgreSQL for task definitions, schedules, execution history, and dependencies. Use adjacency list for DAG representation.
- **Scheduler process**: Single leader (elected via distributed lock in Redis) polls the task store every few seconds for tasks due to run. Submits ready tasks to a work queue (Kafka/Redis).
- **Workers**: Pull tasks from the work queue, execute, report status back to the task store. Horizontal scaling — add more workers for more parallelism.
- **Dependency resolution**: Only submit a task to the queue when all its upstream dependencies have completed successfully.
- **Retries**: On failure, increment retry count, apply exponential backoff, re-enqueue.
- **Idempotency**: Tasks must be idempotent — running twice should produce the same result as running once.
- **Dead letter**: After max retries, move to DLQ and alert.

### Design a Notification System

**Requirements**: Send notifications via push (iOS/Android), email, SMS, and in-app; support millions of users; guarantee delivery; handle user preferences and opt-outs.

**Key design decisions**:
- **Notification service**: Accepts notification requests from other services via API. Validates, deduplicates (idempotency key), and enqueues.
- **Channel workers**: Separate workers per channel (push worker, email worker, SMS worker). Workers pull from dedicated queues and call the appropriate external provider (APNs for iOS, FCM for Android, SendGrid for email, Twilio for SMS).
- **User preferences**: Store notification preferences per user per channel per category in a fast-read store (Redis or DynamoDB). Check preferences before enqueueing.
- **Delivery tracking**: Track sent, delivered, opened, failed per notification. Store in Cassandra (time-series write pattern).
- **Rate limiting per user**: Prevent notification spam. Use sliding window rate limiter per user per channel.
- **Template engine**: Store notification templates with variable substitution. Render templates at send time.
- **Batch vs real-time**: Immediate notifications for transactional events; digest/batch for less urgent notifications (daily summary emails).

### Design a Distributed Rate Limiter as a Service

**Requirements**: Rate-limit API requests across multiple backend servers; support multiple algorithms; sub-millisecond overhead; highly available.

**Key design decisions**:
- **Centralized vs distributed**: A centralized Redis cluster stores counters. All API servers check the same Redis, so rate limits are globally enforced (not per-server).
- **Algorithm**: Token bucket in Redis using a Lua script (atomic: check and decrement in one operation). Lua scripts in Redis are atomic, preventing race conditions.
- **Data model**: Redis key: `rl:{tenant_id}:{endpoint}:{window}`, value: count of requests in current window.
- **Sliding window counter**: Two Redis keys per window: current window and previous window. Approximate the sliding window: `count = current_count + previous_count * (1 - elapsed_fraction_of_window)`.
- **Response headers**: Return `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` to clients so they can self-throttle.
- **Local cache**: Each API server caches the rate limit configuration (max requests, window size) locally with a 60-second TTL to avoid Redis lookups for config on every request.
- **Failure mode**: If Redis is unavailable, fail open (allow requests) with an alert, rather than fail closed (block all requests). Rate limiting is a reliability feature, not a security feature.

---

## 40. System Design Interview: Advanced Frameworks

### Capacity Estimation Cheat Sheet (Extended)

**Memory sizing**:
- 1 character = 1–4 bytes (UTF-8)
- 1 UUID = 16 bytes
- 1 64-bit integer = 8 bytes
- 1 small JSON object = ~200–500 bytes
- Redis key + value overhead ≈ 50–100 bytes per entry

**Network bandwidth**:
- 1 Gbps NIC = 125 MB/s
- 10 Gbps NIC = 1.25 GB/s
- Average web page = ~2 MB
- 4K video stream = ~25 Mbps = ~3 MB/s

**Database sizing rules of thumb**:
- PostgreSQL: Single primary up to ~10 TB; shard at 1–5 TB for comfort
- Cassandra write throughput: ~10K–50K writes/sec per node
- Redis: ~100K ops/sec per node; in-memory, size accordingly

**Common QPS benchmarks**:
- Instagram: ~2M photos/day uploaded = ~23/sec
- Twitter: ~500M tweets/day = ~5.8K/sec
- Google Search: ~8.5B queries/day = ~100K queries/sec

### Approaching Ambiguous Problems

When the problem statement is vague ("Design Uber" with no other context), use structured clarification:

**Functional requirements clarification**:
- "Which features specifically? Rider booking, driver tracking, payments, ratings?"
- "For this session, let's focus on ride matching and real-time location tracking."
- "Should I consider ride types (economy, premium, pool)?"

**Non-functional requirements clarification**:
- "What scale are we targeting? 1 city, national, global?"
- "What's the expected number of concurrent active rides?"
- "Is strong consistency required for location updates, or is eventual consistency acceptable?"
- "What's the acceptable latency for matching a rider to a driver?"

**Scope management**:
- Explicitly state what is in scope and out of scope.
- "I'll focus on the ride matching flow. I'll skip payments, ratings, and driver onboarding."
- This shows maturity — real systems are always scoped; you cannot design everything.

### Trade-off Communication Framework

For every major decision, present it as: **Option A vs Option B — I'm choosing A because of X, and I'm accepting the trade-off of Y.**

Examples:
- "I'm choosing Cassandra over PostgreSQL for the location store because we need write-heavy scalability across regions, accepting the trade-off of no ACID transactions and limited query flexibility."
- "I'm using a push-based feed model rather than pull, because it makes reads fast for most users, accepting the higher write amplification for celebrity accounts."
- "I'm using eventual consistency for the user profile cache, accepting the possibility of a user seeing stale data for up to 60 seconds, in exchange for much lower read latency and reduced database load."

### The Non-Functional Requirements Checklist

Before finalizing any design, revisit these axes:

| Axis | Question to ask |
|---|---|
| Scale | What happens at 10x current load? |
| Availability | What is the SLA? Where are the SPOFs? |
| Consistency | What level of stale data is tolerable? |
| Latency | What are the p50, p95, p99 targets? |
| Durability | What is acceptable data loss (RPO)? |
| Security | How is PII protected? Who can access what? |
| Observability | How will you know when something breaks? |
| Cost | What are the major cost drivers? |
| Compliance | Are there regulatory constraints (GDPR, HIPAA)? |
| Operability | How are deployments done? How are incidents handled? |

---

## Appendix B: Updated Technology Selection Guide

| Need | Recommended Options |
|---|---|
| Global distributed SQL | Google Spanner, CockroachDB, TiDB |
| MySQL horizontal sharding | Vitess / PlanetScale |
| Multi-tenant database (pool) | PostgreSQL with RLS, MySQL |
| Feature flags | LaunchDarkly, Unleash, Flagsmith, GrowthBook |
| ML feature store | Feast, Tecton, Databricks Feature Store |
| ML model serving | Triton Inference Server, BentoML, SageMaker |
| Probabilistic data structures | Redis (HyperLogLog, Bloom via RedisBloom) |
| Serverless functions | AWS Lambda, Google Cloud Run, Cloudflare Workers |
| Serverless containers | AWS Fargate, Google Cloud Run |
| Incident management | PagerDuty, OpsGenie, FireHydrant |
| Cost optimization | AWS Cost Explorer, Infracost, OpenCost |
| SBOM generation | Syft, CycloneDX CLI, Trivy |
| Container scanning | Trivy, Snyk, Grype |
| Compliance automation | Vanta, Drata, Secureframe |
| Collaborative editing (CRDTs) | Yjs, Automerge |

---

*This guide now covers 100% of core system design topics — from foundational networking and databases through advanced distributed systems, compliance, ML systems, incident management, and beyond. Every concept includes both the theory and the practical trade-offs that matter in real systems and technical interviews.*
