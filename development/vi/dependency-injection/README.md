# Dependency Injection và Plugin System

## Tổng Quan

Magento 2 sử dụng Dependency Injection (DI) làm pattern chính để quản lý object creation và dependencies. Hệ thống DI được cấu hình qua các file `di.xml` và được compile thành metadata tối ưu.

### Dependency Injection là gì?

Dependency Injection (DI) là một design pattern cho phép:
- **Giảm coupling**: Classes không tự tạo dependencies mà nhận từ bên ngoài
- **Dễ test**: Có thể inject mock objects khi test
- **Linh hoạt**: Có thể thay đổi implementation mà không sửa code
- **Quản lý tập trung**: Tất cả dependencies được cấu hình ở một nơi

### Tại Sao Magento Cần DI?

Magento là một hệ thống lớn với hàng trăm modules. DI giúp:
- **Modularity**: Mỗi module có thể override dependencies của module khác
- **Extensibility**: Có thể thêm plugins mà không sửa core code
- **Performance**: Compile DI config thành PHP code để tăng tốc
- **Configuration-driven**: Thay đổi behavior qua config, không cần sửa code

### ObjectManager - DI Container

`ObjectManager` là DI container của Magento, tương tự như Service Container trong Laravel hay ApplicationContext trong Spring. Nó:
- Tự động resolve dependencies
- Quản lý object lifecycle
- Hỗ trợ singleton và factory patterns
- Generate interceptors cho plugins

## Kiến Trúc DI System

```mermaid
graph TB
    subgraph "DI Configuration Files"
        GlobalDI["app/etc/di.xml<br/>Global Configuration"]
        ModuleDI["Module/etc/di.xml<br/>Per-Module Configuration"]
        AreaDI["Module/etc/frontend/di.xml<br/>Area-Specific Configuration"]
    end
    
    subgraph "Configuration Elements"
        Preferences["Preferences<br/>Interface → Implementation"]
        TypeConfig["Type Configuration<br/>Constructor Arguments<br/>Plugins"]
        VirtualTypes["Virtual Types<br/>Configuration Variants"]
    end
    
    subgraph "Compilation Phase"
        ConfigCompiler["Config Compiler<br/>Merges All di.xml"]
        GeneratedConfig["generated/metadata/<br/>global.php, frontend.php"]
    end
    
    subgraph "Runtime - Object Manager"
        ObjectManager["ObjectManager<br/>DI Container"]
        Factory["Factory Classes<br/>Auto-generated *Factory"]
        InterceptorFactory["Interceptor Factory<br/>Plugin Proxy Generation"]
    end
    
    GlobalDI --> ConfigCompiler
    ModuleDI --> ConfigCompiler
    AreaDI --> ConfigCompiler
    
    ConfigCompiler --> GeneratedConfig
    GeneratedConfig --> ObjectManager
    
    ObjectManager --> Factory
    ObjectManager --> InterceptorFactory
```

## Plugin System

Plugin system là một trong những tính năng mạnh mẽ nhất của Magento 2. Nó cho phép intercept các method calls mà không cần modify core code, tuân thủ nguyên tắc Open/Closed Principle.

### Tại Sao Cần Plugin System?

Trong Magento 1, để thay đổi behavior của core class, bạn phải:
- Override class (copy toàn bộ class)
- Sửa trực tiếp core code (không được khuyến khích)

Với Plugin System trong Magento 2:
- **Không cần override**: Chỉ cần tạo plugin class
- **Không sửa core**: Core code giữ nguyên
- **Nhiều plugins**: Nhiều modules có thể plugin vào cùng một method
- **Thứ tự thực thi**: Control được thứ tự plugins chạy

### Cách Plugin Hoạt Động

Khi bạn khai báo plugin cho một method, Magento:
1. Generate một Interceptor class trong `generated/code/`
2. Interceptor wrap original method
3. Chạy before plugins → around plugins → original method → after plugins
4. Trả về kết quả cuối cùng

Plugin system cho phép intercept các method calls mà không cần modify core code:

