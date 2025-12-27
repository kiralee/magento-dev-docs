# Testing Strategy

## 📋 Tổng Quan

Testing Strategy của Magento 2 được redesign để address current challenges với high-level testing mentality và provide better confidence trong product stability. Document này phân tích new testing strategy với focus vào layered approach và explicit test coverage.

## 🎯 Current Challenges

### Problem Statement

Despite running **20,000 - 30,000 tests per pull request**, có little to no confidence trong stability của product. Điều này means rằng vẫn cần manual regression process kéo dài weeks trong best cases.

### Root Cause

Sizable portion của problem có thể được attribute to current high-level testing mentality:
- **Prioritizes system-level black box testing** over other types of tests
- While these types of tests are necessary và good to have, they chỉ provide **implicit coverage** to code paths của concrete implementations happen to be loaded trong high-level black box tests
- They are also **expensive/difficult to maintain**
- We still need **explicit coverage** cho concrete implementations mà extension developers have hard dependencies on
- This is true cho simple code paths cũng như variations both positive và negative flows

## 🏗️ New Testing Strategy

### Layered Approach

New strategy cho testing relies on having test coverage tại each layer. Idea là have many small và fast tests. Therefore, tests **MUST be written** trong following order của granularity và higher-level the test, fewer tests there will be:

```mermaid
graph TB
    subgraph "Testing Pyramid"
        E2E[E2E Tests<br/>Few, Critical Paths]
        Integration[Integration Tests<br/>Medium, Known Collaborators]
        Unit[Unit Tests<br/>Many, Fast]
    end
    
    E2E --> Integration
    Integration --> Unit
```

### 1. Code MUST be Tested on Its Own

**Level**: Unit hoặc Integration testing as appropriate

**Purpose**: Ensure code can properly function on its own

**Coverage**: 
- Test code in isolation
- Cover all code paths
- Test both positive và negative flows
- Fast execution

**Example**:

```php
class ProductRepositoryTest extends \PHPUnit\Framework\TestCase
{
    public function testGetById()
    {
        $product = $this->productRepository->getById(1);
        $this->assertInstanceOf(ProductInterface::class, $product);
        $this->assertEquals(1, $product->getId());
    }
    
    public function testGetByIdThrowsExceptionWhenNotFound()
    {
        $this->expectException(NoSuchEntityException::class);
        $this->productRepository->getById(999);
    }
}
```

### 2. Code MUST be Shown to Work with Known Collaborators

**Level**: Integration tests

**Purpose**: Ensure code will work với its known associates

**Coverage**:
- Test với as few components as possible per test case
- Test với known collaborators (aggregators, composites, etc.)
- Ensure integration points work correctly

**Example**:

```php
class ProductRepositoryIntegrationTest extends \Magento\TestFramework\TestCase\AbstractBackendController
{
    public function testGetProductWithCategory()
    {
        $product = $this->productRepository->getById(1);
        $categories = $product->getCategoryIds();
        
        $this->assertNotEmpty($categories);
        $this->assertContains(2, $categories);
    }
}
```

### 3. WebAPI Behavior MUST be Covered by Blackbox Tests

**Level**: Blackbox tests

**Purpose**: Assert that service contracts are properly satisfied

**Coverage**:
- Test software package as whole functions properly khi everything is compiled together
- Includes REST/SOAP/GraphQL APIs
- These tests do not exclude underlying concrete implementations from being tested

**Example**:

```php
class ProductApiTest extends \Magento\TestFramework\TestCase\WebapiAbstract
{
    public function testGetProductViaRestApi()
    {
        $serviceInfo = [
            'rest' => [
                'resourcePath' => '/V1/products/1',
                'httpMethod' => \Magento\Framework\Webapi\Rest\Request::HTTP_METHOD_GET,
            ],
        ];
        
        $product = $this->_webApiCall($serviceInfo);
        
        $this->assertArrayHasKey('id', $product);
        $this->assertArrayHasKey('sku', $product);
        $this->assertEquals(1, $product['id']);
    }
}
```

### 4. MFTF Tests SHOULD Only Cover P0/P1 Scenarios

**Level**: MFTF (Magento Functional Testing Framework)

**Purpose**: Cover critical user journeys

**Coverage**:
- Chỉ cover P0/P1 testing scenarios
- Until these scenarios are all completed, product owner **MUST be consulted** cho approval của new tests
- Focus on critical paths và user journeys

**Example**:

