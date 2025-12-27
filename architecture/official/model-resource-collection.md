# Model-Resource-Collection Pattern - Magento 2 Official Architecture

## 📋 Tổng Quan

**Model-Resource-Collection (MRC) Pattern** là pattern cơ bản cho data persistence trong Magento 2. Pattern này tách biệt concerns thành 3 components chính:

- **Model**: Business entities, chứa business logic và data
- **Resource Model**: Database operations, CRUD operations
- **Collection**: Query building, filtering, sorting, pagination

Pattern này đảm bảo separation of concerns, testability, và flexibility trong data management.

**Nguồn chính thức**: [Adobe Developer - Persistence Layer](https://developer.adobe.com/commerce/php/architecture/layers/persistence/)

## 🎯 Tại Sao Cần Pattern Này?

### 1. Separation of Concerns
Mỗi component có trách nhiệm riêng biệt:
- **Model**: Business logic, validation, events
- **Resource**: Database operations, SQL queries
- **Collection**: Set operations, filtering

### 2. Testability
Có thể test business logic độc lập với database:
- Mock Resource Models trong unit tests
- Test Models mà không cần database connection

### 3. Flexibility
Có thể thay đổi database schema mà không ảnh hưởng business logic:
- Resource Model xử lý database changes
- Model code không cần thay đổi

### 4. Reusability
Resource và Collection có thể reuse:
- Một Resource Model có thể serve nhiều Models
- Collections có thể extend và customize

## 🏗️ Kiến Trúc Pattern

```mermaid
graph TB
    subgraph "Model Layer"
        AbstractModel["AbstractModel<br/>Business Entity<br/>Events, Validation"]
        ExtensibleModel["AbstractExtensibleModel<br/>Extension Attributes"]
    end
    
    subgraph "Resource Layer"
        AbstractDb["AbstractDb<br/>CRUD Operations<br/>SQL Queries"]
        AbstractResource["AbstractResource<br/>Base Resource"]
    end
    
    subgraph "Collection Layer"
        AbstractCollection["AbstractCollection<br/>Entity Sets<br/>Filtering, Sorting"]
    end
    
    subgraph "Database"
        Connection["DB Connection<br/>AdapterInterface"]
        Tables[("Database Tables<br/>MySQL/MariaDB")]
    end
    
    ExtensibleModel --> AbstractModel
    AbstractModel --> AbstractDb
    AbstractDb --> AbstractResource
    AbstractDb --> Connection
    AbstractCollection --> AbstractDb
    AbstractCollection --> Connection
    Connection --> Tables
```

## 1. Model (Business Entity)

### 1.1. Tổng Quan

**Model** đại diện cho một single entity hoặc data object. Model extends `Magento\Framework\Model\AbstractModel` và chịu trách nhiệm:

- **Business Logic**: Operations có thể perform trên entity
- **Data Storage**: Inherit từ `Magento\Framework\DataObject`
- **Event Dispatching**: Dispatch events trong lifecycle
- **Resource Model Association**: Reference đến Resource Model

### 1.2. Model Structure

```php
namespace Magento\Catalog\Model;

class Product extends \Magento\Framework\Model\AbstractModel
{
    /**
     * Initialize resource model
     */
    protected function _construct()
    {
        $this->_init(\Magento\Catalog\Model\ResourceModel\Product::class);
    }
    
    /**
     * Business logic: Get final price
     */
    public function getFinalPrice()
    {
        $price = $this->getPrice();
        $discount = $this->getDiscount();
        return $price - ($price * $discount / 100);
    }
    
    /**
     * Business rule: Can be purchased?
     */
    public function canBePurchased()
    {
        return $this->getStatus() == \Magento\Catalog\Model\Product\Attribute\Source\Status::STATUS_ENABLED
            && $this->getStockStatus();
    }
}
```

### 1.3. Model Lifecycle Methods

#### load()
Load data từ database (deprecated, nên dùng Repository):

```php
// Deprecated approach
$product = $this->productFactory->create();
$product->load($productId);

// Recommended approach
$product = $this->productRepository->getById($productId);
```

#### save()
Save data vào database (deprecated, nên dùng Repository):

```php
// Deprecated approach
$product->setName('New Product');
$product->save();

// Recommended approach
$product->setName('New Product');
$this->productRepository->save($product);
```

#### delete()
Delete entity từ database:

```php
// Deprecated approach
$product->delete();

// Recommended approach
$this->productRepository->delete($product);
```

**Lưu ý**: Magento khuyến nghị sử dụng **Service Contracts** (Repository Interfaces) thay vì direct Model methods.

### 1.4. Event Dispatching

Models dispatch events trong lifecycle:

```php
class Product extends \Magento\Framework\Model\AbstractModel
{
    /**
     * Event prefix
     */
    protected $_eventPrefix = 'catalog_product';
    
    /**
     * Event object name
     */
    protected $_eventObject = 'product';
    
    /**
     * Before save
     */
    protected function _beforeSave()
    {
        // Dispatch: catalog_product_save_before
        parent::_beforeSave();
    }
    
    /**
     * After save
     */
    protected function _afterSave()
    {
        // Dispatch: catalog_product_save_after
        parent::_afterSave();
    }
}
```

**Events được dispatch**:
- `{eventPrefix}_save_before`
- `{eventPrefix}_save_after`
- `{eventPrefix}_load_before`
- `{eventPrefix}_load_after`
- `{eventPrefix}_delete_before`
- `{eventPrefix}_delete_after`

### 1.5. Data Storage

Models inherit data storage từ `Magento\Framework\DataObject`:

```php
// Set data
$product->setName('Product Name');
$product->setPrice(99.99);
$product->setData('custom_attribute', 'value');

// Get data
$name = $product->getName();
$price = $product->getPrice();
$custom = $product->getData('custom_attribute');

// Has data
if ($product->hasData('name')) {
    // Do something
}
```

### 1.6. Resource Model Association

Model reference Resource Model qua `_init()`:

```php
protected function _construct()
{
    $this->_init(
        \Magento\Catalog\Model\ResourceModel\Product::class
    );
}
```

Model access Resource Model qua `_getResource()`:

```php
$resource = $this->_getResource();
$resource->save($this);
```

---

## 2. Resource Model (Database Operations)

### 2.1. Tổng Quan

**Resource Model** chịu trách nhiệm direct database interactions. Resource Model extends `Magento\Framework\Model\ResourceModel\Db\AbstractDb` và xử lý:

- **CRUD Operations**: Create, Read, Update, Delete
- **SQL Queries**: Build và execute SQL queries
- **Table Mapping**: Map model properties to database columns
- **Transaction Management**: Manage database transactions

### 2.2. Resource Model Structure

```php
namespace Magento\Catalog\Model\ResourceModel;

class Product extends \Magento\Framework\Model\ResourceModel\Db\AbstractDb
{
    /**
     * Initialize resource model
     */
    protected function _construct()
    {
        $this->_init('catalog_product_entity', 'entity_id');
    }
    
    /**
     * Custom load logic
     */
    public function load(\Magento\Framework\Model\AbstractModel $object, $value, $field = null)
    {
        $field = $field ?: $this->getIdFieldName();
        $connection = $this->getConnection();
        
        $select = $connection->select()
            ->from($this->getMainTable())
            ->where($field . ' = ?', $value);
        
        $data = $connection->fetchRow($select);
        
        if ($data) {
            $object->setData($data);
        }
        
        $this->unserializeFields($object);
        $this->_afterLoad($object);
        
        return $this;
    }
    
    /**
     * Custom save logic
     */
    public function save(\Magento\Framework\Model\AbstractModel $object)
    {
        $this->_beforeSave($object);
        
        $connection = $this->getConnection();
        $connection->beginTransaction();
        
        try {
            if ($object->isObjectNew()) {
                $this->insert($object);
            } else {
                $this->update($object);
            }
            
            $this->_afterSave($object);
            $connection->commit();
        } catch (\Exception $e) {
            $connection->rollBack();
            throw $e;
        }
        
        return $this;
    }
}
```

### 2.3. CRUD Operations

#### Create (Insert)

```php
protected function _insert(\Magento\Framework\Model\AbstractModel $object)
{
    $connection = $this->getConnection();
    $data = $this->_prepareDataForTable($object, $this->getMainTable());
    
    $connection->insert($this->getMainTable(), $data);
    $object->setId($connection->lastInsertId($this->getMainTable()));
    
    return $this;
}
```

#### Read (Load)

```php
public function load(\Magento\Framework\Model\AbstractModel $object, $value, $field = null)
{
    $field = $field ?: $this->getIdFieldName();
    $connection = $this->getConnection();
    
    $select = $connection->select()
        ->from($this->getMainTable())
        ->where($field . ' = ?', $value);
    
    $data = $connection->fetchRow($select);
    
    if ($data) {
        $object->setData($data);
    }
    
    return $this;
}
```

#### Update

```php
protected function _update(\Magento\Framework\Model\AbstractModel $object)
{
    $connection = $this->getConnection();
    $data = $this->_prepareDataForTable($object, $this->getMainTable());
    
    $connection->update(
        $this->getMainTable(),
        $data,
        [$this->getIdFieldName() . ' = ?' => $object->getId()]
    );
    
    return $this;
}
```

#### Delete

```php
public function delete(\Magento\Framework\Model\AbstractModel $object)
{
    $connection = $this->getConnection();
    $connection->delete(
        $this->getMainTable(),
        [$this->getIdFieldName() . ' = ?' => $object->getId()]
    );
    
    return $this;
}
```

### 2.4. Transaction Management

Resource Models quản lý transactions:

```php
public function save(\Magento\Framework\Model\AbstractModel $object)
{
    $connection = $this->getConnection();
    $connection->beginTransaction();
    
    try {
        // Perform operations
        $this->_save($object);
        
        $connection->commit();
    } catch (\Exception $e) {
        $connection->rollBack();
        throw $e;
    }
    
    return $this;
}
```

**Nested Transactions**:
```php
// Transaction level 1
$connection->beginTransaction();

// Transaction level 2
$connection->beginTransaction();

// Commit level 2
$connection->commit();

// Commit level 1
$connection->commit();
```

### 2.5. Commit Callbacks

Execute callbacks sau khi commit thành công:

```php
$connection->addCommitCallback(function () {
    // This code runs after successful commit
    // Useful for operations that shouldn't be rolled back
    // e.g., sending emails, calling external APIs
});
```

---

## 3. Collection (Entity Sets)

### 3.1. Tổng Quan

**Collection** được sử dụng để retrieve một set của Model instances từ database. Collection extends `Magento\Framework\Model\ResourceModel\Db\Collection\AbstractCollection` và cung cấp:

- **Query Building**: Build database queries
- **Filtering**: Add filters (WHERE clauses)
- **Sorting**: Add sorting (ORDER BY)
- **Pagination**: Set page size và current page

### 3.2. Collection Structure

```php
namespace Magento\Catalog\Model\ResourceModel\Product;

class Collection extends \Magento\Framework\Model\ResourceModel\Db\Collection\AbstractCollection
{
    /**
     * Initialize collection
     */
    protected function _construct()
    {
        $this->_init(
            \Magento\Catalog\Model\Product::class,
            \Magento\Catalog\Model\ResourceModel\Product::class
        );
    }
    
    /**
     * Add custom filter
     */
    public function addStatusFilter($status)
    {
        $this->addFieldToFilter('status', $status);
        return $this;
    }
}
```

### 3.3. Basic Usage

```php
// Create collection
$collection = $this->productCollectionFactory->create();

// Add filters
$collection->addFieldToFilter('status', 1)
           ->addFieldToFilter('visibility', [4, 2])
           ->addFieldToFilter('price', ['gt' => 50]);

// Add sorting
$collection->setOrder('created_at', 'DESC')
           ->setOrder('name', 'ASC');

// Pagination
$collection->setPageSize(10)
           ->setCurPage(1);

// Get items
foreach ($collection as $product) {
    echo $product->getName();
}
```

### 3.4. Filtering Methods

#### addFieldToFilter()
Add WHERE clause:

```php
// Simple filter
$collection->addFieldToFilter('status', 1);

// Multiple values (IN)
$collection->addFieldToFilter('status', [1, 2]);

// Comparison operators
$collection->addFieldToFilter('price', ['gt' => 50]);  // Greater than
$collection->addFieldToFilter('price', ['lt' => 100]); // Less than
$collection->addFieldToFilter('price', ['gteq' => 50]); // Greater than or equal
$collection->addFieldToFilter('price', ['lteq' => 100]); // Less than or equal
$collection->addFieldToFilter('name', ['like' => '%shirt%']); // LIKE
$collection->addFieldToFilter('name', ['nlike' => '%shirt%']); // NOT LIKE
$collection->addFieldToFilter('sku', ['null' => true]); // IS NULL
$collection->addFieldToFilter('sku', ['notnull' => true]); // IS NOT NULL
```

#### addAttributeToFilter() (EAV)
For EAV entities:

```php
$collection->addAttributeToFilter('name', ['like' => '%shirt%'])
           ->addAttributeToFilter('price', ['gt' => 50]);
```

### 3.5. Sorting

```php
// Single sort
$collection->setOrder('created_at', 'DESC');

// Multiple sorts
$collection->setOrder('created_at', 'DESC')
           ->setOrder('name', 'ASC');

// Using addOrder
$collection->addOrder('price', 'ASC')
           ->addOrder('name', 'DESC');
```

### 3.6. Pagination

```php
// Set page size
$collection->setPageSize(20);

// Set current page
$collection->setCurPage(1);

// Get total pages
$totalPages = $collection->getLastPageNumber();

// Get total count
$totalCount = $collection->getSize();
```

### 3.7. Advanced Queries

#### Join Tables

```php
$collection->getSelect()
    ->join(
        ['category' => $this->getTable('catalog_category_product')],
        'main_table.entity_id = category.product_id',
        ['category_id']
    )
    ->where('category.category_id = ?', $categoryId);
```

#### Group By

```php
$collection->getSelect()
    ->group('main_table.status');
```

#### Having

```php
$collection->getSelect()
    ->having('COUNT(*) > ?', 10);
```

---

## 🔄 Data Flow: Model Lifecycle

```mermaid
sequenceDiagram
    participant Model as AbstractModel
    participant Resource as AbstractDb
    participant DB as Database
    participant Events as Event Manager
    
    Note over Model,DB: Save Operation
    Model->>Resource: save($object)
    Resource->>Model: validateBeforeSave()
    Resource->>Events: dispatch('model_save_before')
    Resource->>Model: beforeSave()
    Resource->>Resource: beginTransaction()
    
    alt Is New Entity
        Resource->>DB: INSERT INTO table
        DB-->>Resource: lastInsertId()
        Resource->>Model: setId($id)
    else Is Update Entity
        Resource->>DB: UPDATE table WHERE id=?
    end
    
    Resource->>Model: afterSave()
    Resource->>Events: dispatch('model_save_after')
    Resource->>Resource: commit()
    Resource->>Model: afterCommitCallback()
```

### Lifecycle Hooks

#### 1. validateBeforeSave()
Validate data trước khi save:

```php
protected function _beforeSave()
{
    if (empty($this->getName())) {
        throw new \Magento\Framework\Exception\LocalizedException(
            __('Name is required')
        );
    }
    return parent::_beforeSave();
}
```

#### 2. beforeSave()
Hook point trước khi save:

```php
protected function _beforeSave()
{
    // Custom logic before save
    $this->setUpdatedAt(time());
    return parent::_beforeSave();
}
```

#### 3. afterSave()
Hook point sau khi save:

```php
protected function _afterSave()
{
    // Custom logic after save
    $this->reindex();
    return parent::_afterSave();
}
```

---

## 📊 EAV (Entity-Attribute-Value) Pattern

### Tổng Quan

Một số entities sử dụng **EAV pattern** cho flexible attributes:

- **Customer**: Customer attributes
- **Catalog (Products)**: Product attributes
- **Order**: Order attributes

### EAV Structure

```
eav_entity_type (entity type definition)
├── eav_entity (main table)
├── eav_entity_varchar (varchar attributes)
├── eav_entity_int (integer attributes)
├── eav_entity_decimal (decimal attributes)
└── eav_entity_text (text attributes)
```

### EAV Resource Model

```php
class Product extends \Magento\Eav\Model\Entity\AbstractEntity
{
    protected function _construct()
    {
        $this->setType('catalog_product');
    }
}
```

### Ưu và Nhược Điểm

**Ưu điểm**:
- ✅ Flexible: Thêm attributes mà không cần alter table
- ✅ Dynamic: Attributes có thể define từ Admin
- ✅ Scalable: Không giới hạn số lượng attributes

**Nhược điểm**:
- ❌ Performance: Nhiều JOINs
- ❌ Complexity: Phức tạp hơn flat tables
- ❌ Query overhead: Queries phức tạp hơn

---

## 🎯 Best Practices

### 1. Sử Dụng Service Contracts
Thay vì direct Model methods:

```php
// ❌ Not recommended
$product = $this->productFactory->create();
$product->load($productId);

// ✅ Recommended
$product = $this->productRepository->getById($productId);
```

### 2. Transaction Management
Luôn sử dụng transactions cho multiple operations:

```php
$connection = $this->getConnection();
$connection->beginTransaction();

try {
    $product->save();
    $stockItem->save();
    $connection->commit();
} catch (\Exception $e) {
    $connection->rollBack();
    throw $e;
}
```

### 3. Collection Optimization
Optimize collections cho performance:

```php
// ❌ Load all data
$collection->load();

// ✅ Load only needed fields
$collection->addFieldToSelect(['name', 'price', 'sku']);

// ✅ Use pagination
$collection->setPageSize(20);
```

### 4. Event Usage
Sử dụng events thay vì direct modifications:

```php
// ❌ Direct modification
$product->setPrice($newPrice);
$product->save();

// ✅ Use events
$this->eventManager->dispatch('product_price_update', ['product' => $product]);
```

---

## 📚 Tóm Tắt

| Component | Trách Nhiệm | Key Methods | Extends |
|-----------|-------------|-------------|---------|
| **Model** | Business Logic, Events | getData(), setData(), save() | AbstractModel |
| **Resource** | Database Operations | load(), save(), delete() | AbstractDb |
| **Collection** | Query Building | addFieldToFilter(), setOrder() | AbstractCollection |

---

## 🔗 Tài Liệu Liên Quan

- [Architecture Layers](./architecture-layers.md)
- [Database Architecture](./database.md)
- [Extensibility & Modularity](./extensibility.md)

---

**Nguồn tham khảo chính thức**:
- [Adobe Developer - Persistence Layer](https://developer.adobe.com/commerce/php/architecture/layers/persistence/)
- [Magento DevDocs - Model-Resource-Collection](https://devdocs.magento.com/guides/v2.4/extension-dev-guide/modeling/entity-model/)