```mermaid
sequenceDiagram
    participant Client
    participant Interceptor as Generated Interceptor
    participant BeforePlugins as Before Plugins
    participant AroundPlugins as Around Plugins
    participant OriginalMethod as Original Method
    participant AfterPlugins as After Plugins
    
    Client->>Interceptor: $object->methodName()
    Interceptor->>BeforePlugins: Execute before plugins
    BeforePlugins-->>Interceptor: Modified arguments
    Interceptor->>AroundPlugins: Execute around plugins
    AroundPlugins->>OriginalMethod: $proceed()
    OriginalMethod-->>AroundPlugins: Result
    AroundPlugins-->>Interceptor: Modified result
    Interceptor->>AfterPlugins: Execute after plugins
    AfterPlugins-->>Interceptor: Modified result
    Interceptor-->>Client: Final result
```

## Plugin Types

Magento hỗ trợ 3 loại plugins, mỗi loại có mục đích và cách sử dụng khác nhau:

### Before Plugin

Before plugin chạy TRƯỚC khi original method được gọi. Nó có thể:
- **Modify arguments**: Thay đổi giá trị arguments trước khi pass vào method
- **Validate**: Kiểm tra và reject arguments không hợp lệ
- **Log**: Ghi log trước khi method chạy

```php
<?php
namespace Vendor\Module\Plugin;

class ProductPlugin
{
    /**
     * Before plugin cho method getName()
     * Có thể modify arguments hoặc thực hiện logic trước
     */
    public function beforeGetName(
        \Magento\Catalog\Model\Product $subject,
        $storeId = null
    ) {
        // Validate storeId
        if ($storeId === null) {
            $storeId = $subject->getStoreId();
        }
        
        // Return modified arguments
        return [$storeId];
    }
}
```

**Khi nào dùng Before Plugin:**
- Cần validate hoặc normalize arguments
- Cần set default values
- Cần log trước khi method chạy

### Around Plugin

Around plugin là loại mạnh nhất, cho phép:
- **Bypass original method**: Có thể không gọi original method
- **Wrap original method**: Thêm logic trước và sau
- **Conditional execution**: Chỉ chạy original method trong điều kiện nhất định

```php
<?php
namespace Vendor\Module\Plugin;

class ProductPlugin
{
    /**
     * Around plugin cho method getPrice()
     * Có thể thay thế hoàn toàn logic hoặc wrap original method
     */
    public function aroundGetPrice(
        \Magento\Catalog\Model\Product $subject,
        \Closure $proceed,
        $qty = null
    ) {
        // Logic trước khi gọi original method
        if ($subject->getData('custom_price')) {
            // Bypass original method, return custom price
            return $subject->getData('custom_price');
        }
        
        // Gọi original method
        $price = $proceed($qty);
        
        // Logic sau khi original method chạy
        // Ví dụ: apply discount
        $discount = $price * 0.1; // 10% discount
        return $price - $discount;
    }
}
```

**Lưu ý quan trọng:**
- Phải gọi `$proceed()` nếu muốn chạy original method
- Nếu không gọi `$proceed()`, original method sẽ không chạy
- Có thể có nhiều around plugins, chúng sẽ wrap nhau

**Khi nào dùng Around Plugin:**
- Cần thay đổi hoàn toàn logic của method
- Cần cache kết quả
- Cần thêm try-catch hoặc error handling

### After Plugin

After plugin chạy SAU khi original method đã chạy xong. Nó có thể:
- **Modify result**: Thay đổi giá trị return
- **Add side effects**: Gửi email, log, update database khác
- **Transform data**: Format lại dữ liệu trước khi return

```php
<?php
namespace Vendor\Module\Plugin;

class ProductPlugin
{
    /**
     * After plugin cho method getName()
     * Modify result sau khi original method chạy
     */
    public function afterGetName(
        \Magento\Catalog\Model\Product $subject,
        $result
    ) {
        // Modify result
        if (empty($result)) {
            return 'Default Product Name';
        }
        
        // Add prefix/suffix
        return '[NEW] ' . $result;
    }
    
    /**
     * After plugin với multiple arguments
     */
    public function afterSave(
        \Magento\Catalog\Model\Product $subject,
        $result,
        $product
    ) {
        // Side effect: Send notification
        $this->notificationService->sendProductSavedNotification($product);
        
        // Return original result
        return $result;
    }
}
```

