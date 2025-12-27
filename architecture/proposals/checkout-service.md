# Checkout Service Architecture

## 📋 Tổng Quan

Checkout Service là một trong những services quan trọng nhất trong e-commerce flow, chịu trách nhiệm cho toàn bộ quá trình từ Add to Cart đến Place Order. Document này phân tích chi tiết về architecture, communication patterns, và optimization strategies của Checkout Service trong context của service isolation.

## 🎯 Tại Sao Cần Checkout Service Riêng Biệt?

### Business Critical Flow

Checkout là **business critical flow** của bất kỳ e-commerce platform nào:
- Ảnh hưởng trực tiếp đến conversion rate
- Yêu cầu high performance và reliability
- Cần independent scaling
- Phải handle high traffic

### Service Isolation Benefits

Tách Checkout thành service riêng biệt mang lại:
- **Independent scaling**: Scale checkout service độc lập với catalog
- **Clear boundaries**: Tách biệt business logic
- **Better performance**: Optimize riêng cho checkout flow
- **Easier maintenance**: Maintain và update độc lập

## 🔄 Communication Patterns

### Current State - Monolith

Trong monolith, các modules giao tiếp trực tiếp:

```mermaid
sequenceDiagram
    participant Client
    participant Checkout
    participant Quote
    participant Catalog
    participant Inventory
    participant Customer
    participant Payment
    
    Client->>Checkout: Add to Cart
    Checkout->>Quote: Load Quote
    Checkout->>Catalog: Get Product
    Checkout->>Inventory: Check Stock
    Checkout->>Customer: Get Customer
    Checkout->>Payment: Validate Payment
    Checkout->>Quote: Save Quote
    Checkout-->>Client: Success
```

### First Iteration - Service Boundaries

Sau khi introduce boundaries giữa modules và make network calls:

```mermaid
sequenceDiagram
    participant Client
    participant BFF
    participant Checkout Service
    participant Catalog Service
    participant Inventory Service
    participant Customer Service
    
    Client->>BFF: Add to Cart Request
    BFF->>Checkout Service: Add Item (1)
    Checkout Service->>Catalog Service: Get Product (2)
    Checkout Service->>Inventory Service: Check Stock (3)
    Checkout Service->>Customer Service: Get Customer (4)
    Checkout Service->>Checkout Service: Calculate Totals
    Checkout Service-->>BFF: Cart Updated
    BFF-->>Client: Success
```

**Vấn đề**: System makes **23 calls** và **~8.5 times slower** so với monolith.

### Optimized State - After Refactoring

Sau khi apply optimizations:

```mermaid
sequenceDiagram
    participant Client
    participant BFF
    participant Checkout Service
    participant Catalog Service
    
    Client->>BFF: Add to Cart Request
    Note over BFF: Customer + Product<br/>passed together
    BFF->>Checkout Service: Add Item (1)
    Note over Checkout Service: Inventory check<br/>disabled on load
    Checkout Service->>Catalog Service: Get Product List (2)
    Note over Checkout Service: Customer shared<br/>via registry
    Checkout Service->>Checkout Service: Calculate Totals
    Checkout Service->>Checkout Service: Save Quote
    Checkout Service-->>BFF: Cart Updated
    BFF-->>Client: Success
```

**Kết quả**: System makes **4 calls** và **~2 times slower** (sau khi add caching sẽ là **1.5 times slower**).

## 🚀 Optimization Techniques

### 1. Disable Inventory Checks on Quote Load

**Problem**: Inventory checks được thực hiện mỗi lần load quote, gây ra nhiều network calls.

**Solution**: 
- Disable inventory checks trên quote load
- Thực hiện inventory checks:
  - **Asynchronously** trên shopping cart page
  - **Synchronously** trước khi place order

### 2. Pass Customer with Customer Groups

**Problem**: Customer data được fetch nhiều lần từ different services.

**Solution**:
- Pass customer với customer groups trong add to cart operation
- Share customer data giữa multiple service contracts sử dụng registry

### 3. Disable Authorization/Authentication

**Problem**: Auth checks tạo thêm network calls.

