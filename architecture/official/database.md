# Database Architecture - Magento 2 Official Architecture

## 📋 Tổng Quan

Database Architecture của Magento 2 được thiết kế để support multiple RDBMS systems (MySQL, MariaDB) với abstraction layer cho schema management, metadata handling, và database compatibility. Document này phân tích chi tiết về Declarative Schema, Information Schema abstraction, database profiles, và schema migration strategies.

**Nguồn chính thức**: 
- [Adobe Developer - Persistence Layer](https://developer.adobe.com/commerce/php/architecture/layers/persistence/)
- [Magento DevDocs - Declarative Schema](https://devdocs.magento.com/guides/v2.4/extension-dev-guide/declarative-schema/db-schema.html)

## 🎯 Tại Sao Cần Database Abstraction?

### Multi-Database Support

Magento 2 cần support multiple RDBMS systems:
- **MySQL** (5.6, 5.7, 8.0)
- **MariaDB** (10.2, 10.3, 10.4+)

Mỗi database có:
- Different metadata formats
- Different data type interpretations
- Different information_schema implementations
- Different default value representations

### Declarative Schema Challenge

Declarative schema relies on querying metadata từ database để compare với XML definitions. Các differences giữa MySQL và MariaDB có thể gây ra compatibility issues.

## 🏗️ Declarative Schema

### Tổng Quan

**Declarative Schema** được introduce trong Magento 2.3, cho phép define database schema trong XML files thay vì PHP upgrade scripts.

**File**: `db_schema.xml`

**Location**: `etc/db_schema.xml` trong module

### Ưu Điểm

1. **No Upgrade Scripts**: Jump directly to final state
2. **Version Control**: Schema changes tracked trong code
3. **Rollback Support**: Có thể rollback schema changes
4. **Consistency**: Schema definition trong một place

### Basic Structure

```xml
<?xml version="1.0"?>
<schema xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:framework:Setup/Declaration/Schema/etc/schema.xsd">
    <table name="custom_table" resource="default" engine="innodb" comment="Custom Table">
        <column xsi:type="int" name="id" unsigned="true" nullable="false" identity="true" comment="ID"/>
        <column xsi:type="varchar" name="name" length="255" nullable="false" comment="Name"/>
        <column xsi:type="timestamp" name="created_at" nullable="false" default="CURRENT_TIMESTAMP" comment="Created At"/>
        <constraint xsi:type="primary" referenceId="PRIMARY">
            <column name="id"/>
        </constraint>
        <index referenceId="IDX_NAME" indexType="btree">
            <column name="name"/>
        </index>
    </table>
</schema>
```

### Column Types

#### Integer Types

```xml
<!-- INT -->
<column xsi:type="int" name="quantity" unsigned="true" nullable="false" default="0"/>

<!-- BIGINT -->
<column xsi:type="bigint" name="entity_id" unsigned="true" nullable="false" identity="true"/>

<!-- SMALLINT -->
<column xsi:type="smallint" name="status" unsigned="true" nullable="false" default="0"/>
```

#### String Types

```xml
<!-- VARCHAR -->
<column xsi:type="varchar" name="name" length="255" nullable="false"/>

<!-- TEXT -->
<column xsi:type="text" name="description" nullable="true"/>

<!-- MEDIUMTEXT -->
<column xsi:type="mediumtext" name="content" nullable="true"/>
```

#### Decimal Types

```xml
<!-- DECIMAL -->
<column xsi:type="decimal" name="price" precision="12" scale="4" nullable="false" default="0.0000"/>
```

#### Date/Time Types

```xml
<!-- TIMESTAMP -->
<column xsi:type="timestamp" name="created_at" nullable="false" default="CURRENT_TIMESTAMP" on_update="true"/>

<!-- DATETIME -->
<column xsi:type="datetime" name="updated_at" nullable="true"/>
```

### Constraints

#### Primary Key

```xml
<constraint xsi:type="primary" referenceId="PRIMARY">
    <column name="id"/>
</constraint>
```

#### Foreign Key

```xml
<constraint xsi:type="foreign" referenceId="FK_PRODUCT_CATEGORY" 
            table="custom_table" column="category_id" 
            referenceTable="catalog_category_entity" referenceColumn="entity_id" 
            onDelete="CASCADE"/>
```

#### Unique Constraint

```xml
<constraint xsi:type="unique" referenceId="UNQ_SKU">
    <column name="sku"/>
</constraint>
```

### Indexes

```xml
<!-- B-Tree Index -->
<index referenceId="IDX_NAME" indexType="btree">
    <column name="name"/>
</index>

<!-- Fulltext Index -->
<index referenceId="FTI_DESCRIPTION" indexType="fulltext">
    <column name="description"/>
</index>
```

### Schema Patches

Để modify existing schema, sử dụng `db_schema_whitelist.json` và patches:

```json
{
    "custom_table": {
        "column": {
            "new_column": {
                "xsi:type": "varchar",
                "length": "255",
                "nullable": true
            }
        }
    }
}
```

## 🔧 Database Abstraction Layer

### Connection Adapters

Magento sử dụng connection adapters để abstract database operations:

```php
// Get connection
$connection = $this->resourceConnection->getConnection();

// Execute query
$select = $connection->select()
    ->from('custom_table')
    ->where('status = ?', 1);

$results = $connection->fetchAll($select);
```

### Database Profiles

#### MySQL Profile

```php
namespace Magento\Framework\DB\Adapter\Pdo;

class Mysql extends \Magento\Framework\DB\Adapter\Pdo\Mysql
{
    // MySQL-specific implementations
}
```

#### MariaDB Profile

```php
namespace Magento\Framework\DB\Adapter\Pdo;

class Mysql extends \Magento\Framework\DB\Adapter\Pdo\Mysql
{
    // MariaDB compatibility layer
    // Handles differences between MySQL and MariaDB
}
```

### Information Schema Abstraction

Magento abstracts information_schema queries để handle differences giữa MySQL và MariaDB:

```php
interface InformationSchemaInterface
{
    /**
     * Get table information
     */
    public function getTableInfo($tableName);
    
    /**
     * Get column information
     */
    public function getColumnInfo($tableName, $columnName);
}
```

## 📊 EAV (Entity-Attribute-Value) Tables

### Tổng Quan

EAV pattern được sử dụng cho flexible attributes trong:
- **Customer**: Customer attributes
- **Catalog (Products)**: Product attributes
- **Order**: Order attributes

### EAV Structure

```
eav_entity_type (entity type definition)
├── eav_entity (main table)
├── eav_entity_varchar (varchar attributes)
├── eav_entity_int (integer attributes)
├── eav_entity_decimal (decimal attributes)
└── eav_entity_text (text attributes)
```

### EAV Resource Model

```php
class Product extends \Magento\Eav\Model\Entity\AbstractEntity
{
    protected function _construct()
    {
        $this->setType('catalog_product');
    }
}
```

### Ưu và Nhược Điểm

**Ưu điểm**:
- ✅ Flexible: Thêm attributes mà không cần alter table
- ✅ Dynamic: Attributes có thể define từ Admin
- ✅ Scalable: Không giới hạn số lượng attributes

**Nhược điểm**:
- ❌ Performance: Nhiều JOINs
- ❌ Complexity: Phức tạp hơn flat tables
- ❌ Query overhead: Queries phức tạp hơn

## 🔄 Schema Migration

### Upgrade Scripts (Legacy)

Trước Magento 2.3, schema changes được handle bằng upgrade scripts:

```php
// InstallSchema.php
public function install(
    \Magento\Framework\Setup\SchemaSetupInterface $setup,
    \Magento\Framework\Setup\ModuleContextInterface $context
) {
    $setup->startSetup();
    
    $table = $setup->getConnection()
        ->newTable($setup->getTable('custom_table'))
        ->addColumn(
            'id',
            \Magento\Framework\DB\Ddl\Table::TYPE_INTEGER,
            null,
            ['identity' => true, 'unsigned' => true, 'nullable' => false, 'primary' => true],
            'ID'
        )
        ->addColumn(
            'name',
            \Magento\Framework\DB\Ddl\Table::TYPE_TEXT,
            255,
            ['nullable' => false],
            'Name'
        );
    
    $setup->getConnection()->createTable($table);
    $setup->endSetup();
}
```

### Declarative Schema (Recommended)

Từ Magento 2.3+, sử dụng `db_schema.xml`:

```xml
<table name="custom_table" resource="default" engine="innodb">
    <column xsi:type="int" name="id" identity="true" unsigned="true" nullable="false"/>
    <column xsi:type="varchar" name="name" length="255" nullable="false"/>
</table>
```

### Migration Strategy

1. **Create `db_schema.xml`**: Define final schema state
2. **Create `db_schema_whitelist.json`**: Whitelist existing columns
3. **Run `setup:upgrade`**: Magento compares và applies changes

## 🛠️ Database Operations

### CRUD Operations

#### Create (Insert)

```php
$connection = $this->resourceConnection->getConnection();
$connection->insert(
    'custom_table',
    ['name' => 'Test', 'status' => 1]
);
```

#### Read (Select)

```php
$select = $connection->select()
    ->from('custom_table')
    ->where('status = ?', 1)
    ->order('created_at DESC')
    ->limit(10);

$results = $connection->fetchAll($select);
```

#### Update

```php
$connection->update(
    'custom_table',
    ['name' => 'Updated Name'],
    ['id = ?' => 1]
);
```

#### Delete

```php
$connection->delete(
    'custom_table',
    ['id = ?' => 1]
);
```

### Transactions

```php
$connection = $this->resourceConnection->getConnection();
$connection->beginTransaction();

try {
    $connection->insert('table1', $data1);
    $connection->insert('table2', $data2);
    $connection->commit();
} catch (\Exception $e) {
    $connection->rollBack();
    throw $e;
}
```

## 📐 Database Configuration

### env.php Configuration

```php
'db' => [
    'table_prefix' => '',
    'connection' => [
        'default' => [
            'host' => 'localhost',
            'dbname' => 'magento2',
            'username' => 'magento',
            'password' => 'password',
            'model' => 'mysql4',
            'engine' => 'innodb',
            'initStatements' => 'SET NAMES utf8;',
            'active' => '1',
        ],
    ],
],
```

### Multiple Database Connections

```php
'connection' => [
    'default' => [
        // Default connection
    ],
    'indexer' => [
        // Indexer connection
        'host' => 'localhost',
        'dbname' => 'magento2_indexer',
        // ...
    ],
],
```

## 🎯 Best Practices

### 1. Sử Dụng Declarative Schema
Prefer `db_schema.xml` over upgrade scripts:

```xml
<!-- ✅ Recommended -->
<table name="custom_table">
    <column xsi:type="int" name="id" identity="true"/>
</table>

<!-- ❌ Not recommended (legacy) -->
// InstallSchema.php
```

### 2. Index Optimization
Add indexes cho frequently queried columns:

```xml
<index referenceId="IDX_STATUS" indexType="btree">
    <column name="status"/>
</index>
```

### 3. Foreign Key Constraints
Use foreign keys để maintain referential integrity:

```xml
<constraint xsi:type="foreign" referenceId="FK_PARENT" 
            table="child_table" column="parent_id" 
            referenceTable="parent_table" referenceColumn="id" 
            onDelete="CASCADE"/>
```

### 4. Transaction Management
Luôn sử dụng transactions cho multiple operations:

```php
$connection->beginTransaction();
try {
    // Multiple operations
    $connection->commit();
} catch (\Exception $e) {
    $connection->rollBack();
    throw $e;
}
```

## 📚 Tóm Tắt

| Component | Mô Tả | Key Features |
|-----------|-------|--------------|
| **Declarative Schema** | XML-based schema definition | No upgrade scripts, version control |
| **Database Abstraction** | Connection adapters | Multi-database support |
| **EAV Pattern** | Flexible attributes | Dynamic attribute system |
| **Schema Migration** | Upgrade process | Declarative vs Legacy scripts |

---

## 🔗 Tài Liệu Liên Quan

- [Model-Resource-Collection Pattern](./model-resource-collection.md)
- [Architecture Layers](./architecture-layers.md)
- [Persistence Layer](./architecture-layers.md#4-persistence-layer-lớp-lưu-trữ)

---

**Nguồn tham khảo chính thức**:
- [Adobe Developer - Persistence Layer](https://developer.adobe.com/commerce/php/architecture/layers/persistence/)
- [Magento DevDocs - Declarative Schema](https://devdocs.magento.com/guides/v2.4/extension-dev-guide/declarative-schema/db-schema.html)
- [Magento DevDocs - Database](https://devdocs.magento.com/guides/v2.4/extension-dev-guide/staging/declarative-schema/db-schema.html)

