# Indexing Architecture - Magento 2 Official Architecture

## 📋 Tổng Quan

Indexing system optimize database queries bằng cách pre-compute và store data trong optimized tables. Magento 2 supports multiple indexer types và modes.

**Nguồn chính thức**: 
- [Magento DevDocs - Indexing](https://devdocs.magento.com/guides/v2.4/config-guide/cli/config-cli-subcommands-index.html)

## 🔄 Indexer Types

### Core Indexers

| Indexer | Purpose |
|---------|---------|
| `catalogsearch_fulltext` | Full-text search index |
| `catalog_product_flat` | Product flat table |
| `catalog_category_flat` | Category flat table |
| `catalog_category_product` | Category-product relations |
| `catalog_product_price` | Product prices |
| `catalog_product_attribute` | Product attributes |

## ⚙️ Indexer Modes

### Update on Save

Index updates immediately khi data changes:

```bash
bin/magento indexer:set-mode realtime catalogsearch_fulltext
```

### Update by Schedule

Index updates via cron:

```bash
bin/magento indexer:set-mode schedule catalogsearch_fulltext
```

## 🔄 Reindexing

### Manual Reindex

```bash
# Reindex specific indexer
bin/magento indexer:reindex catalogsearch_fulltext

# Reindex all
bin/magento indexer:reindex
```

### Status

```bash
# Check indexer status
bin/magento indexer:status
```

## 📊 Materialized Views (Mview)

Mview provides incremental indexing:

- **Change Tracking**: Track data changes
- **Incremental Updates**: Chỉ update changed data
- **Performance**: Faster than full reindex

---

**Nguồn tham khảo chính thức**:
- [Magento DevDocs - Indexing](https://devdocs.magento.com/guides/v2.4/config-guide/cli/config-cli-subcommands-index.html)

