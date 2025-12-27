# Quản Lý Dữ Liệu và Persistence

## Tổng Quan

Magento 2 sử dụng pattern Model-Resource-Collection để quản lý data persistence. Pattern này tách biệt business logic (Models), database operations (Resources), và set operations (Collections).

### Tại Sao Cần Pattern Này?

Pattern Model-Resource-Collection giúp:
- **Separation of Concerns**: Mỗi layer có trách nhiệm riêng
- **Testability**: Có thể test business logic độc lập với database
- **Flexibility**: Có thể thay đổi database schema mà không ảnh hưởng business logic
- **Reusability**: Resource và Collection có thể reuse cho nhiều Models

### Kiến Trúc 3 Layers

```
┌─────────────────────────────────────┐
│         Model Layer                 │  ← Business Logic, Events, Validation
│    (AbstractModel)                  │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│      Resource Layer                 │  ← Database Operations, CRUD
│    (AbstractDb)                     │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│      Database Layer                 │  ← MySQL Connection, Queries
│    (AdapterInterface)               │
└─────────────────────────────────────┘
```

### So Sánh với Magento 1

| Aspect | Magento 1 | Magento 2 |
|--------|-----------|-----------|
| **Structure** | Model + Resource trong cùng class | Tách biệt Model và Resource |
| **Collections** | Trong Resource class | Class riêng biệt |
| **Events** | Limited | Rich event system |
| **Transactions** | Manual | Built-in support |
| **Validation** | In Model | Separate validators |

## Model-Resource-Collection Pattern

```mermaid
graph TB
    subgraph "Business Logic Layer"
        AbstractModel["AbstractModel<br/>Business Entity<br/>Events: before_save, after_save"]
        AbstractExtensibleModel["AbstractExtensibleModel<br/>Custom Attributes Support"]
    end
    
    subgraph "Data Access Layer"
        AbstractDb["AbstractDb<br/>CRUD Operations<br/>Transaction Management"]
        AbstractResource["AbstractResource<br/>Base Resource"]
    end
    
    subgraph "Collection Layer"
        AbstractCollection["AbstractCollection<br/>Entity Sets<br/>Filtering, Sorting, Pagination"]
    end
    
    subgraph "Database"
        Connection["DB Connection<br/>AdapterInterface"]
        Tables["Database Tables"]
    end
    
    AbstractExtensibleModel --> AbstractModel
    AbstractModel --> AbstractDb
    AbstractDb --> AbstractResource
    AbstractDb --> Connection
    AbstractCollection --> AbstractDb
    Connection --> Tables
```

## Model Lifecycle

Model lifecycle mô tả quá trình từ khi tạo object đến khi lưu vào database. Hiểu rõ lifecycle giúp bạn biết khi nào events được trigger và khi nào có thể hook vào.

```mermaid
sequenceDiagram
    participant Model as AbstractModel
    participant Resource as AbstractDb
    participant DB as Database
    participant Events as Event Manager
    
    Note over Model,DB: Save Operation
    Model->>Resource: save($object)
    Resource->>Model: validateBeforeSave()
    Note over Model: Validate data trước khi save
    Resource->>Events: dispatch('model_save_before')
    Resource->>Model: beforeSave()
    Note over Model: Hook point cho custom logic
    Resource->>Resource: beginTransaction()
    Note over Resource: Bắt đầu transaction
    
    alt Is New Entity
        Resource->>DB: INSERT INTO main_table
        DB-->>Resource: lastInsertId()
        Resource->>Model: setId($lastInsertId)
        Note over Model: Set ID cho entity mới
    else Is Update Entity
        Resource->>DB: UPDATE main_table WHERE id=?
        Note over DB: Update existing record
    end
    
    Resource->>Model: afterSave()
    Note over Model: Hook point sau khi save
    Resource->>Events: dispatch('model_save_after')
    Resource->>Resource: commit()
    Note over Resource: Commit transaction
    Resource->>Model: afterCommitCallback()
    Note over Model: Callbacks sau khi commit thành công
```

### Giải Thích Chi Tiết Từng Bước

