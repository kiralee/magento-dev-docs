# Magento 2 Overview

## Tổng Quan

Tài liệu này cung cấp một cái nhìn tổng quan về kiến trúc của Magento 2, giải thích cách các hệ thống con chính hoạt động cùng nhau để cung cấp chức năng thương mại điện tử. Tài liệu bao gồm các mẫu kiến trúc nền tảng, hệ thống module, quản lý phụ thuộc, và mối quan hệ giữa các thành phần core.

**Nguồn tham khảo:** [DeepWiki - Magento 2 Overview](https://deepwiki.com/magento/magento2/1-magento-2-overview)

## Magento 2 là gì?

Magento 2 là một nền tảng thương mại điện tử mã nguồn mở được xây dựng trên PHP, cung cấp kiến trúc modular và có thể mở rộng để xây dựng các cửa hàng trực tuyến. Dự án được định nghĩa trong `composer.json` như `magento/magento2ce` (Community Edition) với loại dự án và giấy phép kép OSL-3.0/AFL-3.0.

### Các Nguyên Tắc Core

Nền tảng được thiết kế xung quanh một số nguyên tắc cốt lõi:

- **Modularity (Tính Module)**: Tất cả chức năng được tổ chức thành các module riêng biệt được đăng ký qua Composer
- **Extensibility (Khả Năng Mở Rộng)**: Plugins và dependency injection cho phép sửa đổi mà không cần thay đổi core
- **Service Contracts**: GraphQL và REST APIs expose business logic như các hợp đồng đã được version
- **Separation of Concerns (Tách Biệt Mối Quan Tâm)**: Ranh giới rõ ràng giữa presentation, business logic, và data layers

## Kiến Trúc Hệ Thống - Các Layers

Magento 2 tuân theo mẫu kiến trúc phân lớp (layered architecture pattern) trong đó mỗi layer có trách nhiệm cụ thể và giao tiếp thông qua các interface được định nghĩa rõ ràng.

```mermaid
graph TB
    subgraph "Presentation Layer"
        PWA["PWA / Headless Clients<br/>React, Vue, etc."]
        Storefront["PHP Storefront<br/>Theme Templates<br/>Layout XML"]
        AdminUI["Admin Interface<br/>Magento_Backend<br/>Magento_Ui"]
    end
    
    subgraph "API Layer"
        GraphQL["GraphQL Endpoint<br/>/graphql<br/>webonyx/graphql-php"]
        REST["REST API<br/>Magento_Webapi"]
        SOAP["SOAP API<br/>laminas/laminas-soap"]
    end
    
    subgraph "Service Layer"
        Repositories["Repository Interfaces<br/>*RepositoryInterface<br/>Service Contracts"]
        Management["Management Interfaces<br/>*ManagementInterface<br/>Business Operations"]
    end
    
    subgraph "Business Logic Layer"
        Modules["Domain Modules<br/>Magento_Catalog<br/>Magento_Sales<br/>Magento_Quote"]
        Models["Model Layer<br/>AbstractModel<br/>Business Entities"]
    end
    
    subgraph "Data Access Layer"
        Resources["Resource Models<br/>AbstractDb<br/>CRUD Operations"]
        Collections["Collections<br/>AbstractCollection<br/>Entity Sets"]
        Search["Search Framework<br/>SearchCriteriaInterface"]
    end
    
    subgraph "Infrastructure Layer"
        Framework["Magento Framework<br/>magento/framework<br/>Core Libraries"]
        ORM["Database Abstraction<br/>magento/zend-db<br/>Connection Adapter"]
        Cache["Cache System<br/>colinmollenhour/cache-backend-redis"]
        MessageQueue["Message Queue<br/>magento/framework-message-queue"]
    end
    
    subgraph "External Systems"
        MySQL[("MySQL/MariaDB<br/>ext-pdo_mysql")]
        Elasticsearch[("Search Engine<br/>Elasticsearch 8<br/>OpenSearch")]
        Redis[("Redis Cache<br/>Session Storage")]
    end
    
    PWA --> GraphQL
    Storefront --> Modules
    AdminUI --> Modules
    
    GraphQL --> Repositories
    REST --> Repositories
    SOAP --> Repositories
    
    Repositories --> Modules
    Management --> Modules
    
    Modules --> Models
    Models --> Resources
    Resources --> Collections
    Resources --> Search
    
    Collections --> ORM
    Resources --> ORM
    Search --> ORM
    
    Framework --> ORM
    Framework --> Cache
    Framework --> MessageQueue
    
    ORM --> MySQL
    Search --> Elasticsearch
    Cache --> Redis
```

### Giải Thích Các Layers

#### 1. Presentation Layer (Lớp Hiển Thị)
Xử lý việc render giao diện người dùng. PHP storefront sử dụng layout XML và PHTML templates. Admin interface được xây dựng với các component `Magento_Ui`. Các implementation hiện đại thường sử dụng PWA frontends tiêu thụ GraphQL.

#### 2. API Layer (Lớp API)
Expose chức năng cho các client bên ngoài. GraphQL được implement bằng `webonyx/graphql-php` tại endpoint `/graphql`. REST và SOAP APIs sử dụng service contracts được định nghĩa trong các class `*RepositoryInterface` và `*ManagementInterface`.

#### 3. Service Layer (Lớp Dịch Vụ)
Định nghĩa service contracts cung cấp stable APIs cho các business operations. Các interface này đảm bảo backward compatibility qua các phiên bản.

#### 4. Business Logic Layer (Lớp Logic Nghiệp Vụ)
Chứa logic cụ thể theo domain được tổ chức thành các module. Các module core bao gồm `Magento_Catalog` (sản phẩm), `Magento_Sales` (đơn hàng), và `Magento_Quote` (giỏ hàng).

#### 5. Data Access Layer (Lớp Truy Cập Dữ Liệu)
Cung cấp database abstraction thông qua Resource Models, Collections, và Search Framework. Sử dụng `SearchCriteriaInterface` cho các truy vấn phức tạp.

#### 6. Infrastructure Layer (Lớp Hạ Tầng)
Core framework services bao gồm `magento/framework`, database abstraction qua `magento/zend-db`, caching backends, và asynchronous message queuing.

## Hệ Thống Module Dựa Trên Composer

Magento 2 sử dụng Composer làm nền tảng quản lý phụ thuộc. File root `composer.json` định nghĩa tất cả các phụ thuộc hệ thống và mối quan hệ module.

```mermaid
graph TB
    RootComposer["composer.json<br/>Root Package<br/>type: project"]
    
    subgraph "Framework Dependencies"
        MagentoFramework["magento/framework<br/>type: magento2-library<br/>Core Framework"]
        FrameworkAMQP["magento/framework-amqp<br/>Message Queue Support"]
        FrameworkBulk["magento/framework-bulk<br/>Bulk Operations"]
        FrameworkMQ["magento/framework-message-queue<br/>Queue Infrastructure"]
    end
    
    subgraph "Module Types"
        ModuleType["type: magento2-module<br/>Business Logic Modules"]
        ThemeType["type: magento2-theme<br/>Visual Themes"]
        LanguageType["type: magento2-language<br/>Translation Packs"]
        LibraryType["type: magento2-library<br/>Shared Libraries"]
    end
    
    subgraph "Example Core Modules"
        Catalog["magento/module-catalog<br/>Product Management"]
        Sales["magento/module-sales<br/>Order Management"]
        Quote["magento/module-quote<br/>Cart Management"]
        GraphQL["magento/module-graph-ql<br/>GraphQL Core"]
    end
    
    subgraph "Module Registration"
        ComponentRegistrar["Magento\\Framework\\Component\\ComponentRegistrar<br/>Registration Service"]
        RegistrationPHP["registration.php<br/>Per-Module Registration"]
        ModulesConfig["app/etc/config.php<br/>Enabled Modules List"]
    end
    
    subgraph "Autoloading"
        PSR4["PSR-4 Autoloading<br/>Magento\\Module\\"]
        GeneratedCode["generated/code/<br/>Generated Classes"]
    end
    
    RootComposer --> MagentoFramework
    RootComposer --> FrameworkAMQP
    RootComposer --> FrameworkBulk
    RootComposer --> FrameworkMQ
    
    MagentoFramework --> ModuleType
    
    ModuleType --> Catalog
    ModuleType --> Sales
    ModuleType --> Quote
    ModuleType --> GraphQL
    
    Catalog --> RegistrationPHP
    Sales --> RegistrationPHP
    Quote --> RegistrationPHP
    GraphQL --> RegistrationPHP
    
    RegistrationPHP --> ComponentRegistrar
    ComponentRegistrar --> ModulesConfig
    
    RootComposer --> PSR4
    PSR4 --> GeneratedCode
```

### Các Loại Package

| Type | Mô Tả | Ví Dụ |
|------|-------|-------|
| `magento2-module` | Module logic nghiệp vụ | `Magento_Catalog`, `Magento_Sales` |
| `magento2-library` | Shared libraries và frameworks | `magento/framework` |
| `magento2-theme` | Themes cho frontend/admin | Theme packages |
| `magento2-language` | Translation packages | `magento/language-en_us` |
| `metapackage` | Meta-packages bundling dependencies | Edition packages |

### Quy Trình Đăng Ký Module

1. Composer cài đặt packages và tạo autoload files dựa trên `composer.json`
2. Mỗi module chứa một `registration.php` gọi `ComponentRegistrar::register()`
3. Class `ComponentRegistrar` duy trì một registry của tất cả components
4. Module enablement được kiểm soát qua `app/etc/config.php` hoặc `setup/config/modules.config.php`
5. PSR-4 autoloading maps namespaces như `Magento\Framework\` đến `lib/internal/Magento/Framework/`

## Dependency Injection và Object Lifecycle

Magento 2 sử dụng dependency injection (DI) như mẫu thiết kế cốt lõi để quản lý việc tạo object và dependencies. DI container được cấu hình thông qua các file `di.xml` trong mỗi module.

```mermaid
graph TB
    subgraph "Configuration Phase"
        DIXmlGlobal["app/etc/di.xml<br/>Global Configuration"]
        DIXmlModule["Module/etc/di.xml<br/>Module-Specific DI"]
        DIXmlArea["Module/etc/frontend/di.xml<br/>Area-Specific DI"]
    end
    
    subgraph "Compilation Phase"
        ConfigReader["Magento\\Framework\\ObjectManager\\ConfigInterface<br/>Config Reader"]
        ConfigCompiler["Config Compiler<br/>Merges All di.xml"]
        GeneratedConfig["generated/metadata/<br/>global.php, frontend.php, etc."]
    end
    
    subgraph "Runtime - Object Manager"
        ObjectManager["Magento\\Framework\\ObjectManagerInterface<br/>DI Container"]
        Factory["Factory Classes<br/>Auto-generated *Factory"]
        InterceptorFactory["Interceptor Factory<br/>Plugin Proxy Generation"]
    end
    
    subgraph "DI Configuration Types"
        Preferences["Preferences<br/>Interface → Implementation"]
        TypeConfig["Type Configuration<br/>Constructor Arguments"]
        VirtualTypes["Virtual Types<br/>Configured Variants"]
        Plugins["Plugins<br/>Before/Around/After Interceptors"]
    end
    
    subgraph "Generated Classes"
        Interceptors["Interceptor Classes<br/>*\\Interceptor<br/>Plugin Chain Execution"]
        Proxies["Proxy Classes<br/>*\\Proxy<br/>Lazy Loading"]
        FactoryClasses["Factory Classes<br/>*Factory<br/>Object Creation"]
    end
    
    subgraph "Application Scopes"
        GlobalScope["Global Scope<br/>Base Configuration"]
        FrontendScope["Frontend Scope<br/>Storefront DI"]
        AdminhtmlScope["Adminhtml Scope<br/>Admin DI"]
        WebapiScope["Webapi Scope<br/>API DI"]
    end
    
    DIXmlGlobal --> ConfigCompiler
    DIXmlModule --> ConfigCompiler
    DIXmlArea --> ConfigCompiler
    
    ConfigCompiler --> GeneratedConfig
    GeneratedConfig --> ConfigReader
    
    ConfigReader --> ObjectManager
    ObjectManager --> Factory
    ObjectManager --> InterceptorFactory
    
    Preferences --> ConfigCompiler
    TypeConfig --> ConfigCompiler
    VirtualTypes --> ConfigCompiler
    Plugins --> ConfigCompiler
    
    InterceptorFactory --> Interceptors
    InterceptorFactory --> Proxies
    Factory --> FactoryClasses
    
    GlobalScope -.-> GeneratedConfig
    FrontendScope -.-> GeneratedConfig
    AdminhtmlScope -.-> GeneratedConfig
    WebapiScope -.-> GeneratedConfig
```

### Các Thành Phần DI Container

1. **ObjectManager** (`Magento\Framework\ObjectManagerInterface`): DI container trung tâm tạo và quản lý các instance object
2. **Preferences**: Map interfaces đến concrete implementations (ví dụ: `ProductRepositoryInterface` → `ProductRepository`)
3. **Virtual Types**: Tạo các biến thể cấu hình của các class hiện có mà không cần tạo PHP class mới
4. **Plugins**: Aspect-oriented programming thông qua before/around/after method interceptors
5. **Factories**: Các class tự động tạo (ví dụ: `ProductFactory`) để tạo instances

### Quy Trình Compilation

Hệ thống DI compile cấu hình thành các PHP arrays được tối ưu hóa lưu trong `generated/metadata/`. Điều này xảy ra trong `setup:di:compile` và bao gồm:
- Merge tất cả các file `di.xml` qua các module và scopes
- Generate interceptor classes cho các class có plugins
- Tạo factory và proxy classes
- Validate circular dependencies

## Technology Stack và Dependencies

Magento 2 yêu cầu các phiên bản PHP cụ thể và extensions, cộng với nhiều packages bên thứ ba được quản lý qua Composer.

### Yêu Cầu PHP

Từ `composer.json`: `"php": "~8.2.0||~8.3.0||~8.4.0"`

### PHP Extensions Bắt Buộc

- `ext-bcmath`: Toán học độ chính xác tùy ý
- `ext-ctype`: Kiểm tra loại ký tự
- `ext-curl`: HTTP client operations
- `ext-dom`: XML DOM manipulation
- `ext-gd`: Xử lý hình ảnh
- `ext-hash`: Hashing algorithms
- `ext-iconv`: Chuyển đổi character encoding
- `ext-intl`: Internationalization
- `ext-mbstring`: Multibyte string handling
- `ext-openssl`: Cryptographic operations
- `ext-pdo_mysql`: MySQL database driver
- `ext-simplexml`: XML parsing
- `ext-soap`: SOAP protocol support
- `ext-sodium`: Modern cryptography
- `ext-xsl`: XSL transformations
- `ext-zip`: Archive handling

### Core Third-Party Dependencies

| Package | Mục Đích | Version Constraint |
|---------|---------|-------------------|
| `composer/composer` | Dependency management | `^2.0, !=2.2.16` |
| `elasticsearch/elasticsearch` | Search engine client | `^8.15` |
| `opensearch-project/opensearch-php` | Alternative search engine | `^2.3` |
| `webonyx/graphql-php` | GraphQL implementation | `^15.0` |
| `guzzlehttp/guzzle` | HTTP client | `^7.5` |
| `monolog/monolog` | Logging framework | `^3.6` |
| `symfony/console` | CLI framework | `^6.4` |
| `ramsey/uuid` | UUID generation | `^4.2` |
| `colinmollenhour/cache-backend-redis` | Redis cache backend | `^1.16` |

### Database

Magento 2 yêu cầu MySQL 8.0+ hoặc MariaDB 10.4+ tương thích, được truy cập qua PDO extension. Database abstraction layer sử dụng `magento/zend-db` version `^1.16` (forked từ Zend Framework 1).

## Data Flow Architecture

Dữ liệu chảy qua Magento 2 thông qua một mẫu Model-Resource-Collection có cấu trúc với các lớp bổ sung cho search, indexing, và bulk operations.

```mermaid
graph TB
    subgraph "Entry Points"
        GraphQLResolvers["GraphQL Resolvers<br/>Field-Level Data Fetching"]
        Controllers["Controllers<br/>HTTP Request Handlers"]
        CLI["CLI Commands<br/>Console Operations"]
        Cron["Cron Jobs<br/>Scheduled Tasks"]
    end
    
    subgraph "Service Contracts"
        Repository["Repository<br/>*RepositoryInterface<br/>getById, save, delete"]
        Management["Management<br/>*ManagementInterface<br/>Business Operations"]
        SearchCriteria["SearchCriteriaInterface<br/>Query Builder"]
    end
    
    subgraph "Model Layer"
        AbstractModel["Magento\\Framework\\Model\\AbstractModel<br/>Business Entity<br/>Events: before_save, after_save"]
        ResourceModel["Magento\\Framework\\Model\\ResourceModel\\Db\\AbstractDb<br/>CRUD Operations<br/>Transaction Management"]
        Collection["Magento\\Framework\\Model\\ResourceModel\\Db\\Collection\\AbstractCollection<br/>Entity Sets<br/>Filtering, Sorting, Pagination"]
    end
    
    subgraph "Search & Indexing"
        SearchEngine["Search Engine<br/>Elasticsearch/OpenSearch<br/>Product Catalog Search"]
        Indexers["Indexers<br/>Price, Stock, Category<br/>Mview Changelog"]
        IndexTables[("Index Tables<br/>Optimized Query Tables<br/>catalog_product_index_*")]
    end
    
    subgraph "Database"
        ConnectionAdapter["Magento\\Framework\\DB\\Adapter\\AdapterInterface<br/>MySQL/MariaDB Driver"]
        EntityTables[("Entity Tables<br/>EAV Structure<br/>catalog_product_entity")]
        FlatTables[("Flat Tables<br/>Denormalized Data<br/>catalog_category_flat")]
    end
    
    subgraph "Bulk Operations"
        ImportExport["Magento_CatalogImportExport<br/>CSV Product Import/Export"]
        BulkFramework["magento/framework-bulk<br/>Async Bulk Operations"]
        MessageQueue["magento/framework-message-queue<br/>RabbitMQ/MySQL Queue"]
    end
    
    GraphQLResolvers --> Repository
    Controllers --> Repository
    CLI --> Repository
    Cron --> Management
    
    Repository --> SearchCriteria
    Repository --> AbstractModel
    Management --> AbstractModel
    
    SearchCriteria --> Collection
    AbstractModel --> ResourceModel
    ResourceModel --> Collection
    
    Collection --> ConnectionAdapter
    ResourceModel --> ConnectionAdapter
    
    SearchEngine --> IndexTables
    Indexers --> IndexTables
    ResourceModel --> Indexers
    
    ConnectionAdapter --> EntityTables
    ConnectionAdapter --> FlatTables
    IndexTables --> ConnectionAdapter
    
    ImportExport --> BulkFramework
    ImportExport --> ResourceModel
    BulkFramework --> MessageQueue
```

### Data Access Patterns

1. **Repository Pattern**: Service contract implementations (`*RepositoryInterface`) cung cấp stable APIs cho entity CRUD operations
2. **Search Criteria**: `SearchCriteriaInterface` với filters và sort orders cho phép các truy vấn phức tạp mà không cần kiến thức SQL
3. **Model Events**: `AbstractModel` fire events (`before_save`, `after_save`, etc.) cho phép plugins intercept và modify data
4. **Collections**: Cung cấp lazy-loaded, filterable sets của entities với automatic pagination
5. **Indexing**: Mview (Materialized View) tracks database changes qua changelog tables, triggering indexer updates

## GraphQL API Layer

Magento 2 cung cấp một GraphQL API được xây dựng trên `webonyx/graphql-php` expose business functionality cho headless clients.

### GraphQL Module Structure

```mermaid
graph LR
    subgraph "Client Request"
        Client["PWA/Mobile App<br/>POST /graphql<br/>Query/Mutation"]
    end
    
    subgraph "Core GraphQL Infrastructure"
        Endpoint["Magento_GraphQl<br/>Entry Point Controller"]
        SchemaConfig["GraphQL Schema Config<br/>Merged from all modules<br/>graphql.xml files"]
        QueryComplexity["Query Complexity Limiter<br/>Prevents DoS"]
    end
    
    subgraph "Domain Schema Modules"
        CatalogGQL["Magento_CatalogGraphQl<br/>products query<br/>ProductInterface"]
        QuoteGQL["Magento_QuoteGraphQl<br/>cart, addProductsToCart<br/>CartInterface"]
        SalesGQL["Magento_SalesGraphQl<br/>customerOrders query<br/>OrderInterface"]
        CustomerGQL["Magento_CustomerGraphQl<br/>customer query<br/>generateCustomerToken"]
    end
    
    subgraph "Resolvers"
        ProductResolver["Product Resolver<br/>Fetches Product Data"]
        CartResolver["Cart Resolver<br/>Cart Operations"]
        OrderResolver["Order Resolver<br/>Order Data"]
    end
    
    subgraph "Business Services"
        ProductRepo["ProductRepositoryInterface"]
        QuoteRepo["CartRepositoryInterface"]
        OrderRepo["OrderRepositoryInterface"]
    end
    
    Client --> Endpoint
    Endpoint --> SchemaConfig
    Endpoint --> QueryComplexity
    
    SchemaConfig --> CatalogGQL
    SchemaConfig --> QuoteGQL
    SchemaConfig --> SalesGQL
    SchemaConfig --> CustomerGQL
    
    CatalogGQL --> ProductResolver
    QuoteGQL --> CartResolver
    SalesGQL --> OrderResolver
    
    ProductResolver --> ProductRepo
    CartResolver --> QuoteRepo
    OrderResolver --> OrderRepo
```

### Key GraphQL Modules

| Module | Mục Đích | Key Types |
|--------|---------|-----------|
| `Magento_GraphQl` | Core GraphQL infrastructure | Base resolvers, schema stitching |
| `Magento_CatalogGraphQl` | Product catalog queries | `ProductInterface`, `CategoryInterface` |
| `Magento_QuoteGraphQl` | Shopping cart operations | `CartInterface`, `CartItemInterface` |
| `Magento_SalesGraphQl` | Order management | `OrderInterface`, `InvoiceInterface` |
| `Magento_CustomerGraphQl` | Customer authentication | `CustomerToken`, `Customer` |

### Schema Definition

Mỗi GraphQL module định nghĩa schema của nó trong các file `etc/schema.graphqls`. Hệ thống merge tất cả các file schema để tạo một API thống nhất. Type resolution xử lý polymorphic types (ví dụ: các loại sản phẩm khác nhau: Simple, Configurable, Bundle).

## Admin Interface Architecture

Admin interface (`Magento_Backend`) cung cấp cho merchants các công cụ để quản lý sản phẩm, đơn hàng, khách hàng, và cấu hình hệ thống.

### Admin UI Stack

```mermaid
graph TB
    subgraph "Admin Entry Point"
        AdminURL["Admin URL<br/>/admin or custom path<br/>Magento_Backend module"]
        AdminAuth["Admin Authentication<br/>User/Role/ACL System"]
    end
    
    subgraph "UI Components Framework"
        UIComponent["Magento_Ui<br/>UI Component Framework<br/>XML-Based Layout"]
        FormComponent["Form Component<br/>Admin Forms"]
        GridComponent["Listing/Grid Component<br/>Data Tables"]
        ChartComponent["Chart Component<br/>chartjs integration"]
    end
    
    subgraph "Content Editing"
        WYSIWYG["WYSIWYG Editor<br/>TinyMCE (HugeRTE)<br/>hugerte/hugerte.min"]
        WidgetPlugin["Widget Plugin<br/>Insert Widgets<br/>Dynamic Content"]
        VariablePlugin["Variable Plugin<br/>Store Variables<br/>{{config path=...}}"]
        MediaGallery["Media Gallery<br/>Magento_MediaGallery<br/>Image Management"]
    end
    
    subgraph "Backend APIs"
        AdminControllers["Admin Controllers<br/>Magento\\Backend\\App\\Action"]
        MassActions["Mass Actions<br/>Bulk Operations"]
        InlineEdit["Inline Editing<br/>Grid Cell Editing"]
    end
    
    subgraph "JavaScript Framework"
        RequireJS["RequireJS<br/>Module Loading"]
        KnockoutJS["Knockout.js<br/>Data Binding"]
        jQuery["jQuery + jQuery UI<br/>DOM Manipulation"]
        UIRegistry["UI Registry<br/>Component Communication"]
    end
    
    AdminURL --> AdminAuth
    AdminAuth --> UIComponent
    
    UIComponent --> FormComponent
    UIComponent --> GridComponent
    UIComponent --> ChartComponent
    
    FormComponent --> WYSIWYG
    WYSIWYG --> WidgetPlugin
    WYSIWYG --> VariablePlugin
    WYSIWYG --> MediaGallery
    
    FormComponent --> AdminControllers
    GridComponent --> AdminControllers
    GridComponent --> MassActions
    GridComponent --> InlineEdit
    
    UIComponent --> RequireJS
    RequireJS --> KnockoutJS
    RequireJS --> jQuery
    RequireJS --> UIRegistry
```

### WYSIWYG Editor Configuration

Admin sử dụng TinyMCE (aliased as HugeRTE) được cấu hình trong `app/code/Magento/Ui/view/base/requirejs-config.js`:
- Maps `tinymce` đến `hugerte/hugerte.min`
- Cung cấp `wysiwygAdapter` cho Magento integration
- Hỗ trợ widget và variable plugins cho dynamic content insertion

### UI Components

Admin forms và grids được định nghĩa trong các file XML layout (`*_form.xml`, `*_listing.xml`) và sử dụng UI Component framework để render các interface tương tác. Components giao tiếp qua pattern `uiRegistry`.

## Installation và Setup System

Magento 2 bao gồm một hệ thống cài đặt toàn diện xử lý database schema creation, data migration, và module setup.

### Setup Components

```mermaid
graph TB
    subgraph "CLI Setup Commands"
        SetupInstall["bin/magento setup:install<br/>Initial Installation"]
        SetupUpgrade["bin/magento setup:upgrade<br/>Module Updates"]
        SetupDiCompile["bin/magento setup:di:compile<br/>DI Compilation"]
        SetupStaticContent["bin/magento setup:static-content:deploy<br/>Static Asset Deployment"]
    end
    
    subgraph "Schema Management"
        DeclarativeSchema["Declarative Schema<br/>db_schema.xml<br/>Per-Module Schema Definition"]
        WhitelistGen["db_schema_whitelist.json<br/>Backward Compatibility"]
        SchemaUpgrade["Schema Upgrade Scripts<br/>Compares & Applies Changes"]
    end
    
    subgraph "Database Operations"
        DBSchemaWriter["DbSchemaWriter<br/>Generates DDL"]
        ConnectionFactory["Connection Factory<br/>MySQL/MariaDB PDO"]
        VersionManager["Version Manager<br/>Charset/Collation Selection"]
    end
    
    subgraph "Patch System"
        DataPatches["Data Patches<br/>Setup\\Patch\\Data<br/>Revertable Data Changes"]
        SchemaPatch["Schema Patches<br/>Setup\\Patch\\Schema<br/>Complex Migrations"]
        PatchHistory["patch_list table<br/>Applied Patches Tracking"]
    end
    
    subgraph "Configuration"
        EnvPHP["app/etc/env.php<br/>Database Credentials<br/>Cache Configuration"]
        ConfigPHP["app/etc/config.php<br/>Module Enable/Disable<br/>Scopes Configuration"]
    end
    
    SetupInstall --> DeclarativeSchema
    SetupUpgrade --> DeclarativeSchema
    SetupInstall --> DataPatches
    SetupUpgrade --> SchemaPatch
    
    DeclarativeSchema --> WhitelistGen
    DeclarativeSchema --> SchemaUpgrade
    SchemaUpgrade --> DBSchemaWriter
    
    DBSchemaWriter --> VersionManager
    DBSchemaWriter --> ConnectionFactory
    
    DataPatches --> PatchHistory
    SchemaPatch --> PatchHistory
    
    SetupInstall --> EnvPHP
    SetupInstall --> ConfigPHP
```

### Installation Flow

1. **Initial Setup**: `setup:install` tạo database, cài đặt schema từ tất cả các file `db_schema.xml` của module
2. **Schema Validation**: So sánh `db_schema.xml` với `db_schema_whitelist.json` để đảm bảo backward compatibility
3. **Patch Application**: Chạy data và schema patches từ thư mục `Setup/Patch/` của module
4. **DI Compilation**: Generate optimized DI configuration và interceptor classes
5. **Static Content**: Deploy CSS, JavaScript, và images cho themes

### Declarative Schema

Mỗi module khai báo database tables của nó trong `etc/db_schema.xml`. Hệ thống tự động:
- Tạo tables và columns mới
- Sửa đổi cấu trúc hiện có
- Quản lý indexes và foreign keys
- Xử lý thay đổi kiểu dữ liệu

## Module Directory Structure

Mỗi Magento module tuân theo một cấu trúc thư mục tiêu chuẩn:

```
app/code/Magento/[ModuleName]/
├── Api/                          # Service contracts (interfaces)
│   └── Data/                     # Data interfaces
├── Block/                        # View models for templates
├── Console/                      # CLI commands
├── Controller/                   # HTTP controllers
│   ├── Adminhtml/               # Admin controllers
│   └── [Area]/                  # Frontend controllers
├── Cron/                        # Scheduled tasks
├── etc/                         # Configuration files
│   ├── di.xml                   # Dependency injection
│   ├── module.xml              # Module declaration
│   ├── db_schema.xml           # Database schema
│   ├── graphql/                # GraphQL schema
│   └── [area]/                 # Area-specific config
├── Helper/                      # Helper classes (deprecated pattern)
├── i18n/                       # Translation CSV files
├── Model/                       # Business logic and entities
│   └── ResourceModel/          # Database operations
│       └── [Entity]/           # Entity-specific resources
│           └── Collection.php  # Entity collections
├── Observer/                    # Event observers
├── Plugin/                      # Interceptor plugins
├── Setup/                       # Installation/upgrade scripts
│   └── Patch/                  # Data and schema patches
│       ├── Data/               # Data patches
│       └── Schema/             # Schema patches
├── Test/                        # Automated tests
│   ├── Unit/                   # Unit tests
│   ├── Integration/            # Integration tests
│   └── Mftf/                   # Functional tests (MFTF)
├── Ui/                         # UI components
│   └── DataProvider/           # Grid data providers
├── view/                        # Frontend assets
│   ├── adminhtml/              # Admin area views
│   │   ├── layout/             # XML layouts
│   │   ├── templates/          # PHTML templates
│   │   ├── ui_component/       # UI component configs
│   │   └── web/                # CSS, JS, images
│   └── frontend/               # Storefront views
│       └── [same structure]
├── composer.json                # Module dependencies
└── registration.php             # Module registration
```

### Key Directories

- **Api/**: Service contract interfaces định nghĩa stable public APIs
- **Model/**: Business logic entities và operations
- **Model/ResourceModel/**: Database CRUD operations và collections
- **Controller/**: HTTP request handlers (frontend và admin)
- **etc/**: XML configuration files (DI, routes, events, etc.)
- **view/**: Templates, layouts, và static assets per area (frontend/adminhtml)

## Module Dependency Resolution

Module dependencies được khai báo trong `composer.json` và `module.xml` files. Hệ thống resolve dependencies trong quá trình cài đặt và đảm bảo proper load order.

### Dependency Types

1. **Composer Dependencies**: Định nghĩa package requirements và versions
2. **Module Sequence**: Kiểm soát module load order trong Magento
3. **Soft Dependencies**: Referenced qua plugins hoặc event observers mà không có hard requirements

## Extension Points và Customization

Magento 2 cung cấp nhiều extension points để customization mà không cần sửa đổi core code:

### Extension Mechanisms

| Mechanism | Use Case | Configuration |
|-----------|----------|---------------|
| **Plugins** | Intercept public methods (before/after/around) | `di.xml` `<type><plugin>` |
| **Observers** | React to events throughout system | `events.xml` `<event><observer>` |
| **Preferences** | Replace interface implementations | `di.xml` `<preference>` |
| **Virtual Types** | Create configured class variants | `di.xml` `<virtualType>` |
| **Extension Attributes** | Add data to existing entities | `extension_attributes.xml` |
| **UI Components** | Customize admin grids/forms | `*_listing.xml`, `*_form.xml` |
| **Layout XML** | Modify page structure | `*.xml` in `view/[area]/layout/` |

### Extension Attribute Example

Extension attributes cho phép thêm data vào service contract responses mà không cần sửa đổi core classes:

```xml
<extension_attributes for="Magento\Quote\Api\Data\CartInterface">
    <attribute code="quoteApiTestAttribute" type="Magento\User\Api\Data\UserInterface">
        <join reference_table="admin_user"
              join_on_field="store_id"
              reference_field="user_id">
            <field>firstname</field>
            <field>lastname</field>
            <field>email</field>
        </join>
    </attribute>
</extension_attributes>
```

## Development và Testing

Magento 2 bao gồm testing infrastructure toàn diện được định nghĩa trong `composer.json`:

### Testing Frameworks

- **PHPUnit** (`^10.5`): Unit và integration tests
- **MFTF** (`magento/magento2-functional-testing-framework`): Functional/UI tests
- **PHPStan** (`^1.9`): Static analysis
- **PHP CS Fixer** (`^3.22`): Code style enforcement
- **Allure** (`allure-framework/allure-phpunit`): Test reporting

### Test Types

1. **Unit Tests**: Nằm trong `Test/Unit/`, test các class riêng lẻ trong isolation
2. **Integration Tests**: Nằm trong `Test/Integration/`, test module interactions
3. **Functional Tests**: MFTF tests trong `Test/Mftf/`, test user workflows
4. **API Tests**: Nằm trong `dev/tests/api-functional/`, test REST/GraphQL APIs
5. **Static Tests**: Nằm trong `dev/tests/static/`, enforce coding standards

## Performance và Scalability Features

Magento 2 bao gồm một số tính năng cho performance và scalability:

### Caching System

- **Cache Backends**: Redis (`colinmollenhour/cache-backend-redis`), File, Memcached
- **Full Page Cache**: Varnish hoặc built-in caching
- **Application Cache Types**: Configuration, layout, block HTML, collections, etc.

### Asynchronous Operations

Bulk operations framework cho phép:
- Background processing của các operations lớn
- Message queue integration (RabbitMQ, MySQL queue)
- Progress tracking và error handling

### Database Optimization

- **Flat Tables**: Denormalized product và category data cho queries nhanh hơn
- **Indexing**: Mview-based indexing cho prices, inventory, search, etc.
- **Read/Write Splitting**: Separate database connections cho read replicas

### Search Performance

- **Elasticsearch 8** hoặc **OpenSearch**: Full-text search và faceted navigation
- **Index Optimization**: Pre-computed aggregations và filters

## Deployment và Configuration

Magento 2 sử dụng environment-based configuration để hỗ trợ các deployment scenarios khác nhau:

### Configuration Files

| File | Mục Đích | Version Control |
|------|---------|-----------------|
| `app/etc/config.php` | Module enablement, scopes | Yes (committed) |
| `app/etc/env.php` | Database credentials, cache config | No (secrets) |
| `app/etc/di.xml` | Global DI configuration | Yes |

### Deployment Modes

1. **Developer Mode**: No caching, detailed errors, slow performance
2. **Production Mode**: Full caching, optimized, errors logged
3. **Default Mode**: Hybrid mode cho development

### Static Content Deployment

Assets được compile và deploy per theme và locale:
```bash
bin/magento setup:static-content:deploy en_US de_DE -f
```

Generated content đi đến các thư mục `pub/static/[area]/[theme]/[locale]/`.

## Tóm Tắt

Magento 2 là một nền tảng thương mại điện tử modular, có thể mở rộng được xây dựng trên:
- **Composer-based module system** với standardized package types
- **Dependency injection** và plugin architecture cho extensibility
- **Service contracts** cung cấp stable APIs qua các versions
- **Multiple API layers** (GraphQL, REST, SOAP) cho headless commerce
- **Declarative schema management** cho database versioning
- **Comprehensive testing infrastructure** cho quality assurance

Nền tảng hỗ trợ các yêu cầu thương mại điện tử hiện đại thông qua:
- Headless/PWA architecture qua GraphQL
- Asynchronous processing cho bulk operations
- Advanced search với Elasticsearch/OpenSearch
- Horizontal scalability thông qua caching và database optimization

## Tài Liệu Liên Quan

Để tìm hiểu chi tiết về các hệ thống con cụ thể, tham khảo:

- **Module System và Composer Architecture**: Xem [Module System và Composer Architecture](../development/vi/module-system/README.md)
- **Dependency Injection và Plugin System**: Xem [Dependency Injection và Plugin System](../development/vi/dependency-injection/README.md)
- **Data Management và Persistence**: Xem [Data Management và Persistence](../development/vi/data-management/README.md)
- **GraphQL API Infrastructure**: Xem [GraphQL API Infrastructure](../development/vi/graphql-api/README.md)
- **Testing**: Xem [Development và Testing](../development/vi/testing/README.md)
- **Developer Tools**: Xem [Developer Tools và Infrastructure](../development/vi/tools/README.md)

## Nguồn Tham Khảo

- [DeepWiki - Magento 2 Overview](https://deepwiki.com/magento/magento2/1-magento-2-overview)
- [Magento 2 GitHub Repository](https://github.com/magento/magento2)
- [Magento 2 Developer Documentation](https://devdocs.magento.com/)

