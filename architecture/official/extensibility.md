# Extensibility & Modularity - Magento 2 Official Architecture

## 📋 Tổng Quan

Extensibility là core principle của Magento 2 architecture. Magento được thiết kế từ đầu để dễ dàng extend và customize mà không cần modify core code. Document này phân tích chi tiết về các mechanisms để extend Magento: Modules, Service Contracts, Plugins, Observers, và Dependency Injection.

**Nguồn chính thức**: 
- [Adobe Developer - Extensibility](https://developer.adobe.com/commerce/php/architecture/modules/)
- [Adobe Developer - Service Contracts](https://developer.adobe.com/commerce/php/architecture/layers/service/)

## 🎯 Tại Sao Cần Extensibility?

Extensibility cho phép:

- **Customization**: Customize storefront behavior mà không sửa core
- **Third-party Extensions**: Install extensions từ Marketplace
- **Business Growth**: Extend capabilities khi business grows
- **Maintainability**: Update core mà không break customizations
- **Community**: Rich ecosystem của extensions

## 🏗️ Extension Mechanisms

### 1. Modules

Modules là building blocks của Magento. Mỗi module:

- **Self-contained**: Discrete code organized by feature
- **Independent**: Có thể modify hoặc replace mà không affect modules khác
- **Loose Coupling**: Giảm ripple effects khi thay đổi code

**Module Structure**:
```
app/code/Vendor/Module/
├── Api/              # Service contracts
├── Model/            # Business logic
├── etc/              # Configuration
└── registration.php  # Module registration
```

### 2. Service Contracts

Service Contracts là PHP interfaces định nghĩa stable APIs:

- **Repository Interfaces**: CRUD operations
- **Management Interfaces**: Business operations
- **Data Interfaces**: Entity data structures

**Example**:
```php
interface ProductRepositoryInterface
{
    public function get($sku);
    public function save(ProductInterface $product);
    public function deleteById($sku);
}
```

### 3. Plugins

Plugins cho phép intercept method calls:

- **Before Plugins**: Modify arguments trước khi method chạy
- **Around Plugins**: Wrap original method, có thể bypass
- **After Plugins**: Modify result sau khi method chạy

**Configuration (di.xml)**:
```xml
<type name="Magento\Catalog\Model\Product">
    <plugin name="customProductPlugin" 
            type="Vendor\Module\Plugin\ProductPlugin" 
            sortOrder="10"/>
</type>
```

### 4. Observers

Observers listen to events:

- **Event-Driven**: React to system events
- **Loose Coupling**: Không cần direct dependencies
- **Multiple Observers**: Nhiều observers cho cùng event

**Configuration (events.xml)**:
```xml
<event name="catalog_product_save_after">
    <observer name="customObserver" instance="Vendor\Module\Observer\ProductSave"/>
</event>
```

### 5. Dependency Injection

DI cho phép:

- **Preferences**: Override implementations
- **Virtual Types**: Configuration variants
- **Constructor Injection**: Automatic dependency resolution

**Configuration (di.xml)**:
```xml
<preference for="Magento\Catalog\Api\ProductRepositoryInterface" 
            type="Vendor\Module\Model\ProductRepository"/>
```

## 📊 Extension Points Comparison

| Mechanism | Use Case | Complexity | Performance Impact |
|-----------|----------|------------|-------------------|
| **Modules** | New features | Medium | Low |
| **Service Contracts** | Stable APIs | Low | Low |
| **Plugins** | Method interception | Medium | Medium |
| **Observers** | Event handling | Low | Low |
| **DI Preferences** | Override implementations | Low | Low |

## 🎯 Best Practices

### 1. Use Service Contracts
Always use service contracts thay vì direct model calls:

```php
// ✅ Recommended
$product = $this->productRepository->get($sku);

// ❌ Not recommended
$product = $this->productFactory->create()->load($sku);
```

### 2. Prefer Plugins over Overrides
Use plugins thay vì class overrides:

```php
// ✅ Recommended - Plugin
class ProductPlugin
{
    public function afterGetPrice($subject, $result) {
        return $result * 1.1; // Add 10%
    }
}

// ❌ Not recommended - Override
class Product extends \Magento\Catalog\Model\Product
{
    public function getPrice() {
        return parent::getPrice() * 1.1;
    }
}
```

### 3. Use Events cho Loose Coupling
Use events thay vì direct method calls:

```php
// ✅ Recommended
$this->eventManager->dispatch('custom_event', ['data' => $data]);

// ❌ Not recommended
$this->customService->process($data);
```

---

**Nguồn tham khảo chính thức**:
- [Adobe Developer - Extensibility](https://developer.adobe.com/commerce/php/architecture/modules/)
- [Adobe Developer - Service Contracts](https://developer.adobe.com/commerce/php/architecture/layers/service/)