#### 1. validateBeforeSave()
- **Mục đích**: Validate dữ liệu trước khi save
- **Có thể throw exception**: Nếu validation fail, sẽ throw exception và rollback
- **Override**: Có thể override method này trong Model để thêm custom validation

```php
protected function _beforeSave()
{
    if (empty($this->getName())) {
        throw new \Magento\Framework\Exception\LocalizedException(
            __('Product name is required')
        );
    }
    return parent::_beforeSave();
}
```

#### 2. beforeSave() Event
- **Event name**: `model_save_before`
- **Event data**: Model object
- **Use case**: Có thể hook vào để modify data trước khi save

#### 3. beginTransaction()
- **Mục đích**: Bắt đầu database transaction
- **Lợi ích**: Nếu có lỗi, tất cả changes sẽ được rollback
- **Nested transactions**: Hỗ trợ nested transactions (transaction levels)

#### 4. INSERT/UPDATE
- **Is New**: Nếu `$model->getId()` là null hoặc empty
- **Is Update**: Nếu `$model->getId()` có giá trị
- **Resource method**: `_save()` trong Resource class

#### 5. afterSave() Event
- **Event name**: `model_save_after`
- **Event data**: Model object
- **Use case**: Trigger indexing, send notifications, update related entities

#### 6. commit()
- **Mục đích**: Commit transaction
- **Sau khi commit**: Data đã được lưu vào database
- **Callbacks**: Execute các callbacks đã đăng ký

#### 7. afterCommitCallback()
- **Mục đích**: Chạy callbacks sau khi commit thành công
- **Use case**: Các operations không cần rollback (email, external API calls)

## Transaction Management

Transaction management đảm bảo data consistency. Nếu một operation fail, tất cả changes sẽ được rollback.

```mermaid
graph TB
    subgraph "Transaction Control"
        start["beginTransaction()"]
        commit["commit()"]
        rollback["rollBack()"]
    end
    
    subgraph "Connection State"
        txLevel["getTransactionLevel()"]
        inTx["isInTransaction()"]
    end
    
    subgraph "Callbacks"
        addCallback["addCommitCallback($callback)"]
        executeCallbacks["Execute callbacks on commit"]
        CallbackPool["CallbackPool"]
    end
    
    start --> txLevel
    commit --> txLevel
    commit --> executeCallbacks
    rollback --> txLevel
    
    addCallback --> CallbackPool
    executeCallbacks --> CallbackPool
```

### Nested Transactions

Magento hỗ trợ nested transactions (transactions trong transactions):

```php
// Transaction level 1
$connection->beginTransaction(); // Level = 1

try {
    // Transaction level 2
    $connection->beginTransaction(); // Level = 2
    
    // Save operations...
    
    $connection->commit(); // Level = 1 (chưa commit thực sự)
} catch (\Exception $e) {
    $connection->rollBack(); // Rollback to level 1
}

$connection->commit(); // Commit thực sự (level = 0)
```

**Cách hoạt động:**
- Mỗi `beginTransaction()` tăng transaction level lên 1
- `commit()` giảm level xuống 1
- Chỉ khi level = 0 thì mới commit thực sự
- `rollBack()` rollback về level 0

### Commit Callbacks

Commit callbacks cho phép thực hiện operations SAU KHI transaction đã commit thành công:

```php
$connection->addCommitCallback(function () {
    // Gửi email notification
    $this->emailService->sendNotification();
    
    // Call external API
    $this->externalApi->syncData();
    
    // Update cache
    $this->cache->clean();
});
```

**Tại sao cần callbacks?**
- Email/API calls không nên rollback nếu transaction rollback
- Cache operations nên chạy sau khi data đã commit
- Indexing operations có thể chạy async

**Lưu ý:**
- Callbacks chỉ chạy nếu transaction commit thành công
- Nếu rollback, callbacks sẽ không chạy
- Callbacks chạy trong cùng transaction context (có thể access connection)

## Custom Attributes và Extension Attributes

Magento 2 hỗ trợ 3 loại attributes để mở rộng entities:

