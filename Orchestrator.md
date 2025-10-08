# Orchestrator

Chain multiple MCP tools into powerful automated workflows.

[![npm version](https://img.shields.io/npm/v/@j0kz/orchestrator-mcp)](https://www.npmjs.com/package/@j0kz/orchestrator-mcp)
[![Version](https://img.shields.io/badge/version-1.0.35-blue.svg)](https://github.com/j0KZ/mcp-agents/blob/main/CHANGELOG.md)

## Overview

Orchestrator MCP enables you to chain multiple MCP tools into automated workflows, run pre-built workflows (pre-commit, pre-merge, quality-audit), and create custom multi-tool sequences for your development process.

## Key Features

- **Pre-Built Workflows** - Ready-to-use pre-commit, pre-merge, quality-audit workflows
- **Custom Sequences** - Chain any MCP tools in any order
- **Dependency Management** - Define step dependencies with `dependsOn`
- **Performance** - Saves 25-55 seconds per commit, 2.5-5 minutes per PR
- **Error Handling** - Graceful failure handling and rollback
- **Git Hook Integration** - Integrate with Husky or other git hooks

## Installation

### Quick Install (All Tools)
```bash
npx @j0kz/mcp-agents@latest
```

### Install Only Orchestrator

**Claude Code:**
```bash
claude mcp add orchestrator "npx @j0kz/orchestrator-mcp@latest" --scope user
```

**Cursor/Windsurf:** Add to `mcp_config.json`:
```json
{
  "mcpServers": {
    "orchestrator": {
      "command": "npx",
      "args": ["-y", "@j0kz/orchestrator-mcp@latest"]
    }
  }
}
```

## Pre-Built Workflows

### 1. Pre-Commit Workflow

Fast local checks before every commit (2-5 seconds).

**Steps:**
- Code review (moderate severity)
- Security scan

**Usage:**
```
"Run pre-commit workflow on auth.ts"
```

### 2. Pre-Merge Workflow

Comprehensive PR validation before merging (10-30 seconds).

**Steps:**
- Batch code review (strict)
- Architecture analysis (circular dependency detection)
- Security audit (project-wide)
- Test coverage check (70% target)

**Usage:**
```
"Run pre-merge workflow for this PR"
```

### 3. Quality-Audit Workflow

Deep analysis and reporting (30-60 seconds).

**Steps:**
- Security report generation
- Architecture analysis with dependency graph
- Documentation generation

**Usage:**
```
"Run quality audit on the entire project"
```

## API Reference

### Tool: `run_workflow`

Execute a pre-built workflow.

**Parameters:**
- `workflow` (required): `'pre-commit' | 'pre-merge' | 'quality-audit'`
- `files` (required): Array of file paths
- `projectPath` (optional): Project root path (default: `'.'`)

**Returns:**
```typescript
{
  workflow: string;
  success: boolean;
  duration: number;
  steps: Array<{
    name: string;
    success: boolean;
    duration: number;
    data?: any;
    error?: string;
  }>;
  errors: string[];
}
```

### Tool: `run_sequence`

Execute a custom sequence of MCP tools.

**Parameters:**
- `steps` (required): Array of workflow steps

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

### Tool: `list_workflows`

List all available workflows with metadata.

**Parameters:** None

**Returns:**
```typescript
{
  workflows: Array<{
    id: string;
    name: string;
    description: string;
    steps: number;
  }>;
}
```

## Custom Workflow Example

### Review → Refactor → Test → Document

```typescript
{
  "steps": [
    {
      "name": "review",
      "mcp": "smart-reviewer",
      "tool": "review_file",
      "params": {
        "filePath": "src/auth.ts",
        "config": { "severity": "strict" }
      }
    },
    {
      "name": "refactor",
      "mcp": "refactor-assistant",
      "tool": "suggest_refactorings",
      "params": { "code": "..." },
      "dependsOn": ["review"]
    },
    {
      "name": "generate-tests",
      "mcp": "test-generator",
      "tool": "generate_tests",
      "params": { "sourceFile": "src/auth.ts" },
      "dependsOn": ["refactor"]
    },
    {
      "name": "generate-docs",
      "mcp": "doc-generator",
      "tool": "generate_jsdoc",
      "params": { "filePath": "src/auth.ts" }
    }
  ]
}
```

## Available MCPs

| MCP | Tools | Purpose |
|-----|-------|---------|
| `smart-reviewer` | `review_file`, `batch_review` | Code quality |
| `security-scanner` | `scan_file`, `scan_project` | Security |
| `test-generator` | `generate_tests`, `batch_generate` | Testing |
| `architecture-analyzer` | `analyze_architecture` | Architecture |
| `refactor-assistant` | `suggest_refactorings` | Refactoring |
| `doc-generator` | `generate_jsdoc`, `generate_full_docs` | Documentation |
| `api-designer` | `generate_openapi` | API design |
| `db-schema` | `design_schema` | Database |

## Git Hook Integration

### Husky Setup

```bash
npm install --save-dev husky
npx husky install
npx husky add .husky/pre-commit "npx orchestrator-cli pre-commit"
```

### Pre-Commit Hook

```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

STAGED_FILES=$(git diff --cached --name-only --diff-filter=ACM)
echo "$STAGED_FILES" | npx run-orchestrator-workflow pre-commit
```

## Performance Benefits

- **Pre-commit**: 25-55 seconds saved vs running MCPs separately
- **Pre-merge**: 2.5-5 minutes saved per PR
- **Quality-audit**: Parallel execution reduces total time by 40%

## Best Practices

### 1. Use Pre-Built Workflows

```
Start with standard workflows:
"Run pre-commit on my staged files"
```

### 2. Build Custom Workflows Incrementally

```
Start simple, add complexity:
1. Review + Scan
2. Review + Scan + Test
3. Review + Scan + Test + Docs
```

### 3. Define Clear Dependencies

```
Ensure proper ordering:
- Review before refactor
- Refactor before tests
- Tests before deploy
```

### 4. Handle Errors Gracefully

```
Plan for failures:
- Continue on low-severity issues
- Stop on critical failures
- Provide clear error messages
```

## Troubleshooting

### MCP Not Installed

Install required MCPs:
```bash
npx @j0kz/mcp-agents@latest
```

### Workflow Timeout

Increase timeout or reduce scope:
- Scan fewer files
- Lower coverage targets
- Skip non-critical steps

### Circular Dependency

Check `dependsOn` fields - steps cannot depend on each other circularly.

## Related Tools

- [Smart Reviewer](Smart-Reviewer) - Code review
- [Security Scanner](Security-Scanner) - Security scanning
- [Test Generator](Test-Generator) - Test generation
- [Architecture Analyzer](Architecture-Analyzer) - Architecture analysis

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues)
