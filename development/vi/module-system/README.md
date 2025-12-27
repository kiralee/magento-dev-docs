# Hệ Thống Module và Kiến Trúc Composer

## Tổng Quan

Magento 2 sử dụng Composer làm nền tảng quản lý dependencies và hệ thống module để tổ chức code thành các module độc lập. Mỗi module là một package Composer riêng biệt với cấu trúc chuẩn.

### Tại Sao Cần Module System?

Module system trong Magento 2 cho phép:
- **Tổ chức code**: Chia nhỏ ứng dụng lớn thành các module quản lý được
- **Tái sử dụng**: Modules có thể được sử dụng lại trong nhiều dự án
- **Dễ bảo trì**: Mỗi module có trách nhiệm riêng, dễ debug và update
- **Mở rộng**: Có thể thêm/xóa modules mà không ảnh hưởng đến core
- **Quản lý dependencies**: Composer tự động quản lý version và dependencies

### Composer là gì?

Composer là dependency manager cho PHP, tương tự như npm cho Node.js hay pip cho Python. Trong Magento 2, Composer:
- Quản lý tất cả các thư viện và modules
- Tự động resolve dependencies (module A cần module B)
- Lock versions để đảm bảo môi trường nhất quán
- Cung cấp autoloading cho các classes

## Kiến Trúc Module System

```mermaid
graph TB
    subgraph "Composer Package System"
        RootComposer["composer.json<br/>Root Package<br/>type: project"]
        ComposerLock["composer.lock<br/>Locked Versions"]
        VendorDir["vendor/<br/>Installed Packages"]
    end
    
    subgraph "Module Types"
        ModuleType["type: magento2-module<br/>Business Logic Modules"]
        LibraryType["type: magento2-library<br/>Shared Libraries"]
        ThemeType["type: magento2-theme<br/>Visual Themes"]
        LanguageType["type: magento2-language<br/>Translation Packs"]
    end
    
    subgraph "Module Registration"
        RegistrationPHP["registration.php<br/>Per-Module Registration"]
        ComponentRegistrar["ComponentRegistrar<br/>Registration Service"]
        ModulesConfig["app/etc/config.php<br/>Enabled Modules List"]
    end
    
    subgraph "Autoloading"
        PSR4["PSR-4 Autoloading<br/>Magento\\Module\\"]
        GeneratedCode["generated/code/<br/>Generated Classes"]
    end
    
    RootComposer --> ModuleType
    RootComposer --> LibraryType
    RootComposer --> ThemeType
    RootComposer --> LanguageType
    
    ModuleType --> RegistrationPHP
    RegistrationPHP --> ComponentRegistrar
    ComponentRegistrar --> ModulesConfig
    
    RootComposer --> PSR4
    PSR4 --> GeneratedCode
```

## Cấu Trúc Module

Mỗi module trong Magento 2 tuân theo cấu trúc chuẩn. Cấu trúc này giúp Magento tự động nhận diện và load module một cách nhất quán.

### Giải Thích Chi Tiết Các Thư Mục

```
app/code/Magento/[ModuleName]/
├── Api/                          # Service contracts (interfaces)
│   └── Data/                     # Data transfer objects (DTOs)
│
├── Block/                        # View models - xử lý logic cho templates
│   └── Adminhtml/               # Blocks cho admin area
│
├── Controller/                   # HTTP request handlers
│   ├── Adminhtml/               # Admin controllers (backend)
│   └── [Area]/                  # Frontend controllers
│
├── etc/                          # Configuration files - cấu hình module
│   ├── di.xml                   # Dependency injection config
│   ├── module.xml               # Module declaration (tên, version, dependencies)
│   ├── db_schema.xml            # Database schema declaration
│   ├── events.xml               # Event observers
│   ├── routes.xml               # URL routing
│   └── [area]/                  # Area-specific configs (frontend, adminhtml)
│
├── Model/                        # Business logic và entities
│   └── ResourceModel/           # Database operations
│       └── [Entity]/           # Entity-specific resources
│           └── Collection.php  # Entity collections
│
├── view/                         # Frontend assets (templates, CSS, JS)
│   ├── adminhtml/              # Admin area views
│   │   ├── layout/             # XML layouts
│   │   ├── templates/          # PHTML templates
│   │   └── web/                # CSS, JS, images
│   └── frontend/               # Storefront views
│
├── composer.json                 # Module dependencies (Composer package definition)
└── registration.php              # Module registration (đăng ký với Magento)
```