### 1. Standard Data (Standard Attributes)
- **Lưu trữ**: Trong bảng chính của entity (ví dụ: `catalog_product_entity`)
- **Truy cập**: `$model->getData('attribute_code')` hoặc `$model->getAttributeCode()`
- **Ví dụ**: `sku`, `name`, `price` của Product

### 2. Custom Attributes (EAV Attributes)
- **Lưu trữ**: Trong bảng EAV riêng biệt (`catalog_product_entity_varchar`, `catalog_product_entity_int`, etc.)
- **Truy cập**: `$model->getCustomAttribute('attribute_code')`
- **Đặc điểm**: 
  - Có thể thêm/xóa mà không cần sửa database schema
  - Hỗ trợ nhiều store views
  - Có thể filterable, searchable, sortable

### 3. Extension Attributes
- **Lưu trữ**: Không lưu trong database, được generate tại runtime
- **Truy cập**: `$model->getExtensionAttributes()->getCustomField()`
- **Đặc điểm**:
  - Cho phép modules khác extend entities mà không sửa core
  - Được định nghĩa trong `extension_attributes.xml`
  - Có thể chứa complex objects

```mermaid
graph TB
    subgraph "Attribute Types"
        StandardData["Standard Model Data<br/>$_data array<br/>sku, name, price"]
        CustomAttrs["CUSTOM_ATTRIBUTES<br/>EAV Attributes<br/>color, size, brand"]
        ExtensionAttrs["EXTENSION_ATTRIBUTES_KEY<br/>Runtime Attributes<br/>custom_data, related_items"]
    end
    
    subgraph "Data Access Methods"
        getData["getData('sku')<br/>getSku()"]
        getCustomAttribute["getCustomAttribute('color')<br/>getColor()"]
        getExtensionAttributes["getExtensionAttributes()<br/>->getCustomField()"]
    end
    
    subgraph "Storage"
        MainTable["Main Table<br/>catalog_product_entity"]
        EAVTables["EAV Tables<br/>catalog_product_entity_varchar"]
        Runtime["Runtime<br/>Generated on-the-fly"]
    end
    
    getData --> StandardData
    getData --> CustomAttrs
    getCustomAttribute --> CustomAttrs
    getExtensionAttributes --> ExtensionAttrs
    
    StandardData --> MainTable
    CustomAttrs --> EAVTables
    ExtensionAttrs --> Runtime
```

### Ví Dụ Sử Dụng

#### Custom Attributes (EAV)
```php
// Lấy custom attribute
$color = $product->getCustomAttribute('color');
if ($color) {
    $colorValue = $color->getValue();
}

// Hoặc sử dụng magic method
$color = $product->getColor();
```

#### Extension Attributes
```php
// Lấy extension attributes
$extensionAttributes = $product->getExtensionAttributes();

// Lấy custom field từ extension
$customData = $extensionAttributes->getCustomData();

// Set extension attributes
$extensionAttributes->setCustomData(['key' => 'value']);
$product->setExtensionAttributes($extensionAttributes);
```

### Khi Nào Dùng Loại Nào?

| Loại | Khi Nào Dùng | Ví Dụ |
|------|--------------|-------|
| **Standard Data** | Attributes cố định, luôn có | `sku`, `name`, `price` |
| **Custom Attributes** | Attributes có thể thêm/xóa, cần filterable/searchable | `color`, `size`, `brand` |
| **Extension Attributes** | Data từ module khác, không cần lưu DB | `related_products`, `custom_metadata` |

## Data Flow Integration

```mermaid
sequenceDiagram
    participant Import as Import\Product
    participant Validator as Product\Validator
    participant Repository as ProductRepository
    participant Entity as Product Entity
    participant Indexer as CategoryProductIndexer
    
    Import->>Validator: validateRow()
    Validator-->>Import: validation result
    Import->>Repository: save()
    Repository->>Entity: _save()
    Entity->>Entity: afterSave events
    Entity->>Indexer: markIndexerAsInvalid()
```

## Key Classes

### AbstractModel

Base class cho tất cả business entities trong Magento 2.

**Chức năng chính:**
- Quản lý data trong `$_data` array
- Trigger events (before_save, after_save, etc.)
- Validation hooks
- Magic methods (`getData()`, `setData()`, `getAttributeCode()`)

