# GraphQL API - Magento 2 Official Architecture

## 📋 Tổng Quan

GraphQL là data query language được phát triển bởi Facebook và được implement trong Magento 2 để provide alternative cho REST và SOAP web APIs cho frontend development. GraphQL provides single endpoint với flexible query language cho phép clients chỉ request data cần thiết.

**Nguồn chính thức**: 
- [Adobe Developer - GraphQL](https://developer.adobe.com/commerce/webapi/graphql/)
- [Magento DevDocs - GraphQL](https://devdocs.magento.com/guides/v2.4/graphql/index.html)

## 🎯 Tại Sao Cần GraphQL?

### Vấn Đề với REST API

- **Nhiều Endpoints**: Phải biết nhiều endpoints khác nhau
- **Over-fetching**: Lấy nhiều data không cần thiết
- **Under-fetching**: Phải gọi nhiều requests để lấy đủ data
- **Versioning Phức Tạp**: Version trong URL

### Lợi Ích của GraphQL

- **Single Endpoint**: Chỉ có một endpoint `/graphql`
- **Flexible Queries**: Client chỉ request fields cần thiết
- **Efficient**: Giảm bandwidth và improve performance
- **Type-Safe**: Schema đảm bảo type safety
- **Introspection**: Client có thể query schema

## 🏗️ GraphQL Architecture

### Endpoint

GraphQL endpoint: `http://<magento2-server>/graphql`

### Request Format

```graphql
POST /graphql
Content-Type: application/json

{
  "query": "query { products(filter: {sku: {eq: \"24-MB01\"}}) { items { name price } } }"
}
```

### Response Format

```json
{
  "data": {
    "products": {
      "items": [
        {
          "name": "Joust Duffle Bag",
          "price": {
            "regularPrice": {
              "amount": {
                "value": 34
              }
            }
          }
        }
      ]
    }
  }
}
```

## 📊 Schema Structure

### Schema Definition

Mỗi module define schema trong `etc/schema.graphqls`:

```graphql
type Query {
    products(
        search: String
        filter: ProductAttributeFilterInput
        pageSize: Int = 20
        currentPage: Int = 1
        sort: ProductAttributeSortInput
    ): Products @resolver(class: "Magento\\CatalogGraphQl\\Model\\Resolver\\Products")
}

type Products {
    items: [ProductInterface]
    total_count: Int
    page_info: SearchResultPageInfo
    aggregations: [Aggregation]
}
```

### Schema Stitching

Magento combines multiple `schema.graphqls` files từ các modules thành unified schema:

- **Reader**: `GraphQlSchemaStitching\Reader` reads all schema files
- **Merging**: Schemas được merge theo module dependencies
- **Validation**: Schema được validate bởi `webonyx/graphql-php`

## 🔧 Resolver Architecture

### Resolver Interfaces

Resolvers implement một trong các interfaces:

1. **`ResolverInterface`**: Resolve one field at a time
2. **`BatchResolverInterface`**: Resolve multiple fields cùng lúc (performance optimization)
3. **`BatchServiceContractResolverInterface`**: Delegate to service contracts

### Resolver Example

```php
<?php
namespace Magento\CatalogGraphQl\Model\Resolver;

use Magento\Framework\GraphQl\Query\ResolverInterface;
use Magento\Framework\GraphQl\Config\Element\Field;
use Magento\Framework\GraphQl\Schema\Type\ResolveInfo;

class Products implements ResolverInterface
{
    public function resolve(
        Field $field,
        $context,
        ResolveInfo $info,
        array $value = null,
        array $args = null
    ) {
        // $field: Field definition từ schema
        // $context: Request context (customer, store)
        // $info: Resolve info (selected fields, path)
        // $value: Parent object value
        // $args: Arguments từ query
        
        // Fetch products based on args
        $searchCriteria = $this->buildSearchCriteria($args);
        $products = $this->productRepository->getList($searchCriteria);
        
        return [
            'items' => $products->getItems(),
            'total_count' => $products->getTotalCount(),
        ];
    }
}
```

### Batch Resolvers

Batch resolvers improve performance bằng cách load multiple related items cùng lúc:

```php
class RelatedProducts implements BatchResolverInterface
{
    public function resolve(ContextInterface $context, Field $field, array $requests): BatchResponse
    {
        // Gather all product IDs
        $rootProductIds = array_map(function ($request) {
            return $request->getValue()['model']->getId();
        }, $requests);
        
        // Load all related products in one query
        $productLinks = $this->service->getRelatedProductLinks($rootProductIds);
        
        // Map results back to requests
        $response = new BatchResponse();
        foreach ($requests as $request) {
            $response->addResponse($request, $productLinks[$request->getValue()['model']->getId()]);
        }
        
        return $response;
    }
}
```

## 🔄 Queries

### Product Query

```graphql
query {
  products(filter: {category_id: {eq: "2"}}, pageSize: 20) {
    total_count
    items {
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
    }
    page_info {
      page_size
      current_page
    }
  }
}
```

### Customer Query

```graphql
query {
  customer {
    firstname
    lastname
    email
    addresses {
      street
      city
      region {
        region
      }
    }
  }
}
```

## ✏️ Mutations

### Create Customer Mutation

```graphql
mutation {
  createCustomer(input: {
    firstname: "John"
    lastname: "Doe"
    email: "john.doe@example.com"
    password: "Password123"
  }) {
    customer {
      id
      email
    }
  }
}
```

### Add Products to Cart Mutation

```graphql
mutation {
  addProductsToCart(
    cartId: "abc123"
    cartItems: [{
      sku: "24-MB01"
      quantity: 2
    }]
  ) {
    cart {
      items {
        id
        product {
          name
        }
        quantity
      }
    }
  }
}
```

## 🔐 Authentication

### Customer Token

```graphql
mutation {
  generateCustomerToken(email: "customer@example.com", password: "password") {
    token
  }
}
```

### Use Token

Include token trong `Authorization` header:

```
Authorization: Bearer <token>
```

## 📦 Key GraphQL Modules

| Module | Purpose |
|--------|---------|
| `Magento_GraphQl` | Core GraphQL infrastructure |
| `Magento_CatalogGraphQl` | Product catalog queries |
| `Magento_QuoteGraphQl` | Shopping cart operations |
| `Magento_SalesGraphQl` | Order management |
| `Magento_CustomerGraphQl` | Customer operations |
| `Magento_StoreGraphQl` | Store configuration |

## 🎯 Best Practices

### 1. Use Batch Resolvers

Use batch resolvers cho related data để improve performance:

```php
// ✅ Good - Batch resolver
class RelatedProducts implements BatchResolverInterface

// ❌ Not recommended - Individual resolver
class RelatedProducts implements ResolverInterface
```

### 2. Cache Queries

Use `@cache` directive cho cachable queries:

```graphql
type Query {
    cmsPage(identifier: String): CmsPage 
        @cache(cacheIdentity: "Magento\\CmsGraphQl\\Model\\Resolver\\Block\\Identity")
}
```

### 3. Use Service Contracts

Delegate business logic to service contracts:

```php
// ✅ Good - Use service contract
$products = $this->productRepository->getList($searchCriteria);

// ❌ Not recommended - Direct model access
$products = $this->productFactory->create()->getCollection();
```

### 4. Validate Input

Always validate input arguments:

```php
if (empty($args['sku'])) {
    throw new GraphQlInputException(__('SKU is required'));
}
```

## 📚 Related Topics

- [REST API](./rest-api.md)
- [Web API Architecture](./web-api.md)
- [Authentication - Customer Token](./authentication-customer-token.md)

---

**Nguồn tham khảo chính thức**:
- [Adobe Developer - GraphQL](https://developer.adobe.com/commerce/webapi/graphql/)
- [Magento DevDocs - GraphQL](https://devdocs.magento.com/guides/v2.4/graphql/index.html)
- [GraphQL Resolvers](https://devdocs.magento.com/guides/v2.4/graphql/develop/resolvers.html)