### Tại Sao Cần Cấu Trúc Này?

1. **Tách biệt concerns**: Mỗi thư mục có mục đích rõ ràng
2. **Dễ tìm kiếm**: Developers biết chính xác nơi đặt code
3. **Tự động loading**: Magento tự động load classes dựa trên namespace
4. **Configuration tập trung**: Tất cả config ở `etc/`
5. **Frontend/Backend tách biệt**: `view/adminhtml/` và `view/frontend/` riêng biệt

## Quy Trình Đăng Ký Module

Quá trình đăng ký module là bước quan trọng để Magento nhận diện và kích hoạt module. Đây là cách Magento biết module nào tồn tại và module nào được enable.

```mermaid
sequenceDiagram
    participant Composer as Composer Install
    participant Autoloader as Autoloader
    participant Registration as registration.php
    participant Registrar as ComponentRegistrar
    participant Config as config.php
    
    Composer->>Autoloader: Install packages
    Note over Composer,Autoloader: composer install/update<br/>Downloads và install packages
    Autoloader->>Registration: Include registration.php
    Note over Autoloader,Registration: Autoloader tự động include<br/>file registration.php từ mỗi module
    Registration->>Registrar: ComponentRegistrar::register()
    Note over Registration,Registrar: Đăng ký module với type, name, path
    Registrar->>Registrar: Store module info
    Note over Registrar: Lưu thông tin vào registry<br/>(in-memory cache)
    Registrar->>Config: Update enabled modules
    Note over Registrar,Config: Ghi vào app/etc/config.php<br/>hoặc setup/config/modules.config.php
    Config->>Config: Module ready for use
    Note over Config: Module có thể được sử dụng<br/>trong application
```

### Giải Thích Chi Tiết Từng Bước

#### 1. Composer Install Packages
Khi chạy `composer install` hoặc `composer update`:
- Composer đọc `composer.json` ở root
- Download tất cả packages từ repositories
- Install vào thư mục `vendor/`
- Generate autoloader file (`vendor/autoload.php`)

#### 2. Autoloader Include registration.php
Trong `composer.json`, mỗi module khai báo:
```json
{
    "autoload": {
        "files": ["registration.php"]
    }
}
```
Khi autoloader được load, nó tự động include tất cả `registration.php` files.

#### 3. ComponentRegistrar::register()
Mỗi `registration.php` chứa:
```php
use Magento\Framework\Component\ComponentRegistrar;

ComponentRegistrar::register(
    ComponentRegistrar::MODULE,  // Type: module, library, theme, language
    'Magento_Catalog',           // Module name
    __DIR__                      // Module path
);
```

**Chức năng:**
- Lưu thông tin module vào static registry
- Cho phép Magento biết module nào tồn tại
- Cung cấp path để load config files

#### 4. Update Enabled Modules
Module được enable trong:
- `app/etc/config.php` (production)
- `setup/config/modules.config.php` (setup utilities)

**Lưu ý:** Đăng ký (registration) khác với enable. Module phải được đăng ký TRƯỚC khi có thể enable.

## Module Dependencies

Modules có thể khai báo dependencies theo 2 cách: Composer dependencies và Module sequence. Cả hai đều quan trọng nhưng phục vụ mục đích khác nhau.

### Composer Dependencies

Composer dependencies được khai báo trong `composer.json` của module:

```json
{
    "name": "magento/module-catalog",
    "type": "magento2-module",
    "require": {
        "php": "~8.2.0||~8.3.0||~8.4.0",
        "magento/framework": "*",
        "magento/module-eav": "*",
        "magento/module-store": "*"
    },
    "autoload": {
        "files": ["registration.php"],
        "psr-4": {
            "Magento\\Catalog\\": ""
        }
    }
}
```

**Chức năng:**
- **Quản lý package versions**: Đảm bảo đúng version của dependencies
- **Tự động install**: Composer tự động download và install dependencies
- **Version constraints**: Sử dụng `*`, `^1.0`, `~2.0` để kiểm soát versions
- **Autoloading**: Định nghĩa cách load classes của module

