# Web API Architecture - Magento 2 Official Architecture

## 📋 Tổng Quan

Web API là crucial cho Magento vì need to integrate với order management, customer management, và other enterprise management software systems. Magento 2 provides multiple Web API options: REST, SOAP, và GraphQL. Mỗi API type phục vụ different use cases và client requirements.

**Nguồn chính thức**: 
- [Adobe Developer - Web APIs](https://developer.adobe.com/commerce/webapi/)
- [Adobe Developer - Web API Vision](https://developer.adobe.com/commerce/php/architecture/technical-vision/web-api/)

## 🔌 REST API

### Overview

REST API provides RESTful interface:

- **HTTP Methods**: GET, POST, PUT, DELETE
- **JSON Format**: Request/response trong JSON
- **Stateless**: Stateless communication
- **Versioning**: API versioning support

### Authentication

- **Token-Based**: Access tokens
- **OAuth**: OAuth 1.0a support
- **Integration Tokens**: For third-party integrations

### Configuration (webapi.xml)

```xml
<route url="/V1/products/:sku" method="GET">
    <service class="Magento\Catalog\Api\ProductRepositoryInterface" method="get"/>
</route>
```

## 🔌 SOAP API

### Overview

SOAP API provides SOAP interface:

- **XML Format**: Request/response trong XML
- **WSDL**: Web Service Description Language
- **Type Safety**: Strong typing

## 🔌 GraphQL API

### Overview

GraphQL API provides GraphQL interface:

- **Query Language**: Flexible query language
- **Single Endpoint**: `/graphql` endpoint
- **Client-Defined**: Client defines data structure
- **Reduced Over-fetching**: Chỉ fetch data cần thiết

### Schema

```graphql
type Query {
    products(filter: ProductFilterInput): Products
}

type Product {
    sku: String!
    name: String
    price: PriceRange
}
```

## 🎯 Web API Vision

### High-Level Architecture

Web API request processing flow:

1. **Request**: Client sends API request
2. **Routing**: Front controller routes request
3. **Authentication**: User context verification
4. **Authorization**: Permission check
5. **Service Contract**: Call service contract method
6. **Response**: Return formatted response

### Extension Scenarios

#### Declare New REST/SOAP Endpoint

Any service contract can be exposed as REST và SOAP endpoints via `webapi.xml`:

```xml
<route url="/V1/custom/endpoint" method="GET">
    <service class="Vendor\Module\Api\ServiceInterface" method="getData"/>
</route>
```

#### Declare New GraphQL Query/Mutation

1. Create custom resolvers
2. Declare query/mutation trong `schema.graphqls`

#### Add Custom Authentication

Provide custom implementation của `UserContextInterface`:

```xml
<type name="Magento\Authorization\Model\CompositeUserContext">
    <arguments>
        <argument name="userContexts" xsi:type="array">
            <item name="customUserContext" xsi:type="array">
                <item name="type" xsi:type="object">Vendor\Module\Model\CustomUserContext</item>
            </item>
        </argument>
    </arguments>
</type>
```

## 📋 Model Consistency Constraints

### General Constraints

1. **REST và SOAP**: Designed cho Admin Panel integrations, equal coverage
2. **GraphQL**: Designed cho storefront scenarios
3. **Masked Identifiers**: Guest APIs must mask identifiers
4. **Authentication**: Via `UserContextInterface`
5. **Customer Identifiers**: Deducted from authenticated customer, not request params
6. **Testing**: All endpoints must be covered với functional tests
7. **Routing**: Custom front controllers với optimized routing
8. **Typing**: Strict typing trong schema
9. **Headers**: Authentication via headers
10. **Pagination**: Support cho all list operations

### GraphQL Constraints

1. **Unlimited Nesting**: Support unlimited nesting cho related entities
2. **SQL Filtration**: Filter với SQL queries, not application layer
3. **Separate Customizations**: Service Contracts và GraphQL separate
4. **Modularity**: GraphQL config trong separate module (`MyModuleGraphQl`)
5. **Storefront Focus**: Designed cho storefront, one-page apps, mobile
6. **HTTP Status**: All queries return 200, errors trong response body
7. **Store Code**: Pass via headers

### REST Constraints

1. **Versioning**: Resource URL versioned (V1, V2, etc.)
2. **Plural Resources**: Resource names in plural form
3. **ID in URL**: ID parameters part of resource URL
4. **HTTP Methods**: POST (create), PUT (update), PATCH (patch)
5. **Use Cases**: System integrations, mobile apps, one-page apps
6. **Status Codes**: Standard HTTP status codes
7. **Store Code**: Pass với URL (`/rest/frenchStoreView/V1/products`)

### SOAP Constraints

1. **System Integration**: Designed cho systems integration
2. **Authentication**: Token authentication cho customers và admins
3. **WSDL**: Schema available as WSDL
4. **Status Codes**: All requests return 200, errors trong response

---

**Nguồn tham khảo chính thức**:
- [Adobe Developer - Web APIs](https://developer.adobe.com/commerce/webapi/)
- [Adobe Developer - Web API Vision](https://developer.adobe.com/commerce/php/architecture/technical-vision/web-api/)

