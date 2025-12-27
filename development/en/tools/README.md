# Development Tools

## Overview

Magento 2 provides various development tools in the `dev/tools/` directory to support development workflow, code generation, and maintenance tasks.

## Tools Structure

```mermaid
graph TB
    subgraph "dev/tools/"
        GruntTools["grunt/<br/>Grunt Build Tools"]
        BootstrapPHP["bootstrap.php<br/>Bootstrap Script"]
        DynamicReturnType["dynamicReturnTypeMeta.json<br/>IDE Support"]
    end
    
    subgraph "Grunt Tools"
        Gruntfile["Gruntfile.js<br/>Build Configuration"]
        Tasks["Tasks<br/>- less compilation<br/>- static content deployment<br/>- watch files"]
    end
    
    GruntTools --> Gruntfile
    GruntTools --> Tasks
```

## Grunt Build System

Grunt is used for frontend development:

```mermaid
graph TB
    subgraph "Grunt Tasks"
        LessCompile["less:compile<br/>Compile LESS to CSS"]
        StaticDeploy["static:deploy<br/>Deploy static content"]
        WatchFiles["watch<br/>Watch file changes"]
        CleanFiles["clean<br/>Clean generated files"]
    end
    
    subgraph "File Processing"
        LESSFiles["LESS Files<br/>*.less"]
        CSSOutput["CSS Output<br/>pub/static/"]
        JSFiles["JavaScript Files"]
        MinifiedJS["Minified JS"]
    end
    
    LessCompile --> LESSFiles
    LessCompile --> CSSOutput
    WatchFiles --> LESSFiles
    WatchFiles --> JSFiles
    StaticDeploy --> CSSOutput
    StaticDeploy --> MinifiedJS
```

## Developer Commands

Magento provides CLI commands for developers:

```mermaid
graph TB
    subgraph "Developer Commands"
        GeneratePatch["bin/magento setup:db-declaration:generate-patch<br/>Generate data/schema patches"]
        WhitelistGen["bin/magento setup:db-declaration:generate-whitelist<br/>Generate schema whitelist"]
        DevTests["bin/magento dev:tests:run<br/>Run tests"]
        QueryLog["bin/magento dev:query-log:enable/disable<br/>Enable query logging"]
    end
    
    subgraph "Output"
        PatchFiles["Patch Files<br/>Setup/Patch/Data/<br/>Setup/Patch/Schema/"]
        WhitelistJSON["db_schema_whitelist.json"]
        TestResults["Test Results"]
        QueryLogFile["var/log/query.log"]
    end
    
    GeneratePatch --> PatchFiles
    WhitelistGen --> WhitelistJSON
    DevTests --> TestResults
    QueryLog --> QueryLogFile
```

## Patch Generation

```mermaid
sequenceDiagram
    participant Developer
    participant Command as GeneratePatchCommand
    participant Template as Patch Template
    participant FileSystem as File System
    
    Developer->>Command: bin/magento setup:db-declaration:generate-patch
    Command->>Command: Validate module name
    Command->>Template: Load patch template
    Template->>FileSystem: Create patch file
    FileSystem-->>Command: Patch file created
    Command-->>Developer: Success message
```

## Schema Whitelist Generation

```mermaid
graph TB
    WhitelistCommand["TablesWhitelistGenerateCommand"]
    WhitelistGenerator["WhitelistGenerator"]
    SchemaConfig["SchemaConfig"]
    ReaderComposite["ReaderComposite"]
    JsonPersistor["JsonPersistor"]
    
    WhitelistCommand --> WhitelistGenerator
    WhitelistGenerator --> SchemaConfig
    WhitelistGenerator --> ReaderComposite
    WhitelistGenerator --> JsonPersistor
    
    JsonPersistor --> WhitelistFile["db_schema_whitelist.json"]
```

## Query Logging

```mermaid
graph LR
    QueryLogCommand["dev:query-log:enable"]
    QueryLogger["Query Logger"]
    DatabaseAdapter["Database Adapter"]
    LogFile["var/log/query.log"]
    
    QueryLogCommand --> QueryLogger
    QueryLogger --> DatabaseAdapter
    DatabaseAdapter --> LogFile
```

## Development Workflow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Grunt as Grunt
    participant Magento as Magento CLI
    participant Tests as Test Suite
    
    Dev->>Grunt: grunt watch
    Grunt->>Grunt: Watch for changes
    Note over Grunt: File changed
    Grunt->>Grunt: Compile LESS/JS
    Dev->>Magento: bin/magento setup:upgrade
    Dev->>Magento: bin/magento setup:di:compile
    Dev->>Magento: bin/magento setup:static-content:deploy
    Dev->>Tests: Run tests
    Tests-->>Dev: Test results
```

## Key Tools

| Tool | Purpose | Location |
|------|---------|----------|
| Grunt | Frontend build system | `dev/tools/grunt/` |
| Bootstrap | Test/bootstrap script | `dev/tools/bootstrap.php` |
| Dynamic Return Type | IDE support | `dev/tools/dynamicReturnTypeMeta.json` |

## References

- [Grunt Documentation](https://gruntjs.com/)
- [Magento Developer Tools](https://github.com/magento/magento2)

