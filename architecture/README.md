# 🏗️ Magento 2 Architecture Design Documents

## 📋 Tổng Quan

Folder này chứa các tài liệu phân tích chi tiết về **System Design** và **Architecture Patterns** của Magento 2, được tổng hợp từ các design documents trong repository [magento/architecture](https://github.com/magento/architecture).

### ⚠️ Lưu Ý Quan Trọng Về Repo `magento/architecture`

**Repo `magento/architecture` KHÔNG phải là official documentation về current architecture!**

Theo README của repo này:
> "This repository is created by initiative of Magento architects to **discuss with the Magento community** any open questions around Magento 2 architecture such as **design documents, proposals**, or any other architectural artifacts."
>
> "**We do not guarantee that approved changes will be delivered into Magento code base.** The purpose of the repository is to start **open discussions** with the Magento community around architectural concepts."

**Workflow của repo:**
- 📝 **Active discussions** = Open PRs (đang được thảo luận)
- ✅ **Approved proposals** = Merged PRs (đã được approve, nhưng **không đảm bảo sẽ được implement**)
- ❌ **Declined proposals** = Closed (not merged) PRs (đã bị từ chối)

**Vậy các documents trong folder này bao gồm:**
- ✅ **Current Architecture** - Architecture đã được implement trong Magento 2
- 📋 **Approved Proposals** - Design documents đã được approve nhưng có thể chưa implement
- 🔮 **Future Features** - Architectural vision cho tương lai
- 💡 **Proposals** - Các đề xuất cải tiến architecture

**Khi đọc các documents, hãy chú ý:**
- Một số mô tả architecture **hiện tại** (đã implement)
- Một số là **proposals** (đề xuất cải tiến)
- Một số là **future vision** (chưa implement)

Các tài liệu này cung cấp góc nhìn sâu về:
- **Authentication** và **JWT Support**
- **Message Queue** và **Consumer Architecture**
- **Encryption/Decryption** và **Security Patterns**
- **Redis Caching** và **Cache Architecture**
- **E2E Order và Checkout Flow** và **Business Processes**
- **Checkout Service** và **E-commerce Flow Design**
- **Database Architecture** và **Schema Management**
- **GraphQL API** và **API Design Patterns**
- **Frontend Architecture** và **Technical Vision**
- **Asynchronous Operations** và **Message Queue**
- **Testing Strategy** và **Quality Assurance**
- **Data Transfer Objects (DTO)** và **Data Patterns**
- **Future Features**: Service Isolation và Microservices Architecture

## 🎯 Mục Đích

Các tài liệu trong folder này giúp developers, architects và system integrators:

1. **Hiểu rõ kiến trúc hệ thống** - Nắm vững các design patterns và architectural decisions
2. **Thiết kế solutions đúng đắn** - Áp dụng best practices khi phát triển extensions
3. **Tối ưu performance** - Hiểu cách hệ thống hoạt động để optimize hiệu quả
4. **Plan migration paths** - Chuẩn bị cho việc migrate từ monolith sang microservices
5. **Make informed decisions** - Đưa ra quyết định kỹ thuật dựa trên architectural vision

## 📁 Cấu Trúc Folder

Folder `architecture/` được tổ chức như sau:

```
architecture/
├── README.md                          # File này - tổng quan về architecture docs
├── magento-2-overview.md              # ✅ Current Architecture
├── message-queue-detailed.md          # ✅ Current Architecture
├── encrypt-decrypt-flow.md            # ✅ Current Architecture
├── database-architecture.md           # ✅ Current Architecture
├── official/                          # ✅ Official Architecture Documentation
│   ├── README.md                      # Tổng quan official docs
│   ├── architecture-layers.md         # 4 Layers Architecture
│   ├── model-resource-collection.md   # MRC Pattern
│   ├── database.md                    # Database Architecture
│   ├── caching.md                     # Caching System
│   ├── message-queue.md               # Message Queue
│   ├── extensibility.md               # Extensibility & Modularity
│   ├── framework.md                   # Framework Components
│   ├── security.md                    # Security Architecture
│   ├── dependency-injection.md        # DI System
│   ├── module-system.md               # Module System
│   ├── web-api.md                     # Web APIs
│   ├── indexing.md                    # Indexing System
│   ├── search.md                      # Search Architecture
│   ├── events.md                      # Events System
│   ├── ui-components.md               # UI Components
│   ├── layout-xml.md                  # Layout XML
│   ├── theming.md                     # Theming
│   ├── configuration.md               # Configuration System
│   ├── session.md                     # Session Management
│   └── diagrams.md                    # Official Diagrams
├── proposals/                         # 📋 Design Proposals
│   ├── authentication.md
│   ├── caching-redis.md
│   ├── e2e-order-checkout-flow.md
│   ├── checkout-service.md
│   ├── graphql-architecture.md
│   ├── frontend-architecture.md
│   ├── async-operations.md
│   ├── testing-strategy.md
│   └── dto-pattern.md
└── future-feature/                    # 🔮 Future Features
    ├── README.md
    └── service-isolation.md
```

**Giải thích:**
- **`official/`**: Chứa **Official Architecture Documentation** từ Adobe Developer và Magento DevDocs (✅ Current Architecture - đã implement)
- **Root folder**: Chứa các documents về **Current Architecture** (đã implement)
- **`proposals/`**: Chứa các **Design Proposals** (đề xuất cải tiến, có thể chưa implement)
- **`future-feature/`**: Chứa các **Future Features** (vision cho tương lai)

## 📚 Cấu Trúc Tài Liệu

### ✅ Official Architecture Documentation (`official/` folder)

**Đây là nguồn chính thức và đáng tin cậy nhất!**

Folder `official/` chứa các tài liệu về **Official Architecture** được tổng hợp từ:
- [Adobe Developer Documentation](https://developer.adobe.com/commerce/php/architecture/)
- [Magento DevDocs Repository](https://github.com/magento/devdocs)
- [Magento 2 Main Repository](https://github.com/magento/magento2)

**👉 Xem chi tiết**: [Official Architecture Documentation](./official/README.md)

Folder này bao gồm **18 documents** chi tiết về:
- Architecture Layers (Presentation, Service, Domain, Persistence)
- Model-Resource-Collection Pattern
- Database Architecture (Declarative Schema)
- Caching Architecture (Cache Types, Invalidation, Backends)
- Message Queue System
- Extensibility & Modularity
- Framework Components
- Security Architecture
- Dependency Injection
- Module System
- Web APIs (REST, SOAP, GraphQL)
- Indexing System
- Search Architecture
- Events System
- UI Components
- Layout XML System
- Theming
- Configuration System
- Session Management
- Official Diagrams

**Tất cả documents đều:**
- ✅ Based on official sources
- ✅ Current architecture (đã implement)
- ✅ Chi tiết, dễ hiểu
- ✅ Có diagrams và examples
- ✅ References đến official documentation

---

### ✅ Current Architecture (Root Folder)

Các documents này mô tả architecture **đã được implement** trong Magento 2:

#### 0. [Magento 2 Overview](./magento-2-overview.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐
**Status**: ✅ **Current Architecture** (đã implement trong Magento 2)

Tổng quan toàn diện về Magento 2 architecture, bao gồm:
- System Architecture Layers (Presentation, API, Service, Business Logic, Data Access, Infrastructure)
- Composer-Based Module System
- Dependency Injection và Object Lifecycle
- Technology Stack và Dependencies
- Data Flow Architecture
- GraphQL API Layer
- Admin Interface Architecture
- Installation và Setup System
- Module Directory Structure
- Extension Points và Customization
- Development và Testing
- Performance và Scalability Features

**Key Concepts**: Layered Architecture, Module System, DI Container, Service Contracts, GraphQL, Testing

**Nguồn**: [DeepWiki - Magento 2 Overview](https://deepwiki.com/magento/magento2/1-magento-2-overview)

---

#### 1. [Message Queue Detailed Architecture](./message-queue-detailed.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐
**Status**: 📋 **Approved Proposal** (design document đã được approve, có thể đã hoặc chưa implement)

Phân tích chi tiết về:
- JWT structure và use cases
- PHP JWT Framework implementation
- Key Generator interfaces
- Claims validation
- Security best practices
- Integration với Service Isolation

**Key Concepts**: JWT, JWS, JWE, Claims, Key Management, Authentication

---

### 2. [Message Queue Detailed Architecture](./message-queue-detailed.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐
**Status**: ✅ **Current Architecture** (đã implement - Message Queue system đã có trong Magento 2)

Phân tích chi tiết về:
- Queue Interface và implementations (MySQL, RabbitMQ)
- Consumer Types (Consumer, MassConsumer, BatchConsumer)
- Consumers Runner Process
- Synchronous vs Asynchronous communication
- Configuration và best practices

**Key Concepts**: Message Queue, AMQP, Consumer Pattern, Batch Processing, Queue Interface

---

#### 2. [Encryption/Decryption Flow](./encrypt-decrypt-flow.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐
**Status**: ✅ **Current Architecture** (đã implement - Migration từ mcrypt sang libsodium đã hoàn thành)

Phân tích chi tiết về:
- Migration từ mcrypt sang libsodium
- Encryption Adapter Pattern
- PHP 7.1 và 7.2 support strategy
- Data migration (on-the-fly và CLI)
- Security best practices
- Extension developer guidelines

**Key Concepts**: libsodium, XChaCha20-Poly1305, Encryption Adapter, Key Management, Data Migration

---

#### 3. [Database Architecture](./database-architecture.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐
**Status**: ✅ **Current Architecture** (Declarative Schema đã implement trong Magento 2)

Phân tích chi tiết về:
- Declarative Schema và Database Compatibility
- Information Schema abstraction
- Column types và data type mapping
- Database profiles (MySQL, MariaDB)
- Schema migration strategies

**Key Concepts**: Declarative Schema, Information Schema, Database Abstraction, Schema Migration

---

### 📋 Design Proposals (`proposals/` folder)

Các documents này là **design proposals** - đề xuất cải tiến architecture. Một số có thể đã được approve nhưng **không đảm bảo sẽ được implement**:

#### 1. [Authentication Architecture - JWT Support](./proposals/authentication.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐
**Status**: 📋 **Approved Proposal** (design document đã được approve, có thể đã hoặc chưa implement)

Phân tích chi tiết về:
- JWT structure và use cases
- PHP JWT Framework implementation
- Key Generator interfaces
- Claims validation
- Security best practices
- Integration với Service Isolation

**Key Concepts**: JWT, JWS, JWE, Claims, Key Management, Authentication

---

#### 2. [Redis Caching Architecture](./proposals/caching-redis.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐
**Status**: 📋 **Approved Proposal** (design document cho Service Isolation, có thể chưa fully implement)

Phân tích chi tiết về:
- Caching layers (HTTP Response, Service-to-Service, Application Data)
- Cache types comparison (Local, Remote Dedicated, Remote Shared)
- Redis architecture patterns
- Cache invalidation strategies
- Event-driven invalidation
- Configuration và best practices

**Key Concepts**: Redis, Cache Invalidation, 12-Factor App, Service Isolation, Cache Versioning

---

#### 3. [E2E Order and Checkout Flow](./proposals/e2e-order-checkout-flow.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐
**Status**: 📋 **Proposal** (đề xuất cải tiến checkout flow, một phần có thể đã implement)

Phân tích chi tiết về:
- Current checkout flow và issues
- Alternative checkout flow (uni-directional)
- Quote creation và immutability
- Totals calculation improvements
- Order flow improvements (immediate place order)
- CQRS principles
- GraphQL integration

**Key Concepts**: Cart vs Quote, Totals Pipeline, Order Placement, Payment Processing, CQRS

---

#### 4. [Checkout Service Architecture](./proposals/checkout-service.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐
**Status**: 📋 **Proposal** (design document cho service decomposition, có thể chưa implement)

Phân tích chi tiết về:
- Communication patterns giữa monolith và checkout service
- Add to Cart operation flow
- Transaction management
- File uploading strategy
- Performance optimizations
- Backwards compatibility considerations

**Key Concepts**: Service Decomposition, Network Calls Optimization, BFF Pattern, Distributed Transactions

---

#### 5. [GraphQL Architecture](./proposals/graphql-architecture.md)
**Tầm quan trọng**: ⭐⭐⭐⭐
**Status**: 📋 **Proposal** (ID Improvement Plan - đề xuất cải tiến, có thể chưa implement)

Phân tích chi tiết về:
- ID Improvement Plan
- Primary Identifier vs Foreign Identifier
- Schema standardization
- Backwards compatibility strategy
- Type system improvements

**Key Concepts**: GraphQL Schema, ID Scalar, Type System, Backwards Compatibility

---

#### 6. [Frontend Architecture](./proposals/frontend-architecture.md)
**Tầm quan trọng**: ⭐⭐⭐⭐
**Status**: 📋 **Technical Vision** (vision cho frontend, một phần có thể đã implement trong PWA Studio)

Phân tích chi tiết về:
- Technical Vision cho frontend applications
- React và TypeScript stack
- Portability và code sharing
- UI Component Library strategy
- Testing pyramid
- Performance optimization

**Key Concepts**: React, TypeScript, PWA, Component Library, Testing Pyramid

---

#### 7. [Asynchronous Operations](./proposals/async-operations.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐
**Status**: 📋 **Proposal** (đề xuất cải tiến message queue và async operations)

Phân tích chi tiết về:
- Message Queue Architecture
- Consumer processes improvements
- Poison pill pattern
- Background processes proposal
- Asynchronous import service

**Key Concepts**: Message Queue, AMQP, Consumer Pattern, Async Processing, Background Jobs

---

#### 8. [Testing Strategy](./proposals/testing-strategy.md)
**Tầm quan trọng**: ⭐⭐⭐⭐
**Status**: 📋 **Proposal** (đề xuất cải tiến testing strategy)

Phân tích chi tiết về:
- Current testing challenges
- New testing strategy (layered approach)
- Test coverage requirements
- Definition of Done
- Extension points

**Key Concepts**: Testing Pyramid, Unit Tests, Integration Tests, Blackbox Tests, Test Coverage

---

#### 9. [DTO Pattern](./proposals/dto-pattern.md)
**Tầm quan trọng**: ⭐⭐⭐
**Status**: 📋 **Proposal** (đề xuất cải tiến DTO pattern)

Phân tích chi tiết về:
- Current DTO limitations
- XML declarative DTO definition
- Mutable vs Immutable DTOs
- Extension attributes với immutables
- Code generation strategy

**Key Concepts**: DTO, Immutability, Code Generation, Extension Attributes, Data Transfer

---

### 🔮 Future Features (`future-feature/` folder)

Folder này chứa các architectural features đang được promoted bởi developers nhưng chưa được implement trong core:

- **[Service Isolation Architecture](./future-feature/service-isolation.md)** - Microservices architecture vision

---

## 🔍 Cách Sử Dụng Tài Liệu

### Cho Developers Mới
1. Bắt đầu với [Magento 2 Overview](./magento-2-overview.md) để hiểu tổng quan
2. Đọc [Message Queue Detailed Architecture](./message-queue-detailed.md) để hiểu async processing
3. Xem [Encryption/Decryption Flow](./encrypt-decrypt-flow.md) cho security
4. Tham khảo [Database Architecture](./database-architecture.md) cho data management
5. Xem [Authentication Architecture](./proposals/authentication.md) để hiểu security proposals
6. Đọc [E2E Order and Checkout Flow](./proposals/e2e-order-checkout-flow.md) để hiểu business processes

### Cho Architects
1. Tập trung vào [Magento 2 Overview](./magento-2-overview.md) cho system architecture
2. Phân tích [Message Queue Detailed Architecture](./message-queue-detailed.md)
3. Review [E2E Order and Checkout Flow](./proposals/e2e-order-checkout-flow.md)
4. Xem [Redis Caching Architecture](./proposals/caching-redis.md) cho scalability
5. Tham khảo [Checkout Service Architecture](./proposals/checkout-service.md) cho service decomposition
6. Xem [Future Features](./future-feature/) cho upcoming architecture

### Cho System Integrators
1. Hiểu [Magento 2 Overview](./magento-2-overview.md) cho system understanding
2. Review [Authentication Architecture](./proposals/authentication.md) để plan security integration
3. Xem [E2E Order and Checkout Flow](./proposals/e2e-order-checkout-flow.md) cho payment flows
4. Tham khảo [Message Queue Detailed Architecture](./message-queue-detailed.md) cho async integration
5. Đọc [Encryption/Decryption Flow](./encrypt-decrypt-flow.md) cho data security
6. Xem [Database Architecture](./database-architecture.md) cho schema management

## 🎓 Key Architectural Principles

### 1. Service Isolation
- Services communicate chỉ qua Service Contracts
- No direct inter-module dependencies
- Independent deployment và scaling

### 2. Backwards Compatibility
- Tất cả changes phải maintain backwards compatibility
- Deprecation strategy rõ ràng
- Versioning cho APIs

### 3. Performance First
- Minimize network calls
- Optimize data transfer
- Efficient caching strategies

### 4. Cloud-Native
- 12-factor application principles
- Stateless services
- Horizontal scalability

### 5. Developer Experience
- Clear documentation
- Easy to extend
- Consistent patterns

## 📊 Status Legend

Khi đọc các documents, bạn sẽ thấy các status indicators:

- ✅ **Current Architecture** - Architecture đã được implement và đang chạy trong Magento 2
- 📋 **Approved Proposal** - Design document đã được approve bởi architects, có thể đã hoặc chưa implement
- 📋 **Proposal** - Đề xuất cải tiến architecture, đang được discuss hoặc đã approve
- 📋 **Technical Vision** - Vision cho tương lai, một phần có thể đã implement
- 🔮 **Future Feature** - Chưa được implement, là future vision

**Lưu ý**: Ngay cả khi một proposal đã được approve và merge vào repo, **không đảm bảo** nó sẽ được implement vào Magento codebase. Luôn verify với official Magento documentation hoặc source code.

## 📖 Nguồn Tham Khảo

Tất cả tài liệu trong folder này được phân tích và tổng hợp từ:

- **Repository**: [magento/architecture](https://github.com/magento/architecture)
- **Repository Purpose**: Design documents và proposals để discuss với community
- **Workflow**: PRs → Discussion → Approval → Merge (nhưng không guarantee implementation)
- **Design Documents Folder**: `design-documents/`
- **Key Documents**:
  - `jwt-support.md`
  - `message-queue/MagentoMessageQueueDesign.md`
  - `mcrypt-to-sodium-migration/mcrypt-to-sodium-migration.md`
  - `service-isolation/caching-layer.md`
  - `checkout/alternative-checkout-flow.md`
  - `order-flow-improvements.md`
  - `checkout-service.md`
  - `database/declarative-schema-database-compatibility.md`
  - `graph-ql/id-improvement-plan.md`
  - `frontend/technical-vision.md`
  - `message-queue/message-queue-architecture.md`
  - `testing-strategy.md`
  - `dto/proposal.md`
  - `service-isolation.md` (future feature)

## 🔄 Cập Nhật

Tài liệu này sẽ được cập nhật định kỳ khi có thay đổi trong:
- Magento architecture decisions
- New design documents
- Community feedback
- Best practices evolution

## 📝 Ghi Chú

- Tất cả diagrams được tạo bằng Mermaid
- Code examples được lấy từ official design documents
- Terminology sử dụng thuật ngữ IT chuẩn
- Giải thích được viết dễ hiểu cho developers Việt Nam

---

**Lưu ý Quan Trọng**: 
- Đây là tài liệu phân tích và tổng hợp từ design documents và proposals
- **KHÔNG phải tất cả đều là current architecture** - một số là proposals, một số là future features
- Repo `magento/architecture` chứa các design documents để **discuss**, không guarantee implementation
- Luôn tham khảo [official Magento documentation](https://devdocs.magento.com/) và source code để verify implementation status
- Khi làm việc với production, hãy verify xem feature đã được implement chưa bằng cách check source code hoặc official docs

