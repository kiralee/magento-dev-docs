# Module System - Magento 2 Official Architecture

## 📋 Tổng Quan

Magento 2 sử dụng Composer-based module system để quản lý dependencies và organize code thành các modules độc lập. Mỗi module là một Composer package riêng biệt với cấu trúc chuẩn.

**Nguồn chính thức**: 
- [Adobe Developer - Modules](https://developer.adobe.com/commerce/php/architecture/modules/)

## 🏗️ Composer-Based System

### Package Types

| Type | Purpose |
|------|---------|
| `magento2-module` | Business logic modules |
| `magento2-library` | Shared libraries |
| `magento2-theme` | Visual themes |
| `magento2-language` | Translation packs |
| `metapackage` | Package collections |

### Module Registration

#### registration.php

```php
use Magento\Framework\Component\ComponentRegistrar;

ComponentRegistrar::register(
    ComponentRegistrar::MODULE,
    'Vendor_Module',
    __DIR__
);
```

#### module.xml

```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:framework:Module/etc/module.xsd">
    <module name="Vendor_Module" setup_version="1.0.0">
        <sequence>
            <module name="Magento_Catalog"/>
        </sequence>
    </module>
</config>
```

## 📦 Module Dependencies

### Composer Dependencies

```json
{
    "require": {
        "magento/framework": "*",
        "magento/module-catalog": "*"
    }
}
```

### Module Sequence

```xml
<sequence>
    <module name="Magento_Catalog"/>
    <module name="Magento_Sales"/>
</sequence>
```

## 🔄 Autoloading

### PSR-4 Autoloading

```json
{
    "autoload": {
        "psr-4": {
            "Vendor\\Module\\": ""
        }
    }
}
```

---

**Nguồn tham khảo chính thức**:
- [Adobe Developer - Modules](https://developer.adobe.com/commerce/php/architecture/modules/)