**Ví dụ thực tế:**
- `Magento_Catalog` cần `Magento_Framework` (core framework)
- `Magento_Catalog` cần `Magento_Eav` (Entity-Attribute-Value system)
- Nếu thiếu dependencies, Composer sẽ báo lỗi khi install

### Module Sequence

Module sequence được khai báo trong `etc/module.xml`:

```xml
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
        xsi:noNamespaceSchemaLocation="urn:magento:framework:Module/etc/module.xsd">
    <module name="Magento_Catalog">
        <sequence>
            <module name="Magento_Eav"/>
            <module name="Magento_Store"/>
            <module name="Magento_Customer"/>
        </sequence>
    </module>
</config>
```

**Chức năng:**
- **Load order**: Đảm bảo modules được load theo thứ tự đúng
- **Initialization order**: Modules trong sequence được khởi tạo trước
- **Config merging**: Config files được merge theo thứ tự sequence

**Tại sao cần sequence?**
- Module A có thể cần config từ Module B đã được load
- Event observers cần modules được load trước
- DI configuration có thể depend on other modules

**Ví dụ:**
- `Magento_Catalog` cần `Magento_Eav` load trước vì Catalog sử dụng EAV system
- `Magento_Catalog` cần `Magento_Store` load trước vì cần store configuration

### Sự Khác Biệt Giữa Composer Dependencies và Module Sequence

| Aspect | Composer Dependencies | Module Sequence |
|--------|----------------------|-----------------|
| **Mục đích** | Quản lý package versions | Điều khiển load order |
| **Khi nào check** | Khi `composer install` | Khi Magento bootstrap |
| **Ảnh hưởng** | Package installation | Module initialization |
| **Bắt buộc** | Phải có package | Chỉ cần module tồn tại |
| **Ví dụ** | `magento/framework` package | `Magento_Eav` module |

## Package Types

Magento 2 định nghĩa 6 loại package types để phân loại các components khác nhau. Mỗi type có mục đích và cách xử lý riêng.

| Type | Purpose | Example | Giải Thích |
|------|---------|---------|------------|
| `magento2-module` | Business logic modules | `Magento_Catalog`, `Magento_Sales` | Chứa business logic, models, controllers, views. Đây là loại phổ biến nhất. |
| `magento2-library` | Shared libraries | `magento/framework` | Chứa code dùng chung, không phụ thuộc vào business logic cụ thể. |
| `magento2-theme` | Visual themes | `magento/theme-frontend-luma` | Định nghĩa giao diện frontend hoặc admin. Chứa templates, CSS, JS. |
| `magento2-language` | Translation packages | `magento/language-en_us` | Chứa file dịch (CSV) cho các ngôn ngữ khác nhau. |
| `magento2-component` | UI components | JavaScript libraries | Các component UI có thể tái sử dụng. |
| `metapackage` | Bundle packages | `magento/product-community-edition` | Package tổng hợp, không chứa code mà chỉ bundle các packages khác. |

### Giải Thích Chi Tiết

#### magento2-module
- **Mục đích**: Chứa business logic cho một tính năng cụ thể
- **Vị trí**: `app/code/Magento/[ModuleName]/` hoặc `vendor/magento/module-[name]/`
- **Ví dụ**: `Magento_Catalog` quản lý products, `Magento_Sales` quản lý orders
- **Đặc điểm**: Có thể có models, controllers, blocks, views, config files

#### magento2-library
- **Mục đích**: Code dùng chung, không gắn với business logic cụ thể
- **Vị trí**: `lib/internal/Magento/Framework/` hoặc `vendor/magento/framework-*/`
- **Ví dụ**: `magento/framework` chứa core classes như `ObjectManager`, `EventManager`
- **Đặc điểm**: Các modules khác depend on libraries, không phụ thuộc ngược lại

#### magento2-theme
- **Mục đích**: Định nghĩa giao diện người dùng
- **Vị trí**: `app/design/frontend/[Vendor]/[theme]/` hoặc `vendor/magento/theme-*/`
- **Ví dụ**: `magento/theme-frontend-luma` là theme mặc định của Magento 2
- **Đặc điểm**: Override templates, CSS, JS từ parent theme hoặc modules

#### magento2-language
- **Mục đích**: Cung cấp translations cho các ngôn ngữ
- **Vị trí**: `app/i18n/[Vendor]/[language]/` hoặc `vendor/magento/language-*/`
- **Ví dụ**: `magento/language-en_us` cho tiếng Anh Mỹ
- **Đặc điểm**: Chứa file CSV với cặp key-value cho translations

