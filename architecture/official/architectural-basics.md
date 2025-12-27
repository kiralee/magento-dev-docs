# Architectural Basics - Magento 2 Official Architecture

## 📋 Tổng Quan

Architectural Basics là foundation principles của Magento 2. Document này giải thích các core architectural principles của object-oriented, PHP-based applications và cách chúng apply vào Magento.

**Nguồn chính thức**: 
- [Adobe Developer - Architectural Basics](https://developer.adobe.com/commerce/php/architecture/basics/)

## 🎯 Core Principles

Magento incorporates core architectural principles của object-oriented, PHP-based applications:

### 1. Technology Stack

Magento technology stack bao gồm:

- **PHP**: Core programming language
- **Composer**: Dependency management
- **MySQL/MariaDB**: Database
- **Elasticsearch/OpenSearch**: Search engine
- **Redis**: Caching và session storage
- **Varnish**: Full page cache
- **JavaScript**: Frontend development
- **LESS/CSS**: Styling

**Nguồn**: [Magento System Requirements](https://devdocs.magento.com/guides/v2.4/install-gde/system-requirements.html)

### 2. View Model

Magento View Model pattern:

- **Separation**: Tách biệt presentation logic từ business logic
- **Reusability**: View models có thể reuse
- **Testability**: Dễ test hơn traditional blocks

**Nguồn**: [Magento DevDocs - View Models](https://devdocs.magento.com/guides/v2.4/extension-dev-guide/view-models.html)

### 3. Extensibility

Extensibility là core principle:

- **Modularity**: Module-based architecture
- **Service Contracts**: Stable APIs
- **Plugins**: Method interception
- **Events**: Event-driven architecture

**Nguồn**: [Extensibility & Modularity](./extensibility.md)

### 4. Modularity

Modular design principles:

- **Self-contained Modules**: Modules độc lập
- **Loose Coupling**: Giảm dependencies
- **Feature-based Organization**: Organize by feature

**Nguồn**: [Module System](./module-system.md)

### 5. Event-Driven Architecture

Event-driven patterns:

- **Synchronous Events**: Immediate execution
- **Asynchronous Events**: Background processing
- **Observers**: React to events

**Nguồn**: [Events System](./events.md)

### 6. Security

Security principles:

- **Authentication**: User authentication
- **Authorization**: Access control
- **Data Protection**: Encryption, hashing
- **Input Validation**: XSS, SQL injection prevention

**Nguồn**: [Security Architecture](./security.md)

## 📊 Architecture Overview

```mermaid
graph TB
    subgraph "Core Principles"
        TechStack[Technology Stack]
        ViewModel[View Model]
        Extensibility[Extensibility]
        Modularity[Modularity]
        Events[Event-Driven]
        Security[Security]
    end
    
    subgraph "Architecture Layers"
        Presentation[Presentation Layer]
        Service[Service Layer]
        Domain[Domain Layer]
        Persistence[Persistence Layer]
    end
    
    TechStack --> Presentation
    ViewModel --> Presentation
    Extensibility --> Service
    Modularity --> Domain
    Events --> Domain
    Security --> Service
    
    Presentation --> Service
    Service --> Domain
    Domain --> Persistence
```

## 🔗 Related Topics

- [Architecture Layers](./architecture-layers.md)
- [Extensibility & Modularity](./extensibility.md)
- [Module System](./module-system.md)
- [Events System](./events.md)
- [Security Architecture](./security.md)
- [Architectural Diagrams](./diagrams.md)

---

**Nguồn tham khảo chính thức**:
- [Adobe Developer - Architectural Basics](https://developer.adobe.com/commerce/php/architecture/basics/)
- [Magento DevDocs - Architecture Guide](https://devdocs.magento.com/guides/v2.4/architecture/bk-architecture.html)

