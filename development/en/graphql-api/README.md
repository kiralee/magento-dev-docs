# GraphQL API Infrastructure

## Overview

Magento 2 provides a GraphQL API layer built on `webonyx/graphql-php` that exposes business functionality to headless clients and PWA applications.

## GraphQL Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        PWA["PWA/SPA Client"]
        Mobile["Mobile App"]
        ThirdParty["Third-party Integration"]
    end
    
    subgraph "GraphQL Entry Point"
        Endpoint["/graphql Endpoint<br/>Magento\GraphQl\Controller\GraphQl"]
        SchemaStitching["Schema Stitching<br/>SchemaGeneratorInterface"]
    end
    
    subgraph "Module Schema Contributions"
        CatalogSchema["CatalogGraphQl<br/>schema.graphqls"]
        QuoteSchema["QuoteGraphQl<br/>schema.graphqls"]
        SalesSchema["SalesGraphQl<br/>schema.graphqls"]
    end
    
    subgraph "Type Resolution System"
        ProductTypeResolver["ProductInterfaceTypeResolverComposite"]
        TypeResolvers["CatalogProductTypeResolver<br/>ConfigurableProductTypeResolver"]
    end
    
    subgraph "Resolver Execution"
        FieldResolvers["Field Resolvers<br/>@resolver annotations"]
        BusinessLogic["Repository Layer<br/>Service Contracts"]
    end
    
    PWA --> Endpoint
    Mobile --> Endpoint
    ThirdParty --> Endpoint
    
    Endpoint --> SchemaStitching
    
    SchemaStitching --> CatalogSchema
    SchemaStitching --> QuoteSchema
    SchemaStitching --> SalesSchema
    
    CatalogSchema --> ProductTypeResolver
    ProductTypeResolver --> TypeResolvers
    
    FieldResolvers --> BusinessLogic
```

## Schema Stitching

```mermaid
graph TB
    subgraph "Schema Definition Files"
        CatalogGQL["CatalogGraphQl/etc/schema.graphqls"]
        ConfigurableGQL["ConfigurableProductGraphQl/etc/schema.graphqls"]
        BundleGQL["BundleGraphQl/etc/schema.graphqls"]
    end
    
    subgraph "Schema Reader"
        Reader["GraphQlSchemaStitching\Reader"]
        ProductAttrReader["AttributeReader<br/>Dynamic product attributes"]
    end
    
    subgraph "Type System"
        Schema["Unified GraphQL Schema"]
        ProductInterface["ProductInterface<br/>Common product fields"]
        ProductTypes["SimpleProduct<br/>ConfigurableProduct<br/>BundleProduct"]
    end
    
    CatalogGQL --> Reader
    ConfigurableGQL --> Reader
    BundleGQL --> Reader
    
    Reader --> ProductAttrReader
    Reader --> Schema
    
    Schema --> ProductInterface
    ProductInterface --> ProductTypes
```

## Resolver Architecture

```mermaid
sequenceDiagram
    participant Client
    participant QueryProcessor as QueryProcessor
    participant Schema as GraphQL Schema
    participant Resolver as Field Resolver
    participant Provider as Type-Specific Provider
    participant Repository as Repository/Service Layer
    
    Client->>QueryProcessor: Execute query
    QueryProcessor->>Schema: Resolve field
    Schema->>Resolver: resolve(field, context, info, value, args)
    
    alt Field requires type-specific logic
        Resolver->>Provider: getMinimalFinalPrice(product)
        Provider->>Repository: Fetch product data
        Repository-->>Provider: Product entity
        Provider-->>Resolver: Calculated price
    else Direct repository call
        Resolver->>Repository: Fetch data
        Repository-->>Resolver: Entity data
    end
    
    Resolver-->>Schema: Resolved field value
    Schema-->>QueryProcessor: Complete result
    QueryProcessor-->>Client: JSON response
```

## Product Type Hierarchy

```mermaid
graph TB
    ProductInterface["ProductInterface<br/>(interface)"]
    
    SimpleProduct["SimpleProduct<br/>type_id: simple"]
    VirtualProduct["VirtualProduct<br/>type_id: virtual"]
    ConfigurableProduct["ConfigurableProduct<br/>type_id: configurable"]
    BundleProduct["BundleProduct<br/>type_id: bundle"]
    GroupedProduct["GroupedProduct<br/>type_id: grouped"]
    DownloadableProduct["DownloadableProduct<br/>type_id: downloadable"]
    
    ProductInterface --> SimpleProduct
    ProductInterface --> VirtualProduct
    ProductInterface --> ConfigurableProduct
    ProductInterface --> BundleProduct
    ProductInterface --> GroupedProduct
    ProductInterface --> DownloadableProduct
```

## Dynamic Schema Generation

```mermaid
graph TB
    subgraph "Schema Readers"
        StaticReader["Static Schema Reader<br/>*.graphqls files"]
        ProductAttrReader["AttributeReader<br/>Product EAV attributes"]
        FilterAttrReader["FilterAttributeReader<br/>Filterable attributes"]
    end
    
    subgraph "EAV System"
        AttributeRepo["EAV Attribute Repository"]
        ProductAttributes["Product attributes<br/>is_filterable, is_searchable"]
    end
    
    subgraph "Generated Schema"
        ProductInterface["ProductInterface fields<br/>Static + dynamic attributes"]
        ProductFilterInput["ProductAttributeFilterInput<br/>Dynamic filter fields"]
    end
    
    StaticReader --> ProductInterface
    ProductAttrReader --> AttributeRepo
    AttributeRepo --> ProductAttributes
    ProductAttributes --> ProductAttrReader
    ProductAttrReader --> ProductInterface
    ProductAttrReader --> ProductFilterInput
```

## Key GraphQL Modules

| Module | Purpose | Key Types |
|--------|---------|-----------|
| `Magento_GraphQl` | Core GraphQL infrastructure | Base resolvers, schema stitching |
| `Magento_CatalogGraphQl` | Product catalog queries | `ProductInterface`, `CategoryInterface` |
| `Magento_QuoteGraphQl` | Shopping cart operations | `CartInterface`, `CartItemInterface` |
| `Magento_SalesGraphQl` | Order management | `OrderInterface`, `InvoiceInterface` |

## References

- [GraphQL API Documentation](https://github.com/magento/magento2)
- [GraphQL Best Practices](https://github.com/magento/magento2)

