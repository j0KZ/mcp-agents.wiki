# Architecture Analyzer

Detect circular dependencies, layer violations, and generate dependency graphs.

[![npm version](https://img.shields.io/npm/v/@j0kz/architecture-analyzer-mcp)](https://www.npmjs.com/package/@j0kz/architecture-analyzer-mcp)

## Overview

Architecture Analyzer helps you analyze project architecture, detect circular dependencies, identify layer violations, and generate visual dependency graphs using Mermaid diagrams.

**Key Features:**
- Circular dependency detection - Find and break dependency cycles
- Layer violation analysis - Enforce clean architecture rules
- Visual dependency graphs - Mermaid diagrams of your code structure
- Module analysis - Detailed module information and metrics
- Refactoring suggestions - Actionable improvement recommendations

---

## 💡 How to Use

Just ask naturally in your editor - works in **English and Spanish**:

### Analyze Project Architecture (English / Español)
```
"Analyze the project architecture"
"Analizar la arquitectura del proyecto"

"Check for architecture issues in src/"
"Verificar problemas de arquitectura en src/"
```

### What You Get
```typescript
✓ Architecture Analysis Complete:

📊 Project Metrics:
  - Modules: 47
  - Dependencies: 128
  - Avg dependencies per module: 2.7

🔄 Circular Dependencies: 2 found
  1. auth.ts ↔ user.ts ↔ permissions.ts (3-node cycle)
  2. database.ts ↔ models.ts (2-node cycle)

⚠️  Layer Violations: 3 found
  - UI/UserComponent.tsx → data/Database.ts
  - controllers/AuthController.ts → presentation/LoginView.tsx
  - models/User.ts → services/AuthService.ts
```

### Generate Dependency Graph (English / Español)
```
"Generate a dependency graph for src/services/"
"Generar un gráfico de dependencias para src/services/"
```

### What You Get
```mermaid
graph TD
  A[AuthService] --> B[UserService]
  A --> C[CryptoUtil]
  B --> D[Database]
  B --> E[Validation]
  C --> F[Config]
  D --> F
```

### Find Circular Dependencies (English / Español)
```
"Find all circular dependencies in the codebase"
"Encontrar todas las dependencias circulares en el código"
```

### What You Get
```typescript
🔄 Circular Dependency Report:

Found 2 cycles affecting 6 modules:

1. High Severity (3-node cycle):
   auth.ts → user.ts → permissions.ts → auth.ts

   💡 Suggestions:
   - Extract shared interfaces to types.ts
   - Use dependency injection
   - Introduce an intermediary module

2. Medium Severity (2-node cycle):
   database.ts ↔ models.ts

   💡 Suggestions:
   - Move model definitions to separate file
   - Use event-driven architecture
```

### Check Layer Violations (English / Español)
```
"Check for clean architecture violations"
"Verificar violaciones de arquitectura limpia"
```

### What You Get
```typescript
⚠️  Architecture Layer Violations:

3 violations found:

1. CRITICAL: Presentation → Data
   presentation/UserComponent.tsx imports data/Database.ts
   Rule: Presentation should only depend on Application layer

2. HIGH: Controller → Presentation
   controllers/AuthController.ts imports presentation/LoginView.tsx
   Rule: Controllers should not depend on Presentation

3. MEDIUM: Business → Infrastructure
   business/OrderService.ts imports infrastructure/EmailClient.ts
   Rule: Use dependency injection instead
```

---

## 🔧 Available Tools

### `analyze_architecture`
Analyze project architecture, detect circular dependencies, layer violations, and generate dependency graphs.

**Parameters:**
- `projectPath` (required) - Path to the project root directory
- `config.detectCircular` (optional) - Detect circular dependencies (default: true)
- `config.generateGraph` (optional) - Generate Mermaid graph (default: true)
- `config.layerRules` (optional) - Layer dependency rules
- `config.excludePatterns` (optional) - Patterns to exclude
- `config.maxDepth` (optional) - Max directory depth (default: 10)

### `get_module_info`
Get detailed information about a specific module.

**Parameters:**
- `projectPath` (required) - Path to the project root
- `modulePath` (required) - Relative path to the module

### `find_circular_deps`
Find all circular dependencies in the project.

**Parameters:**
- `projectPath` (required) - Path to the project root

---

## 💡 Best Practices

### Run Before Major Refactorings
```
"Analyze architecture before I refactor the auth module"
"Analizar arquitectura antes de refactorizar el módulo auth"
```

### Monitor Circular Dependencies
```
"Find circular dependencies and compare with last analysis"
"Encontrar dependencias circulares y comparar con el último análisis"
```

### Visualize Complex Modules
```
"Show dependency graph for the services module"
"Mostrar gráfico de dependencias para el módulo services"
```

---

## 🔗 Related Tools

Combine with other tools for powerful workflows:

- **[Refactor Assistant](Refactor-Assistant)** - Break circular dependencies with refactoring
- **[Smart Reviewer](Smart-Reviewer)** - Review code quality and coupling
- **[Doc Generator](Doc-Generator)** - Document architecture decisions

---

## 📚 Learn More

- [Quick Start Guide](Quick-Start) - Get started in 5 minutes
- [Troubleshooting](Troubleshooting) - Common issues
- [Full Documentation](Home) - All tools

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues) | [View documentation](Home)
