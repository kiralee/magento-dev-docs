# Service Isolation Architecture

## 📋 Tổng Quan

Service Isolation là một trong những architectural vision quan trọng nhất của Magento 2, định hướng chuyển đổi từ **monolithic modular application** sang **microservices architecture** với các services độc lập, có thể deploy và scale riêng biệt.

## 🎯 Tại Sao Cần Service Isolation?

### Current State - Vấn Đề

Magento Commerce hiện tại được thiết kế như một **monolithic modular application**:
- Codebase được chia thành các functional modules
- Nhưng tất cả modules được deploy cùng nhau
- Dẫn đến các vấn đề:

```mermaid
graph TB
    subgraph "Current State - Monolith"
        A[Module A] -->|Direct Dependency| B[Module B]
        B -->|Direct Dependency| C[Module C]
        C -->|Direct Dependency| A
        D[Module D] -->|Direct Dependency| B
    end
    
    subgraph "Problems"
        P1[Hard to scale independently]
        P2[Deploy as whole]
        P3[Undesired dependencies]
        P4[No clear ownership]
    end
```

**Vấn đề cụ thể:**

1. **Undesired Dependencies**: Dễ dàng tạo ra dependencies không mong muốn giữa các services vì chúng không được deploy và test độc lập
2. **Deployment**: Phải deploy toàn bộ application như một khối
3. **Scaling**: Không thể scale từng service độc lập
4. **Maintenance**: Khó maintain và test từng service riêng biệt

### Desired State - Giải Pháp

Application sẽ bao gồm các **technically independent services**:
- Có thể deploy riêng biệt hoặc cùng nhau
- Có thể scale độc lập
- Có thể replace và maintain riêng biệt

```mermaid
graph TB
    subgraph "Desired State - Microservices"
        BFF1[Storefront BFF]
        BFF2[Admin BFF]
        BFF3[GraphQL BFF]
        
        BFF1 -->|Service Contract| Catalog[Catalog Service]
        BFF1 -->|Service Contract| Checkout[Checkout Service]
        BFF2 -->|Service Contract| Catalog
        BFF2 -->|Service Contract| Order[Order Service]
        BFF3 -->|Service Contract| Catalog
        BFF3 -->|Service Contract| Checkout
    end
    
    subgraph "Benefits"
        B1[Independent scaling]
        B2[Granular releases]
        B3[Clear ownership]
        B4[Easier to experiment]
    end
```

## 🏗️ Kiến Trúc Service Isolation

### Service Contracts - Nền Tảng

**Service Contracts** là bước đầu tiên hướng tới service isolation:

- Mỗi module định nghĩa API của nó thông qua **Service Contracts** (PHP interfaces)
- Service Contracts có thể được gọi:
  - Trong cùng PHP process (monolith)
  - Hoặc từ xa qua REST, SOAP, AMQP APIs (distributed)

```php
// Service Contract Example
interface CartRepositoryInterface
{
    /**
     * Save quote
     *
     * @param \Magento\Quote\Api\Data\CartInterface $quote
     * @return \Magento\Quote\Api\Data\CartInterface
     */
    public function save(\Magento\Quote\Api\Data\CartInterface $quote);
}
```

### Application Decomposition to Services

#### 1. Entry Point Services (BFFs - Backend for Frontend)

**BFF Pattern**: Client-specific logic được tách khỏi business logic và đặt trong các endpoint services riêng biệt.

Mỗi application client sẽ có một BFF riêng:

```mermaid
graph LR
    subgraph "Clients"
        PWA[PWA App]
        Mobile[Mobile App]
        Admin[Admin UI]
        POS[Point of Sale]
    end
    
    subgraph "BFFs"
        PWA_BFF[Storefront PWA Launcher]
        GraphQL_BFF[Storefront GraphQL Endpoint]
        Admin_BFF[Admin Server-side]
    end
    
    subgraph "Domain Services"
        Catalog[Catalog Service]
        Checkout[Checkout Service]
        Order[Order Service]
    end
    
    PWA --> PWA_BFF
    Mobile --> GraphQL_BFF
    Admin --> Admin_BFF
    
    PWA_BFF --> Catalog
    GraphQL_BFF --> Checkout
    Admin_BFF --> Order
```

**Các BFFs được xác định:**

