# Official Architecture Diagrams - Magento 2

## 📋 Tổng Quan

Document này tổng hợp các official architecture diagrams từ Adobe Developer Documentation.

**Nguồn chính thức**: 
- [Adobe Developer - Architecture Diagrams](https://developer.adobe.com/commerce/php/architecture/basics/diagrams/)

## 🏗️ Architecture Layers Diagram

![Architecture Layers](https://developer.adobe.com/commerce/php/architecture/basics/diagrams/images/architecture-diagram.svg)

### Description

Diagram này shows 4 main layers:
- **Presentation Layer**: UI, Controllers, Templates
- **Service Layer**: Service Contracts, APIs
- **Domain Layer**: Business Logic, Models
- **Persistence Layer**: Resource Models, Database

## 📊 System Architecture

### Component Interaction

```mermaid
graph TB
    subgraph "Presentation"
        UI[User Interface]
    end
    
    subgraph "Service"
        API[Service Contracts]
    end
    
    subgraph "Domain"
        BL[Business Logic]
    end
    
    subgraph "Persistence"
        DB[(Database)]
    end
    
    UI --> API
    API --> BL
    BL --> DB
```

## 🔗 Official Diagrams

Tất cả official diagrams có thể được tìm thấy tại:
- [Adobe Developer - Architecture Diagrams](https://developer.adobe.com/commerce/php/architecture/basics/diagrams/)

---

**Nguồn tham khảo chính thức**:
- [Adobe Developer - Architecture Diagrams](https://developer.adobe.com/commerce/php/architecture/basics/diagrams/)

