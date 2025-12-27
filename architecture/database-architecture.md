# Database Architecture

## 📋 Tổng Quan

Database Architecture của Magento 2 được thiết kế để support multiple RDBMS systems (MySQL, MariaDB) với abstraction layer cho schema management, metadata handling, và database compatibility. Document này phân tích chi tiết về Declarative Schema, Information Schema abstraction, và database compatibility strategies.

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

Declarative schema relies on querying metadata từ database:

```php
// Example query from DbSchemaReader::readColumns
SELECT
    COLUMN_NAME as 'name',
    COLUMN_DEFAULT as 'default',
    DATA_TYPE as 'type',
    IS_NULLABLE as 'nullable',
    COLUMN_TYPE as 'definition',
    EXTRA as 'extra',
    COLUMN_COMMENT as 'comment'
FROM
    information_schema.COLUMNS
WHERE
    TABLE_SCHEMA = 'magento'
AND
    TABLE_NAME = 'store_website'
ORDER BY
    ORDINAL_POSITION ASC;
```

**Problem**: 
- `COLUMN_DEFAULT` returns `NULL` trong MySQL
- `COLUMN_DEFAULT` returns `"NULL"` (string) trong MariaDB 10.2.7+

## 🏗️ Information Schema Abstraction

### Design Approach

Introduce new interfaces dưới Db namespace để get information về table schema, refactor implementations của `DbSchemaReaderInterface` trong declarative schema để use interfaces dưới Db namespace.

### Table Interface

```php
class InformationSchema\Table
{
    /**
     * Returns The name of the schema (database) to which the table belongs.
     *
     * @return string
     */
    public function getSchema(): string;

    /**
     * Returns the name of the table.
     *
     * @return string
     */
    public function getName(): string;

    /**
     * Returns the storage engine for the table.
     * Note: not all RDBMS support this, returning null indicates support.
     *
     * @return EngineEnum|null
     */
    public function getEngine(): ?EngineEnum;

    /**
     * Returns the comment used when creating the table.
     *
     * @return string|null
     */
    public function getComment(): ?string;

    /**
     * Returns the table's default collation.
     *
     * @return string|null
     */
    public function getCollation(): ?string;

    /**
     * Returns the table's default character set.
     *
     * @return string|null
     */
    public function getCharset(): ?string;
}
```

**Note**: `AUTO_INCREMENT` được omit intentionally. Auto increment must not be used cho application logic.

### Engine Enum

```php
class InformationSchema\EngineEnum extends \SplEnum
{
    const __default = self::TRANSACTIONAL;
    const IN_MEMORY = 'in memory';
    const NON_TRANSACTIONAL = 'non transactional';
    const TRANSACTIONAL = 'transactional';
}
```

### Column Types Hierarchy

#### Base Column Class

```php
abstract class InformationSchema\Table\Column
{
    /**
     * Returns the name of the table to which column belongs.
     *
     * @return string
     */
    public function getTableName(): string;

    /**
     * Returns the name of the column.
     *
     * @return string
     */
    public function getName(): string;

    /**
     * Returns whether column is nullable.
     *
     * @return bool
     */
    public function getIsNullable(): bool;

    /**
     * Returns the data object for the extra information of a column.
     *
     * @return ColumnExtraInterface|null
     */
    public function getExtra(): ?ColumnExtraInterface;

    /**
     * Returns the comment included in the column definition.
     *
     * @return string|null
     */
    public function getComment(): ?string;

    /**
     * Returns the default value of the column.
     *
     * @return mixed
     */
    public function getDefaultValue();
}
```

#### Boolean Types

```php
class InformationSchema\Table\BoolColumn extends Column
{
    /**
     * Returns the default value of the column.
     * Note: MySQL/MariaDB maps this to tinyint(1), resulting in integer type.
     *
     * @return int|null
     */
    public function getDefaultValue(): ?int;
}
```

#### Numeric Types

```php
class InformationSchema\Table\IntColumn extends Column
{
    public function getDefaultValue(): ?int;
}

class InformationSchema\Table\SmallIntColumn extends Column
{
    public function getDefaultValue(): ?int;
}

class InformationSchema\Table\BigIntColumn extends Column
{
    public function getDefaultValue(): ?int;
}

class InformationSchema\Table\DecimalColumn extends Column
{
    /**
     * Returns the precision (amount of digits) the column can store.
     *
     * @return int
     */
    public function getPrecision(): int;

    /**
     * Returns the scale (amount of digits right of the decimal point).
     * Returns null if dynamic scale.
     *
     * @return int|null
     */
    public function getScale(): ?int;

    /**
     * Returns the default value of the column.
     *
     * @return float|null
     */
    public function getDefaultValue(): ?float;
}
```

