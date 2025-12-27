# Security Architecture - Magento 2 Official Architecture

## 📋 Tổng Quan

Security là one of the highest priorities trong Magento 2. Document này phân tích chi tiết về security patterns và best practices: Authentication, Authorization, Data Protection, và Input Validation.

**Nguồn chính thức**: 
- [Adobe Developer - Security](https://developer.adobe.com/commerce/php/architecture/basics/security/)

## 🔐 Authentication

### Admin Authentication

Admin users authenticate qua:

- **Username/Password**: Traditional authentication
- **Two-Factor Authentication**: Optional 2FA support
- **Session Management**: Secure session handling

### API Authentication

API authentication supports:

- **Token-Based**: Access tokens
- **OAuth**: OAuth 1.0a support
- **Integration Tokens**: For third-party integrations

## 🛡️ Authorization

### ACL (Access Control List)

ACL controls access to resources:

- **Roles**: User roles
- **Resources**: Protected resources
- **Permissions**: Role-based permissions

### Resource-Based Authorization

```php
if (!$this->_authorization->isAllowed('Magento_Catalog::products')) {
    throw new \Magento\Framework\Exception\AuthorizationException(
        __('Access denied')
    );
}
```

## 🔒 Data Protection

### Encryption

- **Sensitive Data**: Encrypt sensitive data
- **libsodium**: Modern encryption library
- **Key Management**: Secure key storage

### Hashing

- **Passwords**: Bcrypt hashing
- **Data Integrity**: Hash verification

## ✅ Input Validation

### XSS Prevention

- **Output Escaping**: Escape output trong templates
- **Content Security Policy**: CSP headers

### SQL Injection Prevention

- **Prepared Statements**: Use prepared statements
- **Query Builders**: Use query builders

---

**Nguồn tham khảo chính thức**:
- [Adobe Developer - Security](https://developer.adobe.com/commerce/php/architecture/basics/security/)