## Autoloading Mechanism

Magento 2 sử dụng PSR-4 autoloading để map namespaces đến directories. Điều này cho phép Magento tự động load classes khi cần.

### PSR-4 Autoloading

```mermaid
graph LR
    Namespace["Namespace<br/>Magento\\Catalog\\Model\\Product"]
    PSR4Mapping["PSR-4 Mapping<br/>Magento\\Catalog\\ → app/code/Magento/Catalog/"]
    FilePath["File Path<br/>app/code/Magento/Catalog/Model/Product.php"]
    
    Namespace --> PSR4Mapping
    PSR4Mapping --> FilePath
```

**Cách hoạt động:**
1. Khi code gọi `new \Magento\Catalog\Model\Product()`
2. Autoloader tìm namespace `Magento\Catalog\`
3. Map đến directory `app/code/Magento/Catalog/`
4. Tìm file `Model/Product.php` trong directory đó
5. Load file và tạo instance

**Cấu hình trong composer.json:**
```json
{
    "autoload": {
        "psr-4": {
            "Magento\\Framework\\": "lib/internal/Magento/Framework/",
            "Magento\\": "app/code/Magento/"
        }
    }
}
```

### Generated Code

Magento tự động generate các classes trong `generated/code/`:
- **Interceptors**: Classes với plugin chains
- **Proxies**: Lazy-loading proxies
- **Factories**: Auto-generated factory classes

**Ví dụ:**
- `generated/code/Magento/Catalog/Model/Product/Interceptor.php` - Class với plugins
- `generated/code/Magento/Catalog/Model/ProductFactory.php` - Factory để tạo Product instances

## Use Cases Thực Tế

### Tạo Module Mới

**Bước 1: Tạo cấu trúc thư mục**
```bash
app/code/Vendor/MyModule/
├── etc/
│   ├── module.xml
│   └── di.xml
├── registration.php
└── composer.json
```

**Bước 2: Tạo registration.php**
```php
<?php
use Magento\Framework\Component\ComponentRegistrar;

ComponentRegistrar::register(
    ComponentRegistrar::MODULE,
    'Vendor_MyModule',
    __DIR__
);
```

**Bước 3: Tạo etc/module.xml**
```xml
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
        xsi:noNamespaceSchemaLocation="urn:magento:framework:Module/etc/module.xsd">
    <module name="Vendor_MyModule">
        <sequence>
            <module name="Magento_Framework"/>
        </sequence>
    </module>
</config>
```

**Bước 4: Enable module**
```bash
bin/magento module:enable Vendor_MyModule
bin/magento setup:upgrade
```

### Tìm Hiểu Module Dependencies

Để xem module nào depend on module khác:
```bash
# Xem tất cả modules
bin/magento module:status

# Xem dependencies của một module
composer show magento/module-catalog
```

## Best Practices

1. **Đặt tên module rõ ràng**: Sử dụng prefix Vendor và tên mô tả
2. **Khai báo dependencies đầy đủ**: Cả Composer và Module sequence
3. **Tuân thủ cấu trúc chuẩn**: Giúp Magento tự động nhận diện
4. **Version management**: Sử dụng semantic versioning trong composer.json
5. **Documentation**: Thêm README.md trong module để giải thích chức năng

## Troubleshooting

### Module không được nhận diện
- Kiểm tra `registration.php` có đúng format không
- Chạy `composer dump-autoload`
- Kiểm tra `app/etc/config.php` có module không

### Dependencies conflicts
- Chạy `composer update` để resolve
- Kiểm tra version constraints trong composer.json
- Xem `composer.lock` để biết versions đã install

## Hình Ảnh và Tài Nguyên

![Magento 2 Maintainers](https://raw.githubusercontent.com/wiki/magento/magento2/images/maintainers.png)

*Hình ảnh từ [Magento 2 GitHub Repository](https://github.com/magento/magento2)*

## Tài Liệu Tham Khảo

- [Module System Documentation](https://github.com/magento/magento2)
- [Composer Documentation](https://getcomposer.org/doc/)
- [Magento 2 Repository](https://github.com/magento/magento2)
- [PSR-4 Autoloading Standard](https://www.php-fig.org/psr/psr-4/)

