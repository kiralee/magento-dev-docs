# Authentication Architecture - JWT Support

## 📋 Tổng Quan

Magento 2 hỗ trợ JWT (JSON Web Token) authentication out-of-box, cung cấp secure và stateless authentication mechanism cho API communication, client-side sessions, và data exchange giữa multiple servers. Document này phân tích chi tiết về JWT implementation, architecture, và best practices.

## 🎯 Tại Sao Cần JWT Authentication?

### Use Cases

JWT được sử dụng trong các scenarios sau:

#### 1. Client Side Sessions

JWT chứa user's "session" representation. Sau khi login thành công, tất cả user session data (như ID, permissions, etc.) được store trong JWT token và user's permissions và allowed operations có thể được verify chỉ dựa trên information từ JWT.

```mermaid
sequenceDiagram
    participant User
    participant Client
    participant Auth Server
    participant Resource Server
    
    User->>Client: Login Request
    Client->>Auth Server: Authenticate
    Auth Server->>Auth Server: Validate Credentials
    Auth Server->>Auth Server: Generate JWT
    Auth Server-->>Client: JWT Token
    Client->>Client: Store JWT
    
    Note over Client,Resource Server: Subsequent Requests
    Client->>Resource Server: API Request + JWT
    Resource Server->>Resource Server: Verify JWT
    Resource Server->>Resource Server: Extract Claims
    Resource Server-->>Client: Response
```

#### 2. API Authorization

Cho phép client application make API calls đến needed resource với JWT như authorization token. Resource application có thể verify needed permissions từ JWT claims.

```mermaid
graph TB
    subgraph "API Authorization Flow"
        Client[Client App]
        Auth[Authorization Server]
        Resource[Resource Server]
    end
    
    Client -->|1. Request Token| Auth
    Auth -->|2. JWT Token| Client
    Client -->|3. API Call + JWT| Resource
    Resource -->|4. Verify JWT| Resource
    Resource -->|5. Check Permissions| Resource
    Resource -->|6. Response| Client
```

#### 3. Data Exchange

Cho phép build communication giữa multiple servers. Authorization server shares secret keys giữa servers hoặc servers có thể send JWT đến authorization server cho future verification.

#### 4. Data Verification

Cho phép verify nếu data được receive từ trusted source. Diagram shows RSA keys usage cho content encryption nhưng different types của keys có thể được use cho data verification như octet strings, key files, X.509 Certificates, etc.

## 🔐 JWT Structure

JWT structure có 3 main parts:

```
header.payload.signature
```

### 1. Header

Contains information về signature verification algorithms:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

### 2. Payload

Contains data (JWT-claims). RFC defines a list của standard optional claims:
- `iss` (issuer): Who issued the token
- `sub` (subject): Subject of the token
- `aud` (audience): Who the token is intended for
- `exp` (expiration time): When the token expires
- `iat` (issued at): When the token was issued
- `nbf` (not before): Token not valid before this time

### 3. Signature

Used cho data verification và represented như hash của encoded `header` và encoded payload và secret key:

```
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret
)
```

## 🏗️ Implementation Architecture

### PHP JWT Framework

