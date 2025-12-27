# 🏗️ Magento 2 Architecture Design Documents

## 📋 Tổng Quan

Folder này chứa các tài liệu phân tích chi tiết về **System Design** và **Architecture Patterns** của Magento 2, được tổng hợp từ các design documents chính thức trong repository [magento/architecture](https://github.com/magento/architecture).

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

## 📚 Cấu Trúc Tài Liệu

### 0. [Magento 2 Overview](./magento-2-overview.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐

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

### 1. [Authentication Architecture - JWT Support](./authentication.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐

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

Phân tích chi tiết về:
- Queue Interface và implementations (MySQL, RabbitMQ)
- Consumer Types (Consumer, MassConsumer, BatchConsumer)
- Consumers Runner Process
- Synchronous vs Asynchronous communication
- Configuration và best practices

**Key Concepts**: Message Queue, AMQP, Consumer Pattern, Batch Processing, Queue Interface

---

### 3. [Encryption/Decryption Flow](./encrypt-decrypt-flow.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐

Phân tích chi tiết về:
- Migration từ mcrypt sang libsodium
- Encryption Adapter Pattern
- PHP 7.1 và 7.2 support strategy
- Data migration (on-the-fly và CLI)
- Security best practices
- Extension developer guidelines

**Key Concepts**: libsodium, XChaCha20-Poly1305, Encryption Adapter, Key Management, Data Migration

---

### 4. [Redis Caching Architecture](./caching-redis.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐

Phân tích chi tiết về:
- Caching layers (HTTP Response, Service-to-Service, Application Data)
- Cache types comparison (Local, Remote Dedicated, Remote Shared)
- Redis architecture patterns
- Cache invalidation strategies
- Event-driven invalidation
- Configuration và best practices

**Key Concepts**: Redis, Cache Invalidation, 12-Factor App, Service Isolation, Cache Versioning

---

### 5. [E2E Order and Checkout Flow](./e2e-order-checkout-flow.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐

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

### 6. [Checkout Service Architecture](./checkout-service.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐

Phân tích chi tiết về:
- Communication patterns giữa monolith và checkout service
- Add to Cart operation flow
- Transaction management
- File uploading strategy
- Performance optimizations
- Backwards compatibility considerations

**Key Concepts**: Service Decomposition, Network Calls Optimization, BFF Pattern, Distributed Transactions

---

### 7. [Database Architecture](./database-architecture.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐

Phân tích chi tiết về:
- Declarative Schema và Database Compatibility
- Information Schema abstraction
- Column types và data type mapping
- Database profiles (MySQL, MariaDB)
- Schema migration strategies

**Key Concepts**: Declarative Schema, Information Schema, Database Abstraction, Schema Migration

---

### 8. [GraphQL Architecture](./graphql-architecture.md)
**Tầm quan trọng**: ⭐⭐⭐⭐

Phân tích chi tiết về:
- ID Improvement Plan
- Primary Identifier vs Foreign Identifier
- Schema standardization
- Backwards compatibility strategy
- Type system improvements

**Key Concepts**: GraphQL Schema, ID Scalar, Type System, Backwards Compatibility

---

### 9. [Frontend Architecture](./frontend-architecture.md)
**Tầm quan trọng**: ⭐⭐⭐⭐

Phân tích chi tiết về:
- Technical Vision cho frontend applications
- React và TypeScript stack
- Portability và code sharing
- UI Component Library strategy
- Testing pyramid
- Performance optimization

**Key Concepts**: React, TypeScript, PWA, Component Library, Testing Pyramid

---

### 10. [Asynchronous Operations](./async-operations.md)
**Tầm quan trọng**: ⭐⭐⭐⭐⭐

Phân tích chi tiết về:
- Message Queue Architecture
- Consumer processes improvements
- Poison pill pattern
- Background processes proposal
- Asynchronous import service

**Key Concepts**: Message Queue, AMQP, Consumer Pattern, Async Processing, Background Jobs

---

### 11. [Testing Strategy](./testing-strategy.md)
**Tầm quan trọng**: ⭐⭐⭐⭐

Phân tích chi tiết về:
- Current testing challenges
- New testing strategy (layered approach)
- Test coverage requirements
- Definition of Done
- Extension points

**Key Concepts**: Testing Pyramid, Unit Tests, Integration Tests, Blackbox Tests, Test Coverage

---

### 12. [DTO Pattern](./dto-pattern.md)
**Tầm quan trọng**: ⭐⭐⭐

Phân tích chi tiết về:
- Current DTO limitations
- XML declarative DTO definition
- Mutable vs Immutable DTOs
- Extension attributes với immutables
- Code generation strategy

**Key Concepts**: DTO, Immutability, Code Generation, Extension Attributes, Data Transfer

---

### 13. [Future Features](./future-feature/)

Folder này chứa các architectural features đang được promoted bởi developers nhưng chưa được implement trong core:

- **[Service Isolation Architecture](./future-feature/service-isolation.md)** - Microservices architecture vision

---

## 🔍 Cách Sử Dụng Tài Liệu

### Cho Developers Mới
1. Bắt đầu với [Authentication Architecture](./authentication.md) để hiểu security
2. Đọc [E2E Order and Checkout Flow](./e2e-order-checkout-flow.md) để hiểu business processes
3. Xem [Redis Caching Architecture](./caching-redis.md) cho performance optimization
4. Tham khảo [Testing Strategy](./testing-strategy.md) cho quality assurance

### Cho Architects
1. Tập trung vào [Message Queue Detailed Architecture](./message-queue-detailed.md)
2. Phân tích [E2E Order and Checkout Flow](./e2e-order-checkout-flow.md)
3. Review [Redis Caching Architecture](./caching-redis.md) cho scalability
4. Xem [Future Features](./future-feature/) cho upcoming architecture

### Cho System Integrators
1. Hiểu [Authentication Architecture](./authentication.md) để plan security integration
2. Review [E2E Order and Checkout Flow](./e2e-order-checkout-flow.md) cho payment flows
3. Xem [Message Queue Detailed Architecture](./message-queue-detailed.md) cho async integration
4. Tham khảo [Encryption/Decryption Flow](./encrypt-decrypt-flow.md) cho data security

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

## 📖 Nguồn Tham Khảo

Tất cả tài liệu trong folder này được phân tích và tổng hợp từ:

- **Repository**: [magento/architecture](https://github.com/magento/architecture)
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

**Lưu ý**: Đây là tài liệu phân tích và tổng hợp, không phải official documentation. Luôn tham khảo [official Magento documentation](https://devdocs.magento.com/) cho implementation details.

