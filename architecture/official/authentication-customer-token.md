# Authentication - Customer Token - Magento 2 Official Architecture

## 📋 Tổng Quan

Customer token authentication cho phép customers authenticate với Magento Web APIs bằng cách cung cấp email và password để nhận access token. Token này được sử dụng trong subsequent API requests để prove identity.

**Nguồn chính thức**: 
- [Adobe Developer - Token-based Authentication](https://developer.adobe.com/commerce/webapi/get-started/authentication/gs-authentication-token/)
- [Magento DevDocs - Token-based Authentication](https://devdocs.magento.com/guides/v2.4/get-started/authentication/gs-authentication-token.html)

## 🎯 Token Types

Magento issues các loại access tokens:

| Token Type | Description | Default Lifetime |
|------------|-------------|-----------------|
| **Integration** | Merchant determines resources | Indefinite (until revoked) |
| **Admin** | Admin user access | 4 hours |
| **Customer** | Customer access với `anonymous` hoặc `self` permissions | 1 hour |

## 🔐 Customer Token Authentication

### Overview

Customer tokens được issue khi customer provides valid credentials (email và password). Token grants access to resources với `anonymous` hoặc `self` permission levels.

### Token Lifetime

- **Default**: 1 hour
- **Configurable**: Admin > Stores > Settings > Configuration > Services > OAuth > Access Token Expiration
- **Cleanup**: Cron job runs hourly để remove expired tokens

## 📡 Request Token

### REST API

#### REST API Endpoint

```
POST /rest/V1/integration/customer/token
```

#### Request Headers

```http
Content-Type: application/json
```

#### Request Body (JSON)

```json
{
  "username": "customer@example.com",
  "password": "customer_password"
}
```

#### Request Body (XML)

```xml
<login>
    <username>customer@example.com</username>
    <password>customer_password</password>
</login>
```

#### cURL Example

```bash
curl -X POST "https://magento.example.com/rest/V1/integration/customer/token" \
     -H "Content-Type:application/json" \
     -d '{"username":"customer@example.com","password":"customer_password"}'
```

### GraphQL API

#### generateCustomerToken Mutation

GraphQL provides `generateCustomerToken` mutation để generate customer token:

```graphql
mutation {
  generateCustomerToken(
    email: "customer@example.com"
    password: "customer_password"
  ) {
    token
  }
}
```

#### Mutation Schema

```graphql
type Mutation {
    generateCustomerToken(
        email: String!
        password: String!
    ): CustomerToken
        @resolver(class: "Magento\\CustomerGraphQl\\Model\\Resolver\\GenerateCustomerToken")
        @doc(description: "Generate a token for specified customer.")
}

type CustomerToken {
    token: String
}
```

#### GraphQL Request Example

```bash
curl -X POST "https://magento.example.com/graphql" \
     -H "Content-Type: application/json" \
     -d '{
       "query": "mutation { generateCustomerToken(email: \"customer@example.com\", password: \"customer_password\") { token } }"
     }'
```

#### JavaScript/Fetch Example

```javascript
const response = await fetch('https://magento.example.com/graphql', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    query: `
      mutation {
        generateCustomerToken(
          email: "customer@example.com"
          password: "customer_password"
        ) {
          token
        }
      }
    `
  })
});

const result = await response.json();
const token = result.data.generateCustomerToken.token;
```

#### GraphQL Response

```json
{
  "data": {
    "generateCustomerToken": {
      "token": "hoyz7k697ubv5hcpq92yrtx39i7x10um"
    }
  }
}
```

#### Error Response

```json
{
  "errors": [
    {
      "message": "The account sign-in was incorrect or your account is temporarily disabled.",
      "category": "graphql-authentication",
      "extensions": {
        "category": "graphql-authentication"
      }
    }
  ],
  "data": {
    "generateCustomerToken": null
  }
}
```

## ✅ Token Response

### Success Response

Successful request returns token string:

```
asdf3hjklp5iuytre
```

### Error Response

```json
{
  "message": "Invalid login or password.",
  "trace": "..."
}
```

## 🔑 Use Token in API Requests

### Authorization Header

Include token trong `Authorization` header với `Bearer` scheme:

```http
Authorization: Bearer <token>
```

### REST API Example

```bash
curl -X GET "https://magento.example.com/rest/V1/customers/me" \
     -H "Authorization: Bearer asdf3hjklp5iuytre" \
     -H "Accept: application/json"
```

### GraphQL Example

#### Authenticated Query

Sau khi có token, sử dụng trong GraphQL requests:

```bash
curl -X POST "https://magento.example.com/graphql" \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer hoyz7k697ubv5hcpq92yrtx39i7x10um" \
     -d '{
       "query": "query { customer { firstname lastname email } }"
     }'
```

#### JavaScript/Fetch Example

```javascript
const token = 'hoyz7k697ubv5hcpq92yrtx39i7x10um';

const response = await fetch('https://magento.example.com/graphql', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`
  },
  body: JSON.stringify({
    query: `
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
    `
  })
});