**Ví dụ:**
```php
class Product extends \Magento\Framework\Model\AbstractModel
{
    protected function _construct()
    {
        $this->_init(\Magento\Catalog\Model\ResourceModel\Product::class);
    }
}
```

### AbstractDb

Base class cho Resource classes, xử lý tất cả database operations.

**Chức năng chính:**
- CRUD operations (Create, Read, Update, Delete)
- Transaction management
- Connection management
- Query building

**Ví dụ:**
```php
class Product extends \Magento\Framework\Model\ResourceModel\Db\AbstractDb
{
    protected function _construct()
    {
        $this->_init('catalog_product_entity', 'entity_id');
    }
}
```

### AbstractCollection

Base class cho Collections, xử lý operations trên sets of entities.

**Chức năng chính:**
- Lazy loading (chỉ load khi cần)
- Filtering, sorting, pagination
- Iterator interface
- Add/remove items

**Ví dụ:**
```php
$collection = $productCollectionFactory->create();
$collection->addFieldToFilter('status', 1)
           ->addFieldToFilter('price', ['gt' => 100])
           ->setOrder('name', 'ASC')
           ->setPageSize(20)
           ->setCurPage(1);

foreach ($collection as $product) {
    echo $product->getName();
}
```

### AbstractExtensibleModel

Extends `AbstractModel` với support cho custom và extension attributes.

**Chức năng bổ sung:**
- `getCustomAttribute($code)`
- `getExtensionAttributes()`
- `setExtensionAttributes()`

**Khi nào dùng:**
- Entities cần custom attributes (Product, Category, Customer)
- Entities cần extension attributes

| Class | Purpose | Khi Nào Dùng |
|-------|---------|--------------|
| `AbstractModel` | Base class cho business entities | Tất cả entities cơ bản |
| `AbstractDb` | Database operations với transaction management | Tất cả Resource classes |
| `AbstractCollection` | Lazy-loaded, filterable entity sets | Tất cả Collection classes |
| `AbstractExtensibleModel` | Support cho custom và extension attributes | Entities cần EAV hoặc extension attributes |

## Use Cases Thực Tế

### Use Case 1: Tạo Custom Model

```php
<?php
namespace Vendor\Module\Model;

class CustomEntity extends \Magento\Framework\Model\AbstractModel
{
    protected function _construct()
    {
        $this->_init(\Vendor\Module\Model\ResourceModel\CustomEntity::class);
    }
    
    protected function _beforeSave()
    {
        // Custom validation
        if (empty($this->getData('name'))) {
            throw new \Magento\Framework\Exception\LocalizedException(
                __('Name is required')
            );
        }
        return parent::_beforeSave();
    }
}
```

### Use Case 2: Custom Collection với Filtering

```php
<?php
namespace Vendor\Module\Model\ResourceModel\CustomEntity;

class Collection extends \Magento\Framework\Model\ResourceModel\Db\Collection\AbstractCollection
{
    protected function _construct()
    {
        $this->_init(
            \Vendor\Module\Model\CustomEntity::class,
            \Vendor\Module\Model\ResourceModel\CustomEntity::class
        );
    }
    
    public function filterByStatus($status)
    {
        $this->addFieldToFilter('status', $status);
        return $this;
    }
}
```

### Use Case 3: Sử Dụng Transactions

```php
$connection = $resource->getConnection();
$connection->beginTransaction();

try {
    // Save multiple entities
    $entity1->save();
    $entity2->save();
    $entity3->save();
    
    $connection->commit();
} catch (\Exception $e) {
    $connection->rollBack();
    throw $e;
}
```

## Product Import và Export System

Magento 2 cung cấp hệ thống import/export mạnh mẽ để quản lý hàng loạt sản phẩm thông qua file CSV. Hệ thống này cho phép import/export hàng nghìn sản phẩm một cách hiệu quả.

### Tại Sao Cần Import/Export?

- **Bulk operations**: Thay đổi hàng loạt sản phẩm mà không cần thao tác thủ công
- **Data migration**: Chuyển dữ liệu từ hệ thống khác vào Magento
- **Backup/Restore**: Backup và restore dữ liệu sản phẩm
- **Integration**: Tích hợp với hệ thống bên ngoài (ERP, PIM, etc.)

