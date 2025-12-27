# Development Tools

## Tổng Quan

Magento 2 cung cấp nhiều development tools trong thư mục `dev/tools/` để hỗ trợ development workflow, code generation, và maintenance tasks.

### Tại Sao Cần Development Tools?

Development tools giúp:
- **Tăng productivity**: Tự động hóa các tasks lặp đi lặp lại
- **Giảm errors**: Giảm lỗi do manual work
- **Consistency**: Đảm bảo code và config nhất quán
- **Developer experience**: Cải thiện trải nghiệm phát triển

### Các Loại Tools

1. **Build Tools**: Grunt cho frontend development
2. **Code Generation**: Generate patches, whitelists
3. **Database Tools**: Schema management, query logging
4. **Testing Tools**: Test runners, fixtures
5. **IDE Support**: Dynamic return types, autocomplete

## Cấu Trúc Tools

```mermaid
graph TB
    subgraph "dev/tools/"
        GruntTools["grunt/<br/>Grunt Build Tools"]
        BootstrapPHP["bootstrap.php<br/>Bootstrap Script"]
        DynamicReturnType["dynamicReturnTypeMeta.json<br/>IDE Support"]
    end
    
    subgraph "Grunt Tools"
        Gruntfile["Gruntfile.js<br/>Build Configuration"]
        Tasks["Tasks<br/>- less compilation<br/>- static content deployment<br/>- watch files"]
    end
    
    GruntTools --> Gruntfile
    GruntTools --> Tasks
```

## Grunt Build System

Grunt là JavaScript task runner được sử dụng cho frontend development trong Magento 2. Nó tự động hóa các tasks như compile LESS, minify JS, và watch file changes.

### Tại Sao Dùng Grunt?

- **LESS Compilation**: Compile LESS files thành CSS
- **File Watching**: Tự động recompile khi files thay đổi
- **Static Content Deployment**: Deploy static content cho development
- **Minification**: Minify JavaScript và CSS files

```mermaid
graph TB
    subgraph "Grunt Tasks"
        LessCompile["less:compile<br/>Compile LESS to CSS"]
        StaticDeploy["static:deploy<br/>Deploy static content"]
        WatchFiles["watch<br/>Watch file changes"]
        CleanFiles["clean<br/>Clean generated files"]
    end
    
    subgraph "File Processing"
        LESSFiles["LESS Files<br/>*.less<br/>app/design/**/*.less"]
        CSSOutput["CSS Output<br/>pub/static/frontend/"]
        JSFiles["JavaScript Files<br/>*.js"]
        MinifiedJS["Minified JS<br/>pub/static/"]
    end
    
    subgraph "Development Workflow"
        Dev["Developer"]
        Dev --> WatchFiles
        WatchFiles --> LessCompile
        WatchFiles --> JSFiles
    end
    
    LessCompile --> LESSFiles
    LessCompile --> CSSOutput
    WatchFiles --> LESSFiles
    WatchFiles --> JSFiles
    StaticDeploy --> CSSOutput
    StaticDeploy --> MinifiedJS
```

### Cài Đặt Grunt

```bash
# Install dependencies
npm install

# Install Grunt CLI globally (optional)
npm install -g grunt-cli
```

### Các Grunt Tasks Phổ Biến

```bash
# Compile LESS to CSS
grunt less:compile

# Deploy static content
grunt static:deploy

# Watch for changes (development)
grunt watch

# Clean generated files
grunt clean

# Run all tasks
grunt default
```

### Gruntfile.js Structure

```javascript
module.exports = function(grunt) {
    grunt.initConfig({
        less: {
            compile: {
                files: {
                    'pub/static/frontend/Magento/luma/en_US/css/styles.css': 
                        'app/design/frontend/Magento/luma/web/css/source/_module.less'
                }
            }
        },
        watch: {
            less: {
                files: ['app/design/**/*.less'],
                tasks: ['less:compile']
            }
        }
    });
    
    grunt.loadNpmTasks('grunt-contrib-less');
    grunt.loadNpmTasks('grunt-contrib-watch');
};
```

## Developer Commands

Magento cung cấp các CLI commands cho developers để hỗ trợ development workflow. Các commands này giúp tự động hóa các tasks thường xuyên.