```xml
<!-- MFTF Test: Critical Checkout Flow -->
<test name="CheckoutAsGuest">
    <annotations>
        <features value="Checkout"/>
        <stories value="Guest Checkout"/>
        <title value="Guest can complete checkout"/>
        <description value="Verify guest can add product to cart and complete checkout"/>
        <severity value="CRITICAL"/>
    </annotations>
    
    <before>
        <createData entity="SimpleProduct" stepKey="createProduct"/>
    </before>
    
    <actionGroup ref="AddSimpleProductToCart" stepKey="addProductToCart">
        <argument name="product" value="$$createProduct$$"/>
    </actionGroup>
    
    <actionGroup ref="GoToCheckoutFromMinicart" stepKey="goToCheckout"/>
    <actionGroup ref="GuestCheckoutFillingShippingSection" stepKey="fillShippingInfo"/>
    <actionGroup ref="CheckoutPlaceOrder" stepKey="placeOrder"/>
    
    <grabTextFrom selector="{{CheckoutSuccessMainSection.orderNumber}}" stepKey="grabOrderNumber"/>
    <assertNotEmpty stepKey="assertOrderNumber">
        <actualResult type="const">$grabOrderNumber</actualResult>
    </assertNotEmpty>
</test>
```

## 📋 @api Annotation Requirement

### Explicit Test Coverage

**Any class marked với `@api` annotation MUST be covered với explicit test coverage** via integration hoặc unit tests.

**Requirements**:
- These tests **MUST test** concrete implementation's behavior trong way that **can not be inadvertently changed** outside của test itself
- **Example**: Testing concrete class through DI preference is not safe vì it could be overridden via configuration của another loaded module

**Example**:

```php
/**
 * @api
 */
class ProductRepository implements ProductRepositoryInterface
{
    // Implementation
}

// Test MUST test ProductRepository directly, not through interface
class ProductRepositoryTest extends \PHPUnit\Framework\TestCase
{
    public function testGetById()
    {
        // Test concrete implementation
        $repository = $this->objectManager->get(ProductRepository::class);
        $product = $repository->getById(1);
        
        // Assert behavior
        $this->assertInstanceOf(ProductInterface::class, $product);
    }
}
```

## 🔄 What to Test When Changing Code

### Process

1. **Before changing code hoặc writing new code**: Write passing tests (either blackbox hoặc whitebox as appropriate) cho existing behavior that doesn't already have test coverage
2. **Write code/refactor as needed**: Adding new tests as appropriate

### Example Workflow

```mermaid
sequenceDiagram
    participant Developer
    participant Tests
    participant Code
    
    Developer->>Tests: Write tests for existing behavior
    Tests->>Tests: Run tests (should pass)
    Developer->>Code: Write/refactor code
    Developer->>Tests: Add new tests for new behavior
    Tests->>Tests: Run all tests (should pass)
    Developer->>Code: Commit changes
```

## ✅ Acceptance Criteria Fulfillment

### Definition of Done

A new **Definition of Done** will be created và serve as definitive test coverage rule cho all của Magento Commerce sử dụng rules từ Design section above.

**Key Points**:
- Clear guidelines cho what constitutes "done"
- Enforceable rules cho test coverage
- Consistent application across all modules

### Training

Training presentations will also be given để help ease this transition:
- Explain new strategy
- Provide examples
- Show best practices
- Address common questions

## 🔌 Extension Points và Scenarios

### Theoretical Needs

Theoretically có thể cần add additional functionality to integration test framework để be able to cover certain types của extensibility corner cases.

**Current Status**: 
- Unclear what types của changes may need to be made tại this time
- Investigation into this issue showed that no real use cases have ever been discovered hoặc documented

### Future Considerations

Nếu real use cases are discovered:
- Framework có thể need to be extended
- New testing patterns có thể need to be developed
- Documentation sẽ need to be updated

## 📊 Testing Metrics

### Coverage Goals

- **Unit Tests**: High coverage (80%+)
- **Integration Tests**: Medium coverage (60%+)
- **API Tests**: Critical paths covered
- **MFTF Tests**: P0/P1 scenarios only

### Quality Metrics

- **Test execution time**: Fast feedback loops
- **Test maintainability**: Easy to update
- **Test reliability**: Consistent results
- **Test coverage**: Comprehensive coverage

## 🎯 Best Practices

### 1. Write Tests First (TDD)

- Write tests before implementation
- Ensures code is testable
- Provides clear requirements

### 2. Keep Tests Fast

- Unit tests should be very fast (< 1 second)
- Integration tests should be reasonably fast (< 10 seconds)
- Use mocks và stubs khi appropriate

### 3. Keep Tests Independent

- Tests should not depend on each other
- Tests should be able to run in any order
- Use setup và teardown methods

### 4. Test Behavior, Not Implementation

- Focus on what code does, not how it does it
- Tests should survive refactoring
- Test public interfaces

### 5. Use Appropriate Test Types

- Unit tests cho isolated code
- Integration tests cho component interactions
- API tests cho service contracts
- MFTF tests cho critical user journeys

## 🔗 References

- [Testing Strategy Document](https://github.com/magento/architecture/blob/main/design-documents/testing-strategy.md)
- [Service Isolation Architecture](./service-isolation.md)

---

**Next**: [DTO Pattern](./dto-pattern.md)