### Product Import Process

Quá trình import sản phẩm được quản lý bởi class `Magento\CatalogImportExport\Model\Import\Product`. Hệ thống xử lý CSV file theo từng batch (mặc định 20 sản phẩm/batch) để tối ưu memory.

```mermaid
sequenceDiagram
    participant Admin as Admin/CLI
    participant Import as Import\Product
    participant Validator as Product\Validator
    participant Processors as Data Processors
    participant Repository as ProductRepository
    participant Indexer as Indexers
    
    Admin->>Import: Upload CSV file
    Import->>Import: Read CSV (batch size: 20)
    
    loop For each row
        Import->>Validator: validateRow()
        Validator->>Validator: Check media, website,<br/>tier prices, quantity, names
        Validator-->>Import: Validation result
    end
    
    alt Validation fails
        Import-->>Admin: Return errors
    else Validation passes
        Import->>Import: beginTransaction()
        
        loop For each valid row
            Import->>Processors: Process data
            Processors->>Processors: MediaGalleryProcessor<br/>StockProcessor<br/>LinkProcessor<br/>CategoryProcessor
            Processors->>Repository: save()
            Repository->>Repository: Save product entity
        end
        
        Import->>Import: commit()
        Import->>Indexer: Trigger reindexing
        Indexer->>Indexer: Reindex product price,<br/>category, stock
        Import-->>Admin: Import completed
    end
```

### Các Bước Import Chi Tiết

#### 1. Validation Phase

Trước khi import, mỗi row trong CSV được validate bởi `Product\Validator`:

```php
// Validator sử dụng composite pattern
$validators = [
    new Validator\Media(),      // Validate image paths
    new Validator\Website(),    // Validate website codes
    new Validator\Quantity(),   // Validate stock quantities
    new Validator\TierPrice(),  // Validate tier prices
    // ... more validators
];

foreach ($validators as $validator) {
    if (!$validator->isValid($rowData)) {
        $errors[] = $validator->getMessages();
    }
}
```

**Các loại validation:**
- **Media validation**: Kiểm tra đường dẫn hình ảnh có tồn tại không
- **Website validation**: Kiểm tra website codes có hợp lệ không
- **Attribute validation**: Validate theo backend type (varchar, decimal, select, etc.)
- **Product type validation**: Validate attributes theo product type (simple, configurable, etc.)

#### 2. Data Processing Phase

Sau khi validation, data được xử lý bởi các processors:

**MediaGalleryProcessor**: Xử lý hình ảnh và video
- Di chuyển files từ import folder đến `pub/media/catalog/product`
- Xử lý các columns: `base_image`, `small_image`, `thumbnail_image`, `_media_image`
- Tạo media gallery entries

**StockProcessor**: Xử lý inventory data
- Xử lý `qty` (số lượng) và `is_in_stock` (còn hàng hay không)
- Trigger stock indexing sau khi update

**LinkProcessor**: Xử lý product relationships
- Related products (`_related_sku`, `_related_position`)
- Upsell products (`_upsell_sku`)
- Cross-sell products (`_crosssell_sku`)

**CategoryProcessor**: Gán sản phẩm vào categories
- Tạo categories nếu chưa tồn tại (dựa trên path notation)
- Ví dụ: `"Default Category/Gear/Bags"` sẽ tạo category tree

**StatusProcessor**: Quản lý trạng thái sản phẩm
- Enable/disable sản phẩm theo website

#### 3. Row Scope Handling

Mỗi row có thể có scope khác nhau:
- **Global scope**: `_store` column trống → áp dụng cho tất cả stores
- **Website scope**: `_store` = website code → áp dụng cho website đó
- **Store scope**: `_store` = store view code → áp dụng cho store view đó

### Product Export Process

Export process được xử lý bởi `Magento\CatalogImportExport\Model\Export\Product`:

```mermaid
sequenceDiagram
    participant Admin as Admin
    participant Export as Export\Product
    participant Filters as Product Filters
    participant Collection as Product Collection
    participant Customizers as Row Customizers
    participant CSV as CSV Writer
    
    Admin->>Export: Request export
    Export->>Filters: Apply filters
    Filters->>Filters: CategoryFilter<br/>StockStatusFilter<br/>WebsiteFilter
    Filters->>Collection: Filter collection
    Collection->>Collection: Load products
    
    loop For each product
        Collection->>Customizers: Customize row data
        Customizers->>Customizers: Add custom options<br/>Add tier prices<br/>Add media gallery<br/>Add product links
        Customizers->>CSV: Write row
    end
    
    CSV-->>Admin: Download CSV file
```

### Export Filtering

Export system hỗ trợ nhiều filters để giới hạn dữ liệu export:

- **CategoryFilter**: Export products trong categories cụ thể
- **StockStatusFilter**: Export products có stock status cụ thể
- **WebsiteFilter**: Export products thuộc websites cụ thể

### Row Customizers

Row customizers mở rộng dữ liệu export với các columns bổ sung:

- **Custom Options**: Export custom options của sản phẩm
- **Tier Prices**: Export tier prices
- **Media Gallery**: Export media gallery information
- **Product Links**: Export related, upsell, cross-sell products

### CSV Format

**Special Columns:**
- `_sku`: Product SKU (bắt buộc)
- `_store`: Store view code (trống = global)
- `_attribute_set`: Attribute set name
- `product_type`: Product type (simple, configurable, etc.)
- `categories`: Category paths, phân cách bởi `|`
- `_product_websites`: Website codes, phân cách bởi `,`
- `_media_image`: Image paths, phân cách bởi `,`

**Multi-Value Separators:**
- `|`: Phân cách multiple values trong một field (ví dụ: categories)
- `=`: Phân cách name-value pairs (ví dụ: custom options)
- `,`: Default separator cho multiple values

**Empty Value Constant:**
- `__EMPTY__VALUE__`: Dùng để xóa giá trị attribute

**Ví dụ CSV:**
```csv
sku,name,price,categories,_product_websites,_media_image
simple-1,Simple Product 1,29.99,"Default Category/Gear|Default Category/Gear/Bags",base,/path/to/image.jpg
configurable-1,Configurable Product,99.99,"Default Category/Gear",base,/path/to/image1.jpg,/path/to/image2.jpg
```

### Key Components

| Component | Purpose | Location |
|-----------|---------|----------|
| `Import\Product` | Main import class | `Magento\CatalogImportExport\Model\Import\Product` |
| `Export\Product` | Main export class | `Magento\CatalogImportExport\Model\Export\Product` |
| `Product\Validator` | Validation orchestrator | `Magento\CatalogImportExport\Model\Import\Product\Validator` |
| `MediaGalleryProcessor` | Process images/videos | `Magento\CatalogImportExport\Model\Import\Product\MediaGalleryProcessor` |
| `StockProcessor` | Process inventory | `Magento\CatalogImportExport\Model\Import\Product\StockProcessor` |
| `LinkProcessor` | Process relationships | `Magento\CatalogImportExport\Model\Import\Product\LinkProcessor` |
| `CategoryProcessor` | Process categories | `Magento\CatalogImportExport\Model\Import\Product\CategoryProcessor` |

## Search và Indexing Infrastructure

Magento 2 sử dụng hệ thống indexing để tối ưu performance cho catalog và search operations. Indexers xử lý và tổ chức lại dữ liệu để truy vấn nhanh hơn.

### Tại Sao Cần Indexing?

- **Performance**: Truy vấn trên indexed tables nhanh hơn nhiều so với EAV tables
- **Search**: Fulltext search cần indexed data
- **Aggregations**: Category products, product categories cần được index
- **Flat tables**: Chuyển EAV structure thành flat tables để query nhanh hơn

### Indexer System Architecture

