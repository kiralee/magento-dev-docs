# Testing in Magento 2

## Overview

Magento 2 provides a comprehensive testing system with multiple test types to ensure code quality. All tests are organized in the `dev/tests/` directory.

## Testing Structure

```mermaid
graph TB
    subgraph "dev/tests/"
        IntegrationTests["integration/<br/>Integration Tests"]
        UnitTests["unit/<br/>Unit Tests"]
        APIFunctionalTests["api-functional/<br/>API Functional Tests"]
        StaticTests["static/<br/>Static Analysis Tests"]
        SetupIntegrationTests["setup-integration/<br/>Setup Integration Tests"]
        AcceptanceTests["acceptance/<br/>Acceptance Tests"]
    end
    
    subgraph "Test Frameworks"
        PHPUnit["PHPUnit<br/>^10.5"]
        MFTF["MFTF<br/>Functional Testing Framework"]
        PHPStan["PHPStan<br/>^1.9"]
        PHPCsFixer["PHP CS Fixer<br/>^3.22"]
    end
    
    IntegrationTests --> PHPUnit
    UnitTests --> PHPUnit
    APIFunctionalTests --> PHPUnit
    StaticTests --> PHPStan
    StaticTests --> PHPCsFixer
    AcceptanceTests --> MFTF
```

## Test Types

### Unit Tests

Test individual classes in isolation:

```mermaid
graph LR
    UnitTest["Unit Test<br/>Test/Unit/"]
    MockDependencies["Mock Dependencies"]
    TestClass["Test Class"]
    AssertResults["Assert Results"]
    
    UnitTest --> MockDependencies
    MockDependencies --> TestClass
    TestClass --> AssertResults
```

**Location**: `dev/tests/unit/` or `Test/Unit/` in module

**Example**:
```php
class ProductTest extends \PHPUnit\Framework\TestCase
{
    public function testGetName()
    {
        $product = $this->createMock(\Magento\Catalog\Model\Product::class);
        $product->method('getName')->willReturn('Test Product');
        $this->assertEquals('Test Product', $product->getName());
    }
}
```

### Integration Tests

Test interactions between modules and database:

```mermaid
sequenceDiagram
    participant Test as Integration Test
    participant Bootstrap as Test Bootstrap
    participant Database as Database
    participant Module as Module Under Test
    
    Test->>Bootstrap: setUp()
    Bootstrap->>Database: Create test database
    Bootstrap->>Module: Load module
    Test->>Module: Execute test
    Module->>Database: Query/Update
    Database-->>Module: Results
    Module-->>Test: Assert results
    Test->>Bootstrap: tearDown()
    Bootstrap->>Database: Cleanup
```

**Location**: `dev/tests/integration/` or `Test/Integration/` in module

### API Functional Tests

Test REST and GraphQL APIs:

```mermaid
graph TB
    APITest["API Functional Test"]
    WebapiAbstract["WebapiAbstract<br/>Base Test Class"]
    GraphQLTest["GraphQL Test"]
    RESTTest["REST Test"]
    
    APITest --> WebapiAbstract
    WebapiAbstract --> GraphQLTest
    WebapiAbstract --> RESTTest
```

**Location**: `dev/tests/api-functional/`

**Example GraphQL Test**:
```php
class ProductSearchTest extends \Magento\TestFramework\TestCase\WebapiAbstract
{
    public function testProductsQuery()
    {
        $query = <<<QUERY
{
    products(filter: {category_id: {eq: "3"}}) {
        items {
            sku
            name
        }
    }
}
QUERY;
        $response = $this->graphQlQuery($query);
        $this->assertArrayHasKey('products', $response);
    }
}
```

### Static Tests

Static analysis and code style:

```mermaid
graph TB
    StaticTest["Static Tests"]
    PHPStanTest["PHPStan<br/>Static Analysis"]
    CSFixerTest["PHP CS Fixer<br/>Code Style"]
    DependencyTest["Dependency Tests"]
    
    StaticTest --> PHPStanTest
    StaticTest --> CSFixerTest
    StaticTest --> DependencyTest
```

**Location**: `dev/tests/static/`

## Test Execution Flow

```mermaid
sequenceDiagram
    participant Developer
    participant PHPUnit as PHPUnit Runner
    participant Bootstrap as Test Bootstrap
    participant Database as Test Database
    participant Module as Module Code
    
    Developer->>PHPUnit: Run tests
    PHPUnit->>Bootstrap: Initialize
    Bootstrap->>Database: Setup test database
    Bootstrap->>Module: Load modules
    PHPUnit->>Module: Execute test methods
    Module->>Database: Perform operations
    Database-->>Module: Return results
    Module-->>PHPUnit: Test results
    PHPUnit->>Bootstrap: Cleanup
    Bootstrap->>Database: Teardown
    PHPUnit-->>Developer: Test report
```

## Test Fixtures

Fixtures provide test data:

```mermaid
graph TB
    Fixture["Test Fixture"]
    SetupFixture["Setup Fixture<br/>Creates test data"]
    RollbackFixture["Rollback Fixture<br/>Cleans up test data"]
    
    Fixture --> SetupFixture
    Fixture --> RollbackFixture
```

**Example**:
```php
// _files/product_simple.php
$product = $objectManager->create(\Magento\Catalog\Model\Product::class);
$product->setSku('simple-product')
    ->setName('Simple Product')
    ->save();

// _files/product_simple_rollback.php
$product = $productRepository->get('simple-product');
$productRepository->delete($product);
```

## Test Configuration

### phpunit.xml

```xml
<phpunit>
    <testsuite name="Magento Unit Tests">
        <directory>../../../app/code/*/*/Test/Unit</directory>
    </testsuite>
</phpunit>
```

### Test Framework

```mermaid
graph TB
    TestFramework["Magento Test Framework"]
    TestCase["Abstract Test Cases"]
    FixtureLoader["Fixture Loader"]
    MockBuilder["Mock Builder"]
    DatabaseHelper["Database Helper"]
    
    TestFramework --> TestCase
    TestFramework --> FixtureLoader
    TestFramework --> MockBuilder
    TestFramework --> DatabaseHelper
```

## Best Practices

1. **Unit Tests**: Test business logic in isolation
2. **Integration Tests**: Test module interactions and database operations
3. **API Tests**: Test API endpoints and responses
4. **Static Tests**: Ensure code quality and standards

## References

- [Testing Documentation](https://github.com/magento/magento2)
- [PHPUnit Documentation](https://phpunit.de/)
- [MFTF Documentation](https://github.com/magento/magento2-functional-testing-framework)

