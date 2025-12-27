# Testing trong Magento 2

## Tổng Quan

Magento 2 cung cấp hệ thống testing toàn diện với nhiều loại test khác nhau để đảm bảo chất lượng code. Tất cả các test được tổ chức trong thư mục `dev/tests/`.

### Tại Sao Cần Testing?

Testing đảm bảo:
- **Code quality**: Code hoạt động đúng như mong đợi
- **Regression prevention**: Tránh bugs khi thay đổi code
- **Documentation**: Tests là documentation sống về cách code hoạt động
- **Confidence**: Tự tin khi refactor hoặc thay đổi code
- **CI/CD**: Tích hợp vào quy trình CI/CD

### Testing Pyramid

```
        /\
       /  \      E2E Tests (Acceptance)
      /____\     - Ít nhất, chậm nhất, đắt nhất
     /      \    
    /________\   Integration Tests
   /          \  - Vừa phải, test interactions
  /____________\ 
                 Unit Tests
                 - Nhiều nhất, nhanh nhất, rẻ nhất
```

**Nguyên tắc:**
- **Unit tests**: Nhiều nhất, test từng class riêng lẻ
- **Integration tests**: Vừa phải, test interactions giữa components
- **E2E tests**: Ít nhất, test toàn bộ flow từ đầu đến cuối

## Cấu Trúc Testing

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

## Các Loại Test

### Unit Tests

Unit tests test các class riêng lẻ trong isolation, không phụ thuộc vào database, external services, hoặc các classes khác.

**Đặc điểm:**
- **Nhanh**: Chạy trong vài milliseconds
- **Isolated**: Không phụ thuộc vào external resources
- **Mock dependencies**: Sử dụng mocks cho dependencies
- **Deterministic**: Kết quả luôn giống nhau

```mermaid
graph LR
    UnitTest["Unit Test<br/>Test/Unit/"]
    MockDependencies["Mock Dependencies<br/>Database, Services, etc."]
    TestClass["Test Class<br/>Business Logic"]
    AssertResults["Assert Results<br/>Verify Behavior"]
    
    UnitTest --> MockDependencies
    MockDependencies --> TestClass
    TestClass --> AssertResults
```

**Vị trí**: 
- `dev/tests/unit/` - Global unit tests
- `app/code/Vendor/Module/Test/Unit/` - Module-specific tests

**Ví dụ cơ bản**:
```php
<?php
namespace Vendor\Module\Test\Unit\Model;

use PHPUnit\Framework\TestCase;
use Vendor\Module\Model\Product;

class ProductTest extends TestCase
{
    public function testGetName()
    {
        $product = $this->createMock(\Magento\Catalog\Model\Product::class);
        $product->method('getName')->willReturn('Test Product');
        
        $this->assertEquals('Test Product', $product->getName());
    }
}
```

**Ví dụ với mocks**:
```php
<?php
namespace Vendor\Module\Test\Unit\Service;

use PHPUnit\Framework\TestCase;
use Vendor\Module\Service\ProductService;
use Magento\Catalog\Api\ProductRepositoryInterface;

class ProductServiceTest extends TestCase
{
    protected $productRepositoryMock;
    protected $productService;
    
    protected function setUp(): void
    {
        // Mock ProductRepository
        $this->productRepositoryMock = $this->createMock(
            ProductRepositoryInterface::class
        );
        
        // Inject mock vào service
        $this->productService = new ProductService(
            $this->productRepositoryMock
        );
    }
    
    public function testGetProductBySku()
    {
        $sku = 'test-product';
        $productMock = $this->createMock(\Magento\Catalog\Model\Product::class);
        $productMock->method('getSku')->willReturn($sku);
        
        // Configure mock behavior
        $this->productRepositoryMock
            ->expects($this->once())
            ->method('get')
            ->with($sku)
            ->willReturn($productMock);
        
        // Execute
        $result = $this->productService->getProductBySku($sku);
        
        // Assert
        $this->assertEquals($sku, $result->getSku());
    }
}
```

**Best practices:**
- Test một thing tại một thời điểm
- Test names mô tả rõ behavior
- Sử dụng mocks cho tất cả dependencies
- Test cả success và failure cases

### Integration Tests

Integration tests test tương tác giữa các modules, database, và external services. Chúng sử dụng real database và real objects (không mock).

**Đặc điểm:**
- **Real database**: Sử dụng test database thật
- **Real objects**: Sử dụng real Magento objects, không mock
- **Slower**: Chậm hơn unit tests
- **More realistic**: Gần với production environment hơn

```mermaid
sequenceDiagram
    participant Test as Integration Test
    participant Bootstrap as Test Bootstrap
    participant Database as Test Database
    participant Module as Module Under Test
    participant Fixtures as Test Fixtures
    
    Test->>Bootstrap: setUp()
    Bootstrap->>Database: Create test database
    Bootstrap->>Fixtures: Load fixtures
    Fixtures->>Database: Insert test data
    Bootstrap->>Module: Load module
    Test->>Module: Execute test
    Module->>Database: Query/Update
    Database-->>Module: Results
    Module-->>Test: Assert results
    Test->>Bootstrap: tearDown()
    Bootstrap->>Database: Cleanup
    Bootstrap->>Fixtures: Rollback fixtures
```

**Vị trí**: 
- `dev/tests/integration/` - Global integration tests
- `app/code/Vendor/Module/Test/Integration/` - Module-specific tests