```mermaid
graph TB
    subgraph "Indexer Configuration"
        IndexerXML["indexer.xml<br/>Define indexers"]
        IndexerClass["Indexer Class<br/>Implements IndexerInterface"]
    end
    
    subgraph "Indexer Modes"
        Realtime["Update on Save<br/>Realtime mode"]
        Schedule["Update by Schedule<br/>Cron mode"]
    end
    
    subgraph "Mview System"
        MviewXML["mview.xml<br/>Define views"]
        ChangeTracker["Change Tracker<br/>Track table changes"]
        InvalidViews["Invalid Views<br/>Mark views as invalid"]
    end
    
    subgraph "Indexing Process"
        Reindex["Reindex Command<br/>bin/magento indexer:reindex"]
        Indexer["Indexer.execute()"]
        IndexTables["Index Tables<br/>catalog_product_flat<br/>catalogsearch_fulltext"]
    end
    
    IndexerXML --> IndexerClass
    IndexerClass --> Realtime
    IndexerClass --> Schedule
    
    MviewXML --> ChangeTracker
    ChangeTracker --> InvalidViews
    InvalidViews --> Reindex
    
    Reindex --> Indexer
    Indexer --> IndexTables
```

### Indexer Modes

Magento hỗ trợ 2 chế độ indexing:

#### 1. Update on Save (Realtime)
- Index tables được update ngay lập tức khi data thay đổi
- **Ưu điểm**: Data luôn up-to-date
- **Nhược điểm**: Có thể chậm khi save nhiều products
- **Khi nào dùng**: Development, small catalogs

#### 2. Update by Schedule (Cron)
- Index tables được update định kỳ bởi cron jobs
- **Ưu điểm**: Không ảnh hưởng đến performance khi save
- **Nhược điểm**: Data có thể không up-to-date ngay lập tức
- **Khi nào dùng**: Production, large catalogs

**Cấu hình mode:**
```bash
# Set indexer to realtime mode
bin/magento indexer:set-mode realtime catalog_product_price

# Set indexer to schedule mode
bin/magento indexer:set-mode schedule catalog_product_price

# Set all indexers to schedule mode
bin/magento indexer:set-mode schedule
```

### Materialized View (Mview) System

Mview system track changes trong database và mark views là invalid khi cần reindex:

```mermaid
sequenceDiagram
    participant DB as Database Table
    participant Mview as Mview System
    participant ChangeTracker as Change Tracker
    participant InvalidViews as Invalid Views Table
    participant Cron as Cron Job
    participant Indexer as Indexer
    
    DB->>ChangeTracker: Data changed
    ChangeTracker->>InvalidViews: Mark view as invalid
    Note over InvalidViews: View status = 'invalid'
    
    Cron->>Indexer: Check invalid views
    Indexer->>InvalidViews: Get invalid views
    InvalidViews-->>Indexer: List of invalid views
    Indexer->>Indexer: Reindex invalid views
    Indexer->>InvalidViews: Mark views as valid
    Note over InvalidViews: View status = 'valid'
```

**Cách hoạt động:**
1. Khi data trong table thay đổi, Mview system track change
2. Views subscribe đến table đó được mark là invalid
3. Cron job check invalid views và trigger reindex
4. Sau khi reindex, views được mark là valid

### Key Indexers

#### 1. Product Flat Data (`catalog_product_flat`)

**Mục đích**: Chuyển EAV product structure thành flat table để query nhanh hơn

**Cách hoạt động:**
- Lấy tất cả product attributes
- Flatten thành một table duy nhất
- Mỗi store view có một flat table riêng

**Ví dụ:**
```
EAV Structure:
- catalog_product_entity (main table)
- catalog_product_entity_varchar (name, description)
- catalog_product_entity_decimal (price, weight)
- catalog_product_entity_int (status, visibility)

Flat Table (catalog_product_flat_1):
- entity_id, sku, name, description, price, weight, status, visibility, ...
```

**Khi nào dùng**: Khi cần query products nhanh, không cần EAV flexibility

#### 2. Category Flat Data (`catalog_category_flat`)

**Mục đích**: Tương tự product flat, nhưng cho categories

**Cách hoạt động:**
- Flatten category EAV structure
- Mỗi store view có một flat table

#### 3. Category Products (`catalog_category_product`)

**Mục đích**: Index mối quan hệ giữa categories và products

**Cách hoạt động:**
- Tạo index table chứa category_id và product_id
- Update khi products được assign/unassign từ categories

