# Elasticsearch Integration - Magento 2 Official Architecture

## 📋 Tổng Quan

Elasticsearch là primary search engine cho Magento 2 catalog search, replacing default MySQL search. Magento 2 supports Elasticsearch 7.x và 8.x, với integration được handle bởi `Magento_Elasticsearch` module.

**Nguồn chính thức**: 
- [Magento DevDocs - Elasticsearch](https://devdocs.magento.com/guides/v2.4/config-guide/elasticsearch/es-overview.html)
- [Elasticsearch Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)

## 🎯 Tại Sao Cần Elasticsearch?

### Vấn Đề với MySQL Search

- **Performance**: Slow với large catalogs
- **Limited Features**: Basic full-text search only
- **Scalability**: Không scale well
- **Advanced Features**: Không support advanced search features

### Lợi Ích của Elasticsearch

- **Performance**: Fast search với large catalogs
- **Advanced Features**: Faceted search, aggregations, suggestions
- **Scalability**: Horizontal scaling
- **Flexibility**: Flexible querying và filtering

## 🏗️ Elasticsearch Integration Architecture

### Module Structure

```
Magento_Elasticsearch/
├── etc/
│   └── di.xml                    # DI configuration
├── Model/
│   ├── Adapter/
│   │   └── FieldMapper/          # Field mapping
│   └── DataProvider/             # Data providers
├── SearchAdapter/
│   ├── Adapter.php               # Search adapter
│   └── ConnectionManager.php    # Connection management
└── ElasticAdapter/               # Elasticsearch 7.x/8.x support
```

### DI Configuration

`Magento_Elasticsearch` module configures preferences trong `di.xml`:

```xml
<preference for="Magento\CatalogSearch\Model\ResourceModel\Fulltext\Collection" 
            type="Magento\Elasticsearch\SearchAdapter\Collection"/>
```

## 🔧 Search Framework

### Search Adapter

`Magento\Elasticsearch\SearchAdapter\Adapter` connects to Elasticsearch:

```php
class Adapter implements AdapterInterface
{
    public function query(QueryInterface $query)
    {
        // Build Elasticsearch query
        // Execute query
        // Return results
    }
}
```

### Connection Manager

`Magento\Elasticsearch\SearchAdapter\ConnectionManager` manages Elasticsearch connection:

```php
class ConnectionManager
{
    public function getConnection()
    {
        // Get Elasticsearch client
        // Configure connection
        // Return client
    }
}
```

## 📊 Field Mapping

### Product Field Mapper

`Magento\Elasticsearch\Model\Adapter\FieldMapper\ProductFieldMapper` maps product attributes to Elasticsearch fields:

```php
class ProductFieldMapper
{
    public function getFieldName($attributeCode, $context = [])
    {
        // Map attribute code to Elasticsearch field name
        // Handle different field types
        // Return field name
    }
}
```

### Field Types

- **Text Fields**: Full-text searchable
- **Keyword Fields**: Exact match
- **Numeric Fields**: Range queries
- **Date Fields**: Date range queries

## 🔄 Indexing

### Catalog Search Indexer

`catalogsearch_fulltext` indexer populates Elasticsearch với product data:

```bash
bin/magento indexer:reindex catalogsearch_fulltext
```

### Indexing Flow

1. **Product Save**: Product được save
2. **Plugin Trigger**: Plugin triggers re-indexing
3. **Indexer Execution**: Indexer processes products
4. **Elasticsearch Update**: Data được update trong Elasticsearch

### Index Mapping Updates

Khi product attributes change, index mapping được update:

```php
// Plugin triggers mapping update
$this->indexerRegistry->get(Fulltext::INDEXER_ID)->invalidate();
```

## 🔍 Search Operations

### Quick Search

Quick search sử dụng Elasticsearch:

```php
$collection = $this->productCollectionFactory->create();
$collection->addSearchFilter('yoga pants');
$products = $collection->getItems();
```

### Advanced Search

Advanced search với filters và aggregations:

```php
$searchCriteria = $this->searchCriteriaBuilder
    ->addFilter('name', 'yoga', 'like')
    ->addFilter('price', 50, 'gt')
    ->setPageSize(20)
    ->create();

$results = $this->productRepository->getList($searchCriteria);
```

### Search Requests

Elasticsearch requests được structured như sau:

```json
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "name": "yoga pants"
          }
        }
      ],
      "filter": [
        {
          "range": {
            "price": {
              "gte": 50
            }
          }
        }
      ]
    }
  },
  "aggs": {
    "price": {
      "range": {
        "field": "price",
        "ranges": [
          {"to": 50},
          {"from": 50, "to": 100},
          {"from": 100}
        ]
      }
    }
  }
}
```

## ⚙️ Configuration

### Environment Configuration (env.php)

```php
'system' => [
    'default' => [
        'catalog' => [
            'search' => [
                'engine' => 'elasticsearch7',
                'elasticsearch7_server_hostname' => 'localhost',
                'elasticsearch7_server_port' => '9200',
                'elasticsearch7_index_prefix' => 'magento2',
                'elasticsearch7_enable_auth' => '0',
                'elasticsearch7_server_timeout' => '15',
            ],
        ],
    ],
],
```

### Admin Configuration

Admin > Stores > Settings > Configuration > Catalog > Catalog > Search:

- **Search Engine**: Select Elasticsearch version
- **Elasticsearch Server Hostname**: Server hostname
- **Elasticsearch Server Port**: Server port (default: 9200)
- **Elasticsearch Index Prefix**: Index prefix
- **Enable Elasticsearch HTTP Auth**: Enable authentication
- **Elasticsearch Server Timeout**: Request timeout

## 🔄 Collection Overrides

### Fulltext Search Collection

Magento overrides default collections với Elasticsearch-aware collections:

```xml
<virtualType name="elasticsearchFulltextSearchCollection" 
             type="Magento\CatalogSearch\Model\ResourceModel\Fulltext\Collection">
    <arguments>
        <argument name="searchRequestName" xsi:type="string">quick_search_container</argument>
        <argument name="searchResultFactory" xsi:type="object">Magento\Elasticsearch\SearchAdapter\SearchResultFactory</argument>
    </arguments>
</virtualType>
```

### Category Collection

Category collections cũng được override:

```xml
<virtualType name="elasticsearchCategoryCollection" 
             type="Magento\Catalog\Model\ResourceModel\Product\Collection">
    <arguments>
        <argument name="searchRequestName" xsi:type="string">catalog_view_container</argument>
    </arguments>
</virtualType>
```

## 📊 Dynamic Data Providers

### Data Provider

`Magento\Elasticsearch\SearchAdapter\Dynamic\DataProvider` provides dynamic facets và aggregations:

```php
class DataProvider
{
    public function getAggregations($query)
    {
        // Build aggregations query
        // Execute query
        // Return aggregations
    }
}
```

### Suggestions

`Magento\Elasticsearch\Model\DataProvider\Base\Suggestions` provides search suggestions:

```php
class Suggestions
{
    public function getItems($query)
    {
        // Query Elasticsearch for suggestions
        // Return suggestions
    }
}
```

## 🎯 Best Practices

### 1. Index Configuration

Configure proper index settings:

```json
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 1,
    "analysis": {
      "analyzer": {
        "magento_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "stop"]
        }
      }
    }
  }
}
```

### 2. Regular Reindexing

Reindex regularly để keep data up-to-date:

```bash
# Reindex catalog search
bin/magento indexer:reindex catalogsearch_fulltext

# Or reindex all
bin/magento indexer:reindex
```

### 3. Monitor Performance

Monitor Elasticsearch performance:

- **Query Time**: Monitor query execution time
- **Index Size**: Monitor index size
- **Cluster Health**: Monitor cluster health

### 4. Use Stopwords

Configure stopwords để improve search quality:

Admin > Stores > Settings > Configuration > Catalog > Catalog > Search > Search Stopwords

## 📚 Related Topics

- [Search Architecture](./search.md)
- [Indexing System](./indexing.md)
- [Database Architecture](./database.md)

---

**Nguồn tham khảo chính thức**:
- [Magento DevDocs - Elasticsearch](https://devdocs.magento.com/guides/v2.4/config-guide/elasticsearch/es-overview.html)
- [Elasticsearch Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [Configure Magento for Elasticsearch](https://devdocs.magento.com/guides/v2.4/config-guide/elasticsearch/configure-magento.html)

