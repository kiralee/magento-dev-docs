# REST API - Magento 2 Official Architecture

## 📋 Tổng Quan

REST API là một trong ba Web API options của Magento 2 (REST, SOAP, GraphQL). REST API provides RESTful interface với JSON/XML format, designed cho system integrations, mobile apps, và one-page applications.

**Nguồn chính thức**: 
- [Adobe Developer - REST API](https://developer.adobe.com/commerce/webapi/rest/)
- [Magento DevDocs - Getting Started with Web APIs](https://devdocs.magento.com/guides/v2.4/get-started/bk-get-started-api.html)

## 🎯 REST API Overview

### Key Features

- **RESTful Design**: Follows REST principles
- **JSON/XML Support**: Request và response trong JSON hoặc XML
- **Versioning**: API versioning trong URL (`/V1/`, `/V2/`)
- **CRUD Operations**: Create, Read, Update, Delete
- **Search Support**: Search criteria cho filtering
- **Field Filtering**: Filter response fields để conserve bandwidth

### Use Cases

- **System Integrations**: CRM, ERP integrations
- **Mobile Applications**: Native mobile apps
- **One-Page Applications**: SPAs
- **Third-Party Services**: External service integrations

## 🏗️ REST API Architecture

### Endpoint Structure

```
http://<magento-host>/rest/<store_code>/V<version>/<resource>
```

**Example**:
```
http://magento.example.com/rest/default/V1/products
http://magento.example.com/rest/frenchStoreView/V1/customers/me
```

### Store Codes

- **`default`**: Default store (khi không specify)
- **`<store_code>`**: Specific store code
- **`all`**: All stores (chỉ cho CMS và Product modules)

## 📡 HTTP Methods

| Method | Purpose | Example |
|--------|---------|---------|
| **GET** | Retrieve data | `GET /V1/products/:sku` |
| **POST** | Create entity | `POST /V1/customers` |
| **PUT** | Update entity | `PUT /V1/products/:sku` |
| **PATCH** | Partial update | `PATCH /V1/products/:sku` |
| **DELETE** | Delete entity | `DELETE /V1/customers/:id` |

## 🔧 Request Structure

### HTTP Headers

```http
Authorization: Bearer <token>
Accept: application/json
Content-Type: application/json
```

### Request Example

```bash
curl -X GET "https://magento.example.com/rest/V1/products/24-MB01" \
     -H "Authorization: Bearer vbnf3hjklp5iuytre" \
     -H "Accept: application/json"
```

### Request Body (POST/PUT/PATCH)

```json
{
  "customer": {
    "email": "customer@example.com",
    "firstname": "John",
    "lastname": "Doe"
  }
}
```

## 📥 Response Structure

### Success Response

```json
{
  "id": 1,
  "email": "customer@example.com",
  "firstname": "John",
  "lastname": "Doe",
  "created_at": "2023-01-01 00:00:00"
}
```

### Error Response

```json
{
  "message": "The customer email is missing. Enter and try again.",
  "errors": [
    {
      "message": "The customer email is missing. Enter and try again.",
      "parameters": []
    }
  ],
  "code": 400,
  "parameters": [],
  "trace": "..."
}
```

## 🔐 Authentication

REST API supports multiple authentication methods:

### 1. Bearer Token (Customer/Admin)

```bash
# Get token
curl -X POST "https://magento.example.com/rest/V1/integration/customer/token" \
     -H "Content-Type:application/json" \
     -d '{"username":"customer@example.com","password":"password"}'

# Use token
curl -X GET "https://magento.example.com/rest/V1/customers/me" \
     -H "Authorization: Bearer <token>"
```

### 2. OAuth 1.0a (Integrations)

OAuth 1.0a cho third-party integrations:

- **Request Token**: `/oauth/token/request`
- **Access Token**: `/oauth/token/access`
- **Signed Requests**: OAuth signature trong Authorization header

## 📋 Configuration (webapi.xml)

### Define REST Endpoint

```xml
<?xml version="1.0"?>
<routes xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Webapi:etc/webapi.xsd">
    <route url="/V1/products/:sku" method="GET">
        <service class="Magento\Catalog\Api\ProductRepositoryInterface" method="get"/>
        <resources>
            <resource ref="Magento_Catalog::products"/>
        </resources>
    </route>
    
    <route url="/V1/products" method="POST">
        <service class="Magento\Catalog\Api\ProductRepositoryInterface" method="save"/>
        <resources>
            <resource ref="Magento_Catalog::products"/>
        </resources>
    </route>
</routes>
```

### Route Attributes

- **`url`**: Resource URL với template parameters (`:sku`, `:id`)
- **`method`**: HTTP method (GET, POST, PUT, DELETE, PATCH)
- **`service`**: Service contract class và method
- **`resources`**: ACL resources required

## 🔍 Search API

### Search Criteria

```bash
GET /V1/customers/search?searchCriteria[filterGroups][0][filters][0][field]=email&searchCriteria[filterGroups][0][filters][0][value]=%25example%25&searchCriteria[filterGroups][0][filters][0][conditionType]=like
```

### Search Criteria Structure

```json
{
  "searchCriteria": {
    "filterGroups": [
      {
        "filters": [
          {
            "field": "email",
            "value": "%example%",
            "conditionType": "like"
          }
        ]
      }
    ],
    "currentPage": 1,
    "pageSize": 20,
    "sortOrders": [
      {
        "field": "created_at",
        "direction": "DESC"
      }
    ]
  }
}
```

### Search Response

```json
{
  "items": [
    {
      "id": 1,
      "email": "customer@example.com",
      "firstname": "John",
      "lastname": "Doe"
    }
  ],
  "search_criteria": {
    "filter_groups": [...],
    "current_page": 1,
    "page_size": 20
  },
  "total_count": 1
}
```

## 📊 Field Filtering

Filter response fields để conserve bandwidth:

```bash
GET /V1/customers/me?fields=id,email,firstname,lastname
```

Response chỉ chứa specified fields:

```json
{
  "id": 1,
  "email": "customer@example.com",
  "firstname": "John",
  "lastname": "Doe"
}
```

## 🎯 Best Practices

### 1. Use Service Contracts

Always use service contracts thay vì direct model access:

```php
// ✅ Good
$product = $this->productRepository->get($sku);

// ❌ Not recommended
$product = $this->productFactory->create()->load($sku);
```

### 2. Version URLs

Version resources trong URL:

```xml
<!-- ✅ Good -->
<route url="/V1/products/:sku" method="GET">

<!-- ❌ Not recommended -->
<route url="/products/:sku" method="GET">
```

### 3. Use Plural Resource Names

Use plural form cho resource names:

```xml
<!-- ✅ Good -->
<route url="/V1/products/:sku" method="GET">
<route url="/V1/customers/:id" method="GET">

<!-- ❌ Not recommended -->
<route url="/V1/product/:sku" method="GET">
```

### 4. Proper HTTP Methods

Use correct HTTP methods:

- **POST**: Create new entity
- **PUT**: Update entire entity
- **PATCH**: Partial update
- **DELETE**: Delete entity

### 5. Error Handling

Return proper HTTP status codes:

- **200**: Success
- **201**: Created
- **400**: Bad Request
- **401**: Unauthorized
- **404**: Not Found
- **500**: Internal Server Error

## 📚 Related Topics

- [GraphQL API](./graphql.md)
- [Authentication - Customer Token](./authentication-customer-token.md)
- [Web API Architecture](./web-api.md)

---

**Nguồn tham khảo chính thức**:
- [Adobe Developer - REST API](https://developer.adobe.com/commerce/webapi/rest/)
- [Magento DevDocs - Getting Started with Web APIs](https://devdocs.magento.com/guides/v2.4/get-started/bk-get-started-api.html)
- [Construct a Request](https://devdocs.magento.com/guides/v2.4/get-started/gs-web-api-request.html)