**Khi nào dùng After Plugin:**
- Cần modify return value
- Cần thực hiện side effects (email, log, etc.)
- Cần format/transform data

### So Sánh 3 Loại Plugins

| Aspect | Before | Around | After |
|--------|--------|--------|-------|
| **Thời điểm chạy** | Trước original method | Thay thế/wrap original method | Sau original method |
| **Có thể modify arguments** | ✅ Có | ✅ Có | ❌ Không |
| **Có thể bypass original** | ❌ Không | ✅ Có | ❌ Không |
| **Có thể modify result** | ❌ Không | ✅ Có | ✅ Có |
| **Performance** | Nhanh nhất | Chậm nhất (nếu wrap) | Nhanh |
| **Use case** | Validate, normalize | Thay đổi logic | Transform, side effects |

## DI Configuration

DI configuration được định nghĩa trong các file `di.xml`. Magento merge tất cả `di.xml` files từ tất cả modules theo thứ tự module sequence.

### Preferences

Preferences cho phép map một interface hoặc class đến một implementation cụ thể. Đây là cách để override default implementation.

```xml
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
        xsi:noNamespaceSchemaLocation="urn:magento:framework:ObjectManager/etc/config.xsd">
    <!-- Map interface đến implementation -->
    <preference for="Magento\Store\Model\StoreManagerInterface" 
                type="Magento\Store\Model\StoreManager" />
    
    <!-- Map class đến class khác (override) -->
    <preference for="Magento\Catalog\Model\Product" 
                type="Vendor\Module\Model\Product" />
</config>
```

**Chức năng:**
- Khi code yêu cầu `StoreManagerInterface`, Magento sẽ tạo instance của `StoreManager`
- Cho phép override core classes mà không cần sửa code gọi nó
- Có thể có nhiều preferences, preference sau sẽ override preference trước

**Ví dụ thực tế:**
```php
// Code này không cần biết implementation cụ thể
public function __construct(
    \Magento\Store\Model\StoreManagerInterface $storeManager
) {
    $this->storeManager = $storeManager;
}
```

### Type Configuration

Type configuration cho phép:
- Inject arguments vào constructor
- Configure properties
- Set virtual types

```xml
<config>
    <!-- Configure constructor arguments -->
    <type name="Magento\Store\Model\Store">
        <arguments>
            <!-- Inject string argument -->
            <argument name="currencyInstalled" xsi:type="string">system/currency/installed</argument>
            
            <!-- Inject object -->
            <argument name="config" xsi:type="object">Magento\Store\Model\Config</argument>
            
            <!-- Inject array -->
            <argument name="data" xsi:type="array">
                <item name="key" xsi:type="string">value</item>
            </argument>
            
            <!-- Inject constant -->
            <argument name="cacheLifetime" xsi:type="constant">Magento\Framework\App\CacheInterface::CACHE_LIFETIME</argument>
        </arguments>
    </type>
</config>
```

**Các kiểu argument types:**
- `string`, `int`, `float`, `bool`: Primitive types
- `object`: Inject một object (sẽ được resolve bởi DI)
- `array`: Inject array
- `constant`: Inject PHP constant
- `null`: Inject null value
- `init_parameter`: Inject từ app/etc/env.php

### Plugin Configuration

Plugin configuration khai báo plugins cho các methods:

```xml
<config>
    <type name="Magento\Framework\App\Response\Http">
        <plugin name="response-http-page-cache" 
                type="Magento\PageCache\Model\App\Response\HttpPlugin" 
                sortOrder="100"
                disabled="false"/>
    </type>
</config>
```

