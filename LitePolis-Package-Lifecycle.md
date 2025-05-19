This document outlines the complete lifecycle of LitePolis packages, from development to deployment, focusing on initialization, configuration management, and runtime behavior.

## Package Types

LitePolis supports four main package types, each serving a different purpose in the application architecture:

- **Router packages** (`litepolis-router-*`): Define API endpoints and request handling
- **Database packages** (`litepolis-database-*`): Manage database connections and persistence
- **Middleware packages** (`litepolis-middleware-*`): Implement request/response interceptors
- **UI packages** (`litepolis-ui-*`): Provide user interface components

## Package Naming Convention

All LitePolis packages must follow the naming convention:
- Package name format: `litepolis-[type]-[name]`
- Python import name format: `litepolis_[type]_[name]` (underscores replace hyphens)

## Package Development Workflow

### 1. Creating a New Package

Use the `litepolis create` command to scaffold a new package:

```bash
litepolis create router my-package-name
litepolis create database my-package-name
litepolis create middleware my-package-name
litepolis create ui my-package-name
```

This command:
1. Clones the appropriate template repository
2. Initializes a new git repository
3. Customizes the package with your specified name
4. Provides next steps for development

### 2. Package Structure Requirements

Each package type must implement specific interfaces:

#### Router Packages
- Must define `router` object (FastAPI router)
- Must define `prefix` (API path prefix)
- Must define `dependencies` (route dependencies)

#### Database Packages
- Must define `DEFAULT_CONFIG` (dictionary of default configuration values)

#### Middleware Packages
- Must implement `add_middleware(app)` function

#### UI Packages
- Must define `prefix`, `files`, and `name` for UI routing

## Package Lifecycle

### 1. Installation Phase

When a developer runs `litepolis deploy add-deps`:

```bash
litepolis deploy add-deps litepolis-router-example==0.1.0
```

The following actions occur:
1. The package specification is added to `~/.litepolis/packages.txt`
2. The package is downloaded from PyPI and installed using `uv pip install`
3. Version information is preserved for reproducibility

### 2. Configuration Phase

When a developer runs `litepolis deploy init-config`:

1. The system reads `~/.litepolis/packages.txt` to identify all installed packages
2. For each package:
   - The package is imported using its normalized name (hyphens replaced with underscores)
   - The `DEFAULT_CONFIG` dictionary is extracted from the module
   - A section is created in `~/.litepolis/config.ini` using the package's name
   - All keys/values from `DEFAULT_CONFIG` are added to this section

The developer should then edit `~/.litepolis/config.ini` to customize settings for their environment.

### 3. Deployment Phase

When a developer runs `litepolis deploy serve` or `litepolis deploy local`:

1. Ray is initialized (either connecting to an existing cluster or starting locally)
2. The `register_config_service()` function creates a Ray-managed configuration service
3. The system loads all packages from `~/.litepolis/packages.txt`
4. Each package is processed according to its type:

#### Database Package Initialization
- Database actors are created in Ray
- Database connections are established
- Tables and schemas are initialized

#### UI Package Initialization
- Static files and routes are included in the FastAPI application
- UI routes are registered with appropriate prefixes

#### Router Package Initialization
- API endpoints are registered in the FastAPI application 
- Routes are added with the specified prefixes and dependencies

#### Middleware Package Initialization
- Middleware components are added to the FastAPI application
- Request/response processing pipelines are configured

### 4. Runtime Phase

During application execution:

- **Configuration Access**: Any component can access configuration via `litepolis.get_config()`
- **Service Discovery**: Components can locate other services via Ray's named actors
- **Request Processing**: Requests flow through the middleware chain to routers
- **Data Persistence**: Routers interact with database actors for data operations
- **UI Serving**: Static files and UI components are served to clients

## CLI Package Management

### Listing Dependencies
```bash
litepolis deploy list-deps
```
This command displays all currently installed packages and compares required versions with installed ones.

### Adding Dependencies
```bash
litepolis deploy add-deps litepolis-router-example==0.1.0
```
This command:
1. Adds the package to `~/.litepolis/packages.txt`
2. Installs the package with the specified version

### Removing Dependencies
```bash
litepolis deploy remove-deps litepolis-router-example
```
This command removes the package reference from `~/.litepolis/packages.txt` (does not uninstall).

### Syncing Dependencies
```bash
litepolis deploy sync-deps
```
This command ensures all packages listed in `~/.litepolis/packages.txt` are installed with correct versions.

## Best Practices

1. **Version Pinning**: Always specify exact versions using `==` syntax
2. **Configuration Management**: Store sensitive data like database URLs in `~/.litepolis/config.ini`
3. **Package Isolation**: Each package should focus on a single responsibility
4. **Dependency Management**: Regularly run `sync-deps` to ensure environment consistency

## Troubleshooting

If packages fail to initialize or run:
1. Check that all dependencies are properly installed with `litepolis deploy list-deps`
2. Verify configuration in `~/.litepolis/config.ini`
3. Examine logs for import errors or configuration issues
4. Ensure package naming conventions are followed correctly
