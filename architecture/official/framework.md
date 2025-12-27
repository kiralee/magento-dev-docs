# Framework Components - Magento 2 Official Architecture

## 📋 Tổng Quan

Magento Framework là foundation của Magento 2 application. Framework controls how application components interact, including request flow, routing, indexing, caching, và exception handling. Framework provides services giúp giảm effort khi tạo modules chứa business logic.

**Nguồn chính thức**: 
- [Adobe Developer - Framework](https://developer.adobe.com/commerce/php/architecture/framework/)

## 🏗️ Framework Structure

### Directory Structure

```
vendor/magento/framework/     # PHP libraries
lib/internal/                  # Non-PHP components (JS, CSS)
lib/web/                      # Web-accessible files (JS, CSS)
```

### Key Namespaces

| Namespace | Purpose |
|-----------|---------|
| `Magento\Framework\App` | Application bootstrap, routing, deployment context |
| `Magento\Framework\Model` | Base Model classes |
| `Magento\Framework\View` | Page rendering, layouts |
| `Magento\Framework\Controller` | Controller base classes |
| `Magento\Framework\DataObject` | Standard data storage |
| `Magento\Framework\ObjectManager` | Dependency injection |
| `Magento\Framework\Api` | Extension attributes, extensible objects |
| `Magento\Framework\Config` | Configuration readers |
| `Magento\Framework\Filesystem` | File system operations |
| `Magento\Framework\HTTP` | HTTP request/response |
| `Magento\Framework\Session` | Session management |
| `Magento\Framework\Event` | Event system |
| `Magento\Framework\Exception` | Exception handling |
| `Magento\Framework\Validator` | Data validation |

## 🔧 Key Framework Components

### 1. Application Bootstrap

`Magento\Framework\App` chứa code bootstrap application:

- **Bootstrap**: Application initialization
- **Routing**: Request routing
- **Deployment Context**: Database config, languages, caching

### 2. Model Framework

`Magento\Framework\Model` provides base classes:

- **AbstractModel**: Base model class
- **AbstractResource**: Base resource model
- **AbstractCollection**: Base collection class

### 3. View Framework

`Magento\Framework\View` handles rendering:

- **Layout**: Layout XML processing
- **Templates**: Template rendering
- **Blocks**: Block system

### 4. Controller Framework

`Magento\Framework\Controller` provides controller base classes:

- **Action**: Base action class
- **ResultInterface**: Result types (JSON, redirect, etc.)

### 5. Object Manager

`Magento\Framework\ObjectManager` là DI container:

- **Dependency Resolution**: Automatic dependency injection
- **Object Creation**: Factory pattern support
- **Lifecycle Management**: Singleton, prototype

---

**Nguồn tham khảo chính thức**:
- [Adobe Developer - Framework](https://developer.adobe.com/commerce/php/architecture/framework/)

