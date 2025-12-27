# Development Documentation - Tài Liệu Phát Triển

## Tổng Quan

Thư mục này chứa tài liệu về phát triển Magento 2, bao gồm các chủ đề chính về kiến trúc, module system, dependency injection, data management, GraphQL API, testing và development tools.

## Cấu Trúc Tài Liệu

```mermaid
graph TB
    Development["Development Documentation"]
    
    ModuleSystem["Module System<br/>Hệ thống Module"]
    DependencyInjection["Dependency Injection<br/>Hệ thống DI"]
    DataManagement["Data Management<br/>Quản lý Dữ liệu"]
    GraphQLAPI["GraphQL API<br/>GraphQL API"]
    Testing["Testing<br/>Kiểm thử"]
    Tools["Development Tools<br/>Công cụ Phát triển"]
    
    Development --> ModuleSystem
    Development --> DependencyInjection
    Development --> DataManagement
    Development --> GraphQLAPI
    Development --> Testing
    Development --> Tools
```

## Các Chủ Đề

### 1. Module System và Composer Architecture

Hệ thống module và kiến trúc Composer trong Magento 2.

- [📖 Xem tài liệu](module-system/README.md)

**Nội dung chính:**
- Composer package system
- Module registration
- Autoloading mechanism
- Module dependencies

### 2. Dependency Injection và Plugin System

Hệ thống Dependency Injection và Plugin để mở rộng functionality.

- [📖 Xem tài liệu](dependency-injection/README.md)

**Nội dung chính:**
- DI configuration
- Plugin types (before, around, after)
- Compilation process
- Application scopes

### 3. Data Management và Persistence

Pattern Model-Resource-Collection để quản lý data persistence.

- [📖 Xem tài liệu](data-management/README.md)

**Nội dung chính:**
- Model lifecycle
- Transaction management
- Custom attributes
- Extension attributes

### 4. GraphQL API Infrastructure

Kiến trúc GraphQL API cho headless commerce.

- [📖 Xem tài liệu](graphql-api/README.md)

**Nội dung chính:**
- Schema stitching
- Type resolution
- Resolver architecture
- Dynamic schema generation

### 5. Testing trong Magento 2

Hệ thống testing toàn diện với nhiều loại test.

- [📖 Xem tài liệu](testing/README.md)

**Nội dung chính:**
- Unit tests
- Integration tests
- API functional tests
- Static analysis tests

### 6. Development Tools

Các công cụ phát triển và build system.

- [📖 Xem tài liệu](tools/README.md)

**Nội dung chính:**
- Grunt build system
- Developer commands
- Patch generation
- Schema whitelist generation

## Luồng Học Tập Đề Xuất

```mermaid
graph LR
    Start["Bắt Đầu"] --> ModuleSystem
    ModuleSystem --> DependencyInjection
    DependencyInjection --> DataManagement
    DataManagement --> GraphQLAPI
    GraphQLAPI --> Testing
    Testing --> Tools
    Tools --> Advanced["Advanced Topics"]
```

## Tài Nguyên Bổ Sung

- [Magento 2 GitHub Repository](https://github.com/magento/magento2)
- [Magento 2 Developer Documentation](https://developer.adobe.com/commerce/docs/)
- [Magento 2 Community](https://opensource.magento.com/)

