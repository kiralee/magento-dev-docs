# Dependency Injection - Magento 2 Official Architecture

## 📋 Tổng Quan

Dependency Injection (DI) là core pattern của Magento 2 để quản lý object creation và dependencies. DI system được cấu hình qua `di.xml` files và được compile thành optimized metadata.

**Nguồn chính thức**: 
- [Adobe Developer - Dependency Injection](https://developer.adobe.com/commerce/php/development/components/dependency-injection/)

## 🎯 Tại Sao Cần DI?

DI giúp:

- **Reduce Coupling**: Classes không tự tạo dependencies
- **Testability**: Có thể inject mock objects
- **Flexibility**: Thay đổi implementation qua config
- **Centralized Management**: Dependencies configured ở một place

## 🏗️ DI Container

### ObjectManager

`ObjectManager` là DI container:

- **Automatic Resolution**: Resolve dependencies automatically
- **Object Lifecycle**: Manage object lifecycle
- **Singleton Support**: Singleton pattern support
- **Factory Generation**: Auto-generate factory classes

### Configuration (di.xml)

```xml
<type name="Vendor\Module\Model\Service">
    <arguments>
        <argument name="repository" xsi:type="object">Magento\Catalog\Api\ProductRepositoryInterface</argument>
    </arguments>
</type>
```

## 🔧 DI Mechanisms

### 1. Preferences

Override implementations:

```xml
<preference for="Magento\Catalog\Api\ProductRepositoryInterface" 
            type="Vendor\Module\Model\ProductRepository"/>
```

### 2. Virtual Types

Configuration variants:

```xml
<virtualType name="CustomCollection" type="Magento\Framework\Model\ResourceModel\Db\Collection\AbstractCollection">
    <arguments>
        <argument name="model" xsi:type="string">Vendor\Module\Model\Item</argument>
    </arguments>
</virtualType>
```

### 3. Constructor Injection

Automatic dependency injection:

```php
class Service
{
    public function __construct(
        \Magento\Catalog\Api\ProductRepositoryInterface $productRepository
    ) {
        $this->productRepository = $productRepository;
    }
}
```

## 🔄 Compilation Process

DI configuration được compile:

1. **Merge di.xml**: Merge tất cả di.xml files
2. **Generate Metadata**: Generate PHP metadata files
3. **Generate Interceptors**: Generate plugin interceptors
4. **Optimize**: Optimize cho performance

---

**Nguồn tham khảo chính thức**:
- [Adobe Developer - Dependency Injection](https://developer.adobe.com/commerce/php/development/components/dependency-injection/)