**Ví dụ**:
```php
<?php
namespace Vendor\Module\Test\Integration\Model;

use Magento\TestFramework\Helper\Bootstrap;
use Magento\Catalog\Api\ProductRepositoryInterface;
use Magento\Framework\Exception\NoSuchEntityException;

class ProductRepositoryTest extends \PHPUnit\Framework\TestCase
{
    /**
     * @var ProductRepositoryInterface
     */
    protected $productRepository;
    
    protected function setUp(): void
    {
        $objectManager = Bootstrap::getObjectManager();
        $this->productRepository = $objectManager->get(
            ProductRepositoryInterface::class
        );
    }
    
    /**
     * @magentoDataFixture Magento/Catalog/_files/product_simple.php
     */
    public function testGetProduct()
    {
        $sku = 'simple';
        $product = $this->productRepository->get($sku);
        
        $this->assertNotNull($product);
        $this->assertEquals($sku, $product->getSku());
    }
    
    /**
     * @magentoDataFixture Magento/Catalog/_files/product_simple.php
     */
    public function testDeleteProduct()
    {
        $sku = 'simple';
        $product = $this->productRepository->get($sku);
        
        $this->productRepository->delete($product);
        
        $this->expectException(NoSuchEntityException::class);
        $this->productRepository->get($sku);
    }
}
```

**Annotations:**
- `@magentoDataFixture`: Load test data từ fixture file
- `@magentoAppIsolation`: Isolate application state
- `@magentoDbIsolation`: Isolate database state

### API Functional Tests

Test REST và GraphQL APIs:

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

**Vị trí**: `dev/tests/api-functional/`

**Ví dụ GraphQL Test**:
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

Static analysis và code style:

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

**Vị trí**: `dev/tests/static/`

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

Fixtures cung cấp test data:

```mermaid
graph TB
    Fixture["Test Fixture"]
    SetupFixture["Setup Fixture<br/>Creates test data"]
    RollbackFixture["Rollback Fixture<br/>Cleans up test data"]
    
    Fixture --> SetupFixture
    Fixture --> RollbackFixture
```

**Ví dụ**:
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

### Unit Tests
1. **Test một thing tại một thời điểm**: Mỗi test method chỉ test một behavior
2. **Sử dụng mocks**: Mock tất cả dependencies
3. **Test names mô tả rõ**: `testGetProductReturnsProductWhenSkuExists()`
4. **Test cả success và failure**: Test cả happy path và error cases
5. **Fast execution**: Unit tests phải chạy nhanh (< 1 second)

### Integration Tests
1. **Sử dụng fixtures**: Load test data từ fixture files
2. **Clean up**: Luôn cleanup sau mỗi test
3. **Isolate tests**: Sử dụng `@magentoDbIsolation` để isolate database
4. **Test real scenarios**: Test scenarios thực tế, không chỉ happy path
5. **Use repositories**: Sử dụng repositories thay vì direct model access

### API Tests
1. **Test contracts**: Test API contracts, không test implementation
2. **Test error cases**: Test error responses và status codes
3. **Test authentication**: Test với authenticated và unauthenticated requests
4. **Test pagination**: Test pagination và filtering
5. **Use fixtures**: Load test data trước khi test

### Static Tests
1. **Run before commit**: Chạy static tests trước khi commit code
2. **Fix all issues**: Fix tất cả issues trước khi merge
3. **Follow standards**: Tuân thủ coding standards
4. **Document exceptions**: Document nếu cần ignore một rule

## Test Execution

### Chạy Unit Tests
```bash
# Chạy tất cả unit tests
vendor/bin/phpunit dev/tests/unit/

# Chạy tests trong một module
vendor/bin/phpunit app/code/Vendor/Module/Test/Unit/

# Chạy một test class cụ thể
vendor/bin/phpunit app/code/Vendor/Module/Test/Unit/Model/ProductTest.php

# Chạy một test method
vendor/bin/phpunit --filter testGetName app/code/Vendor/Module/Test/Unit/
```

### Chạy Integration Tests
```bash
# Chạy tất cả integration tests
vendor/bin/phpunit dev/tests/integration/

# Chạy tests trong một module
vendor/bin/phpunit app/code/Vendor/Module/Test/Integration/

# Chạy với coverage
vendor/bin/phpunit --coverage-html coverage/ dev/tests/integration/
```

### Chạy Static Tests
```bash
# PHPStan
vendor/bin/phpstan analyse app/code/Vendor/Module/

# PHP CS Fixer
vendor/bin/php-cs-fixer fix app/code/Vendor/Module/
```

## Troubleshooting

### Test không chạy
- Kiểm tra PHPUnit version: `vendor/bin/phpunit --version`
- Kiểm tra autoload: `composer dump-autoload`
- Kiểm tra bootstrap: Đảm bảo `phpunit.xml` đúng

### Integration test fails
- Kiểm tra test database: Đảm bảo test database được setup
- Kiểm tra fixtures: Đảm bảo fixture files tồn tại
- Kiểm tra isolation: Sử dụng `@magentoDbIsolation` nếu cần

### Mock không hoạt động
- Kiểm tra mock setup: Đảm bảo mock được configure đúng
- Kiểm tra expectations: Đảm bảo expectations match với actual calls

## Tài Liệu Tham Khảo

- [Testing Documentation](https://github.com/magento/magento2)
- [PHPUnit Documentation](https://phpunit.de/)
- [MFTF Documentation](https://github.com/magento/magento2-functional-testing-framework)

