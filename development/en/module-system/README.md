# Module System and Composer Architecture

## Overview

Magento 2 uses Composer as the foundation for dependency management and the module system to organize code into independent modules. Each module is a separate Composer package with a standard structure.

## Module System Architecture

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

## Module Structure

Each module in Magento 2 follows a standard structure:

```
app/code/Magento/[ModuleName]/
├── Api/                          # Service contracts (interfaces)
├── Block/                        # View models
├── Controller/                   # HTTP controllers
├── etc/                          # Configuration files
│   ├── di.xml                   # Dependency injection
│   ├── module.xml               # Module declaration
│   └── db_schema.xml            # Database schema
├── Model/                        # Business logic
├── view/                         # Frontend assets
├── composer.json                 # Module dependencies
└── registration.php              # Module registration
```

## Module Registration Flow

```mermaid
sequenceDiagram
    participant Composer as Composer Install
    participant Autoloader as Autoloader
    participant Registration as registration.php
    participant Registrar as ComponentRegistrar
    participant Config as config.php
    
    Composer->>Autoloader: Install packages
    Autoloader->>Registration: Include registration.php
    Registration->>Registrar: ComponentRegistrar::register()
    Registrar->>Registrar: Store module info
    Registrar->>Config: Update enabled modules
    Config->>Config: Module ready for use
```

## Module Dependencies

Modules can declare dependencies in both `composer.json` and `module.xml`:

### Composer Dependencies

```json
{
    "name": "magento/module-catalog",
    "require": {
        "magento/framework": "*",
        "magento/module-eav": "*"
    }
}
```

### Module Sequence

```xml
<config>
    <module name="Magento_Catalog">
        <sequence>
            <module name="Magento_Eav"/>
            <module name="Magento_Store"/>
        </sequence>
    </module>
</config>
```

## Package Types

| Type | Purpose | Example |
|------|---------|---------|
| `magento2-module` | Business logic modules | `Magento_Catalog`, `Magento_Sales` |
| `magento2-library` | Shared libraries | `magento/framework` |
| `magento2-theme` | Visual themes | Theme packages |
| `magento2-language` | Translation packages | `magento/language-en_us` |

## References

- [Module System Documentation](https://github.com/magento/magento2)
- [Composer Documentation](https://getcomposer.org/doc/)

