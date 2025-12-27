# E2E Order and Checkout Flow

## 📋 Tổng Quan

End-to-End (E2E) Order và Checkout Flow là critical business processes của Magento 2 e-commerce platform. Document này phân tích chi tiết về alternative checkout flow, order placement flow, và improvements được proposed để optimize performance và user experience.

## 🎯 Current Checkout Flow

### Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant Cart
    participant Catalog
    participant Quote
    participant Totals
    participant Checkout
    participant Payment
    participant Order
    
    User->>Cart: Add Product
    Cart->>Catalog: Get Product Details
    User->>Cart: View Cart
    Cart->>Quote: Load Quote
    Quote->>Totals: Estimate Totals
    
    User->>Checkout: Proceed to Checkout
    User->>Checkout: Enter Shipping Address
    Checkout->>Totals: Calculate Shipping Rates
    Totals->>Quote: Recalculate Totals
    
    User->>Checkout: Select Payment Method
    User->>Checkout: Apply Discount/Gift Card
    Checkout->>Totals: Recalculate Totals
    
    User->>Checkout: Place Order
    Checkout->>Payment: Process Payment
    Payment->>Order: Create Order
    Order-->>User: Order Confirmation
```

### Current Issues

1. **Multiple recalculations**: Most actions like page reloading, retrieving shipping rates, applying discounts trigger whole cart/quote recalculation
2. **Unpredictable behavior**: Different calculators can operate với same data, behavior might be unpredictable
3. **Performance**: Too many database queries và calculations
4. **Complexity**: Difficult to customize và extend

## 🚀 Alternative Checkout Flow

### Key Concepts

#### Cart vs Quote

- **Cart**: Just a container cho items user wants to purchase. Created as soon as user adds product to cart. Data từ cart entity should be enough để render mini-cart và cart pages (với totals estimation). Taxes và other adjustments are not calculated tại these steps.

- **Quote**: Contains full breakdown của all adjustments calculated. Provides user với total he has to pay cho items trong cart.

#### Quote Splitting

It is possible to split cart items into separate quotes:
- Based on shipping addresses
- Based on shipping sources

Each quote is used để create separate order.

#### Quote TTL

Quote will have time to live (TTL) based on different factors:
- Coupon expiration time
- Stock availability
- Available store credit
- etc.

#### Multiple Payment Methods

Multiple payment methods (với independent billing address each) can be selected during each order creation.

## 🔄 Uni-directional Checkout Flow

### Data Flow

```mermaid
graph TB
    subgraph "Uni-directional Flow"
        Cart[Cart]
        Catalog[Catalog]
        Quote[Quote]
        PIM[PIM]
        Shipping[Shipping Rates]
        Coupons[Coupons]
        StoreCredit[Store Credit]
        Order[Order]
    end
    
    Cart -->|Depends on| Catalog
    Quote -->|Depends on| PIM
    Quote -->|Depends on| Shipping
    Quote -->|Depends on| Coupons
    Quote -->|Depends on| StoreCredit
    Cart -->|Provides data| Quote
    Quote -->|Provides data| Order
    Order -.->|No knowledge| Catalog
    Order -.->|No knowledge| Quote
    Order -.->|No knowledge| Cart
```

**Key Principle**: Order will not have any knowledge về Catalog, Quote, Cart.

### Flow Steps

```mermaid
sequenceDiagram
    participant User
    participant Cart
    participant Quote
    participant Shipping
    participant Payment
    participant Totals
    participant Order
    
    User->>Cart: Add Item (with all attributes)
    Cart->>Totals: Estimate Basic Price
    
    User->>Cart: Proceed to Checkout
    Cart->>Quote: Create Quote (no totals)
    
    User->>Quote: Specify Shipping Address
    Quote->>Shipping: Get Shipping Methods
    Shipping-->>Quote: Available Methods
    
    User->>Quote: Select Payment Method
    User->>Quote: Apply Discounts/Gift Cards
    Quote->>Totals: Calculate Totals
    
    User->>Quote: Place Order
    Quote->>Order: Create Order
    Order-->>User: Order Confirmation
```

## 📦 Quote Creation Flow

### When Quote is Created?

Quote should be created từ Cart sau khi customer clicks `Proceed to Checkout`. Trên API level, it will be separate service contract như `QuoteEstimator::create`.

### Quote Immutability

After quote is created, it became **immutable object** và chỉ totals can be recalculated (totals will be represented như separate object). Nếu list của items should be changed, a new quote object should be created.

### Quote Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created: Proceed to Checkout
    Created --> Calculating: Request Totals
    Calculating --> Calculated: Totals Ready
    Calculated --> Calculating: Recalculate
    Calculated --> Expired: TTL Expired
    Calculated --> Placed: Place Order
    Placed --> [*]
    Expired --> [*]
```

## 💰 Totals Calculation Improvements

### Current Approach Issues

- Changes trong quote object
- Quote totals collector is difficult to customize
- Complicated logic để define order của totals calculation (tax before/after discount, discount/tax rules cho shipping, etc.)
- Additional calls to 3rd party systems cho shipping rate prices updating

### Proposed Solution

Quote will be **immutable object** và will operate với totals list. Each calculator will create add new totals object based on totals list và order của each calculation can be changed trong runtime.

### Totals Calculation Pipeline

```mermaid
graph TB
    subgraph "Totals Calculation Pipeline"
        Quote[Quote DTO]
        TotalsList[Totals List]
        Calc1[Subtotal Calculator]
        Calc2[Shipping Calculator]
        Calc3[Tax Calculator]
        Calc4[Discount Calculator]
        Calc5[Grand Total Calculator]
        NewTotals[New Totals DTO]
    end
    
    Quote --> Calc1
    TotalsList --> Calc1
    Calc1 --> Calc2
    Calc2 --> Calc3
    Calc3 --> Calc4
    Calc4 --> Calc5
    Calc5 --> NewTotals
    NewTotals --> TotalsList
```

