# GraphQL API Infrastructure

## Tổng Quan

Magento 2 cung cấp GraphQL API layer được xây dựng trên `webonyx/graphql-php`, expose business functionality cho headless clients và PWA applications.

### GraphQL là gì?

GraphQL là một query language và runtime cho APIs, được phát triển bởi Facebook. Khác với REST API:
- **Single endpoint**: Chỉ có một endpoint `/graphql`
- **Flexible queries**: Client chỉ request data cần thiết
- **Strongly typed**: Schema định nghĩa rõ ràng types và fields
- **Introspection**: Client có thể query schema để biết có gì available

### Tại Sao Magento Cần GraphQL?

**Vấn đề với REST API:**
- Nhiều endpoints khác nhau
- Over-fetching: Lấy nhiều data không cần thiết
- Under-fetching: Phải gọi nhiều requests để lấy đủ data
- Versioning phức tạp

**Lợi ích của GraphQL:**
- **Single request**: Lấy tất cả data cần thiết trong một query
- **Efficient**: Chỉ fetch fields được request
- **Type-safe**: Schema đảm bảo type safety
- **Real-time**: Hỗ trợ subscriptions (trong tương lai)

### GraphQL vs REST trong Magento

| Aspect | REST API | GraphQL |
|--------|----------|---------|
| **Endpoints** | Nhiều endpoints (`/rest/V1/products`, `/rest/V1/categories`) | Một endpoint (`/graphql`) |
| **Request method** | GET, POST, PUT, DELETE | POST (cho queries và mutations) |
| **Response format** | Fixed structure | Flexible, theo query |
| **Versioning** | Trong URL (`/rest/V1/`) | Trong schema |
| **Documentation** | Swagger/OpenAPI | Schema introspection |
| **Caching** | HTTP caching | Query-level caching |

## Kiến Trúc GraphQL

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

Resolvers là các classes chịu trách nhiệm resolve (resolve) giá trị cho các fields trong GraphQL query. Mỗi field trong schema có một resolver tương ứng.

```mermaid
sequenceDiagram
    participant Client
    participant QueryProcessor as QueryProcessor
    participant Schema as GraphQL Schema
    participant Resolver as Field Resolver
    participant Provider as Type-Specific Provider
    participant Repository as Repository/Service Layer
    participant Cache as Cache Layer
    
    Client->>QueryProcessor: Execute query
    Note over Client,QueryProcessor: POST /graphql<br/>{ products { name price } }
    QueryProcessor->>Schema: Resolve field
    Schema->>Resolver: resolve(field, context, info, value, args)
    Note over Schema,Resolver: Resolver được gọi<br/>cho mỗi field
    
    alt Field requires type-specific logic
        Resolver->>Cache: Check cache
        Cache-->>Resolver: Cache miss
        Resolver->>Provider: getMinimalFinalPrice(product)
        Provider->>Repository: Fetch product data
        Repository-->>Provider: Product entity
        Provider->>>Resolver: Calculated price
        Resolver->>Cache: Store in cache
    else Direct repository call
        Resolver->>Repository: Fetch data
        Repository-->>Resolver: Entity data
    end
    
    Resolver-->>Schema: Resolved field value
    Schema-->>QueryProcessor: Complete result
    QueryProcessor-->>Client: JSON response
    Note over QueryProcessor,Client: { "data": { "products": [...] } }
```

### Resolver Methods

Resolvers implement `ResolverInterface` với method `resolve()`:

```php
<?php
namespace Magento\CatalogGraphQl\Model\Resolver;

class Products implements \Magento\Framework\GraphQl\Query\ResolverInterface
{
    public function resolve(
        \Magento\Framework\GraphQl\Config\Element\Field $field,
        $context,
        \Magento\Framework\GraphQl\Schema\Type\ResolveInfo $info,
        array $value = null,
        array $args = null
    ) {
        // $field: Field definition từ schema
        // $context: Request context (customer, store, etc.)
        // $info: Resolve info (selected fields, path, etc.)
        // $value: Parent object value (null cho root queries)
        // $args: Arguments từ query (filter, pageSize, etc.)
        
        // Resolve logic here
        return $products;
    }
}
```

### Resolver Parameters

1. **$field**: Field definition từ schema
2. **$context**: Request context chứa:
   - `customerId`: ID của customer (nếu đã login)
   - `storeId`: Store ID
   - `extensionAttributes`: Custom context data
3. **$info**: Resolve info chứa:
   - `fieldName`: Tên field
   - `fieldNodes`: AST nodes
   - `returnType`: Return type
   - `path`: Path đến field trong query
