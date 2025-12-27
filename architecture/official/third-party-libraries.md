# Third-Party Libraries - Magento 2 Official Architecture

## 📋 Tổng Quan

Magento depends on một set của external libraries được manage qua Composer. Document này mô tả các third-party libraries được sử dụng trong Magento 2 và cách chúng được integrate.

**Nguồn chính thức**: 
- [Adobe Developer - Third-Party Libraries](https://developer.adobe.com/commerce/php/architecture/modules/libraries/)

## 📦 Composer-Managed Libraries

### Location

Third-party libraries được install trong `vendor/` directory:

```
vendor/
├── magento/
│   └── framework/          # Magento Framework
├── zendframework/          # Zend Framework
├── symfony/                # Symfony Components
└── [other packages]/       # Other dependencies
```

### Key Libraries

#### Zend Framework

Zend Framework components được sử dụng cho:

- **HTTP Handling**: Request/Response
- **SOAP**: SOAP API implementation
- **Database**: Database abstraction
- **Validation**: Data validation

#### Symfony Components

Symfony components được sử dụng cho:

- **Console**: CLI commands
- **YAML**: Configuration parsing
- **Process**: Process execution
- **Filesystem**: File operations

### Composer Configuration

Libraries được define trong `composer.json`:

```json
{
    "require": {
        "magento/framework": "*",
        "zendframework/zend-db": "*",
        "symfony/console": "*"
    }
}
```

## 📚 Non-Composer Libraries

### Location

Một số libraries không được load bởi Composer, reside trong `lib/`:

```
lib/
├── internal/               # PHP libraries
│   └── Magento/           # Magento internal libraries
└── web/                    # Web-accessible files
    ├── js/                # JavaScript libraries
    └── css/               # CSS/LESS files
```

### JavaScript Libraries

JavaScript libraries trong `lib/web/js/`:

- **jQuery**: DOM manipulation
- **Knockout.js**: MVVM framework
- **RequireJS**: Module loader
- **Magento-specific**: Custom JavaScript

### PHP Libraries

PHP libraries trong `lib/internal/`:

- **Magento Framework**: Core framework code
- **Non-PHP Components**: JavaScript, LESS/CSS

## 🔧 Adding External Libraries

### For Third-Party Integrations

Khi integrate với third-party applications, có thể cần additional libraries:

#### API Wrappers

Simple wrappers cho third-party APIs:

```php
// Example: Payment gateway wrapper
namespace Vendor\Module\Lib;

class PaymentGateway
{
    public function processPayment($data) {
        // Third-party API integration
    }
}
```

#### Full Frameworks

Entire frameworks cho complex integrations:

```json
{
    "require": {
        "vendor/third-party-sdk": "^1.0"
    }
}
```

## 🎯 Best Practices

### 1. Use Composer

Always use Composer cho dependency management:

```bash
composer require vendor/package
```

### 2. Version Locking

Lock versions trong `composer.lock`:

- **Consistency**: Ensure consistent environments
- **Reproducibility**: Reproduce exact versions

### 3. Security Updates

Regularly update libraries:

```bash
composer update
```

### 4. Audit Dependencies

Regularly audit dependencies cho security vulnerabilities:

```bash
composer audit
```

## 📊 Library Management

### Composer Commands

```bash
# Install dependencies
composer install

# Update dependencies
composer update

# Show installed packages
composer show

# Check for outdated packages
composer outdated
```

### Dependency Resolution

Composer automatically resolves dependencies:

- **Version Constraints**: Respects version constraints
- **Conflict Resolution**: Resolves conflicts
- **Autoloading**: Generates autoloader

## 📚 Related Topics

- [Module System](./module-system.md)
- [Framework Components](./framework.md)
- [Dependency Injection](./dependency-injection.md)

---

**Nguồn tham khảo chính thức**:
- [Adobe Developer - Third-Party Libraries](https://developer.adobe.com/commerce/php/architecture/modules/libraries/)
- [Composer Documentation](https://getcomposer.org/doc/)

