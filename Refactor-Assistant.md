# Refactor Assistant

Intelligent code refactoring with pattern detection and suggestions.

[![npm version](https://img.shields.io/npm/v/@j0kz/refactor-assistant-mcp)](https://www.npmjs.com/package/@j0kz/refactor-assistant-mcp)

## Overview

Refactor Assistant provides intelligent code refactoring including function extraction, conditional simplification, design pattern application, dead code removal, and automated renaming.

**Key Features:**
- Smart refactoring - Extract methods, rename, remove duplication
- Pattern detection - Find code smells and anti-patterns
- SOLID principles - Enforce clean code practices
- Safe transformations - Preserve behavior while improving structure
- Design patterns - Apply Gang of Four patterns automatically

---

## 💡 How to Use

Just ask naturally in your editor - works in **English and Spanish**:

### Get Refactoring Suggestions (English / Español)
```
"What refactorings would you suggest for this code?"
"¿Qué refactorizaciones sugerirías para este código?"

"How can I improve this function?"
"¿Cómo puedo mejorar esta función?"
```

### What You Get
```typescript
💡 Refactoring Suggestions:

🔴 High Priority:
  1. Extract Method (lines 42-67)
     - Complex calculation logic
     - 26 lines → Extract to calculateDiscount()
     - Complexity: 18 → 5

  2. Simplify Conditionals (lines 89-112)
     - Nested if/else (4 levels deep)
     - Can reduce to guard clauses
     - Lines: 24 → 8

🟡 Medium Priority:
  3. Remove Dead Code (lines 156-178)
     - Unused variable 'temp'
     - Unreachable code after return

  4. Rename Variable (line 45)
     - 'x' → 'userDiscount' (more descriptive)

📊 Impact: -45 LOC, -60% complexity
```

### Extract Function (English / Español)
```
"Extract lines 42-67 into a separate function"
"Extraer líneas 42-67 en una función separada"
```

### What You Get
```javascript
✓ Function Extracted:

Before (67 lines, complexity 18):
function processOrder(order) {
  // ... 67 lines of mixed logic
}

After (15 lines, complexity 5):
function processOrder(order) {
  validateOrder(order);
  const total = calculateTotal(order.items);
  const discount = applyDiscount(total, order.coupon);
  return createInvoice(total, discount);
}

function calculateTotal(items) {
  return items.reduce((sum, item) =>
    sum + item.price * item.quantity, 0);
}

📉 Complexity reduced by 72%
📏 Main function: 67 → 15 lines
```

### Simplify Conditionals (English / Español)
```
"Simplify the nested conditionals in this function"
"Simplificar los condicionales anidados en esta función"
```

### What You Get
```javascript
✓ Conditionals Simplified:

Before (4 levels deep, 24 lines):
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

After (guard clauses, 4 lines):
function getDiscount(user) {
  if (!user.isPremium && user.yearsActive <= 2) return 0;
  if (!user.isPremium) return 0.05;
  return user.yearsActive > 5 ? 0.2 : 0.1;
}

📉 Reduced from 24 → 4 lines (83% reduction)
```

### Apply Design Pattern (English / Español)
```
"Apply the singleton pattern to this class"
"Aplicar el patrón singleton a esta clase"

"Refactor using the factory pattern"
"Refactorizar usando el patrón factory"
```

### What You Get
```typescript
✓ Singleton Pattern Applied:

Before:
class Database {
  constructor() {
    this.connection = createConnection();
  }
}

After:
class Database {
  private static instance: Database;

  private constructor() {
    this.connection = createConnection();
  }

  public static getInstance(): Database {
    if (!Database.instance) {
      Database.instance = new Database();
    }
    return Database.instance;
  }
}

✅ Benefits:
  - Single instance guaranteed
  - Lazy initialization
  - Global access point
```

---

## 🔧 Available Tools

### `suggest_refactorings`
Analyze code and provide intelligent refactoring suggestions.

**Parameters:**
- `code` (required) - Source code to analyze
- `filePath` (optional) - File path for context

### `extract_function`
Extract a code block into a separate function.

**Parameters:**
- `code` (required) - Source code
- `functionName` (required) - Name for extracted function
- `startLine` (required) - Start line (1-indexed)
- `endLine` (required) - End line (1-indexed, inclusive)
- `arrow` (optional) - Use arrow function (default: false)
- `async` (optional) - Make async (default: false)

### `simplify_conditionals`
Simplify nested conditionals using guard clauses.

**Parameters:**
- `code` (required) - Source code
- `useGuardClauses` (optional) - Apply guard clauses (default: true)
- `useTernary` (optional) - Convert to ternary (default: true)

### `remove_dead_code`
Remove unused variables, unreachable code, and unused imports.

**Parameters:**
- `code` (required) - Source code
- `removeUnusedImports` (optional) - Remove imports (default: true)
- `removeUnreachable` (optional) - Remove unreachable (default: true)

### `apply_pattern`
Apply a design pattern to existing code.

**Parameters:**
- `code` (required) - Source code
- `pattern` (required) - Pattern to apply: `'singleton'` | `'factory'` | `'observer'` | `'strategy'` | `'decorator'` | `'adapter'` | `'facade'` | `'proxy'` | `'command'` | `'chain-of-responsibility'`
- `patternOptions` (optional) - Pattern-specific options

### `rename_variable`
Rename a variable consistently throughout code.

**Parameters:**
- `code` (required) - Source code
- `oldName` (required) - Current variable name
- `newName` (required) - New variable name
- `includeComments` (optional) - Rename in comments (default: false)

### `calculate_metrics`
Calculate code quality metrics.

**Parameters:**
- `code` (required) - Source code to analyze

---

## 💡 Best Practices

### Refactor in Small Steps
```
"Extract just this calculation into a function first"
"Extraer solo este cálculo en una función primero"
```

### Review Before Applying
```
"Get suggestions first, then I'll decide which to apply"
"Obtener sugerencias primero, luego decidiré cuáles aplicar"
```

### Test After Refactoring
```
"Generate tests for the refactored code"
"Generar pruebas para el código refactorizado"
```

---

## 🔗 Related Tools

Combine with other tools for powerful workflows:

- **[Smart Reviewer](Smart-Reviewer)** - Identify code smells, then refactor
- **[Test Generator](Test-Generator)** - Test before and after refactoring
- **[Architecture Analyzer](Architecture-Analyzer)** - Fix circular dependencies

---

## 📚 Learn More

- [Quick Start Guide](Quick-Start) - Get started in 5 minutes
- [Troubleshooting](Troubleshooting) - Common issues
- [Full Documentation](Home) - All tools

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues) | [View documentation](Home)
