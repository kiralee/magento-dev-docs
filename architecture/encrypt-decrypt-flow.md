# Encryption/Decryption Flow

## 📋 Tổng Quan

Magento 2 đã migrate từ mcrypt (deprecated) sang libsodium (modern encryption library) cho secure encryption và decryption operations. Document này phân tích chi tiết về migration strategy, implementation architecture, và encryption/decryption flow.

## 🎯 Tại Sao Cần Migration?

### mcrypt Deprecation

- **mcrypt** đã được deprecated trong PHP 7.1
- **Removed** trong PHP 7.2
- **Security concerns**: mcrypt không được maintain và có known security issues
- **Modern alternative**: libsodium là modern, secure, và actively maintained

### Goals và Requirements

1. **Target Magento version**: 2.3 (possibly 2.3.x patch version)
2. **Backward compatibility**: Implementation should be fully backward compatible
3. **Use Sodium library**: Latest encryption library supported natively bởi latest PHP version (PHP 7.2)
4. **PHP 7.1 support**: Ensure encryption is possible trên PHP 7.1, which is also supported bởi Magento 2.3
5. **Data migration**: Data được migrated to be compatible với new algorithm if necessary
   - On-the-fly migration (data được re-encrypted khi being read/written during application run) is acceptable
   - Upgrade time should not increase significantly trên large stores

## 🔄 Migration Strategy

### PHP 7.1 và 7.2 Support

Magento 2.3 supports both PHP 7.1 và 7.2. This leads to necessity to have solution cho both versions của PHP:

- **PHP 7.1**: Ships với mcrypt nhưng không include sodium
- **PHP 7.2**: Ships với sodium nhưng không include mcrypt

### Solution: Polyfill Libraries

#### 1. Sodium Support cho PHP 7.1