**Các thuộc tính:**
- `name`: Tên unique của plugin (trong scope của type)
- `type`: Class của plugin
- `sortOrder`: Thứ tự chạy (số nhỏ hơn chạy trước)
- `disabled`: Có thể disable plugin mà không xóa config

**Ví dụ với sortOrder:**
```xml
<!-- Plugin 1: sortOrder="10" - Chạy đầu tiên -->
<plugin name="plugin-1" type="Vendor\Module\Plugin\Plugin1" sortOrder="10"/>

<!-- Plugin 2: sortOrder="20" - Chạy sau Plugin 1 -->
<plugin name="plugin-2" type="Vendor\Module\Plugin\Plugin2" sortOrder="20"/>

<!-- Plugin 3: sortOrder="30" - Chạy cuối cùng -->
<plugin name="plugin-3" type="Vendor\Module\Plugin\Plugin3" sortOrder="30"/>
```

### Virtual Types

Virtual types cho phép tạo "variants" của một type với configuration khác nhau mà không cần tạo class mới:

```xml
<config>
    <!-- Virtual type dựa trên class gốc -->
    <virtualType name="Vendor\Module\Model\CustomProduct" type="Magento\Catalog\Model\Product">
        <arguments>
            <argument name="customData" xsi:type="string">custom-value</argument>
        </arguments>
    </virtualType>
    
    <!-- Sử dụng virtual type -->
    <type name="Vendor\Module\Service\ProductService">
        <arguments>
            <argument name="product" xsi:type="object">Vendor\Module\Model\CustomProduct</argument>
        </arguments>
    </type>
</config>
```

**Chức năng:**
- Tạo nhiều variants của cùng một class với config khác nhau
- Không cần tạo class mới
- Giảm code duplication

## Compilation Process

```mermaid
graph TB
    subgraph "Input: DI Configuration"
        DIFiles["di.xml files<br/>All modules + areas"]
        ClassDef["Class Definitions"]
        Relations["Class Relations"]
    end
    
    subgraph "Compilation: PluginListGenerator"
        Reader["Config Reader"]
        ScopeLoader["loadScopedVirtualTypes()"]
        PluginInherit["inheritPlugins()"]
        PluginSort["Sort by sortOrder"]
    end
    
    subgraph "Output: Generated Metadata"
        MetadataFile["generated/metadata/<br/>global|frontend|plugin-list.php"]
    end
    
    DIFiles --> Reader
    ClassDef --> PluginInherit
    Relations --> PluginInherit
    
    Reader --> ScopeLoader
    ScopeLoader --> PluginInherit
    PluginInherit --> PluginSort
    
    PluginSort --> MetadataFile
```

## Application Scopes

Magento hỗ trợ nhiều application scopes (areas) với DI configuration khác nhau. Điều này cho phép:
- Có configuration khác nhau cho frontend và admin
- Tối ưu performance bằng cách chỉ load config cần thiết
- Tách biệt concerns giữa các areas

| Scope | Configuration Path | Purpose | Khi Nào Sử Dụng |
|-------|-------------------|---------|-----------------|
| `global` | `app/etc/di.xml`, `Module/etc/di.xml` | Base configuration | Config dùng chung cho tất cả areas |
| `frontend` | `Module/etc/frontend/di.xml` | Storefront-specific | Config chỉ cho storefront (customer-facing) |
| `adminhtml` | `Module/etc/adminhtml/di.xml` | Admin panel-specific | Config chỉ cho admin panel |
| `webapi_rest` | `Module/etc/webapi_rest/di.xml` | REST API-specific | Config cho REST API endpoints |
| `webapi_soap` | `Module/etc/webapi_soap/di.xml` | SOAP API-specific | Config cho SOAP API |
| `graphql` | `Module/etc/graphql/di.xml` | GraphQL API-specific | Config cho GraphQL resolvers |
| `crontab` | `Module/etc/crontab/di.xml` | Cron job-specific | Config cho cron jobs (CLI context) |

### Ví Dụ Sử Dụng Scopes