const result = await response.json();
console.log(result.data.customer);
```

#### Authenticated Mutation

```graphql
mutation {
  updateCustomer(input: {
    firstname: "John"
    lastname: "Doe"
  }) {
    customer {
      firstname
      lastname
    }
  }
}
```

Request với token:

```bash
curl -X POST "https://magento.example.com/graphql" \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer <token>" \
     -d '{
       "query": "mutation { updateCustomer(input: { firstname: \"John\", lastname: \"Doe\" }) { customer { firstname lastname } } }"
     }'
```

## 🏗️ Implementation Details

### REST API - CustomerTokenService

`Magento\Integration\Model\CustomerTokenService` handles token creation cho REST API:

```php
public function createCustomerAccessToken($username, $password)
{
    // 1. Validate username and password
    // 2. Apply request throttling
    // 3. Authenticate customer
    // 4. Dispatch customer_login event
    // 5. Create access token
    // 6. Return token
}
```

### GraphQL API - GenerateCustomerToken Resolver

`Magento\CustomerGraphQl\Model\Resolver\GenerateCustomerToken` handles token generation cho GraphQL:

```php
<?php
namespace Magento\CustomerGraphQl\Model\Resolver;

use Magento\Framework\GraphQl\Query\ResolverInterface;
use Magento\Framework\GraphQl\Config\Element\Field;
use Magento\Framework\GraphQl\Schema\Type\ResolveInfo;
use Magento\Integration\Api\CustomerTokenServiceInterface;
use Magento\Framework\GraphQl\Exception\GraphQlInputException;
use Magento\Framework\GraphQl\Exception\GraphQlAuthenticationException;

class GenerateCustomerToken implements ResolverInterface
{
    private $customerTokenService;
    
    public function __construct(
        CustomerTokenServiceInterface $customerTokenService
    ) {
        $this->customerTokenService = $customerTokenService;
    }
    
    public function resolve(Field $field, $context, ResolveInfo $info, array $value = null, array $args = null)
    {
        // 1. Validate email and password arguments
        if (empty($args['email']) || empty($args['password'])) {
            throw new GraphQlInputException(__('Email and password are required.'));
        }
        
        // 2. Call CustomerTokenService to create token
        try {
            $token = $this->customerTokenService->createCustomerAccessToken(
                $args['email'],
                $args['password']
            );
            
            return ['token' => $token];
        } catch (EmailNotConfirmedException $e) {
            throw new GraphQlAuthenticationException(__('This account isn\'t confirmed.'));
        } catch (AuthenticationException $e) {
            throw new GraphQlAuthenticationException(__('The account sign-in was incorrect.'));
        }
    }
}
```

### Token Creation Flow

1. **Validate Credentials**: Validate username và password format
2. **Throttling**: Apply request throttling để prevent brute-force attacks
3. **Authentication**: Authenticate customer using `AccountManagementInterface::authenticate`
4. **Event Dispatch**: Dispatch `customer_login` event
5. **Token Generation**: Create access token using `TokenManager`
6. **Return Token**: Return token string

### Token Revocation

#### REST API

Customer tokens có thể được revoke qua REST API:

```php
$customerTokenService->revokeCustomerAccessToken($customerId);
```

#### GraphQL API

GraphQL provides `revokeCustomerToken` mutation để revoke token:

```graphql
mutation {
  revokeCustomerToken {
    result
  }
}
```

**Request Example**:

```bash
curl -X POST "https://magento.example.com/graphql" \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer <token>" \
     -d '{
       "query": "mutation { revokeCustomerToken { result } }"
     }'
