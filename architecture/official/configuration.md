# Configuration System - Magento 2 Official Architecture

## 📋 Tổng Quan

Configuration system manages application settings với support cho different scopes: default, websites, và stores.

**Nguồn chính thức**: 
- [Magento DevDocs - Configuration](https://devdocs.magento.com/guides/v2.4/config-guide/prod/config-reference-configphp.html)

## ⚙️ Configuration Scopes

### Scopes

| Scope | Level | Inheritance |
|-------|-------|-------------|
| **Default** | Global | Base configuration |
| **Website** | Website | Inherits from Default |
| **Store** | Store | Inherits from Website |
| **Store View** | Store View | Inherits from Store |

### Configuration Files

- **config.php**: Production configuration
- **env.php**: Environment-specific configuration
- **system.xml**: Admin configuration UI

---

**Nguồn tham khảo chính thức**:
- [Magento DevDocs - Configuration](https://devdocs.magento.com/guides/v2.4/config-guide/prod/config-reference-configphp.html)