**Note**: ANSI-SQL defines `DECIMAL` và `NUMERIC` as equivalent. MySQL/MariaDB maps `NUMERIC` to `DECIMAL`. PostgreSQL maps `DECIMAL` to `NUMERIC`.

#### String Types

```php
class InformationSchema\Table\CharColumn extends Column
{
    /**
     * Returns the maximum length in characters.
     *
     * @return int
     */
    public function getCharLength(): int;

    public function getDefaultValue(): ?string;
}

class InformationSchema\Table\VarcharColumn extends Column
{
    public function getCharLength(): int;
    public function getDefaultValue(): ?string;
}

class InformationSchema\Table\ClobColumn extends Column
{
    public function getDefaultValue(): ?string;
}
```

**Note**: MySQL/MariaDB và PostgreSQL use type `text` cho CLOB.

#### Date/Time Types

```php
class InformationSchema\Table\DateColumn extends Column
{
    public function getDefaultValue(): ?string;
}

class InformationSchema\Table\TimestampColumn extends Column
{
    /**
     * Returns the fractional seconds precision.
     *
     * @return int|null
     */
    public function getPrecision(): ?int;

    public function getDefaultValue(): ?string;
}
```

#### Binary Types

```php
class InformationSchema\Table\BinaryColumn extends Column
{
    /**
     * Returns the maximum length in bytes.
     *
     * @return int
     */
    public function getByteLength(): int;

    /**
     * Returns the default value as binary string.
     *
     * @return string|null
     */
    public function getDefaultValue(): ?string;
}

class InformationSchema\Table\BlobColumn extends Column
{
    public function getDefaultValue(): ?string;
}
```

## 🔧 Providers Pattern

### Column Provider

Providers chịu trách nhiệm mapping RDBMS-specific types sang ANSI-SQL column types (ví dụ: `text` trong MySQL được map to `ClobColumn`).

```php
interface InformationSchema\Table\ColumnProviderInterface
{
    /**
     * @return Column[]
     */
    public function getColumns(string $tableName): array;
}
```

### Table Provider

```php
interface InformationSchema\TableProviderInterface
{
    public function getTableByName(string $tableName): Table;
}
```

### Connection Resolver

```php
use Magento\Framework\DB\Adapter\AdapterInterface;

class InformationSchema\ConnectionResolver
{
    public function getConnectionForTable(string $tableName): AdapterInterface;
}
```

### Abstract Implementations

```php
abstract class InformationSchema\AbstractTableProvider implements TableProviderInterface
{
    public function __construct(ConnectionResolver $connectionResolver)
    {
        $this->connectionResolver = $connectionResolver;
    }
}

abstract class InformationSchema\AbstractColumnProvider implements ColumnProviderInterface
{
    public function __construct(ConnectionResolver $connectionResolver)
    {
        $this->connectionResolver = $connectionResolver;
    }
}
```

## 📊 Database Profiles

### Profile Configuration

Framework quyết định implementations nào được use dựa trên declared profiles. Profiles được declare trong `di.xml` hoặc separate configuration:

```yaml
information_schema_profiles:
  mysql-5.6:
    table_provider: InformationSchema\TableProviderMysql56
    column_provider: InformationSchema\Table\ColumnProviderMysql56
  mysql-8:
    table_provider: InformationSchema\TableProviderMysql8
    column_provider: InformationSchema\Table\ColumnProviderMysql8
  mariadb-10.2.0:
    table_provider: InformationSchema\TableProviderMariaDb1020
    column_provider: InformationSchema\Table\ColumnProviderMariaDb1020
  mariadb-10.2.3:
    table_provider: InformationSchema\TableProviderMariaDb1020
    column_provider: InformationSchema\Table\ColumnProviderMariaDb1023
  mariadb-10.2.7:
    table_provider: InformationSchema\TableProviderMariaDb1020
    column_provider: InformationSchema\Table\ColumnProviderMariaDb1027

information_schema_default_profile: mysql-8
```

