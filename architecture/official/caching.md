# Caching Architecture - Magento 2 Official Architecture

## 📋 Tổng Quan

Caching system là critical component của Magento 2 architecture, cung cấp high-performance caching layer để improve performance, availability, và scalability. Document này phân tích chi tiết về cache types, cache invalidation với tags, cache backends, và Varnish integration.

**Nguồn chính thức**: 
- [Magento DevDocs - Cache Overview](https://devdocs.magento.com/guides/v2.4/config-guide/cache/cache-overview.html)
- [Magento DevDocs - Redis Cache](https://devdocs.magento.com/guides/v2.4/config-guide/redis/redis-pg-cache.html)

## 🎯 Tại Sao Cần Caching?

Cache là one of the most important parts trong modern web application architecture. Magento caching layer effectively improves:

- **Performance**: Reduce response times và database load
- **Availability**: Protection against outages - can optionally serve stale content
- **Scalability**: Number của caching nodes can be increased
- **User Experience**: Faster page loads, better responsiveness

## 🏗️ Cache Types

Magento 2 defines multiple cache types, mỗi type cache specific data:

### Core Cache Types

| Cache Type | Purpose | Tag Prefix | Backend |
|------------|---------|------------|---------|
| **config** | Merged configuration files | `CONFIG` | File/Redis |
| **layout** | Compiled layout files | `LAYOUT_GENERAL_CACHE_TAG` | File/Redis |
| **block_html** | Block HTML output | `BLOCK_HTML` | File/Redis |
| **collections** | Database query results | `COLLECTION_DATA` | File/Redis |
| **reflection** | Reflection data | `REFLECTION` | File/Redis |
| **db_ddl** | Database schema | `DB_DDL` | File/Redis |
| **compiled_config** | Compiled DI configuration | `COMPILED_CONFIG` | File/Redis |
| **eav** | EAV metadata | `EAV` | File/Redis |
| **customer_notification** | Customer notifications | `CUSTOMER_NOTIFICATION` | File/Redis |
| **config_integration** | Integration configuration | `CONFIG_INTEGRATION` | File/Redis |
| **config_integration_api** | Integration API configuration | `CONFIG_INTEGRATION_API` | File/Redis |
| **full_page** | Full page cache | `FPC` | File/Redis/Varnish |
| **config_webservice_api** | Web API configuration | `CONFIG_WEBSERVICE_API` | File/Redis |

### Cache Type Configuration

Cache types được define trong `app/etc/di.xml`:

```xml
<type name="Magento\Framework\App\Cache\Type\Layout">
    <arguments>
        <argument name="cacheTag" xsi:type="string">LAYOUT_GENERAL_CACHE_TAG</argument>
    </arguments>
</type>
```

### Managing Cache Types

#### Enable/Disable Cache Types

```bash
# Enable specific cache type
bin/magento cache:enable config layout

# Disable specific cache type
bin/magento cache:disable config layout

# Enable all cache types
bin/magento cache:enable

# Disable all cache types
bin/magento cache:disable
```

#### Check Cache Status

```bash
# Check cache status
bin/magento cache:status

# Output:
# Current status:
#                 config: 1
#                 layout: 1
#            block_html: 1
#           collections: 1
#            reflection: 1
#                db_ddl: 1
#               eav: 1
# customer_notification: 1
#    config_integration: 1
# config_integration_api: 1
#         full_page: 1
#             config_webservice_api: 1
```

## 🔄 Cache Invalidation

### Tag-Based Invalidation

Magento sử dụng **tags** để invalidate cache entries. Khi data thay đổi, cache entries với matching tags được invalidated.

#### Cache Tags

```php
class Product extends \Magento\Framework\Model\AbstractModel
{
    /**
     * Get cache tags
     */
    public function getCacheTags()
    {
        return [
            \Magento\Catalog\Model\Product::CACHE_TAG . '_' . $this->getId(),
            \Magento\Catalog\Model\Product::CACHE_TAG,
        ];
    }
    
    /**
     * Clean cache after save
     */
    protected function _afterSave()
    {
        $this->cleanModelCache();
        parent::_afterSave();
    }
}
```

#### Invalidation Flow

```mermaid
sequenceDiagram
    participant Model
    participant EventManager
    participant CacheManager
    participant CacheBackend
    
    Model->>Model: save()
    Model->>Model: _afterSave()
    Model->>EventManager: dispatch('clean_cache_by_tags')
    EventManager->>CacheManager: cleanCacheByTags($tags)
    CacheManager->>CacheBackend: clean(CLEANING_MODE_MATCHING_TAG, $tags)
    CacheBackend->>CacheBackend: Remove matching entries
```

### Event-Driven Invalidation

Cache invalidation được trigger bởi events:

```php
// Observer listens to clean_cache_by_tags event
class FlushCacheByTags implements \Magento\Framework\Event\ObserverInterface
{
    public function execute(\Magento\Framework\Event\Observer $observer)
    {
        $tags = $observer->getEvent()->getTags();
        $this->cacheManager->clean($tags);
    }
}
```

### Manual Cache Cleaning

#### Clean Specific Cache Type

```bash
# Clean specific cache type
bin/magento cache:clean config layout

# Clean all cache types
bin/magento cache:clean
```

#### Flush Cache

```bash
# Flush all cache
bin/magento cache:flush
```

## 💾 Cache Backends

### File Backend (Default)

File backend stores cache trong filesystem:

**Location**: `var/cache/`

**Configuration**: Default, no configuration needed

**Pros**:
- ✅ Simple setup
- ✅ No additional services required
- ✅ Good for development

**Cons**:
- ❌ Slower than Redis/Memcached
- ❌ Not suitable for production scale
- ❌ File system I/O overhead

### Redis Backend

Redis backend provides high-performance caching với full tag support.

#### Configuration (env.php)

```php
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

#### Redis Features

- **Tag Support**: Full support cho cache tags
- **Persistence**: RDB snapshots, AOF
- **Replication**: Master-slave replication
- **High Performance**: In-memory data structure store
- **Advanced Data Structures**: Lists, Sets, Sorted Sets, Hashes

**Pros**:
- ✅ High performance
- ✅ Full tag support
- ✅ Scalable
- ✅ Rich features

**Cons**:
- ❌ Requires Redis server
- ❌ Additional infrastructure

### Memcached Backend

Memcached backend provides simple key-value caching.

#### Configuration (env.php)

```php
'cache' => [
    'frontend' => [
        'default' => [
            'backend' => 'Cm_Cache_Backend_Memcached',
            'backend_options' => [
                'servers' => [
                    [
                        'host' => '127.0.0.1',
                        'port' => '11211',
                    ]
                ],
            ]
        ]
    ]
]
```

**Pros**:
- ✅ High performance
- ✅ Simple design
- ✅ Good for simple caching

**Cons**:
- ❌ Limited tag support
- ❌ No persistence
- ❌ No advanced data structures

## 🚀 Varnish Integration

### Full Page Cache với Varnish

Varnish được sử dụng cho full page caching ở reverse proxy level.

#### Varnish Configuration

```vcl
backend default {
    .host = "127.0.0.1";
    .port = "8080";
}

sub vcl_recv {
    if (req.method == "PURGE") {
        return (purge);
    }
}

sub vcl_purge {
    return (synth(200, "Purged"));
}
```

#### Cache Invalidation

Magento sends PURGE requests đến Varnish khi cache cần được invalidated:

```php
class InvalidateVarnishObserver implements \Magento\Framework\Event\ObserverInterface
{
    public function execute(\Magento\Framework\Event\Observer $observer)
    {
        $tags = $observer->getEvent()->getTags();
        $this->purgeCache->sendPurgeRequest($tags);
    }
}
```

#### Varnish Benefits

- **Performance**: Serve cached pages từ memory
- **Scalability**: Handle high traffic
- **Flexibility**: VCL configuration
- **Protection**: Shield origin server

## 📊 Cache Architecture

```mermaid
graph TB
    subgraph "Application Layer"
        App[Magento Application]
        CacheManager[Cache Manager]
    end
    
    subgraph "Cache Backend"
        File[File Backend]
        Redis[Redis Backend]
        Memcached[Memcached Backend]
    end
    
    subgraph "Reverse Proxy"
        Varnish[Varnish]
    end
    
    App --> CacheManager
    CacheManager --> File
    CacheManager --> Redis
    CacheManager --> Memcached
    CacheManager --> Varnish
    
    Varnish --> App
```

## 🎯 Best Practices

### 1. Use Redis cho Production
Redis provides best performance và full tag support:

```php
// env.php
'cache' => [
    'frontend' => [
        'default' => [
            'backend' => 'Cm_Cache_Backend_Redis',
            // ...
        ]
    ]
]
```

### 2. Separate Cache Databases
Use different Redis databases cho different cache types:

```php
'default' => [
    'database' => '0',  // Application cache
],
'page_cache' => [
    'database' => '1',  // Full page cache
],
```

### 3. Cache Tagging
Always tag cache entries properly:

```php
public function getCacheTags()
{
    return [
        self::CACHE_TAG . '_' . $this->getId(),
        self::CACHE_TAG,
    ];
}
```

### 4. Varnish cho Full Page Cache
Use Varnish cho full page caching trong production:

```php
'http_cache_hosts' => [
    [
        'host' => '127.0.0.1',
        'port' => '80',
    ]
]
```

### 5. Cache Warming
Warm cache sau khi deploy:

```bash
# Reindex
bin/magento indexer:reindex

# Flush cache
bin/magento cache:flush
```

## 📚 Tóm Tắt

| Component | Mô Tả | Key Features |
|-----------|-------|--------------|
| **Cache Types** | Different cache types cho different data | config, layout, block_html, full_page |
| **Tag-Based Invalidation** | Invalidate cache bằng tags | Event-driven, automatic |
| **Cache Backends** | Storage backends | File, Redis, Memcached |
| **Varnish Integration** | Full page cache | Reverse proxy caching |

---

## 🔗 Tài Liệu Liên Quan

- [Architecture Layers](./architecture-layers.md)
- [Framework Components](./framework.md)
- [Performance Optimization](./../proposals/caching-redis.md)

---

**Nguồn tham khảo chính thức**:
- [Magento DevDocs - Cache Overview](https://devdocs.magento.com/guides/v2.4/config-guide/cache/cache-overview.html)
- [Magento DevDocs - Redis Cache](https://devdocs.magento.com/guides/v2.4/config-guide/redis/redis-pg-cache.html)
- [Magento DevDocs - Varnish](https://devdocs.magento.com/guides/v2.4/config-guide/varnish/config-varnish.html)

