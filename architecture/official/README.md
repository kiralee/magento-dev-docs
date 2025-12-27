# 📚 Official Magento 2 Architecture Documentation

## 📋 Tổng Quan

Folder này chứa các tài liệu về **Official Architecture** của Magento 2, được tổng hợp từ các nguồn chính thức:

- **[Adobe Developer Documentation](https://developer.adobe.com/commerce/php/architecture/)** - Official architecture documentation site
- **[magento/devdocs](https://github.com/magento/devdocs)** - Official documentation repository
- **[magento/magento2](https://github.com/magento/magento2)** - Main codebase và Wiki

**Lưu ý quan trọng**: Đây là documentation về **Current Architecture** - architecture đã được implement và đang chạy trong Magento 2, khác với các **Design Proposals** trong folder `proposals/`.

## 🎯 Mục Đích

Các tài liệu trong folder này giúp developers:

1. **Hiểu rõ kiến trúc hiện tại** - Nắm vững architecture đã được implement
2. **Áp dụng đúng patterns** - Sử dụng đúng các design patterns và best practices
3. **Phát triển extensions** - Tạo extensions tuân thủ architecture chính thức
4. **Tối ưu performance** - Hiểu cách hệ thống hoạt động để optimize

## 📚 Cấu Trúc Tài Liệu

### 1. [Architecture Layers](./architecture-layers.md) ⭐⭐⭐⭐⭐
**Tầm quan trọng**: Core Architecture

Tổng quan về 4 layers chính của Magento 2:
- **Presentation Layer** - UI, Controllers, Templates, GraphQL, PWA
- **Service Layer** - Service Contracts, Repository Interfaces, API
- **Domain Layer** - Business Logic, Models, Business Rules
- **Persistence Layer** - Resource Models, Collections, Database Access

**Nguồn**: [Adobe Developer - Architecture Layers](https://developer.adobe.com/commerce/php/architecture/layers/)

---

### 2. [Model-Resource-Collection Pattern](./model-resource-collection.md) ⭐⭐⭐⭐⭐
**Tầm quan trọng**: Core Data Pattern

Pattern cơ bản cho data persistence trong Magento 2:
- **Model** - Business entities, data objects
- **Resource Model** - Database operations, CRUD
- **Collection** - Query building, filtering, pagination
- **EAV Pattern** - Entity-Attribute-Value cho flexible attributes

**Nguồn**: [Adobe Developer - Persistence Layer](https://developer.adobe.com/commerce/php/architecture/layers/persistence/)

---

### 3. [Database Architecture](./database.md) ⭐⭐⭐⭐⭐
**Tầm quan trọng**: Data Persistence

Database architecture và schema management:
- **Declarative Schema** - XML-based schema definition
- **Database Abstraction** - Connection adapters, query builders
- **Schema Migration** - Upgrade scripts, versioning
- **EAV Tables** - Entity-Attribute-Value structure

**Nguồn**: [Adobe Developer - Persistence Layer](https://developer.adobe.com/commerce/php/architecture/layers/persistence/)

---

### 4. [Caching Architecture](./caching.md) ⭐⭐⭐⭐⭐
**Tầm quan trọng**: Performance

Caching system trong Magento 2:
- **Cache Types** - config, layout, blocks, full_page, etc.
- **Cache Invalidation** - Tags, events, observers
- **Cache Backends** - File, Redis, Memcached
- **Varnish Integration** - Full page cache

**Nguồn**: [Magento DevDocs - Caching](https://devdocs.magento.com/guides/v2.4/config-guide/cache/cache-overview.html)

---

### 5. [Message Queue System](./message-queue.md) ⭐⭐⭐⭐⭐
**Tầm quan trọng**: Asynchronous Processing

Message Queue architecture:
- **Queue Interface** - MySQL, RabbitMQ implementations
- **Consumers** - Consumer, MassConsumer, BatchConsumer
- **Consumer Runner** - Process management
- **Async Operations** - Background jobs, bulk operations

**Nguồn**: [Magento DevDocs - Message Queue](https://devdocs.magento.com/guides/v2.4/config-guide/mq/rabbitmq-overview.html)

---

### 6. [Extensibility & Modularity](./extensibility.md) ⭐⭐⭐⭐⭐
**Tầm quan trọng**: Extension Development

Các mechanisms để extend Magento:
- **Modules** - Module structure, dependencies
- **Service Contracts** - Stable APIs, interfaces
- **Plugins** - Before, around, after interceptors
- **Observers** - Event-driven architecture
- **Dependency Injection** - DI Container, preferences

**Nguồn**: [Adobe Developer - Extensibility](https://developer.adobe.com/commerce/php/architecture/modules/)

---

### 7. [Framework Components](./framework.md) ⭐⭐⭐⭐
**Tầm quan trọng**: Core Framework
**Tầm quan trọng**: Core Framework

Magento Framework libraries:
- **Framework Structure** - vendor/magento/framework, lib/internal
- **Key Namespaces** - Framework\Model, Framework\App, Framework\View
- **HTTP Handling** - Request/Response, routing
- **Exception Handling** - Error management

**Nguồn**: [Adobe Developer - Framework](https://developer.adobe.com/commerce/php/architecture/framework/)

---

### 8. [Security Architecture](./security.md) ⭐⭐⭐⭐⭐
**Tầm quan trọng**: Security

Security patterns và best practices:
- **Authentication** - Admin, API authentication
- **Authorization** - ACL, permissions
- **Data Protection** - Encryption, hashing
- **Input Validation** - XSS, SQL injection prevention

**Nguồn**: [Adobe Developer - Security](https://developer.adobe.com/commerce/php/architecture/basics/security/)

---

### 9. [Architectural Basics](./architectural-basics.md) ⭐⭐⭐⭐
**Tầm quan trọng**: Foundation Principles

Core architectural principles:
- **Technology Stack** - PHP, Composer, MySQL, etc.
- **View Model** - Presentation pattern
- **Extensibility** - Extension mechanisms
- **Modularity** - Module-based design
- **Event-Driven** - Event architecture
- **Security** - Security principles

**Nguồn**: [Adobe Developer - Architectural Basics](https://developer.adobe.com/commerce/php/architecture/basics/)

---

### 10. [Frontend Customization Strategies](./frontend-customization.md) ⭐⭐⭐⭐
**Tầm quan trọng**: Frontend Development

Frontend customization strategies:
- **Customization Levels** - 4 levels từ simple đến complex
- **Magento Blank Theme** - Starting point
- **UI Components** - Component library
- **Admin Pattern Library** - Design patterns
- **Best Practices** - Customization guidelines

**Nguồn**: [Adobe Developer - Frontend Customization](https://developer.adobe.com/commerce/php/architecture/basics/frontend-customization/)

---

### 11. [Third-Party Libraries](./third-party-libraries.md) ⭐⭐⭐
**Tầm quan trọng**: Dependencies

Third-party libraries management:
- **Composer-Managed** - Libraries trong vendor/
- **Non-Composer** - Libraries trong lib/
- **Zend Framework** - Framework components
- **Symfony Components** - Symfony libraries
- **Adding Libraries** - Integration strategies

**Nguồn**: [Adobe Developer - Third-Party Libraries](https://developer.adobe.com/commerce/php/architecture/modules/libraries/)

---

### 12. [GraphQL API](./graphql.md) ⭐⭐⭐⭐⭐
**Tầm quan trọng**: API Development

GraphQL API architecture:
- **Schema Structure** - Schema definition và stitching
- **Resolver Architecture** - Batch và individual resolvers
- **Queries và Mutations** - Query language và mutations
- **Authentication** - Token-based authentication
- **Key Modules** - GraphQL module structure

**Nguồn**: [Adobe Developer - GraphQL](https://developer.adobe.com/commerce/webapi/graphql/)

---

### 13. [REST API](./rest-api.md) ⭐⭐⭐⭐⭐
**Tầm quan trọng**: API Development

REST API architecture:
- **Endpoint Structure** - URL structure và versioning
- **HTTP Methods** - GET, POST, PUT, PATCH, DELETE
- **Request/Response** - Request structure và response format
- **Search API** - Search criteria và filtering
- **Field Filtering** - Response field filtering

**Nguồn**: [Adobe Developer - REST API](https://developer.adobe.com/commerce/webapi/rest/)

---

### 14. [Authentication - Customer Token](./authentication-customer-token.md) ⭐⭐⭐⭐⭐
**Tầm quan trọng**: Security

Customer token authentication:
- **Token Types** - Integration, Admin, Customer tokens
- **Token Request** - How to request tokens
- **Token Usage** - Using tokens in API requests
- **Security** - Security considerations và best practices
- **Permission Levels** - Anonymous và self permissions

**Nguồn**: [Adobe Developer - Token-based Authentication](https://developer.adobe.com/commerce/webapi/get-started/authentication/gs-authentication-token/)

---

### 15. [Elasticsearch Integration](./elasticsearch.md) ⭐⭐⭐⭐⭐
**Tầm quan trọng**: Search Performance

Elasticsearch integration:
- **Integration Architecture** - Module structure và DI configuration
- **Search Framework** - Search adapter và connection manager
- **Field Mapping** - Product field mapping
- **Indexing** - Catalog search indexer
- **Search Operations** - Quick search và advanced search
- **Configuration** - Environment và admin configuration

**Nguồn**: [Magento DevDocs - Elasticsearch](https://devdocs.magento.com/guides/v2.4/config-guide/elasticsearch/es-overview.html)

---

## 🔗 Nguồn Tham Khảo Chính Thức

### Official Documentation Sites

1. **Adobe Developer Documentation**
   - Architecture Overview: https://developer.adobe.com/commerce/php/architecture/
   - Architecture Basics: https://developer.adobe.com/commerce/php/architecture/basics/
   - Architecture Diagrams: https://developer.adobe.com/commerce/php/architecture/basics/diagrams/
   - Architecture Layers: https://developer.adobe.com/commerce/php/architecture/layers/

2. **Adobe Experience League**
   - Commerce Documentation: https://experienceleague.adobe.com/docs/commerce.html

3. **Magento DevDocs Repository**
   - GitHub: https://github.com/magento/devdocs
   - Architecture Folder: `src/guides/v2.4/architecture/`

4. **Magento 2 Main Repository**
   - GitHub: https://github.com/magento/magento2
   - Wiki: https://github.com/magento/magento2/wiki

### Official PDF Documents

- **Adobe Commerce Architecture Revealed**: https://business.adobe.com/content/dam/dx/us/en/resources/adobe-commerces-architecture-revealed/adobe-commerces-architecture-revealed.pdf
- **Magento Security, Privacy and Architecture Guide**: https://www.adobe.com/content/dam/dx/us/en/products/magento/pdfs/Magento_Security_Privacy_and_Architecture_Guide_2020_10_07.pdf

## 📊 So Sánh với Proposals

| Aspect | Official Docs (`official/`) | Design Proposals (`proposals/`) |
|--------|----------------------------|--------------------------------|
| **Status** | ✅ Current Architecture | 📋 Proposals (có thể chưa implement) |
| **Nguồn** | Adobe Developer, DevDocs | magento/architecture repo |
| **Mục đích** | Hiểu architecture hiện tại | Thảo luận cải tiến tương lai |
| **Độ tin cậy** | Official, đã implement | Đề xuất, không đảm bảo |
| **Sử dụng** | Development, Production | Research, Planning |

## 🎓 Cách Sử Dụng

### Cho Developers Mới
1. Bắt đầu với [Architectural Basics](./architectural-basics.md) để hiểu foundation
2. Đọc [Architecture Layers](./architecture-layers.md) để hiểu tổng quan
3. Xem [Model-Resource-Collection Pattern](./model-resource-collection.md) cho data handling
4. Học [Extensibility & Modularity](./extensibility.md) để tạo extensions
5. Tham khảo [Frontend Customization Strategies](./frontend-customization.md) cho frontend work
6. Xem [Caching Architecture](./caching.md) cho performance

### Cho Experienced Developers
1. Review [Framework Components](./framework.md) cho deep dive
2. Phân tích [Message Queue System](./message-queue.md) cho async operations
3. Xem [Database Architecture](./database.md) cho schema management
4. Tham khảo [Security Architecture](./security.md) cho security best practices

## 🔄 Cập Nhật

Tài liệu này sẽ được cập nhật khi:
- Adobe release official documentation mới
- Có thay đổi trong architecture chính thức
- Phát hiện thông tin mới từ official sources

## 📝 Ghi Chú

- Tất cả diagrams được lấy từ official sources hoặc tạo dựa trên official documentation
- Code examples được verify với official Magento 2 codebase
- Terminology sử dụng thuật ngữ chính thức từ Adobe Developer Documentation
- Giải thích được viết dễ hiểu cho developers Việt Nam

---

**Lưu ý**: Đây là tài liệu tổng hợp từ official sources. Luôn tham khảo [official Adobe Developer Documentation](https://developer.adobe.com/commerce/php/architecture/) để có thông tin mới nhất và chính xác nhất.

