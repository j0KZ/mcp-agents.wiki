# Smart Reviewer

AI-powered code review with quality metrics and automated fixes.

[![npm version](https://img.shields.io/npm/v/@j0kz/smart-reviewer-mcp)](https://www.npmjs.com/package/@j0kz/smart-reviewer-mcp)
[![Version](https://img.shields.io/badge/version-1.0.35-blue.svg)](https://github.com/j0KZ/mcp-agents/blob/main/CHANGELOG.md)

## Overview

Smart Reviewer is an AI-powered code quality analysis tool that provides deep code reviews, quality metrics, and automated fixes following the Pareto 80/20 principle. It analyzes your code for bugs, code smells, anti-patterns, and provides actionable recommendations with automatic fix capabilities.

## Key Features

- **Deep Code Analysis** - Find bugs, code smells, and anti-patterns
- **Quality Metrics** - Complexity, maintainability, coverage scores
- **Auto-Fix Engine** - Pareto 80/20 fixes: unused imports, console.log, null checks
- **Safe by Default** - AST validation, auto-backup, rollback on error
- **Fast Reviews** - Analyze entire projects in seconds
- **Batch Processing** - Review multiple files at once

## Installation

### Quick Install (All Tools)

```bash
npx @j0kz/mcp-agents@latest
```

### Install Only Smart Reviewer

**Claude Code:**
```bash
claude mcp add smart-reviewer "npx @j0kz/smart-reviewer-mcp@latest" --scope user
```

**Cursor/Windsurf:** Add to `mcp_config.json`:
```json
{
  "mcpServers": {
    "smart-reviewer": {
      "command": "npx",
      "args": ["-y", "@j0kz/smart-reviewer-mcp@latest"]
    }
  }
}
```

## Usage Examples

### Basic Code Review

```
You: "Review the auth.js file"
AI: *Analyzes code* Found 3 issues: unused variable, missing error handling,
    inconsistent formatting. Here are fixes...
```

### Check Quality Metrics

```
You: "Check code quality metrics for src/"
AI: Complexity: 8.5/10, Maintainability: 75%, Test Coverage: 82%.
    Suggestions: Extract method in processUser()...
```

### Detect Code Smells

```
You: "What code smells are in this file?"
AI: Detected: Long method (calculateTotal - 150 lines), Feature Envy
    (uses Customer data), Duplicate code...
```

### Generate Auto-Fixes

```
You: "Generate auto-fixes for this file"
AI: *Using generate_auto_fixes* Found 5 fixes: 2 unused imports (100% safe),
    3 console.log (90% safe), 1 null check (80% - review needed)
```

### Apply Safe Fixes

```
You: "Apply the safe fixes only"
AI: *Using apply_auto_fixes* ✅ Applied 5 safe fixes. Backup: file.ts.backup
```

## Auto-Fix Capabilities

### Safe Fixes (100% confidence)

- ✅ Remove unused imports (AST-validated)
- ✅ Remove console.log statements
- ✅ Format code (Prettier-compatible)

### Suggestions (requires review)

- 💡 Add null/undefined checks (optional chaining)
- 💡 Fix type assertions
- 💡 Improve error handling

## API Reference

### Tool: `review_file`

Review a single file and provide detailed analysis.

**Parameters:**
- `filePath` (required): Path to the file to review
- `config` (optional): Review configuration
  - `severity`: `'strict' | 'moderate' | 'lenient'` (default: `'moderate'`)
  - `includeMetrics`: `boolean` (default: `true`)
  - `autoFix`: `boolean` (default: `false`)

**Example:**
```typescript
{
  "filePath": "src/auth.ts",
  "config": {
    "severity": "strict",
    "includeMetrics": true,
    "autoFix": false
  }
}
```

**Returns:**
```typescript
{
  "success": true,
  "issues": [
    {
      "severity": "high",
      "message": "Unused variable 'count'",
      "line": 42,
      "column": 10,
      "type": "unused-variable"
    }
  ],
  "metrics": {
    "complexity": 8.5,
    "maintainability": 75,
    "coverage": 82
  },
  "recommendations": [
    "Extract method in processUser()",
    "Add error handling for async operations"
  ]
}
```

### Tool: `batch_review`

Review multiple files at once.

**Parameters:**
- `filePaths` (required): Array of file paths to review
- `config` (optional): Review configuration (same as `review_file`)

**Example:**
```typescript
{
  "filePaths": [
    "src/auth.ts",
    "src/user.ts",
    "src/database.ts"
  ],
  "config": {
    "severity": "moderate",
    "includeMetrics": true
  }
}
```

**Returns:**
```typescript
{
  "success": true,
  "results": [
    {
      "filePath": "src/auth.ts",
      "issues": [...],
      "metrics": {...}
    },
    {
      "filePath": "src/user.ts",
      "issues": [...],
      "metrics": {...}
    }
  ],
  "summary": {
    "totalIssues": 12,
    "averageComplexity": 7.3,
    "filesReviewed": 3
  }
}
```

### Tool: `generate_auto_fixes`

Generate automatic fixes using Pareto principle (20% fixes solve 80% issues). Returns preview without applying changes.

**Parameters:**
- `filePath` (required): Path to the file to analyze
- `safeOnly` (optional): Only return safe fixes (default: `false`)

**Example:**
```typescript
{
  "filePath": "src/utils.ts",
  "safeOnly": true
}
```

**Returns:**
```typescript
{
  "success": true,
  "fixes": [
    {
      "type": "remove-unused-import",
      "line": 5,
      "description": "Remove unused import 'lodash'",
      "confidence": 100,
      "safe": true,
      "preview": {
        "before": "import lodash from 'lodash';",
        "after": ""
      }
    }
  ],
  "summary": {
    "totalFixes": 5,
    "safeFixes": 3,
    "suggestedFixes": 2
  }
}
```

### Tool: `apply_auto_fixes`

Apply generated auto-fixes to a file. SAFE: Creates backup before applying.

**Parameters:**
- `filePath` (required): Path to the file to fix
- `safeOnly` (optional): Only apply safe fixes (default: `true`)

**Example:**
```typescript
{
  "filePath": "src/utils.ts",
  "safeOnly": true
}
```

**Returns:**
```typescript
{
  "success": true,
  "applied": 5,
  "skipped": 2,
  "backupPath": "src/utils.ts.backup",
  "message": "Applied 5 safe fixes. Backup created at src/utils.ts.backup"
}
```

## Configuration Options

### Severity Levels

- **strict**: Catches all issues, even minor ones (best for production code)
- **moderate**: Balanced approach (default)
- **lenient**: Only major issues (good for prototyping)

### Include Metrics

When `includeMetrics: true`, you get:
- **Complexity**: Cyclomatic complexity score (0-100)
- **Maintainability**: Maintainability index (0-100)
- **Coverage**: Estimated test coverage (0-100)

### Auto-Fix Mode

When `autoFix: true`:
- Automatically applies safe fixes (100% confidence)
- Creates backup file before modifications
- Rolls back on any error
- Returns list of applied fixes

## Best Practices

### 1. Review Before Committing

```
Use smart-reviewer in strict mode before committing:
"Review my changes with smart-reviewer in strict mode"
```

### 2. Batch Review for Large Projects

```
Review multiple related files together:
"Use smart-reviewer to batch review all files in src/services/"
```

### 3. Generate Fixes First, Review, Then Apply

```
1. "Generate auto-fixes for this file"
2. Review the suggested fixes
3. "Apply only the safe fixes"
```

### 4. Focus on High-Severity Issues First

```
"Show me only high-severity issues from the review"
```

### 5. Use Metrics to Track Improvement

```
"Show metrics trends over time for src/core/"
```

## Code Quality Metrics

### Complexity Score

- **0-25**: Simple, easy to maintain
- **25-50**: Moderate complexity
- **50-75**: Complex, consider refactoring
- **75-100**: Very complex, high maintenance risk

### Maintainability Index

- **85-100**: Highly maintainable
- **65-85**: Moderately maintainable
- **50-65**: Low maintainability
- **0-50**: Very difficult to maintain

## Integration with Other Tools

### With Test Generator

```
1. Review code with smart-reviewer
2. Generate tests with test-generator for uncovered functions
3. Re-review to verify coverage improvement
```

### With Refactor Assistant

```
1. Review identifies code smells
2. Use refactor-assistant to apply patterns
3. Re-review to verify improvements
```

### With Security Scanner

```
1. smart-reviewer finds code quality issues
2. security-scanner finds security vulnerabilities
3. Apply fixes from both tools
```

## Common Use Cases

### Pre-Commit Hook

```
Review staged files before committing:
"Review my staged files with smart-reviewer in strict mode"
```

### Code Review Process

```
Review pull request changes:
"Batch review all changed files in this PR"
```

### Technical Debt Analysis

```
Identify high-complexity areas:
"Find the top 10 most complex functions in the project"
```

### Onboarding New Developers

```
Review contributions from new team members:
"Review the files modified by this developer with detailed explanations"
```

## Error Handling

Smart Reviewer handles errors gracefully:

- **File not found**: Returns clear error message
- **Parse errors**: Reports syntax issues in source file
- **Large files**: Automatically chunks files over 100KB
- **Timeout**: Configurable timeout for large projects

## Performance Tips

1. **Use batch review** for multiple files instead of individual reviews
2. **Enable caching** for faster subsequent reviews
3. **Exclude large files** (minified, bundled) from review
4. **Focus on modified files** in large projects

## Troubleshooting

### Reviews are slow

- Exclude `node_modules`, `dist`, and other build directories
- Use batch review instead of individual file reviews
- Consider reviewing only changed files

### Too many false positives

- Adjust severity to 'moderate' or 'lenient'
- Configure ignore patterns for generated files
- Review configuration for your coding standards

### Auto-fixes not working

- Ensure file is valid JavaScript/TypeScript
- Check file permissions
- Verify backup directory is writable
- Try `safeOnly: true` mode first

## Related Tools

- [Refactor Assistant](Refactor-Assistant) - Apply refactoring patterns
- [Test Generator](Test-Generator) - Generate test coverage
- [Security Scanner](Security-Scanner) - Security vulnerability detection
- [Architecture Analyzer](Architecture-Analyzer) - Dependency analysis

## See Also

- [Quick Start Guide](Quick-Start)
- [Orchestrator](Orchestrator)
- [Usage Guide](https://github.com/j0KZ/mcp-agents/blob/main/USAGE_GUIDE.md)
- [Full Documentation](Home)

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues) or check the [Troubleshooting Guide](Troubleshooting)