1. **Storefront server-side content generation**
   - Existing UI (sẽ deprecated sau này)

2. **Storefront PWA launcher**
   - Launch PWA Application shell với page data
   - Routing cho storefront scenarios

3. **Storefront GraphQL endpoint**
   - Serve GraphQL requests từ PWA application
   - Có thể merge với Storefront PWA launcher

4. **Admin server-side content generation**
   - Dùng bởi admin app và integrations
   - Chủ yếu CRUD operations
   - Token-based authentication
   - ACL-based authorization
   - REST API

#### 2. Business Logic Services (Domain Services)

Functionality chịu trách nhiệm cho business logic được đặt trong **Domain services**. Mỗi self-sufficient business process nằm trong một Domain service riêng biệt.

**Các Domain Services được xác định:**

```mermaid
graph TB
    subgraph "Domain Services"
        Catalog[Catalog Service]
        Checkout[Checkout Service]
        Order[Order Service]
        Customer[Customer Service]
        Inventory[Inventory Service]
        Payment[Payment Service]
        Shipping[Shipping Service]
        CMS[CMS Service]
    end
    
    subgraph "Modules Mapping"
        Catalog --> C1[Magento/Catalog]
        Catalog --> C2[Magento/CatalogGraphql]
        Catalog --> C3[Magento/ConfigurableProduct]
        
        Checkout --> CH1[Magento/Checkout]
        Checkout --> CH2[Magento/Quote]
        Checkout --> CH3[Magento/Multishipping]
        
        Order --> O1[Magento/Sales]
        Order --> O2[Magento/SalesSequence]
    end
```

**Service Mapping:**

- **Catalog Service**
  - `Magento/Catalog`
  - `Magento/CatalogGraphql`
  - `Magento/ConfigurableProduct`
  - `Magento/Downloadable`
  - `Magento/BundleProduct`
  - ...

- **Checkout Service**
  - `Magento/Checkout`
  - `Magento/Quote`
  - `Magento/Multishipping`
  - `Magento/CheckoutAgreements`
  - ...

- **Order Service**
  - `Magento/Sales`
  - `Magento/SalesSequence`
  - ...

## 🔑 Design Principles

### 1. Platform Consistency

Platform và main APIs phải giữ nguyên:
- PHP
- Magento Framework

### 2. Cloud-Native