Magento sử dụng [PHP JWT Framework](https://github.com/web-token/jwt-framework) vì:

- Implements all algorithms từ RFC
- Provides implementation cho JWS, JWT, JWE, JWA, JWK, JSON Web Key Thumbprint, Unencoded Payload Option
- Supports different serialization modes
- Supports multiple compression methods
- Full support của JSON Web Key Set
- Has good documentation
- Supports detached payload, multiple signatures, nested tokens

### Class Diagram

```mermaid
classDiagram
    class KeyGeneratorInterface {
        <<interface>>
        +generate() Jwk
    }
    
    class ManagementInterface {
        <<interface>>
        +encode(claims: array) string
        +decode(token: string) array
    }
    
    class ClaimCheckerManager {
        +check(payload: array) array
    }
    
    class ClaimCheckerInterface {
        <<interface>>
        +checkClaim(value: mixed) void
        +supportedClaim() string
    }
    
    class CryptKey {
        +generate() Jwk
    }
    
    class Management {
        +encode(claims: array) string
        +decode(token: string) array
        -verify(jws: CoreJwt) bool
    }
    
    KeyGeneratorInterface <|.. CryptKey
    ManagementInterface <|.. Management
    Management --> KeyGeneratorInterface
    Management --> ClaimCheckerManager
    ClaimCheckerManager --> ClaimCheckerInterface
```

### Key Generator Interface

`\Magento\Framework\Jwt\KeyGeneratorInterface` provides possibility để use different types của key generators:

```php
interface KeyGeneratorInterface
{
    public function generate(): Jwk;
}
```

**Default Implementation - CryptKey**:

```php
class CryptKey implements KeyGeneratorInterface
{
    public function __construct(
        SecretKeyFactory $keyFactory,
        DeploymentConfig $deploymentConfig
    ) {
        $this->deploymentConfig = $deploymentConfig;
        $this->keyFactory = $keyFactory;
    }

    public function generate(): Jwk
    {
        $secret = (string) $this->deploymentConfig->get('crypt/key');
        return $this->keyFactory->create($secret);
    }
}
```

**Custom Key Generators**:
- Based on Magento deployment secret key (`CryptKey`)
- X.509 certificates
- RSA keys
- Simple string (`StringKey`)
- Random string
- API keys

### Management Interface

`\Magento\Framework\Jwt\ManagementInterface` là base abstraction cho JWT encoding/decoding/verification:

```php
interface ManagementInterface
{
    /**
     * Generates JWT in header.payload.signature format.
     *
     * @param array $claims
     * @return string
     * @throws \Exception
     */
    public function encode(array $claims): string;

    /**
     * Parses JWT and returns payload.
     *
     * @param string $token
     * @return array
     */
    public function decode(string $token): array;
}
```

**Default Implementation - Management (JWS)**:

```php
class Management implements ManagementInterface
{
    public function __construct(
        KeyGeneratorInterface $keyGenerator,
        SerializerInterface $serializer,
        AlgorithmFactory $algorithmFactory,
        Json $json,
        Manager $claimCheckerManager,
        BuilderFactory $builderFactory
    ) {
        $this->keyGenerator = $keyGenerator;
        $this->serializer = $serializer;
        $this->algorithmFactory = $algorithmFactory;
        $this->json = $json;
        $this->claimCheckerManager = $claimCheckerManager;
        $this->builderFactory = $builderFactory;
    }

    public function encode(array $claims): string
    {
        // Sort claims để ensure consistent payload hash
        ksort($claims);
        $payload = $this->json->serialize($claims);

        $jwsBuilder = $this->builderFactory->create(
            $this->algorithmFactory->getAlgorithmManager()
        );
        $jws = $jwsBuilder->create()
            ->withPayload($payload)
            ->addSignature(
                $this->keyGenerator->generate()->getKey(),
                [
                    'alg' => $this->algorithmFactory->getAlgorithmName(),
                    'typ' => 'JWT'
                ]
            )
            ->build();

        return $this->serializer->serialize(new Jwt($jws));
    }

    public function decode(string $token): array
    {
        $jws = $this->serializer->unserialize($token)->getToken();

        if (!$this->verify($jws)) {
            throw new \InvalidArgumentException(
                'JWT signature verification failed'
            );
        }

        return $this->json->unserialize($jws->getPayload());
    }

    private function verify(CoreJwt $jws): bool
    {
        $verifier = $this->getVerifier();
        if (!$verifier->verifyWithKey(
            $jws,
            $this->keyGenerator->generate()->getKey(),
            0
        )) {
            return false;
        }

        $payload = $this->json->unserialize($jws->getPayload());
        $this->claimCheckerManager->check($payload);

        return true;
    }
}
```

## ✅ Claims Validation

### Claim Checker Manager

`\Magento\Framework\Jwt\ClaimCheckerManager` provides possibility để validate different set của claims như issuer, token, expiration time, audience.

List của claim checkers có thể được provide via `di.xml` và mỗi checker should implement `\Magento\Framework\Jwt\ClaimCheckerInterface`.

### Configuration via di.xml

```xml
<virtualType 
    name="Magento\ModuleName\Model\VirtualClaimCheckerManager" 
    type="Magento\Framework\Jwt\ClaimCheckerManager">
    <arguments>
        <argument name="checkers" xsi:type="array">
            <item name="exp" xsi:type="string">
                Magento\Framework\Jwt\ClaimChecker\ExpirationTime
            </item>
            <item name="iss" xsi:type="string">
                Magento\Framework\Jwt\ClaimChecker\Issuer
            </item>
            <item name="iat" xsi:type="string">
                Magento\Framework\Jwt\ClaimChecker\IssuedAt
            </item>
        </argument>
        <argument name="mandatoryClaims" xsi:type="array">
            <item name="exp" xsi:type="string">exp</item>
            <item name="iss" xsi:type="string">iss</item>
        </argument>
    </arguments>
</virtualType>
```

**Note**: Nếu `mandatoryClaims` argument không được specify và needed claim không presented trong payload, check cho claim này sẽ được skipped.

### Custom Claim Checker Example

```php
class CustomClaimChecker implements ClaimCheckerInterface
{
    public function checkClaim($value)
    {
        if (!is_string($value)) {
            throw new InvalidClaimException(
                'The claim "custom" must be a string.',
                'custom',
                $value
            );
        }
        
        if (!in_array($value, ['allowed_value_1', 'allowed_value_2'])) {
            throw new InvalidClaimException(
                'The claim "custom" must be one of allowed values.',
                'custom',
                $value
            );
        }
    }

    public function supportedClaim(): string
    {
        return 'custom';
    }
}
```

### Test Example

```php
public function testCheck(): void
{
    $claims = [
        'iss' => 'dev',
        'iat' => 1561564372,
        'exp' => 1593100372,
        'aud' => 'dev',
        'sub' => 'test',
        'key' => 'value'
    ];

    /** @var ClaimCheckerManager $claimCheckerManager */
    $claimCheckerManager = $objectManager->create(
        ClaimCheckerManager::class,
        [
            'checkers' => [
                IssuerChecker::class,
                ExpirationTimeChecker::class,
                IssuedAtChecker::class
            ]
        ]
    );

    $checked = $claimCheckerManager->check($claims, ['iss', 'iat', 'exp']);
    
    self::assertEquals(
        [
            'iss' => 'dev',
            'iat' => 1561564372,
            'exp' => 1593100372,
        ],
        $checked
    );
}
```

## 🔑 Custom Key Generators

### String Key Generator

```php
class StringKey implements KeyGeneratorInterface
{
    public function __construct(string $secretKey)
    {
        $this->secretKey = $secretKey;
    }

    public function generate(): Jwk
    {
        return $this->keyFactory->create($this->secretKey);
    }
}
```

### RSA Key Generator

```php
class RsaKey implements KeyGeneratorInterface
{
    public function __construct(string $publicKeyPath, string $privateKeyPath)
    {
        $this->publicKeyPath = $publicKeyPath;
        $this->privateKeyPath = $privateKeyPath;
    }

    public function generate(): Jwk
    {
        // Load RSA keys from files
        $publicKey = file_get_contents($this->publicKeyPath);
        $privateKey = file_get_contents($this->privateKeyPath);
        
        return $this->keyFactory->createFromKey($publicKey, $privateKey);
    }
}
```

## 📊 Supported Algorithms

Magento JWT implementation supports:

### Symmetric Algorithms (HMAC)
- HS256 (HMAC with SHA-256)
- HS384 (HMAC with SHA-384)
- HS512 (HMAC with SHA-512)

### Asymmetric Algorithms (RSA)
- RS256 (RSA with SHA-256)
- RS384 (RSA with SHA-384)
- RS512 (RSA with SHA-512)

### Asymmetric Algorithms (ECDSA)
- ES256 (ECDSA with P-256 and SHA-256)
- ES384 (ECDSA with P-384 and SHA-384)
- ES512 (ECDSA with P-521 and SHA-512)

## 🔒 Security Best Practices

### 1. Key Management

- **Never commit keys to version control**
- **Use strong keys**: At least 32 characters cho HMAC keys
- **Rotate keys regularly**: Implement key rotation strategy
- **Store keys securely**: Use secure storage như environment variables hoặc key management services

### 2. Token Expiration

- **Set reasonable expiration times**: Không quá dài để minimize risk nếu token bị compromised
- **Use refresh tokens**: Cho long-lived sessions
- **Validate expiration**: Always check `exp` claim

### 3. Token Validation

- **Always verify signature**: Never trust tokens without verification
- **Validate all claims**: Check issuer, audience, expiration
- **Use HTTPS**: Always transmit tokens over HTTPS
- **Validate algorithm**: Ensure expected algorithm được use

### 4. Claims Management

- **Minimize claims**: Chỉ include necessary information
- **Don't store sensitive data**: JWT payload is base64 encoded, not encrypted
- **Use JWE for sensitive data**: Nếu cần encrypt sensitive data, use JWE (JSON Web Encryption)

## 📚 Usage Examples

### Generate JWT Token

```php
/** @var \Magento\Framework\Jwt\ManagementInterface $jwtManager */
$jwtManager = $objectManager->get(\Magento\Framework\Jwt\ManagementInterface::class);

$claims = [
    'iss' => 'magento',
    'iat' => time(),
    'exp' => time() + 3600, // 1 hour
    'sub' => 'user123',
    'customer_id' => 123,
    'customer_group' => 2
];

$token = $jwtManager->encode($claims);
```

### Verify và Decode JWT Token

```php
/** @var \Magento\Framework\Jwt\ManagementInterface $jwtManager */
$jwtManager = $objectManager->get(\Magento\Framework\Jwt\ManagementInterface::class);

try {
    $claims = $jwtManager->decode($token);
    
    // Use claims
    $customerId = $claims['customer_id'];
    $customerGroup = $claims['customer_group'];
} catch (\InvalidArgumentException $e) {
    // Token invalid
    throw new AuthenticationException('Invalid token');
}
```

### Custom Claim Checker

```php
class CustomerGroupChecker implements ClaimCheckerInterface
{
    public function checkClaim($value)
    {
        if (!is_int($value)) {
            throw new InvalidClaimException(
                'The claim "customer_group" must be an integer.',
                'customer_group',
                $value
            );
        }
        
        $allowedGroups = [1, 2, 3]; // General, Wholesale, Retailer
        if (!in_array($value, $allowedGroups)) {
            throw new InvalidClaimException(
                'Invalid customer group.',
                'customer_group',
                $value
            );
        }
    }

    public function supportedClaim(): string
    {
        return 'customer_group';
    }
}
```

## 🔗 Integration với Service Isolation

Trong context của Service Isolation, JWT được sử dụng cho:

### Customer Context JWT

Data lookup cho storefront API query enrichment được done using following sources trong specified order:

1. **Customer ID** sẽ always được taken từ Authentication JWT
2. **Customer group, customer segment** và any extensions to customer context sẽ always được taken từ Customer Context JWT
3. Data từ GraphQL query body
4. Data từ store context headers

### Webhook Authentication

During registration của webhook, mỗi subscriber sẽ receive a unique shared secret. Mỗi message produced bởi webhook framework sẽ được wrapped trong JWT token signed bởi appropriate shared secret sử dụng HMAC-SHA256 algorithm.

**Security Requirements**:
- All shared secrets should be at least 32 chars long
- Consumers MUST allow chỉ this algorithm trong JWT verification library

## 📖 References

- [JWT Support Design Document](https://github.com/magento/architecture/blob/main/design-documents/jwt-support.md)
- [RFC 7519 - JSON Web Token](https://tools.ietf.org/html/rfc7519)
- [PHP JWT Framework](https://github.com/web-token/jwt-framework)
- [JWT.io](https://jwt.io/)
- [Service Isolation Architecture](./future-feature/service-isolation.md)

---

**Next**: [Message Queue Detailed Architecture](./message-queue-detailed.md)