4. **$value**: Giá trị của parent object (null cho root queries)
5. **$args**: Arguments từ query

### Resolver Annotations

Resolvers được khai báo trong schema file:

```graphql
type Query {
    products(
        filter: ProductAttributeFilterInput
        pageSize: Int = 20
    ): Products @resolver(class: "Magento\\CatalogGraphQl\\Model\\Resolver\\Products")
}
```

`@resolver` annotation chỉ định class resolver cho field.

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

| Module | Purpose | Key Types | Queries/Mutations |
|--------|---------|-----------|------------------|
| `Magento_GraphQl` | Core GraphQL infrastructure | Base resolvers, schema stitching | N/A (infrastructure) |
| `Magento_CatalogGraphQl` | Product catalog queries | `ProductInterface`, `CategoryInterface` | `products`, `category` |
| `Magento_QuoteGraphQl` | Shopping cart operations | `CartInterface`, `CartItemInterface` | `cart`, `createCart`, `addProductsToCart` |
| `Magento_SalesGraphQl` | Order management | `OrderInterface`, `InvoiceInterface` | `customerOrders`, `reorderItems` |
| `Magento_CustomerGraphQl` | Customer operations | `Customer`, `CustomerAddress` | `customer`, `createCustomer` |
| `Magento_CheckoutGraphQl` | Checkout flow | `PlaceOrderOutput` | `placeOrder` |

### Ví Dụ Queries

#### Products Query
```graphql
query {
    products(
        filter: {
            category_id: {eq: "3"}
            price: {from: "10", to: "100"}
        }
        pageSize: 20
        currentPage: 1
        sort: {name: ASC}
    ) {
        items {
            id
            sku
            name
            price {
                regularPrice {
                    amount {
                        value
                        currency
                    }
                }
            }
            image {
                url
                label
            }
        }
        total_count
        page_info {
            current_page
            page_size
        }
    }
}
```

#### Cart Operations
```graphql
mutation {
    createCart {
        cart {
            id
        }
    }
}

mutation {
    addProductsToCart(
        cartId: "cart-id-here"
        cartItems: [
            {
                sku: "product-sku"
                quantity: 2
            }
        ]
    ) {
        cart {
            items {
                id
                product {
                    sku
                    name
                }
                quantity
            }
            prices {
                grand_total {
                    value
                    currency
                }
            }
        }
    }
}
```

## Use Cases Thực Tế

### Use Case 1: Tạo Custom Resolver

**Mục đích**: Tạo resolver cho custom field

**Bước 1**: Thêm field vào schema
```graphql
# Vendor/ModuleGraphQl/etc/schema.graphqls
type ProductInterface {
    custom_field: String @resolver(class: "Vendor\\ModuleGraphQl\\Model\\Resolver\\CustomField")
}
```

**Bước 2**: Tạo Resolver class
```php
<?php
namespace Vendor\ModuleGraphQl\Model\Resolver;

class CustomField implements \Magento\Framework\GraphQl\Query\ResolverInterface
{
    public function resolve(
        \Magento\Framework\GraphQl\Config\Element\Field $field,
        $context,
        \Magento\Framework\GraphQl\Schema\Type\ResolveInfo $info,
        array $value = null,
        array $args = null
    ) {
        // $value là ProductInterface object
        $product = $value;
        
        // Return custom field value
        return $product->getData('custom_field');
    }
}
```

### Use Case 2: Thêm Custom Query

**Mục đích**: Tạo custom query endpoint

```graphql
type Query {
    customProducts(
        customFilter: CustomFilterInput
    ): CustomProducts @resolver(class: "Vendor\\ModuleGraphQl\\Model\\Resolver\\CustomProducts")
}

input CustomFilterInput {
    customField: String
}

type CustomProducts {
    items: [ProductInterface]
    total_count: Int
}
```

## Best Practices

1. **Sử dụng repositories**: Resolvers nên gọi repositories, không trực tiếp access models
2. **Cache expensive operations**: Cache kết quả của expensive resolvers
3. **Error handling**: Luôn handle errors và return proper error messages
4. **Type safety**: Đảm bảo return types match schema
5. **Performance**: Optimize N+1 queries bằng cách batch load data
6. **Documentation**: Document custom types và fields trong schema

## Tài Liệu Tham Khảo

- [GraphQL API Documentation](https://github.com/magento/magento2)
- [GraphQL Best Practices](https://github.com/magento/magento2)