Use polyfill library [paragonie/sodium_compat](https://github.com/paragonie/sodium_compat), which provides Sodium support to PHP installations that don't have Sodium support:

- Uses PHP extension nếu it exists (more performant)
- Falls back to pure PHP implementation nếu extension không available

#### 2. mcrypt Support cho PHP 7.2

Use polyfill library [phpseclib/mcrypt_compat](https://github.com/phpseclib/mcrypt_compat) để decrypt old data encrypted với mcrypt:

- Allows decrypting legacy data trên PHP 7.2
- Sodium không support same algorithms như mcrypt

## 🏗️ Implementation Architecture

### Encryption Adapter Pattern

```mermaid
classDiagram
    class EncryptionAdapterInterface {
        <<interface>>
        +encrypt(data: string) string
        +decrypt(data: string) string
    }
    
    class McryptAdapter {
        +encrypt(data: string) string
        +decrypt(data: string) string
    }
    
    class SodiumAdapter {
        +encrypt(data: string) string
        +decrypt(data: string) string
    }
    
    class Encryptor {
        +encrypt(data: string) string
        +decrypt(data: string) string
        +validateKey(key: string) bool
    }
    
    EncryptionAdapterInterface <|.. McryptAdapter
    EncryptionAdapterInterface <|.. SodiumAdapter
    Encryptor --> EncryptionAdapterInterface
```

### Adapter Implementations

#### Mcrypt Adapter

```php
class McryptAdapter implements EncryptionAdapterInterface
{
    /**
     * Uses phpseclib/mcrypt_compat
     */
    public function encrypt(string $data): string
    {
        // Use mcrypt_compat for encryption
        return mcrypt_encrypt(
            MCRYPT_RIJNDAEL_128,
            $this->getKey(),
            $data,
            MCRYPT_MODE_CBC
        );
    }
    
    public function decrypt(string $data): string
    {
        // Use mcrypt_compat for decryption
        return mcrypt_decrypt(
            MCRYPT_RIJNDAEL_128,
            $this->getKey(),
            $data,
            MCRYPT_MODE_CBC
        );
    }
}
```

#### Sodium Adapter

```php
class SodiumAdapter implements EncryptionAdapterInterface
{
    /**
     * Uses paragonie/sodium_compat
     * Uses crypto_aead_xchacha20poly1305_ietf* methods
     * See: https://paragonie.com/blog/2017/06/libsodium-quick-reference-quick-comparison-similar-functions-and-which-one-use
     */
    public function encrypt(string $data): string
    {
        $nonce = random_bytes(
            SODIUM_CRYPTO_AEAD_XCHACHA20POLY1305_IETF_NPUBBYTES
        );
        
        $ciphertext = sodium_crypto_aead_xchacha20poly1305_ietf_encrypt(
            $data,
            '', // Additional authenticated data
            $nonce,
            $this->getKey()
        );
        
        return $nonce . $ciphertext;
    }
    
    public function decrypt(string $data): string
    {
        $nonceLength = SODIUM_CRYPTO_AEAD_XCHACHA20POLY1305_IETF_NPUBBYTES;
        $nonce = substr($data, 0, $nonceLength);
        $ciphertext = substr($data, $nonceLength);
        
        $plaintext = sodium_crypto_aead_xchacha20poly1305_ietf_decrypt(
            $ciphertext,
            '', // Additional authenticated data
            $nonce,
            $this->getKey()
        );
        
        if ($plaintext === false) {
            throw new \RuntimeException('Decryption failed');
        }
        
        return $plaintext;
    }
}
```

### Encryptor Class

`\Magento\Framework\Encryption\Encryptor` là public API (`@api` annotation should be added) cho encryption, which uses `EncryptionAdapterInterface` under the hood:

```php
/**
 * @api
 */
class Encryptor
{
    private $adapter;
    
    public function __construct(EncryptionAdapterInterface $adapter)
    {
        $this->adapter = $adapter;
    }
    
    /**
     * Encrypt data
     *
     * @param string $data
     * @return string
     */
    public function encrypt(string $data): string
    {
        return $this->adapter->encrypt($data);
    }
    
    /**
     * Decrypt data
     *
     * @param string $data
     * @return string
     */
    public function decrypt(string $data): string
    {
        return $this->adapter->decrypt($data);
    }
    
    /**
     * Validate encryption key
     *
     * @param string $key
     * @return bool
     */
    public function validateKey(string $key): bool
    {
        // Validate key format and strength
        return strlen($key) >= 32;
    }
}
```

### Deprecated Crypt Class

Old `\Magento\Framework\Encryption\Crypt` class is deprecated, và reuses new implementation để avoid code duplication:

```php
/**
 * @deprecated Use \Magento\Framework\Encryption\Encryptor instead
 */
class Crypt
{
    private $encryptor;
    
    public function __construct(Encryptor $encryptor)
    {
        $this->encryptor = $encryptor;
    }
    
    /**
     * @deprecated
     */
    public function encrypt($data)
    {
        return $this->encryptor->encrypt($data);
    }
    
    /**
     * @deprecated
     */
    public function decrypt($data)
    {
        return $this->encryptor->decrypt($data);
    }
}
```

## 📦 Data Migration

### Migration Strategy

#### 1. Limited Data Migration

Cho limited hoặc expected-to-be small amount của data to be converted during upgrade process:

- Migrate during `setup:upgrade`
- Use database patches
- Suitable cho small datasets

#### 2. On-the-Fly Migration

Cho large amount của data to be migrated on the fly:

- Data được re-encrypted khi read và stored again during application work
- Currently used encryption algorithms are secure enough để allow data stay
- No immediate migration required

#### 3. CLI Command Migration

Additionally, a Magento CLI command can be implemented để convert data after application is upgraded:

```bash
bin/magento encryption:migrate-data
```

**Benefits**:
- Should not cause issues vì both old và new data is supported bởi application
- Command is implemented cho potentially large amounts của data
- Can be run during maintenance window

### Migration Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant Encryptor as Encryptor
    participant Adapter as Adapter
    participant DB as Database
    
    App->>DB: Read Encrypted Data
    DB-->>App: Old Format (mcrypt)
    App->>Encryptor: Decrypt
    Encryptor->>Adapter: Decrypt (Mcrypt)
    Adapter-->>Encryptor: Plaintext
    Encryptor-->>App: Plaintext
    
    Note over App: Use Plaintext
    
    App->>Encryptor: Encrypt
    Encryptor->>Adapter: Encrypt (Sodium)
    Adapter-->>Encryptor: New Format (sodium)
    Encryptor-->>App: Encrypted Data
    App->>DB: Save Encrypted Data (New Format)
```

## 🔐 Encryption Algorithms

### mcrypt Algorithm (Legacy)

- **Algorithm**: Rijndael-128 (AES-128)
- **Mode**: CBC (Cipher Block Chaining)
- **Key size**: 32 bytes (256 bits)
- **IV**: Random initialization vector

### Sodium Algorithm (Current)

- **Algorithm**: XChaCha20-Poly1305 (IETF variant)
- **Mode**: AEAD (Authenticated Encryption with Associated Data)
- **Key size**: 32 bytes (256 bits)
- **Nonce**: 24 bytes (192 bits)

**Why XChaCha20-Poly1305?**
- Modern, secure algorithm
- Authenticated encryption (prevents tampering)
- High performance
- Recommended bởi [Paragonie](https://paragonie.com/blog/2017/06/libsodium-quick-reference-quick-comparison-similar-functions-and-which-one-use)

## 📝 Extension Developer Guidelines

### Using Encryptor

Extension developers should use `\Magento\Framework\Encryption\Encryptor` cho encryption:

```php
/** @var \Magento\Framework\Encryption\Encryptor $encryptor */
$encryptor = $objectManager->get(\Magento\Framework\Encryption\Encryptor::class);

// Encrypt
$encrypted = $encryptor->encrypt('sensitive data');

// Decrypt
$decrypted = $encryptor->decrypt($encrypted);
```

### Database Patch Migration

They may also implement a DB patch để re-encrypt data, nếu amount của data is not expected to be large:

```php
class ReEncryptData implements PatchInterface
{
    private $encryptor;
    private $resourceConnection;
    
    public function apply()
    {
        $connection = $this->resourceConnection->getConnection();
        
        // Read old encrypted data
        $select = $connection->select()
            ->from('custom_table', ['id', 'encrypted_field']);
        
        $rows = $connection->fetchAll($select);
        
        foreach ($rows as $row) {
            // Decrypt với old method
            $decrypted = $this->decryptOldFormat($row['encrypted_field']);
            
            // Encrypt với new method
            $encrypted = $this->encryptor->encrypt($decrypted);
            
            // Update
            $connection->update(
                'custom_table',
                ['encrypted_field' => $encrypted],
                ['id = ?' => $row['id']]
            );
        }
    }
}
```

## 🔒 Security Best Practices

### 1. Key Management

- **Never commit keys**: Keys should never be committed to version control
- **Use strong keys**: At least 32 bytes (256 bits)
- **Store securely**: Use environment variables hoặc secure key management
- **Rotate keys**: Implement key rotation strategy

### 2. Algorithm Selection

- **Use Sodium**: Always use Sodium adapter cho new implementations
- **Avoid mcrypt**: Never use mcrypt cho new code
- **AEAD mode**: Use authenticated encryption (XChaCha20-Poly1305)

### 3. Nonce Management

- **Never reuse nonces**: Each encryption operation should use unique nonce
- **Random generation**: Use cryptographically secure random number generator
- **Proper size**: Ensure nonce has correct size (24 bytes cho XChaCha20)

### 4. Data Handling

- **Minimize exposure**: Decrypt data chỉ when needed
- **Clear memory**: Clear sensitive data from memory after use
- **Secure storage**: Store encrypted data securely

## 📚 Resources

- [mcrypt-to-sodium Migration Document](https://github.com/magento/architecture/blob/main/design-documents/mcrypt-to-sodium-migration/mcrypt-to-sodium-migration.md)
- [libsodium Documentation](https://libsodium.gitbook.io/doc/)
- [paragonie/sodium_compat](https://github.com/paragonie/sodium_compat)
- [phpseclib/mcrypt_compat](https://github.com/phpseclib/mcrypt_compat)
- [Paragonie Recommendations](https://paragonie.com/blog/2017/06/libsodium-quick-reference-quick-comparison-similar-functions-and-which-one-use)

## 🔗 References

- [Encryption Architecture](./encrypt-decrypt-flow.md)
- [Service Isolation Architecture](./future-feature/service-isolation.md)

---

**Next**: [Redis Caching Architecture](./caching-redis.md)