**Sử dụng**: Để query products trong một category nhanh

#### 4. Product Categories (`catalog_product_category`)

**Mục đích**: Index categories mà một product thuộc về

**Cách hoạt động:**
- Tạo index table chứa product_id và category_id
- Update khi product được assign/unassign từ categories

**Sử dụng**: Để query categories của một product nhanh

#### 5. Product Price (`catalog_product_price`)

**Mục đích**: Index product prices với các rules (tier prices, catalog rules, etc.)

**Cách hoạt động:**
- Tính toán final price cho mỗi product
- Áp dụng tier prices, catalog rules, special prices
- Lưu vào index table

**Sử dụng**: Để hiển thị price nhanh, không cần tính toán realtime

#### 6. Catalog Search Fulltext (`catalogsearch_fulltext`)

**Mục đích**: Index products cho fulltext search

**Cách hoạt động:**
- Lấy tất cả searchable attributes
- Tạo fulltext index
- Có thể tích hợp với Elasticsearch

**Cấu hình search engine:**
```bash
# Set search engine to MySQL
bin/magento config:set catalog/search/engine mysql

# Set search engine to Elasticsearch
bin/magento config:set catalog/search/engine elasticsearch7
```

**Searchable attributes:**
- Attributes có `is_searchable = 1` trong EAV
- Thường là: name, description, sku, etc.

### Indexer Configuration

Indexers được định nghĩa trong `indexer.xml`:

```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
        xsi:noNamespaceSchemaLocation="urn:magento:framework:Indexer/etc/indexer.xsd">
    <indexer id="catalog_product_price" view_id="catalog_product_price" class="Magento\Catalog\Model\Indexer\Product\Price">
        <title translate="true">Product Prices</title>
        <description translate="true">Index product prices</description>
    </indexer>
</config>
```

**Các thuộc tính:**
- `id`: Unique identifier của indexer
- `view_id`: ID của mview view
- `class`: Class implement indexing logic
- `title`: Tên hiển thị trong admin
- `description`: Mô tả chức năng

### Reindexing Commands

```bash
# Reindex một indexer cụ thể
bin/magento indexer:reindex catalog_product_price

# Reindex tất cả indexers
bin/magento indexer:reindex

# Xem status của indexers
bin/magento indexer:status

# Reset indexer (mark as invalid)
bin/magento indexer:reset catalog_product_price
```

### Indexer Lifecycle

```mermaid
sequenceDiagram
    participant Data as Data Change
    participant Mview as Mview System
    participant Indexer as Indexer
    participant IndexTable as Index Table
    
    Data->>Mview: Table changed
    Mview->>Mview: Mark view as invalid
    
    Note over Indexer: Cron or manual reindex
    
    Indexer->>Mview: Get invalid views
    Mview-->>Indexer: List of invalid views
    Indexer->>Indexer: Execute indexing logic
    Indexer->>IndexTable: Update index table
    Indexer->>Mview: Mark view as valid
```

### Best Practices cho Indexing

1. **Sử dụng Schedule mode trong production**: Tránh ảnh hưởng đến performance
2. **Reindex sau khi import**: Chạy `indexer:reindex` sau khi import products
3. **Monitor indexer status**: Kiểm tra status thường xuyên
4. **Use flat tables**: Enable product/category flat nếu không cần EAV flexibility
5. **Optimize search engine**: Sử dụng Elasticsearch cho large catalogs

## Best Practices

1. **Luôn sử dụng transactions** cho operations liên quan
2. **Override `_beforeSave()`** để validate data
3. **Sử dụng events** thay vì modify core code
4. **Lazy load collections** - chỉ load data khi cần
5. **Cache expensive operations** trong collections
6. **Sử dụng repositories** thay vì direct model access khi có thể
7. **Validate import data** trước khi import
8. **Use batch processing** cho import operations lớn
9. **Reindex sau khi import** để đảm bảo data consistency
10. **Monitor indexer status** trong production

## Tài Liệu Tham Khảo

- [Model-Resource-Collection Pattern](https://github.com/magento/magento2)
- [Data Management Best Practices](https://github.com/magento/magento2)

