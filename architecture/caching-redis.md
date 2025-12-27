# Redis Caching Architecture

## 📋 Tổng Quan

Redis Caching là critical component của Magento 2 architecture, cung cấp high-performance caching layer để improve performance, availability, và scalability. Document này phân tích chi tiết về caching strategies, Redis architecture, và cache invalidation patterns.

## 🎯 Tại Sao Cần Caching?

Cache là one of the most important parts trong modern web application architecture. Magento caching layer should effectively improve:

- **Performance**: Reduce response times và database load
- **Availability**: Protection against outages - can optionally serve stale content khi có problem với origin server
- **Scalability**: Number của caching nodes can be increased

## 🏗️ Caching Layers

Caching should be implemented trên several levels:

### 1. HTTP Response Caching (BFF)

Caching của http-responses returned bởi [BFF](https://github.com/magento/architecture/blob/master/design-documents/service-isolation.md#backends-for-frontends) (exposed web-server).

BFF http-responses contains:
- **Static assets**: Should be cached using CDN
- **Public dynamic content**: Should be cached using reverse proxy
- **Private dynamic content**: Should be stored on client-side (browser)

#### Public Content Caching

```mermaid
graph TB
    subgraph "Public Content Caching"
        Client[Client]
        CDN[CDN]
        Varnish[Varnish/Fastly]
        BFF[BFF]
    end
    
    Client -->|1. Request| CDN
    CDN -->|2. Cache Miss| Varnish
    Varnish -->|3. Cache Miss| BFF
    BFF -->|4. Response| Varnish
    Varnish -->|5. Cache + Response| CDN
    CDN -->|6. Cached Response| Client
```

**Benefits**:
- Protection against outages
- Scalability
- Flexibility với Varnish Configuration Language (VCL)

#### Private Content Caching

```mermaid
graph TB
    subgraph "Private Content Caching"
        Client[Client Browser]
        BFF[BFF]
    end
    
    Client -->|1. GET Request| BFF
    BFF -->|2. Private Content| Client
    Client -->|3. Store in Browser Cache| Client
    
    Note over Client: POST Request
    Client -->|4. POST Request| BFF
    Client -->|5. Flush Cache| Client
    BFF -->|6. Updated Content| Client
```

**Behavior**:
- Private hoặc visitor-specific content được stored on client-side (browser)
- Every time HTTP POST request được made, cache trong web browser sẽ be flushed
- AJAX call được done để fetch updated copy của private content
- Private content cache on client-side should expire according to TTL

### 2. Service-to-Service Communication Caching

Services can produce a lot của GET requests to each other trong private network.

**Strategy**:
- First of all service application should be as fast as possible để avoid using reverse proxy như cache layer
- But nếu application is not able to hold the load, reverse proxy can be used để reduce overall load on service origin
- **Varnish** is offered như proven solution cho such cases
- Should be aligned với request authorization approach

```mermaid
graph TB
    subgraph "Service-to-Service Caching"
        Service1[Service 1]
        Varnish[Varnish]
        Service2[Service 2]
    end
    
    Service1 -->|1. GET Request| Varnish
    Varnish -->|2. Cache Miss| Service2
    Service2 -->|3. Response| Varnish
    Varnish -->|4. Cache + Response| Service1
    
    Service1 -->|5. GET Request (Cached)| Varnish
    Varnish -->|6. Cached Response| Service1
```

### 3. Application Data Caching

Service application needs to cache such data như:
- DB query results
- Merged configurations
- Computed values

Cho efficiently và rapidly respond to requests.

## 📊 Cache Types Comparison

### Local Caches

**Pros**:
- Fast, no network traffic associated với retrieving data

**Cons**:
- Shares sources với application
- Can lead to data inconsistency khi multiple instances của application servers are created
- Information stored within individual cache node cannot be shared với other application servers
- Not follow 12-factor principles (any data that needs to persist must be stored trong stateful backing service)

```mermaid
graph TB
    subgraph "Local Cache"
        App1[App Instance 1]
        App2[App Instance 2]
        App3[App Instance 3]
        
        App1 -->|Local Cache| Cache1[Cache 1]
        App2 -->|Local Cache| Cache2[Cache 2]
        App3 -->|Local Cache| Cache3[Cache 3]
    end
    
    Note over Cache1,Cache3: Not Shared
```

### Remote Caches Dedicated to Each Service

**Pros**:
- Scalable, adheres to 12-factor principles
- Externalize application state
- Possibility dynamically change number của service instances
- Contains chỉ dedicated service data
- Multiple instances của same service can use same cache instance

**Cons**:
- Slight delay trong network calls
- Difficulties với centralized cache invalidation

```mermaid
graph TB
    subgraph "Remote Dedicated Cache"
        Service1[Service Instance 1]
        Service2[Service Instance 2]
        Service3[Service Instance 3]
        Cache[Redis Cache]
    end
    
    Service1 --> Cache
    Service2 --> Cache
    Service3 --> Cache
```

### Remote Caches Shared Across Services

**Pros**:
- Centralized cache invalidation is easy
- Scalable
- Adheres to 12-factor principles

**Cons**:
- Cache nodes contain mixed data từ different services

```mermaid
graph TB
    subgraph "Shared Cache Cluster"
        Service1[Service 1]
        Service2[Service 2]
        Service3[Service 3]
        Cache[Redis Cluster]
    end
    
    Service1 --> Cache
    Service2 --> Cache
    Service3 --> Cache
```

## ✅ Resolution: Remote Cache Dedicated to Each Service

**Model "Remote cache dedicated to each service" is most suitable cho application data cache.**

### Reasons

1. **Service Isolation**: Each service owns its cache
2. **Scalability**: Can scale independently
3. **12-Factor Compliance**: Externalizes state
4. **Clear Boundaries**: Clear ownership và responsibility

## 🔄 Cache Invalidation

### Rules

1. **Service owns data**: Service should store trong cache chỉ own data (DB, configuration, etc.) và be fully responsible cho cache invalidation
2. **No cross-service caching**: Service mustn't store trong cache data retrieved từ other Magento service
3. **Entry point for invalidation**: Trong case của "Remote caches dedicated to each service" model, service should provide entry point cho full cache invalidation
4. **Shared cache invalidation**: Trong case của "Remote caches shared across services" model, full cache invalidation can be performed bởi any service

### Event-Driven Invalidation

Cache invalidation sẽ be event driven, should be described trong separate proposal.

**Flow**:

```mermaid
sequenceDiagram
    participant Service
    participant EventBus as Event Bus
    participant Cache as Redis Cache
    
    Service->>Service: Update Data
    Service->>EventBus: Publish Invalidation Event
    EventBus->>Cache: Invalidate Cache
    Cache->>Cache: Remove Keys
```

## 🛠️ Technology: Redis

### Why Redis?

Today most key/value stores như Memcached và Redis can store terabytes worth của data. Redis also provides:

- **High availability**: Redis Sentinel, Redis Cluster
- **Persistence features**: RDB snapshots, AOF (Append Only File)
- **High performance**: In-memory data structure store
- **Rich features**: 
  - Snapshots
  - Replication
  - Transactions
  - Advanced data structures (Strings, Lists, Sets, Sorted Sets, Hashes, Bitmaps, HyperLogLogs, Streams)

### Redis vs Memcached

| Feature | Memcached | Redis |
|---------|-----------|-------|
| **Design** | Simplicity | Rich feature set |
| **Performance** | High | High |
| **Data Structures** | Simple key-value | Advanced (Lists, Sets, Hashes, etc.) |
| **Persistence** | No | Yes (RDB, AOF) |
| **Replication** | No | Yes |
| **Transactions** | No | Yes |
| **Pub/Sub** | No | Yes |

**Conclusion**: Redis offers rich set của features that make it effective cho wide range của use cases.

## 📐 Redis Architecture Patterns

### Standalone Redis

```mermaid
graph TB
    App[Application]
    Redis[Redis Server]
    
    App --> Redis
```

### Redis with Replication

```mermaid
graph TB
    App[Application]
    Master[Redis Master]
    Slave1[Redis Slave 1]
    Slave2[Redis Slave 2]
    
    App --> Master
    Master -->|Replication| Slave1
    Master -->|Replication| Slave2
```

### Redis Cluster

```mermaid
graph TB
    App[Application]
    Node1[Redis Node 1]
    Node2[Redis Node 2]
    Node3[Redis Node 3]
    Node4[Redis Node 4]
    Node5[Redis Node 5]
    Node6[Redis Node 6]
    
    App --> Node1
    App --> Node2
    App --> Node3
    
    Node1 -.->|Cluster| Node2
    Node2 -.->|Cluster| Node3
    Node3 -.->|Cluster| Node4
    Node4 -.->|Cluster| Node5
    Node5 -.->|Cluster| Node6
    Node6 -.->|Cluster| Node1
```

## 🔧 Configuration

### Redis Configuration

```php
// env.php
'cache' => [
    'frontend' => [
        'default' => [
            'backend' => 'Cm_Cache_Backend_Redis',
            'backend_options' => [
                'server' => '127.0.0.1',
                'database' => '0',
                'port' => '6379',
                'password' => '',
                'compress_data' => '1',
                'compression_lib' => 'gzip',
            ]
        ],
        'page_cache' => [
            'backend' => 'Cm_Cache_Backend_Redis',
            'backend_options' => [
                'server' => '127.0.0.1',
                'database' => '1',
                'port' => '6379',
                'password' => '',
            ]
        ]
    ]
]
```

### Cache Types

- **default**: Application cache (config, layout, blocks, etc.)
- **page_cache**: Full page cache
- **session**: Session storage

## 📊 Cache Versioning

Application data cache versioning should be described trong separate document.

**Purpose**: Ensure cache compatibility across deployments và upgrades.

## 🔗 References

- [Caching Layer Design Document](https://github.com/magento/architecture/blob/main/design-documents/service-isolation/caching-layer.md)
- [Redis Documentation](https://redis.io/documentation)
- [Service Isolation Architecture](./future-feature/service-isolation.md)

---

**Next**: [E2E Order and Checkout Flow](./e2e-order-checkout-flow.md)