```

**Response**:

```json
{
  "data": {
    "revokeCustomerToken": {
      "result": true
    }
  }
}
```

After revocation, subsequent API calls với token đó sẽ fail.

## 🔒 Security Considerations

### Request Throttling

Magento applies request throttling để prevent brute-force attacks:

- **Rate Limiting**: Limit số requests per time period
- **Account Lockout**: Lock account sau nhiều failed attempts

### Token Storage

- **Database**: Tokens stored trong database
- **Expiration**: Tokens expire sau configured time
- **Cleanup**: Expired tokens được cleanup bởi cron job

### Best Practices

1. **HTTPS Only**: Always use HTTPS cho token requests
2. **Secure Storage**: Store tokens securely trong client applications
3. **Token Rotation**: Rotate tokens regularly
4. **Revoke on Logout**: Revoke tokens khi customer logs out

## 📊 Permission Levels

### Anonymous

Resources với `anonymous` permission có thể được access bởi:

- **Guest Users**: Không cần authentication
- **Authenticated Users**: Có thể access với hoặc không có token

### Self

Resources với `self` permission chỉ có thể được access bởi:

- **Authenticated Customers**: Customer phải authenticate với token
- **Own Data Only**: Chỉ access own data (e.g., `/customers/me`)

## 🎯 Use Cases

### REST API - Mobile Applications

Mobile apps sử dụng customer tokens để authenticate với REST API:

```javascript
// 1. Get token
const response = await fetch('https://magento.example.com/rest/V1/integration/customer/token', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    username: 'customer@example.com',
    password: 'password'
  })
});

const token = await response.text();

// 2. Use token in subsequent requests
const customerData = await fetch('https://magento.example.com/rest/V1/customers/me', {
  headers: {
    'Authorization': `Bearer ${token}`
  }
});
```

### GraphQL API - Mobile Applications

Mobile apps sử dụng GraphQL mutations để authenticate:

```javascript
// 1. Get token via GraphQL
const loginResponse = await fetch('https://magento.example.com/graphql', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    query: `
      mutation {
        generateCustomerToken(
          email: "customer@example.com"
          password: "password"
        ) {
          token
        }
      }
    `
  })
});

const loginResult = await loginResponse.json();
const token = loginResult.data.generateCustomerToken.token;