### Profile Selection

During application installation và upgrade:
1. Application tries to determine profile dựa trên RDBMS được sử dụng
2. Ví dụ: Nếu Magento được install trên MariaDB 10.2.5, profile `mariadb-10.2.3` được select
3. Nếu không thể determine RDBMS, `information_schema_default_profile` được select
4. Process này được repeat cho mỗi connection

### Profile Storage

Profile được record trong `env.php` như part của installation/upgrade process:

```php
// env.php
'db' => [
    'connection' => [
        'default' => [
            'host' => 'localhost',
            'dbname' => 'magento',
            'username' => 'magento',
            'password' => 'password',
            'model' => 'mysql4',
            'engine' => 'innodb',
            'initStatements' => 'SET NAMES utf8;',
            'active' => '1',
            'profile' => 'mariadb-10.2.7' // Profile được store here
        ]
    ]
]
```

### Manual Profile Specification

User (System Integrator) có thể specify profile manually. Điều này helpful trong case custom distributive của RDBMS được sử dụng và Magento không thể identify correctly profile nào được use.

Tools cung cấp ability để specify profile:
- CLI installation command
- Web installation UI
- CLI command để update profile (hoặc manually update `env.php`)

### Runtime Profile Usage

Khi Magento application đang chạy và cần read DB Information Schema:
- Necessary implementation được select dựa trên profile trong `env.php`
- Profile được use để resolve correct provider implementations

## 🔄 Alternative Approach

Alternative approach là reuse existing interfaces và add replaceability ở level của declarative schema.

### Schema Builder Enhancement

```php
\Magento\Framework\Setup\Declaration\Schema\Db\SchemaBuilder
```

Should accept `\Magento\Framework\Setup\Declaration\Schema\Db\DbSchemaReaderFactory` cho phép create database-specific implementations của `DbSchemaReaderInterface` cho given connection.

### Factory Pattern

```php
\Magento\Framework\Setup\Declaration\Schema\Db\DbSchemaReaderFactory
```

Will depend on `\Magento\Framework\App\DeploymentConfig` để get configuration cho connection, `model` sẽ contain name của database adapter.

### Similar Approach for Other Interfaces

Similar approach cần được apply cho clients của:
1. `\Magento\Framework\Setup\Declaration\Schema\Db\DDLTriggerInterface`
2. `\Magento\Framework\Setup\Declaration\Schema\Db\DbSchemaWriterInterface`
3. `\Magento\Framework\Setup\Declaration\Schema\Db\DbDefinitionProcessorInterface`

## 🔧 Adapter Replaceability

### Current State

`\Magento\Framework\Model\ResourceModel\Type\Db\ConnectionFactoryInterface` hiện tại returns instance của `Magento\Framework\App\ResourceConnection\ConnectionAdapterInterface` được define bởi preference.

### Proposed Enhancement

Should resolve database-specific adapter dựa trên configuration:
- `model` parameter được use để configure database-specific adapters
- Default value là `mysql4`
- Propose add 2 values: `mysql` và `mariadb`
- `mysql4` sẽ là alias cho `mysql`

## ⚠️ Considerations

### Leaky Interface

`\Magento\Framework\DB\Adapter\AdapterInterface` có methods như `describeTable` return raw values từ database engine. Đây là **leaky interface**.

**Solution**: 
- Should have interfaces return normalized data và compatible với all databases
- Methods không return normalized data cần được deprecated trên `AdapterInterface`

## 📚 Resources

- [Information Schema - Wikipedia](https://en.wikipedia.org/wiki/Information_schema)
- [MariaDB Information Schema COLUMNS](https://mariadb.com/kb/en/library/information-schema-columns-table/)
- [MySQL Information Schema COLUMNS](https://dev.mysql.com/doc/refman/5.7/en/columns-table.html)
- [MDEV-13132](https://jira.mariadb.org/browse/MDEV-13132) - MariaDB issue tracker về behavior change của `COLUMN_DEFAULT`

## 🔗 References

- [Declarative Schema Database Compatibility](https://github.com/magento/architecture/blob/main/design-documents/database/declarative-schema-database-compatibility.md)
- [Service Isolation Architecture](./service-isolation.md)

---

**Next**: [GraphQL Architecture](./graphql-architecture.md)

