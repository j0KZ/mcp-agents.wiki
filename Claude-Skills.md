# Claude Skills - Production-Ready Development Workflows

**10 optimized skills for Claude Code** with 41% token savings through intelligent reference file architecture.

## 📊 Performance Metrics

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| **Main Skills Total** | 3,325 lines | 1,958 lines | -41% (-1,367 lines) |
| **Context Usage** | 6.5% | 3.9% | -2.6 percentage points |
| **Token Savings** | - | ~5,468 tokens | Per skill load |
| **Reference Files** | 0 | 8,915 lines | On-demand access |

## 🧠 Available Skills

### 1. Git PR Workflow
**File**: [git-pr-workflow/SKILL.md](https://github.com/j0KZ/mcp-agents/blob/main/.claude/skills/git-pr-workflow/SKILL.md) (279 lines)

**When to use**: Creating commits, PRs, resolving conflicts, managing git workflows

**Optimized**: 706 → 279 lines (-60%)

**Reference Files** (4 files, 2,728 lines):
- `conventional-commits-guide.md` - Complete commit format reference
- `pr-review-checklist.md` - PR templates and merge strategies
- `github-cli-guide.md` - Complete gh CLI reference
- `conflict-resolution-guide.md` - Rebase, merge, conflict resolution

**Quick Commands**:
```bash
# Conventional commit
git commit -m "feat(auth): add OAuth2 support"

# Create PR with gh CLI
gh pr create --title "feat: Add new feature" --body "Description"

# Resolve conflicts
git rebase main
```

---

### 2. Testing Patterns (Vitest)
**File**: [testing-patterns-vitest/SKILL.md](https://github.com/j0KZ/mcp-agents/blob/main/.claude/skills/testing-patterns-vitest/SKILL.md) (401 lines)

**When to use**: Writing tests, organizing test suites, debugging test failures

**Optimized**: 728 → 401 lines (-45%)

**Reference Files** (3 files, 1,838 lines):
- `assertion-patterns-guide.md` - Smart assertions by function type
- `mocking-guide.md` - Module mocking, spies, timers
- `coverage-guide.md` - 75% coverage targets and strategies

**Quick Commands**:
```bash
# Run tests
npm test

# Run with coverage
npm run test:coverage

# Watch mode
npm run test:watch
```

---

### 3. Documentation Generation
**File**: [documentation-generation/SKILL.md](https://github.com/j0KZ/mcp-agents/blob/main/.claude/skills/documentation-generation/SKILL.md) (380 lines)

**When to use**: Creating READMEs, updating CHANGELOGs, managing badges, wiki sync

**Optimized**: 684 → 380 lines (-44%)

**Reference Files** (3 files, 1,592 lines):
- `badge-management-guide.md` - Version, test count, coverage badge updates
- `wiki-sync-guide.md` - Wiki publishing workflow
- `documentation-templates.md` - Complete README, CHANGELOG, PR templates

**Quick Commands**:
```bash
# Update test count badge
npm run update:test-count

# Sync version across all packages
npm run version:sync

# Publish wiki
./publish-wiki.ps1
```

---

### 4. MCP Troubleshooting
**File**: [mcp-troubleshooting/SKILL.md](https://github.com/j0KZ/mcp-agents/blob/main/.claude/skills/mcp-troubleshooting/SKILL.md) (405 lines)

**When to use**: Installing MCP tools, debugging errors, fixing config issues

**Optimized**: 630 → 405 lines (-36%)

**Reference Files** (3 files, 1,943 lines):
- `installation-guide.md` - Step-by-step installation for all platforms
- `platform-config-guide.md` - Config file locations for all editors
- `debugging-strategies.md` - Systematic debugging approach

**Quick 5-Minute Fix**:
```bash
npm cache clean --force
npx @j0kz/mcp-agents@latest
# Restart editor (close ALL windows)
# Test: "What MCP tools are available?"
```

---

### 5. Release Publishing Workflow
**File**: [release-publishing-workflow/SKILL.md](https://github.com/j0KZ/mcp-agents/blob/main/.claude/skills/release-publishing-workflow/SKILL.md) (493 lines)

**When to use**: Publishing releases, updating versions, managing npm packages

**Optimized**: 577 → 493 lines (-14%)

**Reference Files** (3 files, 1,414 lines):
- `complete-release-checklist.md` - Full release workflow
- `emergency-rollback-procedures.md` - Rollback procedures
- `troubleshooting-releases.md` - Common release issues

**Quick Commands**:
```bash
# Update version.json (single source of truth)
{ "version": "1.0.37", "sharedVersion": "1.0.37" }

# Sync all packages
npm run version:sync

# Publish all packages
npm run publish-all
```

---

### 6. Code Quality Pipeline
**File**: [code-quality-pipeline/SKILL.md](https://github.com/j0KZ/mcp-agents/blob/main/.claude/skills/code-quality-pipeline/SKILL.md)

**When to use**: Running pre-commit checks, preparing PRs, auditing codebase

**Features**:
- Systematic code review with smart-reviewer MCP
- Test generation with test-generator MCP
- Pareto 80/20 auto-fixes
- Severity-based review (strict/moderate/lenient)

---

### 7. Modular Refactoring Pattern
**File**: [modular-refactoring-pattern/SKILL.md](https://github.com/j0KZ/mcp-agents/blob/main/.claude/skills/modular-refactoring-pattern/SKILL.md)

**When to use**: File exceeds 300 LOC, complexity exceeds 70, code smells detected

**Features**:
- Systematic file refactoring (<300 LOC target)
- constants/, helpers/, utils/ extraction pattern
- Proven results from 2025 refactoring initiatives

---

### 8. Monorepo Package Workflow
**File**: [monorepo-package-workflow/SKILL.md](https://github.com/j0KZ/mcp-agents/blob/main/.claude/skills/monorepo-package-workflow/SKILL.md)

**When to use**: Adding new MCP tool packages, validating package structure

**Features**:
- Modular architecture with constants/, helpers/, utils/
- tools.json registration
- version.json synchronization

---

### 9. MCP Workflow Composition
**File**: [mcp-workflow-composition/SKILL.md](https://github.com/j0KZ/mcp-agents/blob/main/.claude/skills/mcp-workflow-composition/SKILL.md)

**When to use**: Combining multiple MCP tools, creating custom workflows

**Features**:
- MCPPipeline and orchestrator-mcp
- Dependency management
- Error handling strategies
- Pre-built workflow patterns

---

### 10. Project Standardization
**File**: [project-standardization/SKILL.md](https://github.com/j0KZ/mcp-agents/blob/main/.claude/skills/project-standardization/SKILL.md)

**When to use**: Updating versions, modifying tests, releasing packages, updating docs

**Features**:
- version.json single source of truth
- Test count automation
- URL casing rules
- Critical workflow patterns

---

## 🏗️ Architecture Pattern

### Main Skills (Always Loaded)
**Total: 1,958 lines**

Each main skill contains:
- Quick reference sections
- Essential commands (2-3 per topic)
- Common workflows (2-3 examples)
- Links to detailed reference files
- Project-specific context

### Reference Files (On-Demand via grep/cat)
**Total: 8,915 lines across 16 files**

Reference files contain:
- Comprehensive guides
- Detailed examples
- Step-by-step tutorials
- Complete command references
- Platform-specific details

## 📖 Usage Examples

### Quick Reference (No File Access Needed)
```
User: "How do I write a conventional commit?"
→ Main skill has format + 2-3 examples
→ No reference file access needed
```

### Detailed Guide (Load Specific Content)
```
User: "Show me all conventional commit types"
→ grep -i "types" .claude/skills/git-pr-workflow/references/conventional-commits-guide.md
→ Returns ~30 lines (vs 422 full file)
```

### Specific Section (Targeted Access)
```
User: "How do I resolve merge conflicts?"
→ cat .claude/skills/git-pr-workflow/references/conflict-resolution-guide.md | grep -A 20 "Rebase"
→ Returns ~20 lines of relevant content
```

## 🎯 Token Efficiency Benefits

### Before Optimization
- **Main Skills**: 3,325 lines (always loaded)
- **Reference Files**: 0 lines
- **Total Context**: ~13,300 tokens (6.5% of 200K budget)
- **Detail Access**: Must read entire skill

### After Optimization
- **Main Skills**: 1,958 lines (always loaded)
- **Reference Files**: 8,915 lines (on-demand via grep/cat)
- **Total Context**: ~7,832 tokens (3.9% of 200K budget)
- **Detail Access**: grep/cat specific sections (20-50 lines typically)
- **Savings**: ~5,468 tokens per skill load

## 🚀 Getting Started with Skills

### 1. Skills are Already Available
All skills are located in `.claude/skills/` and are automatically loaded by Claude Code.

### 2. Using Skills
Simply ask Claude naturally:
```
"How do I create a conventional commit?"
"Help me resolve this merge conflict"
"Generate tests for this file"
"Update the documentation badges"
```

Claude will automatically use the relevant skill and reference files as needed.

### 3. Accessing Reference Files
If you need detailed information, Claude can access reference files on-demand:
```
"Show me the complete conventional commits guide"
"What are all the PR merge strategies?"
"Give me the full test coverage guide"
```

## 📚 Additional Resources

- [Complete Skills Documentation](https://github.com/j0KZ/mcp-agents/tree/main/docs/claude_skills)
- [Optimization Report](https://github.com/j0KZ/mcp-agents/blob/main/logs/work-2025-10-19-skill-optimization-complete.md)
- [Skills Overview](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
- [CLAUDE.md](https://github.com/j0KZ/mcp-agents/blob/main/CLAUDE.md) - Project-specific guidance

## 🎓 Best Practices

1. **Start with Quick Reference**: Main skills answer 80% of questions
2. **Use Natural Language**: Ask Claude naturally, don't memorize commands
3. **Reference Files On-Demand**: Let Claude load detailed guides when needed
4. **Combine Skills**: Use multiple skills together for complex workflows
5. **Trust the Architecture**: Skills are optimized for token efficiency

## 📊 Optimization Details

| Skill | Before | After | Reduction | References |
|-------|--------|-------|-----------|------------|
| **git-pr-workflow** | 706 lines | 279 lines | -60% | 4 files (2,728 lines) |
| **testing-patterns-vitest** | 728 lines | 401 lines | -45% | 3 files (1,838 lines) |
| **documentation-generation** | 684 lines | 380 lines | -44% | 3 files (1,592 lines) |
| **mcp-troubleshooting** | 630 lines | 405 lines | -36% | 3 files (1,943 lines) |
| **release-publishing-workflow** | 577 lines | 493 lines | -14% | 3 files (1,414 lines) |
| **TOTAL** | **3,325 lines** | **1,958 lines** | **-41%** | **16 files (8,915 lines)** |

---

**Last Updated**: 2025-10-19
**Optimization Status**: ✅ Complete
**Work Log**: [work-2025-10-19-skill-optimization-complete.md](https://github.com/j0KZ/mcp-agents/blob/main/logs/work-2025-10-19-skill-optimization-complete.md)
