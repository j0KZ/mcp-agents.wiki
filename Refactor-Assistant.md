# Refactor Assistant

Intelligent code refactoring with pattern detection and suggestions.

[![npm version](https://img.shields.io/npm/v/@j0kz/refactor-assistant-mcp)](https://www.npmjs.com/package/@j0kz/refactor-assistant-mcp)
[![Version](https://img.shields.io/badge/version-1.0.35-blue.svg)](https://github.com/j0KZ/mcp-agents/blob/main/CHANGELOG.md)

## Overview

Refactor Assistant provides intelligent code refactoring capabilities including function extraction, conditional simplification, design pattern application, dead code removal, and automated renaming. It helps improve code quality while preserving behavior.

## Key Features

- **Smart Refactoring** - Extract methods, rename, remove duplication
- **Pattern Detection** - Find code smells and anti-patterns
- **SOLID Principles** - Enforce clean code practices
- **Safe Transformations** - Preserve behavior while improving structure
- **Design Patterns** - Apply Gang of Four patterns automatically
- **Metrics Calculation** - Track complexity and maintainability

## Installation

### Quick Install (All Tools)

```bash
npx @j0kz/mcp-agents@latest
```

### Install Only Refactor Assistant

**Claude Code:**
```bash
claude mcp add refactor-assistant "npx @j0kz/refactor-assistant-mcp@latest" --scope user
```

**Cursor/Windsurf:** Add to `mcp_config.json`:
```json
{
  "mcpServers": {
    "refactor-assistant": {
      "command": "npx",
      "args": ["-y", "@j0kz/refactor-assistant-mcp@latest"]
    }
  }
}
```

## API Reference

### Tool: `extract_function`

Extract a code block into a separate function with automatic parameter detection.

**Parameters:**
- `code` (required): Source code containing the block to extract
- `functionName` (required): Name for the extracted function
- `startLine` (required): Start line of the code block (1-indexed)
- `endLine` (required): End line of the code block (1-indexed, inclusive)
- `arrow` (optional): Use arrow function syntax (default: `false`)
- `async` (optional): Make the extracted function async (default: `false`)

### Tool: `convert_to_async`

Convert callback-based code to async/await syntax with proper error handling.

**Parameters:**
- `code` (required): Source code with callbacks to convert
- `useTryCatch` (optional): Wrap async code in try/catch blocks (default: `true`)

### Tool: `simplify_conditionals`

Simplify nested conditionals using guard clauses, ternary operators, and combined conditions.

**Parameters:**
- `code` (required): Source code with conditionals to simplify
- `useGuardClauses` (optional): Apply guard clauses for early returns (default: `true`)
- `useTernary` (optional): Convert simple if/else to ternary operators (default: `true`)

### Tool: `remove_dead_code`

Remove dead code including unused variables, unreachable code, and unused imports.

**Parameters:**
- `code` (required): Source code to analyze and clean
- `removeUnusedImports` (optional): Remove unused import statements (default: `true`)
- `removeUnreachable` (optional): Remove unreachable code after return statements (default: `true`)

### Tool: `apply_pattern`

Apply a design pattern to existing code.

**Parameters:**
- `code` (required): Source code to refactor with design pattern
- `pattern` (required): Design pattern to apply
  - `'singleton'` - Ensure single instance
  - `'factory'` - Object creation pattern
  - `'observer'` - Event-driven pattern
  - `'strategy'` - Algorithm selection
  - `'decorator'` - Add behavior dynamically
  - `'adapter'` - Interface compatibility
  - `'facade'` - Simplified interface
  - `'proxy'` - Controlled access
  - `'command'` - Encapsulate requests
  - `'chain-of-responsibility'` - Request handling chain
- `patternOptions` (optional): Pattern-specific options

### Tool: `rename_variable`

Rename a variable consistently throughout the code with word boundary detection.

**Parameters:**
- `code` (required): Source code containing the variable
- `oldName` (required): Current variable name
- `newName` (required): New variable name (must be valid identifier)
- `includeComments` (optional): Also rename variable in comments (default: `false`)

### Tool: `suggest_refactorings`

Analyze code and provide intelligent refactoring suggestions based on best practices.

**Parameters:**
- `code` (required): Source code to analyze
- `filePath` (optional): Optional file path for context

### Tool: `calculate_metrics`

Calculate code quality metrics including complexity, LOC, and maintainability index.

**Parameters:**
- `code` (required): Source code to analyze

## Supported Design Patterns

### Creational Patterns

**Singleton:**
```typescript
// Before
class Database {
  constructor() { ... }
}

// After (Singleton pattern applied)
class Database {
  private static instance: Database;
  private constructor() { ... }
  public static getInstance(): Database {
    if (!Database.instance) {
      Database.instance = new Database();
    }
    return Database.instance;
  }
}
```

**Factory:**
```typescript
// Before
const user = new User(data);
const admin = new Admin(data);

// After (Factory pattern applied)
class UserFactory {
  static create(type: string, data: any) {
    switch(type) {
      case 'user': return new User(data);
      case 'admin': return new Admin(data);
      default: throw new Error('Unknown type');
    }
  }
}
```

### Behavioral Patterns

**Observer:**
```typescript
// Implements event-driven architecture
class Subject {
  private observers: Observer[] = [];

  attach(observer: Observer) {
    this.observers.push(observer);
  }

  notify() {
    this.observers.forEach(o => o.update());
  }
}
```

**Strategy:**
```typescript
// Encapsulates algorithms
interface PaymentStrategy {
  pay(amount: number): void;
}

class CreditCardPayment implements PaymentStrategy {
  pay(amount: number) { /* ... */ }
}

class PayPalPayment implements PaymentStrategy {
  pay(amount: number) { /* ... */ }
}
```

### Structural Patterns

**Decorator:**
```typescript
// Add behavior dynamically
class Logger {
  log(message: string) { /* ... */ }
}

class TimestampDecorator extends Logger {
  log(message: string) {
    super.log(`[${new Date().toISOString()}] ${message}`);
  }
}
```

**Adapter:**
```typescript
// Make incompatible interfaces compatible
interface OldAPI {
  legacyMethod(): void;
}

class NewAPIAdapter implements OldAPI {
  constructor(private newAPI: NewAPI) {}
  legacyMethod() {
    this.newAPI.modernMethod();
  }
}
```

## Refactoring Techniques

### Extract Function

**Before:**
```typescript
function processOrder(order) {
  // Validate
  if (!order.items || order.items.length === 0) {
    throw new Error('Empty order');
  }

  // Calculate total
  let total = 0;
  for (const item of order.items) {
    total += item.price * item.quantity;
  }

  // Apply discount
  if (order.coupon) {
    total *= (1 - order.coupon.discount);
  }

  return total;
}
```

**After:**
```typescript
function processOrder(order) {
  validateOrder(order);
  let total = calculateTotal(order.items);
  total = applyDiscount(total, order.coupon);
  return total;
}

function validateOrder(order) {
  if (!order.items || order.items.length === 0) {
    throw new Error('Empty order');
  }
}

function calculateTotal(items) {
  return items.reduce((sum, item) =>
    sum + item.price * item.quantity, 0);
}

function applyDiscount(total, coupon) {
  return coupon ? total * (1 - coupon.discount) : total;
}
```

### Simplify Conditionals

**Before:**
```typescript
function getDiscount(user) {
  if (user.isPremium) {
    if (user.yearsActive > 5) {
      return 0.2;
    } else {
      return 0.1;
    }
  } else {
    if (user.yearsActive > 2) {
      return 0.05;
    } else {
      return 0;
    }
  }
}
```

**After:**
```typescript
function getDiscount(user) {
  if (!user.isPremium && user.yearsActive <= 2) return 0;
  if (!user.isPremium) return 0.05;
  return user.yearsActive > 5 ? 0.2 : 0.1;
}
```

### Convert to Async/Await

**Before:**
```typescript
function fetchUserData(userId, callback) {
  db.getUser(userId, (err, user) => {
    if (err) {
      callback(err, null);
    } else {
      api.getDetails(user.id, (err, details) => {
        if (err) {
          callback(err, null);
        } else {
          callback(null, { ...user, ...details });
        }
      });
    }
  });
}
```

**After:**
```typescript
async function fetchUserData(userId) {
  try {
    const user = await db.getUser(userId);
    const details = await api.getDetails(user.id);
    return { ...user, ...details };
  } catch (error) {
    throw error;
  }
}
```

## Best Practices

### 1. Refactor in Small Steps

```
Make incremental changes:
"Extract just this calculation into a function first"
```

### 2. Review Before Applying

```
Get suggestions first:
"What refactorings would you suggest for this code?"
```

### 3. Test After Refactoring

```
Verify behavior unchanged:
"Generate tests for the refactored code"
```

### 4. Use Metrics to Guide

```
Track improvement:
"Calculate metrics before and after refactoring"
```

### 5. Apply Patterns Carefully

```
Consider complexity:
"Is the singleton pattern appropriate here?"
```

## Integration with Other Tools

### With Smart Reviewer

```
1. Smart Reviewer identifies code smells
2. Refactor Assistant applies fixes
3. Re-review to verify improvements
```

### With Test Generator

```
1. Generate tests for current code
2. Refactor code
3. Verify tests still pass
```

### With Architecture Analyzer

```
1. Detect circular dependencies
2. Use refactoring to break cycles
3. Re-analyze to verify fix
```

## Related Tools

- [Smart Reviewer](Smart-Reviewer) - Code quality analysis
- [Test Generator](Test-Generator) - Test generation
- [Architecture Analyzer](Architecture-Analyzer) - Dependency analysis
- [Doc Generator](Doc-Generator) - Documentation

## See Also

- [Quick Start Guide](Quick-Start)
- [Orchestrator](Orchestrator)
- [Usage Guide](https://github.com/j0KZ/mcp-agents/blob/main/USAGE_GUIDE.md)

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues) or check the [Troubleshooting Guide](Troubleshooting)