```mermaid
graph TB
    subgraph "Developer Commands"
        GeneratePatch["bin/magento setup:db-declaration:generate-patch<br/>Generate data/schema patches"]
        WhitelistGen["bin/magento setup:db-declaration:generate-whitelist<br/>Generate schema whitelist"]
        DevTests["bin/magento dev:tests:run<br/>Run tests"]
        QueryLog["bin/magento dev:query-log:enable/disable<br/>Enable query logging"]
        DiCompile["bin/magento setup:di:compile<br/>Compile DI"]
        StaticDeploy["bin/magento setup:static-content:deploy<br/>Deploy static content"]
    end
    
    subgraph "Output"
        PatchFiles["Patch Files<br/>Setup/Patch/Data/<br/>Setup/Patch/Schema/"]
        WhitelistJSON["db_schema_whitelist.json"]
        TestResults["Test Results"]
        QueryLogFile["var/log/query.log"]
        GeneratedCode["generated/code/"]
        StaticFiles["pub/static/"]
    end
    
    GeneratePatch --> PatchFiles
    WhitelistGen --> WhitelistJSON
    DevTests --> TestResults
    QueryLog --> QueryLogFile
    DiCompile --> GeneratedCode
    StaticDeploy --> StaticFiles
```

### Generate Patch Command

**Mục đích**: Tạo patch file template cho database schema hoặc data changes

**Cú pháp**:
```bash
bin/magento setup:db-declaration:generate-patch \
    --module=Vendor_Module \
    --type=schema \
    --name=AddCustomColumn
```

**Output**: Tạo file `Setup/Patch/Schema/AddCustomColumn.php`

**Ví dụ patch file**:
```php
<?php
namespace Vendor\Module\Setup\Patch\Schema;

use Magento\Framework\Setup\Patch\SchemaPatchInterface;
use Magento\Framework\Setup\ModuleContextInterface;
use Magento\Framework\Setup\SchemaSetupInterface;

class AddCustomColumn implements SchemaPatchInterface
{
    public function apply(SchemaSetupInterface $setup, ModuleContextInterface $context)
    {
        $setup->getConnection()->addColumn(
            $setup->getTable('custom_table'),
            'custom_column',
            [
                'type' => \Magento\Framework\DB\Ddl\Table::TYPE_TEXT,
                'length' => 255,
                'nullable' => true,
                'comment' => 'Custom Column'
            ]
        );
    }
    
    public static function getDependencies()
    {
        return [];
    }
    
    public function getAliases()
    {
        return [];
    }
}
```

### Generate Whitelist Command

**Mục đích**: Generate whitelist file cho database schema để track changes

**Cú pháp**:
```bash
bin/magento setup:db-declaration:generate-whitelist \
    --module=Vendor_Module
```

**Output**: Tạo/update file `db_schema_whitelist.json`

**Ví dụ whitelist file**:
```json
{
    "custom_table": {
        "column": {
            "id": {
                "xsi:type": "int",
                "unsigned": true,
                "nullable": false,
                "identity": true,
                "comment": "ID"
            },
            "name": {
                "xsi:type": "varchar",
                "length": "255",
                "nullable": false,
                "comment": "Name"
            }
        },
        "constraint": {
            "PRIMARY": {
                "type": "primary",
                "column": ["id"]
            }
        }
    }
}
```

### Query Logging

**Mục đích**: Enable/disable query logging để debug database queries

**Cú pháp**:
```bash
# Enable query logging
bin/magento dev:query-log:enable

# Disable query logging
bin/magento dev:query-log:disable
```

**Output**: Logs được ghi vào `var/log/query.log`

**Ví dụ log**:
```
[2024-01-01 10:00:00] SELECT * FROM `catalog_product_entity` WHERE `sku` = 'test-product'
[2024-01-01 10:00:01] UPDATE `catalog_product_entity` SET `name` = 'Test Product' WHERE `entity_id` = 1
```

### DI Compile

**Mục đích**: Compile DI configuration thành PHP code để tăng performance

**Cú pháp**:
```bash
bin/magento setup:di:compile
```

**Output**: Generated code trong `generated/code/` và `generated/metadata/`

**Khi nào chạy**:
- Sau khi thay đổi `di.xml` files
- Sau khi thêm/sửa plugins
- Trước khi deploy production

### Static Content Deploy

**Mục đích**: Deploy static content (CSS, JS, images) cho production

**Cú pháp**:
```bash
# Deploy cho tất cả locales
bin/magento setup:static-content:deploy

# Deploy cho specific locale
bin/magento setup:static-content:deploy -f en_US

# Deploy với compression
bin/magento setup:static-content:deploy -f en_US --js=minify --css=minify
```

**Output**: Static files trong `pub/static/`

## Patch Generation