Magento application tuân theo principles của [12-factor application](https://12factor.net/):
- Codebase
- Dependencies
- Config
- Backing services
- Build, release, run
- Processes
- Port binding
- Concurrency
- Disposability
- Dev/prod parity
- Logs
- Admin processes

### 3. General Principles

#### Service Contracts
- **Current service contracts SHOULD BE preserved** cho backward compatibility
- **All new service contracts MUST follow** design principles trong technical guidelines

#### Operations
- **All operations MUST BE idempotent**: Network communication không đáng tin cậy, retries sẽ được yêu cầu
- **Sagas SHOULD BE used** cho consistency của distributed operations
- **All new service contracts SHOULD expose asynchronous APIs**
- **All new state modifying operations SHOULD expose bulk APIs**
- **All Domain service operations MUST BE stateless**

#### Data Dependencies
- **There MUST BE NO data dependencies between services**
- **Command & Query responsibility segregation**: Storefront APIs cho data immutable trong storefront (catalog) nên được optimize cho data retrieval

#### Session Management
- **Domain services MUST NOT manage session**, đây là responsibility của BFF
- APIs của services phải explicitly declare tất cả required arguments

## 📐 Services Decomposition Guidelines

### Guideline 1: Store/Website Information

Services **should not maintain** information về available stores/websites. Services có thể:
- Store scoped information (quote, configuration, reviews, etc.)
- Validate store/website information từ websites service nếu cần
- Omit validation nếu không critical

### Guideline 2: Directory Data

Directory data (countries, cities, states) nên được:
- Reuse giữa different services
- Move to configuration để share across services
- Không cần directory service riêng (vì data này hầu như không thay đổi)

### Guideline 3: Session Handling

- **Session handling là responsibility của BFF**
- BFF có thể pass user data đến service nếu cần

### Guideline 4: Reporting

Cho reporting purposes:
- Services **should publish events** trong message queue với data cho reporting services
- Reporting service consume và aggregate data
- Service publish excessive data sau sanitation để minimize changes khi reports evolve

### Guideline 5: Code Reuse

Cần cân nhắc **disadvantage của code reuse** khi apply decomposition:
- Sharing code giữa different services nghĩa là khi update một service, có thể cần redeploy service khác
- Cần đảm bảo không require redeploy cùng lúc

### Guideline 6: Efficient Communication

Tất cả network calls cần được evaluate và unnecessary calls nên được eliminate:

**Techniques để reduce số lượng calls:**

1. **Group calls**: Related data có thể được request trong một call
2. **Move logic to separate scenario**: Ví dụ, validate QTY trên shopping cart page thay vì mỗi quote load
3. **Eliminate unnecessary operations**: Ví dụ, websites/stores validation có thể không cần trong checkout service
4. **Service owns data**: Mỗi service nên own configuration của nó
5. **Create new service**: Ví dụ, service để calculate totals cho cart giúp reduce calls

### Guideline 7: Service-Specific Interfaces

Services có thể có separate interfaces:
- Checkout service có thể có ProductInterface riêng chỉ chứa fields cần thiết
- Nếu cần thêm fields, có thể extend interface (nhưng là breaking change)
- Alternative: Define fields cần thiết trong configuration và generate interface/DTO
- Checkout service có thể request fields cần thiết từ Catalog service

### Guideline 8: API Compatibility

- **Web API của BFF should not change**
- BFF có thể expose composite operations hoặc proxy operations
- API của services có thể change trong transition nhưng sau đó phải giữ backwards compatible

### Guideline 9: Resource Sharing

- **Resources should not be shared** giữa different services
- Multiple Checkout instances có thể dùng cùng database
- Nhưng Checkout và Catalog **cannot** dùng cùng database

### Guideline 10: Data Interfaces

- Nếu interfaces missing data, cần modify để include missing data

### Guideline 11: DTOs

- **DTOs should be lightweight**
- Models nên được convert to DTOs

### Guideline 12: Translation

- Translation files nên ở **Storefront modules deployed on BFF**

### Guideline 13: Extension Mechanisms

Extension mechanisms cho service giống như monolith:
- Framework level (modules, DI, plugins, etc.)
- Extension points provided bởi individual modules

### Guideline 14: Working with Data

**Consumers:**
- Should accept unknown fields (ignore fields không dùng)
- Should validate only against required fields

**Producers:**
- Should ignore unknown attributes
- Returning more data is always backwards compatible
- Returning less data is breaking change

### Guideline 15: Minimize Redeployments

Design services và APIs để minimize số services cần redeploy khi một service change:
- Follow best practices về working with data
- Use API versioning
- Be cautious về code reuse

### Guideline 16: Framework vs Infrastructure

- **Framework should not manage**: retries, timeouts, circuit breaking, load balancing
- **Service mesh should be used** thay vì implement trong application

## 🚀 Implementation Roadmap

### Phase 1: Foundation
- Expand framework cho AMQP và Worker management
- Review queue interfaces
- Standardize data structure
- Error handling, logging và alerting

### Phase 2: Service Isolation
- Isolate Catalog Service
- Isolate Checkout Service
- Isolate Order Service
- ...

### Phase 3: BFF Implementation
- Storefront PWA Launcher
- GraphQL Endpoint
- Admin BFF

## 📊 Benefits

1. **Easier to comprehend**: Services với ít dependencies hơn
2. **Easier for System Integrators**: Replace Magento built-in services với third-party systems
3. **Independent scaling**: Services có thể scale độc lập
4. **Clear ownership**: Teams có clear ownership boundaries
5. **Granular releases**: Services có thể release độc lập
6. **Appropriate storage models**: Dễ dàng sử dụng data storage phù hợp hơn
7. **Easier to experiment**: Dễ dàng experiment và replace services

## 🔗 References

- [Service Isolation Implementation](https://github.com/magento/architecture/tree/main/design-documents/service-isolation)
- [Services Decomposition Guidelines](./service-isolation.md#services-decomposition-guidelines)
- [12-Factor App](https://12factor.net/)
- [Tolerant Reader Pattern](https://martinfowler.com/bliki/TolerantReader.html)

---

**Next**: [Checkout Service Architecture](./checkout-service.md)

