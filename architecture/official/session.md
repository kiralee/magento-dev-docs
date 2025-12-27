# Session Management - Magento 2 Official Architecture

## 📋 Tổng Quan

Session management handles user sessions với support cho multiple storage backends: File, Redis, và Database.

**Nguồn chính thức**: 
- [Magento DevDocs - Sessions](https://devdocs.magento.com/guides/v2.4/config-guide/redis/redis-session.html)

## 💾 Session Storage

### File Storage (Default)

Sessions stored trong filesystem:

- **Location**: `var/session/`
- **Simple**: No additional setup
- **Not Scalable**: Không suitable cho multiple servers

### Redis Storage

Sessions stored trong Redis:

- **Scalable**: Support multiple servers
- **Performance**: Fast access
- **Configuration**: Configure trong env.php

### Database Storage

Sessions stored trong database:

- **Persistent**: Survive server restarts
- **Scalable**: Support multiple servers
- **Performance**: Slower than Redis

## ⚙️ Configuration

```php
// env.php
'session' => [
    'save' => 'redis',
    'redis' => [
        'host' => '127.0.0.1',
        'port' => '6379',
        'database' => '2',
    ],
],
```

---

**Nguồn tham khảo chính thức**:
- [Magento DevDocs - Sessions](https://devdocs.magento.com/guides/v2.4/config-guide/redis/redis-session.html)

