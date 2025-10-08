# Architecture Analyzer

Detect circular dependencies, layer violations, and generate dependency graphs.

[![npm version](https://img.shields.io/npm/v/@j0kz/architecture-analyzer-mcp)](https://www.npmjs.com/package/@j0kz/architecture-analyzer-mcp)
[![Version](https://img.shields.io/badge/version-1.0.35-blue.svg)](https://github.com/j0KZ/mcp-agents/blob/main/CHANGELOG.md)

## Overview

Architecture Analyzer is a comprehensive tool for analyzing project architecture, detecting circular dependencies, identifying layer violations, and generating visual dependency graphs using Mermaid diagrams. It helps maintain clean architecture and prevent technical debt.

## Key Features

- **Circular Dependency Detection** - Find and break dependency cycles
- **Layer Violation Analysis** - Enforce clean architecture rules
- **Visual Dependency Graphs** - Mermaid diagrams of your code structure
- **Module Analysis** - Detailed module information and metrics
- **Refactoring Suggestions** - Actionable improvement recommendations
- **Performance Monitoring** - Track architecture complexity over time

## Installation

### Quick Install (All Tools)

```bash
npx @j0kz/mcp-agents@latest
```

### Install Only Architecture Analyzer

**Claude Code:**
```bash
claude mcp add architecture-analyzer "npx @j0kz/architecture-analyzer-mcp@latest" --scope user
```

**Cursor/Windsurf:** Add to `mcp_config.json`:
```json
{
  "mcpServers": {
    "architecture-analyzer": {
      "command": "npx",
      "args": ["-y", "@j0kz/architecture-analyzer-mcp@latest"]
    }
  }
}
```

## Usage Examples

### Analyze Project Architecture

```
You: "Analyze project architecture"
AI: *Scans codebase* Found: 2 circular dependencies (auth ↔ user),
    3 layer violations (UI calls Database directly)...
```

### Generate Dependency Graph

```
You: "Generate dependency graph for src/services"
AI: *Creates Mermaid diagram* [Shows visual graph] AuthService → UserService
    → Database, PaymentService → External API...
```

### Find Circular Dependencies

```
You: "Find all circular dependencies in the project"
AI: Found 2 circular dependency cycles:
    1. auth.ts ↔ user.ts ↔ permissions.ts
    2. database.ts ↔ models.ts
```

### Check Layer Violations

```
You: "Check for architecture layer violations"
AI: 3 violations found:
    - UI component directly imports from Database layer
    - Controller skips Service layer
    - Repository depends on Presentation layer
```

## API Reference

### Tool: `analyze_architecture`

Analyze project architecture, detect circular dependencies, layer violations, and generate dependency graphs.

**Parameters:**
- `projectPath` (required): Path to the project root directory
- `config` (optional): Analysis configuration
  - `detectCircular`: Detect circular dependencies (default: `true`)
  - `generateGraph`: Generate Mermaid dependency graph (default: `true`)
  - `layerRules`: Layer dependency rules (e.g., `{"presentation": ["business"], "business": ["data"]}`)
  - `excludePatterns`: Patterns to exclude from analysis (e.g., `["node_modules", "dist"]`)
  - `maxDepth`: Maximum depth for directory traversal (default: `10`)

**Example:**
```typescript
{
  "projectPath": "/path/to/project",
  "config": {
    "detectCircular": true,
    "generateGraph": true,
    "layerRules": {
      "presentation": ["business"],
      "business": ["data"],
      "data": []
    },
    "excludePatterns": ["node_modules", "dist", "test"]
  }
}
```

**Returns:**
```typescript
{
  "success": true,
  "analysis": {
    "modules": 47,
    "dependencies": 128,
    "circularDependencies": [
      {
        "cycle": ["auth.ts", "user.ts", "auth.ts"],
        "length": 2,
        "severity": "high"
      }
    ],
    "layerViolations": [
      {
        "from": "presentation/UserComponent.tsx",
        "to": "data/Database.ts",
        "rule": "presentation should not depend on data",
        "severity": "high"
      }
    ],
    "graph": "graph TD\n  A[auth] --> B[user]\n  B --> C[database]",
    "metrics": {
      "avgDependencies": 2.7,
      "maxDependencies": 12,
      "cohesion": 0.75,
      "coupling": 0.35
    }
  }
}
```

### Tool: `get_module_info`

Get detailed information about a specific module.

**Parameters:**
- `projectPath` (required): Path to the project root
- `modulePath` (required): Relative path to the module

**Example:**
```typescript
{
  "projectPath": "/path/to/project",
  "modulePath": "src/services/auth.ts"
}
```

**Returns:**
```typescript
{
  "success": true,
  "module": {
    "path": "src/services/auth.ts",
    "imports": [
      "src/models/user.ts",
      "src/utils/crypto.ts",
      "jsonwebtoken"
    ],
    "exports": [
      "authenticateUser",
      "generateToken",
      "verifyToken"
    ],
    "dependencies": 3,
    "dependents": 8,
    "lines": 142,
    "complexity": 15
  }
}
```

### Tool: `find_circular_deps`

Find all circular dependencies in the project.

**Parameters:**
- `projectPath` (required): Path to the project root

**Example:**
```typescript
{
  "projectPath": "/path/to/project"
}
```

**Returns:**
```typescript
{
  "success": true,
  "circularDependencies": [
    {
      "cycle": ["auth.ts", "user.ts", "permissions.ts", "auth.ts"],
      "length": 3,
      "files": [
        "/path/to/project/src/auth.ts",
        "/path/to/project/src/user.ts",
        "/path/to/project/src/permissions.ts"
      ],
      "severity": "high",
      "suggestions": [
        "Extract shared interfaces to a separate file",
        "Use dependency injection",
        "Introduce an intermediary module"
      ]
    }
  ],
  "totalCycles": 2,
  "summary": "Found 2 circular dependency cycles affecting 6 modules"
}
```

## Dependency Graph Visualization

### Mermaid Format

The tool generates Mermaid diagrams that can be rendered in GitHub, GitLab, or any Mermaid-compatible viewer:

```mermaid
graph TD
  A[auth] --> B[user]
  A --> C[crypto]
  B --> D[database]
  B --> E[validation]
  C --> F[config]
  D --> F
```

### Graph Types

**Module Dependency Graph:**
Shows how modules depend on each other.

**Layer Architecture Graph:**
Visualizes architectural layers and their relationships.

**Circular Dependency Graph:**
Highlights dependency cycles for easier debugging.

## Layer Rules Configuration

### Clean Architecture Example

```typescript
{
  "layerRules": {
    "presentation": ["application"],
    "application": ["domain"],
    "domain": [],
    "infrastructure": ["domain"]
  }
}
```

This enforces:
- Presentation layer can only depend on Application layer
- Application layer can only depend on Domain layer
- Domain layer has no dependencies (pure business logic)
- Infrastructure layer can only depend on Domain layer

### MVC Architecture Example

```typescript
{
  "layerRules": {
    "views": ["controllers"],
    "controllers": ["models", "services"],
    "models": [],
    "services": ["models"]
  }
}
```

### Hexagonal Architecture Example

```typescript
{
  "layerRules": {
    "adapters": ["ports", "domain"],
    "ports": ["domain"],
    "domain": []
  }
}
```

## Best Practices

### 1. Run Architecture Analysis Regularly

```
Run before major refactorings:
"Analyze architecture before I start refactoring the auth module"
```

### 2. Enforce Layer Rules in CI/CD

```
Fail builds on layer violations:
"Check for layer violations with strict rules"
```

### 3. Monitor Circular Dependencies

```
Track circular dependencies over time:
"Find circular dependencies and compare with last analysis"
```

### 4. Visualize Complex Modules

```
Generate graphs for high-coupling areas:
"Show dependency graph for the services module"
```

### 5. Document Architecture Decisions

```
Use generated graphs in documentation:
"Generate architecture diagram for the README"
```

## Common Use Cases

### Pre-Merge Checks

```
Verify architecture hasn't degraded:
"Check for new circular dependencies in this PR"
```

### Refactoring Planning

```
Identify refactoring candidates:
"Find modules with highest coupling for refactoring"
```

### Onboarding Documentation

```
Generate architecture diagrams for new developers:
"Create dependency graph showing the main application flow"
```

### Technical Debt Assessment

```
Measure architecture quality:
"Analyze architecture and show metrics trends"
```

## Metrics Explained

### Average Dependencies

Number of dependencies per module. Lower is better.

- **0-3**: Well-modularized
- **3-6**: Moderate coupling
- **6-10**: High coupling, consider refactoring
- **10+**: Very high coupling, refactoring recommended

### Cohesion

How well module elements belong together (0-1).

- **0.7-1.0**: High cohesion (good)
- **0.4-0.7**: Moderate cohesion
- **0-0.4**: Low cohesion (refactor recommended)

### Coupling

How dependent modules are on each other (0-1).

- **0-0.3**: Low coupling (good)
- **0.3-0.6**: Moderate coupling
- **0.6-1.0**: High coupling (refactoring needed)

## Breaking Circular Dependencies

### Strategy 1: Extract Interface

```typescript
// Before: auth.ts ↔ user.ts

// After: Create shared types
// types.ts
export interface IUser { ... }

// auth.ts
import { IUser } from './types';

// user.ts
import { IUser } from './types';
```

### Strategy 2: Dependency Injection

```typescript
// Before: Direct dependency

// After: Inject dependency
class AuthService {
  constructor(private userService: IUserService) {}
}
```

### Strategy 3: Event-Driven

```typescript
// Before: Direct call

// After: Emit event
eventEmitter.emit('user.created', user);
```

### Strategy 4: Intermediary Module

```typescript
// Before: A ↔ B

// After: A → C ← B
// C becomes the single source of truth
```

## Integration with Other Tools

### With Smart Reviewer

```
1. Architecture Analyzer finds coupling issues
2. Smart Reviewer suggests refactoring patterns
3. Apply changes and re-analyze
```

### With Refactor Assistant

```
1. Find circular dependencies
2. Use refactor-assistant to extract functions
3. Re-analyze to verify cycle is broken
```

### With Doc Generator

```
1. Generate dependency graph
2. Use doc-generator to create architecture documentation
3. Include diagrams in README
```

## Advanced Features

### Exclude Patterns

Exclude specific directories or files:

```typescript
{
  "excludePatterns": [
    "node_modules",
    "dist",
    "**/*.test.ts",
    "**/*.spec.ts"
  ]
}
```

### Max Depth Control

Limit directory traversal depth:

```typescript
{
  "maxDepth": 5  // Only analyze 5 levels deep
}
```

### Custom Layer Detection

Automatically detect layers from directory structure:

```typescript
// Auto-detects layers from:
// src/
//   presentation/
//   application/
//   domain/
//   infrastructure/
```

## Troubleshooting

### Analysis is slow

- Reduce maxDepth
- Add exclude patterns for large directories
- Analyze specific modules instead of entire project

### False positive circular dependencies

- Check for re-exports
- Verify type-only imports
- Review dynamic imports

### Layer violations not detected

- Verify layerRules configuration
- Check module paths match layer names
- Ensure excludePatterns don't exclude layer directories

### Graph too complex to read

- Analyze smaller modules
- Increase exclude patterns
- Focus on specific subsystems

## Performance Tips

1. **Cache results** for faster subsequent analyses
2. **Exclude build artifacts** (dist, node_modules)
3. **Analyze incrementally** (only changed modules)
4. **Use maxDepth** to limit deep traversals

## Related Tools

- [Smart Reviewer](Smart-Reviewer) - Code quality analysis
- [Refactor Assistant](Refactor-Assistant) - Refactoring assistance
- [Doc Generator](Doc-Generator) - Architecture documentation
- [Security Scanner](Security-Scanner) - Security analysis

## See Also

- [Quick Start Guide](Quick-Start)
- [Orchestrator](Orchestrator)
- [Usage Guide](https://github.com/j0KZ/mcp-agents/blob/main/USAGE_GUIDE.md)
- [Full Documentation](Home)

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues) or check the [Troubleshooting Guide](Troubleshooting)
