# Orchestrator

Chain multiple MCP tools into powerful automated workflows.

[![npm version](https://img.shields.io/npm/v/@j0kz/orchestrator-mcp)](https://www.npmjs.com/package/@j0kz/orchestrator-mcp)

## Overview

Orchestrator enables you to chain multiple MCP tools into automated workflows, run pre-built workflows (pre-commit, pre-merge, quality-audit), and create custom multi-tool sequences.

**Key Features:**
- **🎯 Smart Ambiguity Detection** - Clarifies vague requests with focus areas
- **🌍 Bilingual Support** - Works in English and Spanish
- Pre-built workflows - Ready-to-use pre-commit, pre-merge, quality-audit
- Custom sequences - Chain any MCP tools in any order
- Dependency management - Define step dependencies with `dependsOn`
- Performance - Saves 25-55 seconds per commit, 2.5-5 minutes per PR
- Error handling - Graceful failure handling and rollback

### NEW: Ambiguity Detection

When your request is vague, the orchestrator asks for clarification:

**English Example:**
```
You: "review my code"

Orchestrator: "What would you like me to focus on?"
  a) Security Analysis - Fast security scan (pre-commit workflow)
  b) Code Quality - Review with complexity & tests (pre-merge workflow)
  c) Performance - Architecture analysis (quality-audit workflow)
  d) Everything - Complete analysis

You: "b"

Orchestrator: [Executes pre-merge workflow with quality focus]
```

**Spanish Example:**
```
Usuario: "revisar mi código"

Orchestrador: "¿En qué te gustaría que me enfocara?"
  a) Análisis de Seguridad - Escaneo rápido (flujo pre-commit)
  b) Calidad de Código - Revisión con complejidad (flujo pre-merge)
  c) Rendimiento - Análisis de arquitectura (flujo quality-audit)
  d) Todo - Análisis completo

Usuario: "b"

Orchestrador: [Ejecuta flujo pre-merge con enfoque en calidad]
```

**Benefits:**
- ✅ 3x faster execution with targeted workflows
- ✅ Natural conversational UX
- ✅ Works in English and Spanish

---

## 💡 How to Use

Just ask naturally in your editor - works in **English and Spanish**:

### Run Pre-Commit Workflow (English / Español)
```
"Run pre-commit workflow on my staged files"
"Ejecutar workflow pre-commit en mis archivos en staging"
```

### What You Get
```typescript
✓ Pre-Commit Workflow Complete:

⏱️  Duration: 3.2s (saved 45s vs running separately)

✅ Step 1: Code Review (1.8s)
   - Reviewed 3 files
   - 2 warnings, 0 critical issues
   - Complexity: Good (avg 35)

✅ Step 2: Security Scan (1.4s)
   - Scanned 3 files
   - 0 vulnerabilities found
   - No hardcoded secrets

📊 Summary:
   ✅ All checks passed
   🚀 Safe to commit
```

### Run Pre-Merge Workflow (English / Español)
```
"Run pre-merge workflow for this PR"
"Ejecutar workflow pre-merge para este PR"
```

### What You Get
```typescript
✓ Pre-Merge Workflow Complete:

⏱️  Duration: 28.5s (saved 4.2 min vs running separately)

✅ Step 1: Batch Code Review (12.3s)
   - Reviewed 15 files
   - Quality score: 85/100
   - 5 suggestions for improvement

✅ Step 2: Architecture Analysis (8.1s)
   - 0 circular dependencies
   - 0 layer violations
   - Coupling: Low (0.32)

✅ Step 3: Security Audit (5.8s)
   - 0 critical vulnerabilities
   - 2 medium severity issues
   - Dependencies: All up-to-date

✅ Step 4: Test Coverage Check (2.3s)
   - Coverage: 87% (target: 70%)
   - 599 tests passing

📊 Summary:
   ✅ PR approved
   ⚠️  2 medium security issues to address
   🚀 Ready to merge
```

### Run Quality Audit (English / Español)
```
"Run quality audit on the entire project"
"Ejecutar auditoría de calidad en todo el proyecto"
```

### What You Get
```typescript
✓ Quality Audit Complete:

⏱️  Duration: 45.7s

✅ Step 1: Security Report (18.2s)
   - Generated comprehensive security report
   - Files scanned: 47
   - Total findings: 8 (0 critical, 3 high, 5 medium)

✅ Step 2: Architecture Analysis (15.4s)
   - Generated dependency graph
   - Detected 1 circular dependency
   - Overall architecture: Good

✅ Step 3: Documentation Generation (12.1s)
   - Generated README.md
   - Generated API docs (47 functions)
   - Generated CHANGELOG.md

📊 Summary:
   📄 Reports generated in ./reports/
   📈 Architecture score: 82/100
   📚 Documentation: Complete
```

### Create Custom Workflow (English / Español)
```
"Create a workflow that reviews code, generates tests, then creates docs"
"Crear un workflow que revise código, genere pruebas y luego cree documentación"
```

### What You Get
```typescript
✓ Custom Workflow Executed:

✅ Step 1: Review Code (2.1s)
   - Identified 3 untested functions

✅ Step 2: Generate Tests (3.4s) [depends on Step 1]
   - Generated tests for 3 functions
   - 18 test cases created
   - Coverage: 92%

✅ Step 3: Generate Docs (1.8s)
   - Added JSDoc to 3 functions
   - Updated API documentation

📊 Summary:
   ✅ Code reviewed → Tests generated → Docs created
   ⏱️  Total time: 7.3s
   🎯 All steps completed successfully
```

---

## 🔧 Available Tools

### `run_workflow`
Execute a pre-built workflow.

**Parameters:**
- `workflow` (optional) - `'pre-commit'` | `'pre-merge'` | `'quality-audit'`
- `focus` (optional) - `'security'` | `'quality'` | `'performance'` | `'comprehensive'`
- `files` (required) - Array of file paths
- `projectPath` (optional) - Project root path (default: `'.'`)
- `language` (optional) - `'en'` | `'es'` - Response language (auto-detected if not specified)

**Note:** Either `workflow` or `focus` must be provided. If neither is provided, the orchestrator will ask for clarification.

**Focus Areas Map to Workflows:**
- `security` → pre-commit workflow
- `quality` → pre-merge workflow
- `performance` → quality-audit workflow
- `comprehensive` → pre-merge workflow

### `run_sequence`
Execute a custom sequence of MCP tools.

**Parameters:**
- `steps` (required) - Array of workflow steps

**Step Schema:**
```typescript
{
  name: string;          // Step identifier
  mcp: string;           // MCP name (e.g., 'smart-reviewer')
  tool: string;          // Tool name (e.g., 'review_file')
  params?: any;          // Tool parameters
  dependsOn?: string[];  // Steps this depends on
}
```

### `list_workflows`
List all available workflows with metadata.

**Parameters:** None

---

## 💡 Best Practices

### Use Pre-Built Workflows First
```
"Run pre-commit on my staged files before every commit"
"Ejecutar pre-commit en mis archivos antes de cada commit"
```

### Build Custom Workflows Incrementally
```
"Start with review + scan, then add tests"
"Comenzar con revisión + escaneo, luego agregar pruebas"
```

### Define Clear Dependencies
```
"Make sure tests run after refactoring completes"
"Asegurar que las pruebas se ejecuten después de refactorizar"
```

---

## 🔗 Related Tools

Combine with other tools for powerful workflows:

- **[Smart Reviewer](Smart-Reviewer)** - Code review step in workflows
- **[Security Scanner](Security-Scanner)** - Security scanning in workflows
- **[Test Generator](Test-Generator)** - Test generation in workflows
- **[Architecture Analyzer](Architecture-Analyzer)** - Architecture checks in workflows

---

## 📚 Learn More

- [Quick Start Guide](Quick-Start) - Get started in 5 minutes
- [Troubleshooting](Troubleshooting) - Common issues
- [Full Documentation](Home) - All tools

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues) | [View documentation](Home)
