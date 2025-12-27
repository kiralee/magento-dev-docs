# Dependency Injection and Plugin System

## Overview

Magento 2 uses Dependency Injection (DI) as the core pattern for managing object creation and dependencies. The DI system is configured through `di.xml` files and compiled into optimized metadata.

## DI System Architecture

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

The plugin system allows intercepting method calls without modifying core code:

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

### Before Plugin

```php
public function beforeMethodName(
    \Subject\Type $subject,
    $arg1,
    $arg2
) {
    // Can modify arguments
    return [$modifiedArg1, $modifiedArg2];
}
```

### Around Plugin

```php
public function aroundMethodName(
    \Subject\Type $subject,
    \Closure $proceed,
    $arg1,
    $arg2
) {
    // Code before original method
    $result = $proceed($arg1, $arg2);
    // Code after original method
    return $modifiedResult;
}
```

### After Plugin

```php
public function afterMethodName(
    \Subject\Type $subject,
    $result,
    $arg1,
    $arg2
) {
    // Can modify result
    return $modifiedResult;
}
```

## DI Configuration

### Preferences

Map interface to implementation:

```xml
<preference for="Magento\Store\Model\StoreManagerInterface" 
            type="Magento\Store\Model\StoreManager" />
```

### Type Configuration

Configure constructor arguments:

```xml
<type name="Magento\Store\Model\Store">
    <arguments>
        <argument name="currencyInstalled" xsi:type="string">system/currency/installed</argument>
    </arguments>
</type>
```

### Plugin Configuration

```xml
<type name="Magento\Framework\App\Response\Http">
    <plugin name="response-http-page-cache" 
            type="Magento\PageCache\Model\App\Response\HttpPlugin" 
            sortOrder="100"/>
</type>
```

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

Magento supports multiple application scopes with different DI configurations:

| Scope | Configuration Path | Purpose |
|-------|-------------------|---------|
| `global` | `app/etc/di.xml`, `Module/etc/di.xml` | Base configuration |
| `frontend` | `Module/etc/frontend/di.xml` | Storefront-specific |
| `adminhtml` | `Module/etc/adminhtml/di.xml` | Admin panel-specific |
| `webapi_rest` | `Module/etc/webapi_rest/di.xml` | REST API-specific |
| `crontab` | `Module/etc/crontab/di.xml` | Cron job-specific |

## References

- [Dependency Injection Documentation](https://github.com/magento/magento2)
- [Plugin System Best Practices](https://github.com/magento/magento2)

