# Development Documentation

## Overview

This directory contains documentation about Magento 2 development, covering main topics on architecture, module system, dependency injection, data management, GraphQL API, testing, and development tools.

## Documentation Structure

```mermaid
graph TB
    Development["Development Documentation"]
    
    ModuleSystem["Module System"]
    DependencyInjection["Dependency Injection"]
    DataManagement["Data Management"]
    GraphQLAPI["GraphQL API"]
    Testing["Testing"]
    Tools["Development Tools"]
    
    Development --> ModuleSystem
    Development --> DependencyInjection
    Development --> DataManagement
    Development --> GraphQLAPI
    Development --> Testing
    Development --> Tools
```

## Topics

### 1. Module System and Composer Architecture

Module system and Composer architecture in Magento 2.

- [📖 View Documentation](module-system/README.md)

**Key Topics:**
- Composer package system
- Module registration
- Autoloading mechanism
- Module dependencies

### 2. Dependency Injection and Plugin System

Dependency Injection and Plugin system for extending functionality.

- [📖 View Documentation](dependency-injection/README.md)

**Key Topics:**
- DI configuration
- Plugin types (before, around, after)
- Compilation process
- Application scopes

### 3. Data Management and Persistence

Model-Resource-Collection pattern for data persistence management.

- [📖 View Documentation](data-management/README.md)

**Key Topics:**
- Model lifecycle
- Transaction management
- Custom attributes
- Extension attributes

### 4. GraphQL API Infrastructure

GraphQL API architecture for headless commerce.

- [📖 View Documentation](graphql-api/README.md)

**Key Topics:**
- Schema stitching
- Type resolution
- Resolver architecture
- Dynamic schema generation

### 5. Testing in Magento 2

Comprehensive testing system with multiple test types.

- [📖 View Documentation](testing/README.md)

**Key Topics:**
- Unit tests
- Integration tests
- API functional tests
- Static analysis tests

### 6. Development Tools

Development tools and build system.

- [📖 View Documentation](tools/README.md)

**Key Topics:**
- Grunt build system
- Developer commands
- Patch generation
- Schema whitelist generation

## Learning Path

```mermaid
graph LR
    Start["Start"] --> ModuleSystem
    ModuleSystem --> DependencyInjection
    DependencyInjection --> DataManagement
    DataManagement --> GraphQLAPI
    GraphQLAPI --> Testing
    Testing --> Tools
    Tools --> Advanced["Advanced Topics"]
```

## Additional Resources

- [Magento 2 GitHub Repository](https://github.com/magento/magento2)
- [Magento 2 Developer Documentation](https://developer.adobe.com/commerce/docs/)
- [Magento 2 Community](https://opensource.magento.com/)

