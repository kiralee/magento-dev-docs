# Search Architecture - Magento 2 Official Architecture

## 📋 Tổng Quan

Magento 2 supports multiple search engines: Elasticsearch và OpenSearch. Search framework provides abstraction layer cho search operations.

**Nguồn chính thức**: 
- [Magento DevDocs - Elasticsearch](https://devdocs.magento.com/guides/v2.4/config-guide/elasticsearch/configure-magento.html)

## 🔍 Search Engines

### Elasticsearch

- **Version**: Elasticsearch 7.x, 8.x
- **Features**: Full-text search, faceted search, aggregations
- **Performance**: High-performance search

### OpenSearch

- **Version**: OpenSearch 1.x, 2.x
- **Features**: Compatible với Elasticsearch
- **Open Source**: Fully open source

## 🔧 Search Framework

### SearchCriteria

```php
$searchCriteria = $this->searchCriteriaBuilder
    ->addFilter('name', 'shirt', 'like')
    ->addFilter('price', 50, 'gt')
    ->setPageSize(20)
    ->setCurrentPage(1)
    ->create();

$results = $this->productRepository->getList($searchCriteria);
```

### Configuration

```php
// env.php
'search_engine' => 'elasticsearch7',
'elasticsearch' => [
    'server_hostname' => 'localhost',
    'server_port' => '9200',
    'index_prefix' => 'magento2',
],
```

---

**Nguồn tham khảo chính thức**:
- [Magento DevDocs - Elasticsearch](https://devdocs.magento.com/guides/v2.4/config-guide/elasticsearch/configure-magento.html)