**Benefits**:
- Do not change quote object
- Defined interface cho totals
- Change order của calculation trong runtime
- Visualize list của calculators và their order

### Totals Calculation Priority

Current implementation allows to specify priority của calculators execution:

- 100 Subtotal
- 190 Gift Wrapping
- 200 Subtotal Tax
- 225 Weee (FPT)
- 300 Discount
- 350 Shipping
- 375 Shipping Tax
- 400 Shipping Discount
- 425 Gift Wrapping Tax
- 450 Tax
- 460 Weee (FPT) Tax
- 475 Gift Wrapping After Tax
- 550 Grand Total
- 700 Gift Card Account
- 750 Customer Balance
- 1000 Reward

**Issue**: Last three calculators (`Gift Card Account`, `Customer Balance`, `Reward`) have incorrect priority vì they adjust `Grand Total` which should be last trong list.

### Totals Storage

All totals will be persisted như JSON structure into database, which allows having dynamic totals structure cho different entities như quote, order, invoice, credit memo without increasing list của database columns.

**Example**:

```json
{
   "amount": 1002,
   "currency": "USD",
   "display_currency": "EUR",
   "currency_exchange_rate": 0.92,
   "is_applicable": true,
   "code": "totals_list",
   "totals": [
      {
         "code": "subtotal",
         "amount": 902,
         "is_applicable": true
      },
      {
         "code": "shipping",
         "amount": 100,
         "is_applicable": true
      },
      {
         "code": "discount",
         "amount": 0,
         "is_applicable": false
      },
      {
         "code": "grand_total",
         "amount": 1002,
         "is_applicable": true
      }
   ]
}
```

## 📋 Order Flow Improvements

### Current Architecture Issues

Current place order flow assumes that order will be created sau khi payment transaction is completed và approved:

- If payment transaction fails, order entity won't be saved into database
- Successful transaction does not guarantee that order will be saved into database
- If order place action fails, customer won't get any details như reserved order increment ID
- Customer waits success/failure redirect during place order flow
- Order entity state depends on payment transaction details và should be updated directly
- If order fails sau payment transaction, payment transaction won't be void hoặc refunded

### Current Flow

```mermaid
sequenceDiagram
    participant User
    participant Checkout
    participant Payment
    participant Order
    
    User->>Checkout: Place Order
    Checkout->>Payment: Process Payment
    Payment->>Payment: Authorize/Capture
    Payment-->>Checkout: Success/Failure
    Checkout->>Order: Create Order
    Order-->>User: Confirmation
```

**Problem**: Customer waits until order creation và payment transaction processing is finished.

### Desired State

To reduce timeouts, we need to split up place order và processing payment transaction operations:

- Order entity should be saved as soon as it converted từ quote và submitted to place operation
- Payment transaction execution should be asynchronous background process

### Desired Flow

```mermaid
sequenceDiagram
    participant User
    participant Checkout
    participant Order
    participant Payment
    participant Queue
    
    User->>Checkout: Place Order
    Checkout->>Order: Create Order (Immediate)
    Order-->>User: Order Confirmation
    
    Checkout->>Queue: Queue Payment Transaction
    Queue->>Payment: Process Payment (Async)
    Payment->>Order: Update Order Status
```

**Benefits**:
- Customer redirected to success/failure page immediately
- 3D Secure 2.0 standard allows assuming 95% của transactions will be successful
- Fraud check done even before placing order
- If payment transaction fails, customer gets notification và mechanism to make another payment transaction hoặc re-try previous

### CQRS Principles

Magento payment infrastructure should be separated từ Order Management:

- Payment integrations should not worry về order entities
- Payment integrations should get input details như customer data, amount, items và just execute payment operation
- Should not contain any knowledge về order và how to update it

**Implementation**:
- Sales Order Management will dispatch events
- Payment Infrastructure execute appropriate commands và dispatch other events
- Order Management will listen to payment events và update order entities và other related data

## 🔄 GraphQL Integration

GraphQL allows combining multiple queries/mutations trong same HTTP request, which reduces number của communications giữa client và backend applications.

According to proposed flow:
- Requests như getting available shipping và payment methods can be merged into single request
- Requests to select shipping method, payment, applying discount, customer balance can be combined
- Allows to do not re-calculate quote totals cho each operation và do it chỉ once cho final input data

## 📊 Benefits Summary

### Alternative Checkout Flow Benefits

- Clear boundaries giữa Cart và Quote components
- Multi-address checkout out-of-box
- Support của immutable multi-quote flow
- Unified interface via `TotalsListInterface` cho totals calculation
- One-directional flow allows reducing communication giữa components
- Possibility to separate quotes based on stock availability
- Improving API customizability và extensibility
- Performance improvements based on reducing dependencies giữa components và their communication
- Simplified và unified totals storage

### Order Flow Improvements Benefits

- Reduced timeouts
- Immediate order confirmation
- Asynchronous payment processing
- Better error handling
- Separation của concerns (CQRS)
- Service isolation alignment

## 🔗 References

- [Alternative Checkout Flow](https://github.com/magento/architecture/blob/main/design-documents/checkout/alternative-checkout-flow.md)
- [Order Flow Improvements](https://github.com/magento/architecture/blob/main/design-documents/order-flow-improvements.md)
- [Checkout Service Architecture](./checkout-service.md)
- [Service Isolation Architecture](./future-feature/service-isolation.md)

---

**Back to**: [Architecture Overview](./README.md)