**Solution**:
- Disable authorization và authentication trong prototype
- Implement như described trong [authentication and authorization proposal](https://github.com/magento/architecture/pull/48)

### 4. Disable Translation Configuration Loading

**Problem**: Translation configuration được load mỗi request.

**Solution**:
- Disable loading translation configuration
- Translation nên là part của BFF

### 5. Create New Service Contracts

Tạo service contracts mới để optimize:

```php
// New service contract for totals collection
interface TotalsCollectorInterface
{
    /**
     * Collect totals for quote
     *
     * @param \Magento\Quote\Api\Data\CartInterface $quote
     * @return \Magento\Quote\Api\Data\CartInterface
     */
    public function collect(\Magento\Quote\Api\Data\CartInterface $quote);
}

// Enhanced CartRepositoryInterface
interface CartRepositoryInterface
{
    /**
     * Save quote with optimized data
     *
     * @param \Magento\Quote\Api\Data\CartInterface $quote
     * @return \Magento\Quote\Api\Data\CartInterface
     */
    public function save(\Magento\Quote\Api\Data\CartInterface $quote);
}
```

### 6. Avoid Unnecessary Initialization

**Optimizations**:
- Skip `\Magento\Catalog\Model\Product::getCustomAttributes` nếu không cần
- Add missing fields to interfaces để hydration/extraction hoạt động
- Skip websites/stores và directory related logic
- Skip `prepareForCartAdvanced` - checkout service nhận product với tất cả attributes cần thiết

### 7. New Modules Structure

Introduce new modules:
- `SalesProxy`
- `QuoteProxy`
- `QuoteApi`
- `MultishippingProxy`
- `CustomerProxy`
- `CatalogProxy`
- `CheckoutProxy`
- `PaymentProxy`
- `PaypalProxy`

## 📦 API Design

### Add to Cart API

API của add to cart nên receive customer với customer group và product trong full configuration:

```json
{
    "cartItem": {
        "quote_id": "",
        "sku": "",
        "qty": "",
        "product": {
            // Full product data
        }
    },
    "customer": {
        // Customer with customer groups
    }
}
```

### More Decomposition

Sau khi move more parts của system sang services, communication có thể như sau:

```mermaid
graph TB
    subgraph "BFF"
        BFF[Storefront BFF]
    end
    
    subgraph "Services"
        Checkout[Checkout Service]
        Catalog[Catalog Service]
        Totals[Totals Service]
        Inventory[Inventory Service]
    end
    
    BFF -->|1. Add Item| Checkout
    Checkout -->|2. Get Product| Catalog
    Checkout -->|3. Calculate Totals| Totals
    Totals -->|4. Check Inventory| Inventory
    Checkout -->|5. Save| Checkout
```

**Pros**:
- Reduce calls to BFF
- Avoid intermediate state khi calculation totals done trong BFF
- Reduce backwards incompatible changes

**Cons**:
- More work cho initial iteration
- Phải decouple more services với checkout

## 💾 Transaction Management

### Current Responsibility

Hiện tại **Quote module** chịu trách nhiệm tạo order. Điều này cần được move sang **Order service** (BFF sau first iteration).

### BFF Transaction Management

BFF sẽ chịu trách nhiệm:
- Loading quote
- Managing transaction

**Transaction Flow**:

```mermaid
sequenceDiagram
    participant BFF
    participant Checkout Service
    participant Order Service
    
    BFF->>Checkout Service: Load Quote
    BFF->>BFF: Start Transaction
    BFF->>Order Service: Place Order
    alt Order Success
        BFF->>Checkout Service: Remove Quote
        alt Remove Quote Success
            BFF->>BFF: Commit Transaction
        else Remove Quote Failed
            BFF->>BFF: Retry Remove Quote
        end
    else Order Failed
        BFF->>BFF: Rollback Transaction
    end
```

**Key Points**:
- Nếu order placing failed, không cần rollback additional transactions (tất cả transactions được perform trên BFF)
- Nếu order placing successful nhưng removing quote failed, cần **retry** removing quote thay vì rollback
- Mechanism của retrying failed operations là general concern và nên được discuss riêng

## 📎 File Uploading

### Use Case

User có thể upload file cho product option của type file (ví dụ: custom logo cho product).

### Architecture

```mermaid
sequenceDiagram
    participant User
    participant BFF
    participant Checkout Service
    participant File Storage
    
    User->>BFF: Upload File
    BFF->>Checkout Service: Send File
    Checkout Service->>File Storage: Store File
    File Storage-->>Checkout Service: File UUID
    Checkout Service-->>BFF: File UUID
    BFF-->>User: File UUID
    
    Note over User,BFF: Later: User requests file
    User->>BFF: Get File
    BFF->>Checkout Service: Get File (UUID)
    Checkout Service->>File Storage: Retrieve File
    File Storage-->>Checkout Service: File Data
    Checkout Service-->>BFF: File Data
    BFF->>BFF: Cache Locally
    BFF-->>User: File
```

### Storage Options

Có 3 main options cho storing files:

1. **Cloud provided solution** (Recommended)
   - Easiest và most robust
   - AWS S3, Azure Blob Storage, etc.

2. **Mount network file system**
   - Cần tạo solution cho replication và scalability

3. **Create separate service** cho storing files
   - Cần tạo solution cho replication và scalability

**Recommendation**: Option 1 (Cloud solution) là easiest và most robust.

## ⚠️ Prototype Limitations

Prototype hiện tại có các limitations:

1. **Add to cart flow**:
   - Chỉ support simple product không có options
   - Main totals (một số totals có thể missing hoặc không add up correctly)
   - Guest customer only

2. **Place order scenario**:
   - Functional (basic flow, critical data captured)
   - Một số functionality bị broken nhưng được left broken vì easy to fix

3. **Checkout service**:
   - Vẫn chứa tất cả modules (chưa fully isolated)

## 🔄 Backwards Incompatible Changes

### 1. Adding Fields to Interfaces

- Adding fields to interfaces có thể break existing implementations
- Cần careful versioning

### 2. New Service Contracts

- Introducing new service contracts trong monolith sẽ become services trong tương lai
- Có thể keep backwards compatible bằng cách make service contracts use new service

### 3. Enhanced Service Contracts

- Adding new fields to service contracts (ví dụ: passing customer trong `GuestCartItemRepositoryInterface::save`)
- Có thể keep backwards compatible bằng cách:
  - Monolith dùng old service contracts
  - Distributed setup dùng new ones

### 4. Different Field Sets

- Có thể không muốn send tất cả data cho entity qua network
- Approach này sẽ dẫn đến different sets of fields được pass trong monolith vs distributed deployment

### 5. Events

- Events có thể change behavior
- Cần careful migration

### 6. Service Contract Responsibilities

- **Quote module** hiện tại responsible cho saving order nhưng should not be
- Saving order should be responsibility của **Order service** (Sales modules)
- `\Magento\Bundle\Model\Product\Type::_prepareProduct` logic sẽ phải move sang checkout service cho efficiency
- Có thể done backwards compatible way

## ❓ Open Questions

### 1. EAV Attributes Instantiation

**Question**: Instantiation của models cho entities có EAV attributes dẫn đến database queries.

**Answer**: Cần refactor models thành DTOs.

### 2. Data Format Differences

**Question**: Format của data API receives khác với format service contracts use (ví dụ: date là string trong API nhưng array trong interfaces).

**Answer**: Leave external API cho backwards compatibility, introduce new types cho services.

### 3. Hydration/Extraction Triggers

**Question**: Hydration/extraction cho certain entities triggers initialization của resource models/queries to database (ví dụ: `ProductInterface`).

**Answer**: These interfaces cannot be shared, cần investigate separately.

### 4. Missing Fields

**Question**: Nhiều fields không phải part của data interfaces.

**Answer**: Add fields to interfaces.

### 5. Quote Identifiers

**Question**: BFF should not know về numeric quote identifiers.

**Answer**: Use masked IDs hoặc UUIDs.

## 📊 Performance Metrics

### Before Optimization
- **Network calls**: 23 calls
- **Performance**: ~8.5x slower than monolith

### After Optimization
- **Network calls**: 4 calls
- **Performance**: ~2x slower (với caching: ~1.5x slower)

### Target
- **Network calls**: Minimize to essential calls only
- **Performance**: < 1.5x slower than monolith

## 🔗 References

- [Checkout Service Design Document](https://github.com/magento/architecture/blob/main/design-documents/checkout-service.md)
- [Services Decomposition Guidelines](./service-isolation.md#services-decomposition-guidelines)
- [Service Isolation Architecture](./service-isolation.md)

---

**Next**: [Database Architecture](./database-architecture.md)

