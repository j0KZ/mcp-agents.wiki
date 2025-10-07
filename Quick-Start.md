# Quick Start Guide

Get up and running with MCP Agent Toolkit in **5 minutes**!

## 🚀 One-Line Installation

```bash
npx @j0kz/mcp-agents@latest
```

That's it! The installer automatically:
- ✅ Detects your editor (Claude, Cursor, Windsurf, VS Code, etc.)
- ✅ Configures all 9 MCP tools
- ✅ Clears npm cache to prevent issues
- ✅ Fixes malformed config files

**Restart your editor and start using AI-powered development tools immediately!**

## 📱 Editor-Specific Installation

```bash
npx @j0kz/mcp-agents@latest cursor     # Cursor
npx @j0kz/mcp-agents@latest windsurf   # Windsurf
npx @j0kz/mcp-agents@latest vscode     # VS Code
npx @j0kz/mcp-agents@latest roo        # Roo Code
```

## ✅ Verify Installation

After restarting your editor, verify the tools are available:

1. **In Claude Code/Cursor:** Type `@` and you should see all 9 MCP tools listed
2. **Check config file:**
   - **Claude Code:** `%APPDATA%\Claude\claude_desktop_config.json` (Windows) or `~/Library/Application Support/Claude/claude_desktop_config.json` (Mac)
   - **Cursor:** `.cursorrules` or `.cursor/mcp.json`
   - **Windsurf:** `.windsurfrules`

## 🎯 First Usage Examples

### 1. Code Review with Auto-Fixes

```
Can you review src/app.ts using smart-reviewer?
```

**Expected output:**
- Code quality metrics (complexity, maintainability)
- List of issues with severity levels
- Auto-fixable suggestions
- Detailed recommendations

### 2. Generate Tests

```
Generate comprehensive tests for src/utils/parser.ts using test-generator
```

**Expected output:**
- Complete test suite with describe/it blocks
- Edge case coverage
- Error handling tests
- TypeScript type coverage

### 3. Analyze Architecture

```
Use architecture-analyzer to check for circular dependencies in my project
```

**Expected output:**
- Dependency graph (Mermaid diagram)
- Circular dependency detection
- Module cohesion/coupling metrics
- Architecture improvement suggestions

### 4. Security Scan

```
Scan the entire project for security vulnerabilities using security-scanner
```

**Expected output:**
- OWASP Top 10 vulnerability check
- Hardcoded secret detection
- SQL injection / XSS pattern detection
- Severity-ranked findings

### 5. Design an API

```
Use api-designer to create a REST API for a blog system with users, posts, and comments
```

**Expected output:**
- Complete OpenAPI 3.0 specification
- RESTful endpoint design
- Request/response schemas
- Authentication configuration

## 🔄 Common Workflows

### Pre-Commit Workflow

```
1. Review my changes with smart-reviewer (strict mode)
2. Run security-scanner on modified files
3. Check architecture-analyzer for any new circular dependencies
4. Generate tests for untested functions using test-generator
```

### API Development Workflow

```
1. Design the API spec using api-designer
2. Generate API client code
3. Create database schema with db-schema
4. Generate documentation with doc-generator
```

### Refactoring Workflow

```
1. Use refactor-assistant to extract this function into smaller pieces
2. Simplify these nested conditionals with guard clauses
3. Apply the strategy pattern to this switch statement
4. Review the refactored code with smart-reviewer
```

## 📚 Next Steps

- **[Tool Documentation](Home#-whats-inside)** - Learn about each tool
- **[Orchestrator](Orchestrator)** - Chain tools together
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[Usage Guide](https://github.com/j0KZ/mcp-agents/blob/main/USAGE_GUIDE.md)** - Recommended usage patterns

## 🆘 Troubleshooting

### Tools not showing up in editor

1. **Restart your editor** (required after installation)
2. Check config file exists and is valid JSON
3. Run installer again: `npx @j0kz/mcp-agents@latest`

### Permission errors

```bash
# Clear npm cache
npm cache clean --force

# Try installation again
npx @j0kz/mcp-agents@latest
```

### Config file is malformed

The installer automatically fixes malformed JSON. If issues persist:

```bash
# Backup your config
cp ~/.config/claude/claude_desktop_config.json ~/.config/claude/claude_desktop_config.json.backup

# Reinstall
npx @j0kz/mcp-agents@latest
```

## 💡 Pro Tips

1. **Use specific tool names** in your prompts for better results
   - ✅ Good: "Use smart-reviewer to analyze this file"
   - ❌ Less effective: "Review this file"

2. **Chain tools together** for comprehensive workflows
   ```
   First review with smart-reviewer, then generate tests with test-generator,
   then scan for security issues with security-scanner
   ```

3. **Leverage orchestrator** for complex multi-step workflows
   ```
   Use orchestrator to run the pre-commit workflow on my staged files
   ```

4. **Check coverage regularly** with doc-generator
   ```
   Generate API documentation for all my TypeScript source files
   ```

## 📖 Learn More

- [Installation Guide](Installation) - Detailed setup instructions
- [Installation](Installation) - Editor-specific guides
- [Full Documentation](Home) - Full tool API documentation
- [Examples](https://github.com/j0KZ/mcp-agents/tree/main/examples) - Real-world usage examples

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues) or check the [Troubleshooting Guide](Troubleshooting)