// 2. Use token in subsequent GraphQL requests
const customerQuery = await fetch('https://magento.example.com/graphql', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`
  },
  body: JSON.stringify({
    query: `
      query {
        customer {
          firstname
          lastname
          email
          addresses {
            street
            city
          }
        }
      }
    `
  })
});

const customerResult = await customerQuery.json();
console.log(customerResult.data.customer);
```

### GraphQL API - One-Page Applications (SPA)

SPAs sử dụng GraphQL cho authentication và data fetching:

```javascript
// GraphQL client helper
class GraphQLClient {
  constructor(endpoint, token = null) {
    this.endpoint = endpoint;
    this.token = token;
  }
  
  async query(query, variables = {}) {
    const response = await fetch(this.endpoint, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        ...(this.token && { 'Authorization': `Bearer ${this.token}` })
      },
      body: JSON.stringify({ query, variables })
    });
    
    return response.json();
  }
  
  async mutate(mutation, variables = {}) {
    return this.query(mutation, variables);
  }
}

// Usage
const client = new GraphQLClient('https://magento.example.com/graphql');

// 1. Login
const loginResult = await client.mutate(`
  mutation($email: String!, $password: String!) {
    generateCustomerToken(email: $email, password: $password) {
      token
    }
  }
`, {
  email: 'customer@example.com',
  password: 'password'
});

const token = loginResult.data.generateCustomerToken.token;

// 2. Store token
localStorage.setItem('customer_token', token);

// 3. Create authenticated client
const authenticatedClient = new GraphQLClient(
  'https://magento.example.com/graphql',
  token
);

// 4. Fetch customer data
const customerData = await authenticatedClient.query(`
  query {
    customer {
      firstname
      lastname
      email
    }
  }
`);

// 5. Logout
await authenticatedClient.mutate(`
  mutation {
    revokeCustomerToken {
      result
    }
  }
`);

localStorage.removeItem('customer_token');
```

### REST API - One-Page Applications

SPAs sử dụng REST API với customer tokens:

```javascript
// Store token after login
localStorage.setItem('customer_token', token);

// Use token in API calls
fetch('/rest/V1/customers/me', {
  headers: {
    'Authorization': `Bearer ${localStorage.getItem('customer_token')}`
  }
});
```

## 🔄 REST vs GraphQL Authentication

### Comparison

| Aspect | REST API | GraphQL API |
|--------|----------|-------------|
| **Endpoint** | `/rest/V1/integration/customer/token` | `/graphql` (mutation) |
| **Method** | POST | POST (mutation) |
| **Request Format** | JSON/XML body | GraphQL query string |
| **Response Format** | Plain token string | JSON với `data.generateCustomerToken.token` |
| **Error Handling** | HTTP status codes | GraphQL errors trong response |
| **Token Revocation** | Service method | `revokeCustomerToken` mutation |
| **Use Case** | System integrations | Frontend applications, SPAs |

### When to Use REST

- **System Integrations**: Third-party systems, ERP, CRM
- **Mobile Apps**: Native mobile applications
- **Simple Requests**: Simple CRUD operations

### When to Use GraphQL

- **Frontend Applications**: SPAs, PWAs
- **Complex Queries**: Multiple related entities trong one request
- **Flexible Data Fetching**: Client-defined response structure

## 🍪 Session Cookies (GraphQL)

### Overview

GraphQL cũng supports session cookies cho browser-based applications. Tuy nhiên, **Adobe recommends sử dụng authorization tokens** thay vì session cookies.

### Disable Session Cookies

Disable session cookies để avoid conflicts và improve performance:

```bash
bin/magento config:set graphql/session/disable 1
```

### Enable Session Cookies

Re-enable session cookies nếu cần:

```bash
bin/magento config:set graphql/session/disable 0
```

### Why Disable Cookies?

- **Avoid Conflicts**: Prevent issues khi sử dụng cả tokens và cookies
- **Performance**: Reduce server file locks và race conditions
- **Stateless**: Tokens are stateless, cookies are stateful
- **Scalability**: Better scalability với stateless tokens

## 📚 Related Topics

- [REST API](./rest-api.md)
- [GraphQL API](./graphql.md)
- [Security Architecture](./security.md)
- [Web API Architecture](./web-api.md)

---

**Nguồn tham khảo chính thức**:
- [Adobe Developer - Token-based Authentication](https://developer.adobe.com/commerce/webapi/get-started/authentication/gs-authentication-token/)
- [Magento DevDocs - Token-based Authentication](https://devdocs.magento.com/guides/v2.4/get-started/authentication/gs-authentication-token.html)
- [Adobe Developer - GraphQL Authorization Tokens](https://developer.adobe.com/commerce/webapi/graphql/usage/authorization-tokens/)
- [Magento DevDocs - GraphQL Authorization](https://devdocs.magento.com/guides/v2.4/graphql/authorization-tokens.html)