**Global scope** - Config dùng chung:
```xml
<!-- Module/etc/di.xml -->
<config>
    <type name="Magento\Framework\App\Cache\Type\FrontendPool">
        <arguments>
            <argument name="cacheFrontendCustomPool" xsi:type="string">default</argument>
        </arguments>
    </type>
</config>
```

**Frontend scope** - Chỉ cho storefront:
```xml
<!-- Module/etc/frontend/di.xml -->
<config>
    <type name="Magento\Framework\View\Element\Template">
        <plugin name="custom-template-plugin" 
                type="Vendor\Module\Plugin\TemplatePlugin"/>
    </type>
</config>
```

**Adminhtml scope** - Chỉ cho admin:
```xml
<!-- Module/etc/adminhtml/di.xml -->
<config>
    <type name="Magento\Backend\Model\Menu\Builder">
        <plugin name="custom-menu-builder" 
                type="Vendor\Module\Plugin\MenuBuilderPlugin"/>
    </type>
</config>
```

### Load Order của Config Files

Khi Magento bootstrap một area, nó load config files theo thứ tự:
1. `app/etc/di.xml` (global base)
2. `Module/etc/di.xml` (global module configs) - theo module sequence
3. `Module/etc/{area}/di.xml` (area-specific configs) - theo module sequence

Config sau sẽ merge/override config trước.

## Use Cases Thực Tế

### Use Case 1: Override Core Class

**Mục đích**: Thay đổi behavior của core class mà không sửa core code

```xml
<!-- Vendor/Module/etc/di.xml -->
<config>
    <preference for="Magento\Catalog\Model\Product" 
                type="Vendor\Module\Model\Product" />
</config>
```

```php
<?php
namespace Vendor\Module\Model;

class Product extends \Magento\Catalog\Model\Product
{
    public function getName()
    {
        $name = parent::getName();
        return '[CUSTOM] ' . $name;
    }
}
```

### Use Case 2: Add Plugin để Log Method Calls

**Mục đích**: Log tất cả calls đến method `save()` của Product

```xml
<!-- Vendor/Module/etc/di.xml -->
<config>
    <type name="Magento\Catalog\Model\Product">
        <plugin name="product-save-logger" 
                type="Vendor\Module\Plugin\ProductSaveLogger" />
    </type>
</config>
```

```php
<?php
namespace Vendor\Module\Plugin;

class ProductSaveLogger
{
    protected $logger;
    
    public function __construct(\Psr\Log\LoggerInterface $logger)
    {
        $this->logger = $logger;
    }
    
    public function beforeSave(\Magento\Catalog\Model\Product $subject)
    {
        $this->logger->info('Product save called', [
            'sku' => $subject->getSku(),
            'name' => $subject->getName()
        ]);
    }
}
```

### Use Case 3: Cache Method Result

**Mục đích**: Cache kết quả của method expensive operation

```php
<?php
namespace Vendor\Module\Plugin;

class ProductPriceCache
{
    protected $cache;
    
    public function aroundGetPrice(
        \Magento\Catalog\Model\Product $subject,
        \Closure $proceed,
        $qty = null
    ) {
        $cacheKey = 'product_price_' . $subject->getId() . '_' . $qty;
        
        if ($cached = $this->cache->load($cacheKey)) {
            return $cached;
        }
        
        $price = $proceed($qty);
        $this->cache->save($price, $cacheKey, [], 3600);
        
        return $price;
    }
}
```

## Best Practices

1. **Ưu tiên Plugin hơn Preference**: Plugin ít invasive hơn, dễ maintain
2. **Sử dụng đúng scope**: Đặt config ở scope phù hợp để tối ưu performance
3. **Đặt sortOrder hợp lý**: Đảm bảo plugins chạy đúng thứ tự
4. **Tránh circular dependencies**: Cẩn thận khi inject dependencies
5. **Test plugins**: Luôn test plugins với unit tests và integration tests
6. **Document plugins**: Ghi rõ mục đích và behavior của plugin

## Tài Liệu Tham Khảo

- [Dependency Injection Documentation](https://github.com/magento/magento2)
- [Plugin System Best Practices](https://github.com/magento/magento2)

