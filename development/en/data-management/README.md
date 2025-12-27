# Data Management and Persistence

## Overview

Magento 2 uses the Model-Resource-Collection pattern to manage data persistence. This pattern separates business logic (Models), database operations (Resources), and set operations (Collections).

## Model-Resource-Collection Pattern

```mermaid
graph TB
    subgraph "Business Logic Layer"
        AbstractModel["AbstractModel<br/>Business Entity<br/>Events: before_save, after_save"]
        AbstractExtensibleModel["AbstractExtensibleModel<br/>Custom Attributes Support"]
    end
    
    subgraph "Data Access Layer"
        AbstractDb["AbstractDb<br/>CRUD Operations<br/>Transaction Management"]
        AbstractResource["AbstractResource<br/>Base Resource"]
    end
    
    subgraph "Collection Layer"
        AbstractCollection["AbstractCollection<br/>Entity Sets<br/>Filtering, Sorting, Pagination"]
    end
    
    subgraph "Database"
        Connection["DB Connection<br/>AdapterInterface"]
        Tables["Database Tables"]
    end
    
    AbstractExtensibleModel --> AbstractModel
    AbstractModel --> AbstractDb
    AbstractDb --> AbstractResource
    AbstractDb --> Connection
    AbstractCollection --> AbstractDb
    Connection --> Tables
```

## Model Lifecycle

```mermaid
sequenceDiagram
    participant Model as AbstractModel
    participant Resource as AbstractDb
    participant DB as Database
    
    Note over Model,DB: Save Operation
    Model->>Resource: save($object)
    Resource->>Model: validateBeforeSave()
    Resource->>Model: beforeSave()
    Resource->>Resource: beginTransaction()
    
    alt Is New
        Resource->>DB: INSERT INTO main_table
        DB-->>Resource: lastInsertId()
        Resource->>Model: setId($lastInsertId)
    else Is Update
        Resource->>DB: UPDATE main_table WHERE id=?
    end
    
    Resource->>Model: afterSave()
    Resource->>Resource: commit()
    Resource->>Model: afterCommitCallback()
```

## Transaction Management

```mermaid
graph TB
    subgraph "Transaction Control"
        start["beginTransaction()"]
        commit["commit()"]
        rollback["rollBack()"]
    end
    
    subgraph "Connection State"
        txLevel["getTransactionLevel()"]
        inTx["isInTransaction()"]
    end
    
    subgraph "Callbacks"
        addCallback["addCommitCallback($callback)"]
        executeCallbacks["Execute callbacks on commit"]
        CallbackPool["CallbackPool"]
    end
    
    start --> txLevel
    commit --> txLevel
    commit --> executeCallbacks
    rollback --> txLevel
    
    addCallback --> CallbackPool
    executeCallbacks --> CallbackPool
```

## Custom Attributes and Extension Attributes

```mermaid
graph TB
    subgraph "Attribute Types"
        StandardData["Standard Model Data<br/>$_data array"]
        CustomAttrs["CUSTOM_ATTRIBUTES<br/>Stored separately"]
        ExtensionAttrs["EXTENSION_ATTRIBUTES_KEY<br/>Generated at runtime"]
    end
    
    subgraph "Data Access"
        getData["getData()"]
        getCustomAttribute["getCustomAttribute($code)"]
        getExtensionAttributes["_getExtensionAttributes()"]
    end
    
    getData --> StandardData
    getData --> CustomAttrs
    getCustomAttribute --> CustomAttrs
    getExtensionAttributes --> ExtensionAttrs
```

## Data Flow Integration

```mermaid
sequenceDiagram
    participant Import as Import\Product
    participant Validator as Product\Validator
    participant Repository as ProductRepository
    participant Entity as Product Entity
    participant Indexer as CategoryProductIndexer
    
    Import->>Validator: validateRow()
    Validator-->>Import: validation result
    Import->>Repository: save()
    Repository->>Entity: _save()
    Entity->>Entity: afterSave events
    Entity->>Indexer: markIndexerAsInvalid()
```

## Key Classes

| Class | Purpose |
|-------|---------|
| `AbstractModel` | Base class for all business entities |
| `AbstractDb` | Database operations with transaction management |
| `AbstractCollection` | Lazy-loaded, filterable entity sets |
| `AbstractExtensibleModel` | Support for custom and extension attributes |

## References

- [Model-Resource-Collection Pattern](https://github.com/magento/magento2)
- [Data Management Best Practices](https://github.com/magento/magento2)