```mermaid
sequenceDiagram
    participant Developer
    participant Command as GeneratePatchCommand
    participant Template as Patch Template
    participant FileSystem as File System
    
    Developer->>Command: bin/magento setup:db-declaration:generate-patch
    Command->>Command: Validate module name
    Command->>Template: Load patch template
    Template->>FileSystem: Create patch file
    FileSystem-->>Command: Patch file created
    Command-->>Developer: Success message
```

## Schema Whitelist Generation

```mermaid
graph TB
    WhitelistCommand["TablesWhitelistGenerateCommand"]
    WhitelistGenerator["WhitelistGenerator"]
    SchemaConfig["SchemaConfig"]
    ReaderComposite["ReaderComposite"]
    JsonPersistor["JsonPersistor"]
    
    WhitelistCommand --> WhitelistGenerator
    WhitelistGenerator --> SchemaConfig
    WhitelistGenerator --> ReaderComposite
    WhitelistGenerator --> JsonPersistor
    
    JsonPersistor --> WhitelistFile["db_schema_whitelist.json"]
```

## Query Logging

```mermaid
graph LR
    QueryLogCommand["dev:query-log:enable"]
    QueryLogger["Query Logger"]
    DatabaseAdapter["Database Adapter"]
    LogFile["var/log/query.log"]
    
    QueryLogCommand --> QueryLogger
    QueryLogger --> DatabaseAdapter
    DatabaseAdapter --> LogFile
```

## Development Workflow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Grunt as Grunt
    participant Magento as Magento CLI
    participant Tests as Test Suite
    
    Dev->>Grunt: grunt watch
    Grunt->>Grunt: Watch for changes
    Note over Grunt: File changed
    Grunt->>Grunt: Compile LESS/JS
    Dev->>Magento: bin/magento setup:upgrade
    Dev->>Magento: bin/magento setup:di:compile
    Dev->>Magento: bin/magento setup:static-content:deploy
    Dev->>Tests: Run tests
    Tests-->>Dev: Test results
```

## Key Tools

| Tool | Purpose | Location | Khi Nào Dùng |
|------|---------|----------|--------------|
| Grunt | Frontend build system | `dev/tools/grunt/` | Khi develop frontend (LESS, JS) |
| Bootstrap | Test/bootstrap script | `dev/tools/bootstrap.php` | Khi chạy tests |
| Dynamic Return Type | IDE support | `dev/tools/dynamicReturnTypeMeta.json` | Để IDE hiểu return types |
| Patch Generator | Generate patch files | CLI command | Khi cần thay đổi DB schema |
| Whitelist Generator | Generate schema whitelist | CLI command | Khi track DB changes |
| Query Logger | Log database queries | CLI command | Khi debug database issues |

## Development Workflow với Tools

### Workflow Hàng Ngày

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Grunt as Grunt Watch
    participant Magento as Magento CLI
    participant Tests as Tests
    participant Git as Git
    
    Dev->>Grunt: grunt watch
    Note over Grunt: Watch for file changes
    Dev->>Dev: Edit LESS/JS files
    Grunt->>Grunt: Auto compile
    Dev->>Magento: bin/magento setup:upgrade
    Dev->>Magento: bin/magento setup:di:compile
    Dev->>Tests: Run tests
    Tests-->>Dev: Test results
    alt Tests pass
        Dev->>Git: Commit changes
    else Tests fail
        Dev->>Dev: Fix issues
    end
```

### Best Practices

1. **Sử dụng Grunt watch**: Tự động compile khi files thay đổi
2. **Compile DI sau mỗi thay đổi**: Chạy `setup:di:compile` sau khi sửa `di.xml`
3. **Run tests thường xuyên**: Chạy tests trước khi commit
4. **Use query logging**: Enable query logging khi debug database issues
5. **Generate whitelist**: Generate whitelist sau khi thay đổi schema
6. **Clean generated files**: Clean `generated/` và `var/` khi có vấn đề

### Troubleshooting

**Grunt không chạy:**
```bash
# Kiểm tra Node.js version
node --version  # Should be >= 14

# Reinstall dependencies
rm -rf node_modules
npm install
```

**DI compile fails:**
```bash
# Clean generated files
rm -rf generated/code/* generated/metadata/*

# Recompile
bin/magento setup:di:compile
```

**Static content không deploy:**
```bash
# Clean pub/static
rm -rf pub/static/*

# Redeploy
bin/magento setup:static-content:deploy -f
```

## Tài Liệu Tham Khảo

- [Grunt Documentation](https://gruntjs.com/)
- [Magento Developer Tools](https://github.com/magento/magento2)

