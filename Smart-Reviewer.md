# Smart Reviewer

AI-powered code review with quality metrics and automated fixes.

[![npm version](https://img.shields.io/npm/v/@j0kz/smart-reviewer-mcp)](https://www.npmjs.com/package/@j0kz/smart-reviewer-mcp)

## Overview

Smart Reviewer analyzes your code for bugs, code smells, anti-patterns, and provides automated fixes following the Pareto 80/20 principle.

**Key Features:**
- Deep code analysis - Find bugs and anti-patterns
- Quality metrics - Complexity, maintainability scores
- Auto-fix engine - Unused imports, console.log, null checks
- Safe by default - AST validation, auto-backup, rollback
- Batch processing - Review multiple files at once

---

## 💡 How to Use

Just ask naturally in your editor - works in **English and Spanish**:

### Basic Code Review (English / Español)
```
"Review my auth.js file"
"Revisar mi archivo auth.js"

"Check code quality for src/utils/"
"Verificar calidad de código en src/utils/"
```

### What You Get
```javascript
✓ Code Quality Report:

📊 Metrics:
  - Complexity: 42 (moderate)
  - Maintainability: 72/100
  - Lines of Code: 234
  - Duplicate blocks: 2

⚠️ Issues Found (5):
  1. Unused variable 'temp' on line 42
  2. Missing error handling in async function (line 56)
  3. Potential memory leak in event listener (line 89)
  4. Magic number should be a constant (line 112)
  5. Function too complex (18 branches) - line 145

✅ Auto-fixes available for 3 issues
```

### Generate Auto-Fixes (English / Español)
```
"Generate auto-fixes for this file"
"Generar correcciones automáticas para este archivo"
```

### What You Get
```javascript
✓ Auto-Fix Analysis:

Safe Fixes (100% confidence):
  - Remove unused import 'lodash' (line 5)
  - Remove console.log (line 23)
  - Remove console.log (line 87)

Suggested Fixes (review needed):
  - Add null check for user.email (line 42)
  - Convert var to const (line 56)
```

### Apply Safe Fixes (English / Español)
```
"Apply the safe fixes only"
"Aplicar solo las correcciones seguras"

"Apply all auto-fixes"
"Aplicar todas las correcciones automáticas"
```

### Batch Review Multiple Files (English / Español)
```
"Review all files in src/services/"
"Revisar todos los archivos en src/services/"

"Batch review auth.js, user.js, and database.js"
"Revisar en lote auth.js, user.js y database.js"
```

---

## 🔧 Available Tools

### `review_file`
Review a single file with detailed analysis

**Parameters:**
- `filePath` (required) - Path to file
- `config.severity` (optional) - `'strict'` | `'moderate'` | `'lenient'`
- `config.includeMetrics` (optional) - Include quality metrics
- `config.autoFix` (optional) - Auto-apply safe fixes

### `batch_review`
Review multiple files at once

**Parameters:**
- `filePaths` (required) - Array of file paths
- `config` (optional) - Same as review_file

### `generate_auto_fixes`
Preview automatic fixes without applying

**Parameters:**
- `filePath` (required) - Path to file
- `safeOnly` (optional) - Only safe fixes (default: false)

### `apply_auto_fixes`
Apply fixes to file (creates backup first)

**Parameters:**
- `filePath` (required) - Path to file
- `safeOnly` (optional) - Only safe fixes (default: true)

---

## 💡 Best Practices

### Pre-Commit Workflow
```
"Review my changes with strict severity before committing"
"Revisar mis cambios con severidad estricta antes de commit"
```

### Generate, Review, Apply
```
1. "Generate auto-fixes for auth.js"
2. Review the suggested fixes
3. "Apply only the safe fixes"
```

### Focus on High-Severity Issues
```
"Show only high-severity issues from this review"
"Mostrar solo problemas de severidad alta"
```

---

## 📊 Quality Metrics

**Complexity Score:**
- 0-25: Simple, easy to maintain
- 25-50: Moderate complexity
- 50-75: Complex, consider refactoring
- 75-100: Very complex, high risk

**Maintainability Index:**
- 85-100: Highly maintainable
- 65-85: Moderately maintainable
- 50-65: Low maintainability
- 0-50: Very difficult to maintain

---

## 🔗 Related Tools

Combine with other tools for powerful workflows:

- **[Test Generator](Test-Generator)** - Generate tests for uncovered code
- **[Refactor Assistant](Refactor-Assistant)** - Apply refactoring patterns
- **[Security Scanner](Security-Scanner)** - Security vulnerability detection
- **[Orchestrator](Orchestrator)** - Chain multiple tools

---

## 📚 Learn More

- [Quick Start Guide](Quick-Start) - Get started in 5 minutes
- [Troubleshooting](Troubleshooting) - Common issues
- [Full Documentation](Home) - All tools

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues) | [View documentation](Home)
