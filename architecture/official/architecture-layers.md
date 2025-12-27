# Architecture Layers - Magento 2 Official Architecture

## 📋 Tổng Quan

Magento 2 được xây dựng dựa trên **Layered Architecture Pattern**, một pattern phổ biến trong software development. Architecture này chia hệ thống thành 4 layers chính, mỗi layer có trách nhiệm riêng biệt và tương tác với các layers khác thông qua các interfaces được định nghĩa rõ ràng.

**Nguồn chính thức**: [Adobe Developer - Architecture Layers](https://developer.adobe.com/commerce/php/architecture/layers/)

## 🏗️ Tổng Quan 4 Layers

```mermaid
graph TB
    subgraph "Presentation Layer"
        PWA["PWA / Headless<br/>React, Vue"]
        Storefront["PHP Storefront<br/>Templates, Layouts"]
        Admin["Admin Interface<br/>Magento_Backend"]
        Controllers["Controllers<br/>Action Classes"]
    end
    
    subgraph "Service Layer"
        Repositories["Repository Interfaces<br/>*RepositoryInterface"]
        Management["Management Interfaces<br/>*ManagementInterface"]
        ServiceContracts["Service Contracts<br/>PHP Interfaces"]
    end
    
    subgraph "Domain Layer"
        Models["Models<br/>Business Entities"]
        BusinessLogic["Business Logic<br/>Domain Rules"]
        Events["Events<br/>Event Dispatchers"]
    end
    
    subgraph "Persistence Layer"
        Resources["Resource Models<br/>AbstractDb"]
        Collections["Collections<br/>AbstractCollection"]
        DB[("Database<br/>MySQL/MariaDB")]
    end
    
    Controllers --> Repositories
    Storefront --> Repositories
    Admin --> Repositories
    PWA --> Repositories
    
    Repositories --> Models
    Management --> Models
    
    Models --> Resources
    Resources --> Collections
    Collections --> DB
    Resources --> DB
```

## 1. Presentation Layer (Lớp Hiển Thị)

### 1.1. Tổng Quan

**Presentation Layer** là layer trên cùng, chịu trách nhiệm xử lý tất cả các tương tác với người dùng thông qua web interface. Layer này bao gồm:

- **View elements**: Layouts, blocks, templates
- **Controllers**: Xử lý commands từ user interface
- **UI Components**: HTML, CSS, JavaScript, PHTML files

**Nguồn**: [Adobe Developer - Presentation Layer](https://developer.adobe.com/commerce/php/architecture/layers/presentation/)

### 1.2. Các Thành Phần Chính

#### Controllers
Controllers xử lý các HTTP requests và điều hướng đến các service layer methods. Trong Magento 2, controllers được tổ chức theo areas:

- **Frontend Controllers**: `Magento\Framework\App\Action\Action`
- **Admin Controllers**: `Magento\Backend\App\Action`
- **API Controllers**: REST/SOAP endpoints

#### View Elements
View elements được tổ chức thành cây (tree structure):

- **Blocks**: Generate dynamic content, có thể chứa child view elements
- **Containers**: Collect và organize groups of child view elements

```php
// Example: Block structure
class ProductView extends \Magento\Framework\View\Element\Template
{
    public function getProduct()
    {
        // Call service layer
        return $this->productRepository->getById($productId);
    }
}
```

#### Themes
Mỗi theme nằm trong một directory riêng và chứa:
- Custom page layouts
- Templates (PHTML files)
- Skins (CSS, JavaScript)
- Language files

### 1.3. Areas (Vùng)

Magento sử dụng **areas** để load chỉ code cần thiết cho từng loại user:

#### Frontend Area
- **Mục đích**: Storefront cho web users
- **Namespace**: `frontend`
- **View Model**: Hiển thị data từ service layer
- **Templates**: PHTML files trong themes

#### Adminhtml Area
- **Mục đích**: Admin interface cho system administrators
- **Namespace**: `adminhtml`
- **UI Components**: Magento_Ui components
- **Templates**: Admin-specific templates

#### Web API
- **Mục đích**: API calls qua HTTP
- **Types**: REST, SOAP, GraphQL
- **Authentication**: Token-based, OAuth

### 1.4. GraphQL

GraphQL là data query language được implement trong Magento 2 để cung cấp alternative cho REST và SOAP APIs.

**Ưu điểm**:
- Client định nghĩa structure của data cần thiết
- Server chỉ return data được request
- Giảm over-fetching và under-fetching

**Ví dụ**:
```graphql
query {
  products(filter: {sku: {eq: "24-MB01"}}) {
    items {
      name
      price_range {
        minimum_price {
          regular_price {
            value
          }
        }
      }
    }
  }
}
```

**Nguồn**: [Magento GraphQL Developer Guide](https://developer.adobe.com/commerce/graphql/)

### 1.5. Progressive Web Apps (PWA)

Magento PWA Studio là set of developer tools để develop, deploy, và maintain PWA storefront trên Magento 2.

**Components**:
- **React JavaScript components**: UI components
- **Headless backend**: Magento cung cấp GraphQL API
- **Mobile-friendly**: Optimized cho mobile devices

**Nguồn**: [PWA Studio Documentation](https://developer.adobe.com/commerce/pwa-studio/)

### 1.6. View Model

Magento generate HTML cho page từ một tree of view elements:

```mermaid
graph TD
    Page[Page Layout]
    Container1[Container: header]
    Container2[Container: main]
    Block1[Block: product.info]
    Block2[Block: product.images]
    
    Page --> Container1
    Page --> Container2
    Container2 --> Block1
    Container2 --> Block2
```

**Rendering Process**:
1. Browser request page
2. Controller được gọi
3. Layout được load và render
4. Blocks generate content (static HTML, Knockout JS, PHTML)
5. Containers wrap children elements
6. Final HTML được return

### 1.7. Flow: Presentation → Service Layer

Presentation code thường gọi service contracts, đặc biệt cho storefront:

```mermaid
sequenceDiagram
    participant User
    participant Controller
    participant ServiceContract
    participant DomainLayer
    
    User->>Controller: HTTP Request
    Controller->>ServiceContract: getProduct(id)
    ServiceContract->>DomainLayer: Load Product Model
    DomainLayer-->>ServiceContract: Product Data
    ServiceContract-->>Controller: Product Object
    Controller->>Controller: Render View
    Controller-->>User: HTML Response
```

**Best Practice**: Presentation layer nên gọi service contracts thay vì trực tiếp gọi domain layer để maintain loose coupling.

---

## 2. Service Layer (Lớp Dịch Vụ)

### 2.1. Tổng Quan

**Service Layer** cung cấp bridge giữa Presentation Layer và Domain Layer. Layer này được implement bằng **Service Contracts** - các PHP interfaces định nghĩa cách implementation sẽ hoạt động.

**Vị trí**: Nằm giữa Presentation Layer (trên) và Domain Layer (dưới)

**Nguồn**: [Adobe Developer - Service Layer](https://developer.adobe.com/commerce/php/architecture/layers/service/)

### 2.2. Service Contracts

Service Contracts là PHP interfaces định nghĩa public API của một module. Chúng cung cấp:

- **Stable API**: Không thay đổi giữa các versions
- **Loose Coupling**: Clients không phụ thuộc vào implementation
- **Backward Compatibility**: Đảm bảo compatibility qua versions

#### Cấu Trúc Service Contract

```
Module/
├── Api/
│   ├── ProductRepositoryInterface.php
│   ├── CategoryRepositoryInterface.php
│   └── Data/
│       ├── ProductInterface.php
│       └── CategoryInterface.php
```

### 2.3. Các Loại Service Contracts

#### Repository Interfaces
Cung cấp CRUD operations cho entities:

```php
interface ProductRepositoryInterface
{
    /**
     * @param string $sku
     * @param bool $editMode
     * @param int|null $storeId
     * @param bool $forceReload
     * @return \Magento\Catalog\Api\Data\ProductInterface
     * @throws \Magento\Framework\Exception\NoSuchEntityException
     */
    public function get($sku, $editMode = false, $storeId = null, $forceReload = false);
    
    /**
     * @param \Magento\Catalog\Api\Data\ProductInterface $product
     * @param bool $saveOptions
     * @return \Magento\Catalog\Api\Data\ProductInterface
     * @throws \Magento\Framework\Exception\CouldNotSaveException
     */
    public function save(\Magento\Catalog\Api\Data\ProductInterface $product, $saveOptions = false);
    
    /**
     * @param string $sku
     * @return bool Will returned True if deleted
     * @throws \Magento\Framework\Exception\NoSuchEntityException
     * @throws \Magento\Framework\Exception\CouldNotDeleteException
     */
    public function deleteById($sku);
}
```

#### Management Interfaces
Cung cấp business operations:

```php
interface CategoryManagementInterface
{
    /**
     * @param int $categoryId
     * @param int $parentId
     * @param int $afterId
     * @return bool
     */
    public function move($categoryId, $parentId, $afterId = null);
}
```

#### Metadata Interfaces
Cung cấp metadata về entities:

```php
interface ProductAttributeRepositoryInterface
{
    /**
     * @return \Magento\Catalog\Api\Data\ProductAttributeInterface[]
     */
    public function getList(\Magento\Framework\Api\SearchCriteriaInterface $searchCriteria);
}
```

### 2.4. Data Interfaces (Entity Interfaces)

Data interfaces định nghĩa structure của data objects:

```php
interface ProductInterface extends \Magento\Framework\Api\ExtensibleDataInterface
{
    /**
     * @return string|null
     */
    public function getSku();
    
    /**
     * @param string $sku
     * @return $this
     */
    public function setSku($sku);
    
    /**
     * @return string|null
     */
    public function getName();
    
    /**
     * @param string $name
     * @return $this
     */
    public function setName($name);
    
    /**
     * Retrieve existing extension attributes object or create a new one.
     *
     * @return \Magento\Catalog\Api\Data\ProductExtensionInterface|null
     */
    public function getExtensionAttributes();
    
    /**
     * Set an extension attributes object.
     *
     * @param \Magento\Catalog\Api\Data\ProductExtensionInterface $extensionAttributes
     * @return $this
     */
    public function setExtensionAttributes(\Magento\Catalog\Api\Data\ProductExtensionInterface $extensionAttributes);
}
```

### 2.5. Ai Sử Dụng Service Layer?

#### Controllers
Controllers từ presentation layer gọi service contracts:

```php
class View extends \Magento\Framework\App\Action\Action
{
    protected $productRepository;
    
    public function execute()
    {
        $product = $this->productRepository->get('24-MB01');
        // Use product data
    }
}
```

#### Web Services
REST và SOAP APIs expose service contracts:

```xml
<!-- webapi.xml -->
<route url="/V1/products/:sku" method="GET">
    <service class="Magento\Catalog\Api\ProductRepositoryInterface" method="get"/>
</route>
```

#### Other Modules
Modules khác có thể gọi service contracts của modules khác:

```php
class CustomModule
{
    protected $productRepository;
    
    public function doSomething()
    {
        $product = $this->productRepository->get('24-MB01');
        // Use product
    }
}
```

### 2.6. Ưu Điểm của Service Contracts

#### 1. Loose Coupling
Clients không phụ thuộc vào implementation cụ thể:

```php
// Client code
$product = $productRepository->get('24-MB01');

// Implementation có thể thay đổi qua di.xml
<preference for="Magento\Catalog\Api\ProductRepositoryInterface" 
            type="Custom\Module\Model\ProductRepository"/>
```

#### 2. Backward Compatibility
Interface không thay đổi, chỉ implementation thay đổi:

```php
// Version 1.0
interface ProductRepositoryInterface
{
    public function get($sku);
}

// Version 2.0 - Still compatible
interface ProductRepositoryInterface
{
    public function get($sku);
    public function getBySku($sku); // New method, doesn't break existing code
}
```

#### 3. Testability
Dễ dàng mock service contracts trong tests:

```php
$mockProductRepository = $this->createMock(ProductRepositoryInterface::class);
$mockProductRepository->method('get')->willReturn($product);
```

### 2.7. Service Contract Anatomy

Một service contract hoàn chỉnh bao gồm:

```
Module/
├── Api/
│   ├── RepositoryInterface.php          # CRUD operations
│   ├── ManagementInterface.php           # Business operations
│   ├── MetadataInterface.php             # Metadata operations
│   └── Data/
│       ├── EntityInterface.php           # Entity data structure
│       └── EntityExtensionInterface.php  # Extension attributes
```

---

## 3. Domain Layer (Lớp Nghiệp Vụ)

### 3.1. Tổng Quan

**Domain Layer** chứa business logic của một Magento module. Layer này:

- **Không chứa** resource-specific hoặc database-specific information
- **Định nghĩa** generic Magento data objects (models) với business logic
- **Có thể chứa** implementation của service contracts (nhưng không phải definition)

**Nguồn**: [Adobe Developer - Domain Layer](https://developer.adobe.com/commerce/php/architecture/layers/domain/)

### 3.2. Models

Models là business entities chứa business logic và data. Mỗi model:

- **Extends**: `Magento\Framework\Model\AbstractModel`
- **Contains**: Business logic cho operations trên entity
- **References**: Resource Model để retrieve data từ database

```php
class Product extends \Magento\Framework\Model\AbstractModel
{
    protected function _construct()
    {
        $this->_init(\Magento\Catalog\Model\ResourceModel\Product::class);
    }
    
    /**
     * Business logic: Calculate final price
     */
    public function getFinalPrice()
    {
        $price = $this->getPrice();
        $discount = $this->getDiscount();
        return $price - ($price * $discount / 100);
    }
}
```

### 3.3. Business Logic

Domain layer chứa business rules và logic:

```php
class Order extends \Magento\Framework\Model\AbstractModel
{
    /**
     * Business rule: Can only cancel if not shipped
     */
    public function canCancel()
    {
        return $this->getState() !== Order::STATE_COMPLETE 
            && $this->getState() !== Order::STATE_CLOSED;
    }
    
    /**
     * Business logic: Calculate total
     */
    public function calculateTotal()
    {
        $subtotal = $this->getSubtotal();
        $tax = $this->calculateTax($subtotal);
        $shipping = $this->getShippingAmount();
        return $subtotal + $tax + $shipping;
    }
}
```

### 3.4. Truy Cập Domain Layer

Có 3 cách chính để truy cập domain layer code:

#### 1. Service Contracts (Recommended)
Sử dụng service contracts là cách recommended:

```php
// Good: Using service contract
$product = $productRepository->get('24-MB01');

// Service contract implementation calls domain layer
class ProductRepository implements ProductRepositoryInterface
{
    public function get($sku)
    {
        $product = $this->productFactory->create();
        $product->load($sku, 'sku'); // Calls domain layer
        return $product;
    }
}
```

#### 2. Direct Calls (Not Recommended)
Direct calls tạo tight coupling:

```php
// Not recommended: Direct call
$product = $this->productFactory->create();
$product->load($sku, 'sku');
```

#### 3. Extension Points
Domain layer code có thể plug vào modules khác qua:

- **Event Hooks**: Dispatch events
- **Plugins**: Intercept methods
- **di.xml**: Preferences, virtual types

### 3.5. Models và Resource Models

Models trong domain layer reference Resource Models để access database:

```mermaid
graph LR
    Model[Domain Model<br/>Product]
    Resource[Resource Model<br/>Product Resource]
    DB[(Database)]
    
    Model -->|load, save, delete| Resource
    Resource -->|SQL queries| DB
```

**Relationship**:
- Model chứa business logic
- Resource Model chứa database operations
- Model gọi Resource Model để persist data

---

## 4. Persistence Layer (Lớp Lưu Trữ)

### 4.1. Tổng Quan

**Persistence Layer** xử lý tất cả database operations. Magento sử dụng **Active Record Pattern** strategy cho persistence.

**Nguồn**: [Adobe Developer - Persistence Layer](https://developer.adobe.com/commerce/php/architecture/layers/persistence/)

### 4.2. Resource Models

Resource Models chịu trách nhiệm:

- **CRUD Operations**: Create, Read, Update, Delete
- **SQL Execution**: Chứa SQL code cho database operations
- **Business Logic**: Data validation, pre/post save processes

```php
class Product extends \Magento\Framework\Model\ResourceModel\Db\AbstractDb
{
    protected function _construct()
    {
        $this->_init('catalog_product_entity', 'entity_id');
    }
    
    /**
     * Custom load logic
     */
    public function load(\Magento\Framework\Model\AbstractModel $object, $value, $field = null)
    {
        // Custom SQL query
        $connection = $this->getConnection();
        $select = $connection->select()
            ->from($this->getMainTable())
            ->where($field ?: $this->getIdFieldName() . ' = ?', $value);
        
        $data = $connection->fetchRow($select);
        if ($data) {
            $object->setData($data);
        }
        
        $this->unserializeFields($object);
        $this->_afterLoad($object);
        
        return $this;
    }
}
```

### 4.3. Collections

Collections load multiple models từ database:

```php
class Collection extends \Magento\Framework\Model\ResourceModel\Db\Collection\AbstractCollection
{
    protected function _construct()
    {
        $this->_init(
            \Magento\Catalog\Model\Product::class,
            \Magento\Catalog\Model\ResourceModel\Product::class
        );
    }
    
    /**
     * Add filters
     */
    public function addAttributeToFilter($attribute, $condition = null, $joinType = 'inner')
    {
        // Build WHERE clause
        return $this;
    }
}
```

**Usage**:
```php
$collection = $productCollectionFactory->create();
$collection->addFieldToFilter('status', 1)
           ->addFieldToFilter('visibility', [4, 2])
           ->setOrder('created_at', 'DESC')
           ->setPageSize(10);

foreach ($collection as $product) {
    // Process product
}
```

### 4.4. EAV (Entity-Attribute-Value)

Một số entities sử dụng EAV pattern cho flexible attributes:

**EAV Entities**:
- Customer
- Catalog (Products)
- Order

**Structure**:
```
eav_entity_type
├── eav_entity (main table)
├── eav_entity_varchar (varchar attributes)
├── eav_entity_int (integer attributes)
├── eav_entity_decimal (decimal attributes)
└── eav_entity_text (text attributes)
```

**Ưu điểm**:
- Flexible: Thêm attributes mà không cần alter table
- Dynamic: Attributes có thể được define từ Admin

**Nhược điểm**:
- Performance: Nhiều JOINs
- Complexity: Phức tạp hơn flat tables

### 4.5. Declarative Schema

Từ Magento 2.3, **Declarative XML Schemas** được introduce:

**File**: `db_schema.xml`

```xml
<?xml version="1.0"?>
<schema xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:framework:Setup/Declaration/Schema/etc/schema.xsd">
    <table name="custom_table" resource="default" engine="innodb" comment="Custom Table">
        <column xsi:type="int" name="id" unsigned="true" nullable="false" identity="true" comment="ID"/>
        <column xsi:type="varchar" name="name" length="255" nullable="false" comment="Name"/>
        <constraint xsi:type="primary" referenceId="PRIMARY">
            <column name="id"/>
        </constraint>
    </table>
</schema>
```

**Ưu điểm**:
- **No upgrade scripts**: Jump directly to final state
- **Version control**: Schema changes tracked trong code
- **Rollback**: Có thể rollback schema changes

**Nguồn**: [Magento DevDocs - Declarative Schema](https://devdocs.magento.com/guides/v2.4/extension-dev-guide/declarative-schema/db-schema.html)

---

## 🔄 Data Flow: Từ Request đến Response

```mermaid
sequenceDiagram
    participant User
    participant Controller
    participant ServiceContract
    participant DomainModel
    participant ResourceModel
    participant Database
    
    User->>Controller: HTTP Request
    Controller->>ServiceContract: getProduct(sku)
    ServiceContract->>DomainModel: load(sku)
    DomainModel->>ResourceModel: load($object, $sku)
    ResourceModel->>Database: SELECT * FROM products WHERE sku = ?
    Database-->>ResourceModel: Data
    ResourceModel-->>DomainModel: Set data
    DomainModel-->>ServiceContract: Product Object
    ServiceContract-->>Controller: Product Interface
    Controller->>Controller: Render View
    Controller-->>User: HTML Response
```

---

## 📊 Tóm Tắt

| Layer | Trách Nhiệm | Key Components | Access Method |
|-------|-------------|----------------|---------------|
| **Presentation** | UI, Controllers, Templates | Blocks, Containers, Themes | HTTP Requests |
| **Service** | API Contracts, Stable Interfaces | Repository, Management Interfaces | Service Contracts |
| **Domain** | Business Logic, Models | AbstractModel, Business Rules | Service Contracts |
| **Persistence** | Database Operations | Resource Models, Collections | Domain Models |

---

## 🔗 Tài Liệu Liên Quan

- [Model-Resource-Collection Pattern](./model-resource-collection.md)
- [Database Architecture](./database.md)
- [Extensibility & Modularity](./extensibility.md)
- [Framework Components](./framework.md)

---

**Nguồn tham khảo chính thức**:
- [Adobe Developer - Architecture Layers](https://developer.adobe.com/commerce/php/architecture/layers/)
- [Adobe Developer - Presentation Layer](https://developer.adobe.com/commerce/php/architecture/layers/presentation/)
- [Adobe Developer - Service Layer](https://developer.adobe.com/commerce/php/architecture/layers/service/)
- [Adobe Developer - Domain Layer](https://developer.adobe.com/commerce/php/architecture/layers/domain/)
- [Adobe Developer - Persistence Layer](https://developer.adobe.com/commerce/php/architecture/layers/persistence/)

