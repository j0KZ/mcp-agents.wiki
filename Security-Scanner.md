# Security Scanner

Scan for vulnerabilities, OWASP issues, and security best practices.

[![npm version](https://img.shields.io/npm/v/@j0kz/security-scanner-mcp)](https://www.npmjs.com/package/@j0kz/security-scanner-mcp)
[![Version](https://img.shields.io/badge/version-1.0.35-blue.svg)](https://github.com/j0KZ/mcp-agents/blob/main/CHANGELOG.md)

## Overview

Security Scanner is a comprehensive security analysis tool that scans code for vulnerabilities, checks OWASP Top 10 compliance, detects hardcoded secrets, and identifies common security issues like SQL injection and XSS vulnerabilities.

## Key Features

- **Vulnerability Detection** - SQL injection, XSS, CSRF, and more
- **OWASP Top 10** - Check compliance with security standards
- **Secrets Detection** - Find hardcoded credentials and API keys
- **Dependency Scanning** - Detect vulnerable packages
- **Security Reports** - Generate comprehensive security audit reports
- **Custom Patterns** - Define your own security patterns

## Installation

### Quick Install (All Tools)

```bash
npx @j0kz/mcp-agents@latest
```

### Install Only Security Scanner

**Claude Code:**
```bash
claude mcp add security-scanner "npx @j0kz/security-scanner-mcp@latest" --scope user
```

**Cursor/Windsurf:** Add to `mcp_config.json`:
```json
{
  "mcpServers": {
    "security-scanner": {
      "command": "npx",
      "args": ["-y", "@j0kz/security-scanner-mcp@latest"]
    }
  }
}
```

## Usage Examples

### Scan for Security Vulnerabilities

```
You: "Scan for security vulnerabilities"
AI: *Analyzing code* Found: SQL injection risk in query builder, XSS in template,
    hardcoded API key, outdated dependency...
```

### Check OWASP Top 10 Compliance

```
You: "Check OWASP Top 10 compliance"
AI: Issues: A03:Injection (2 cases), A05:Security Misconfiguration
    (JWT secret in code), A06:Outdated Components...
```

### Find Critical Issues

```
You: "What security issues are critical?"
AI: CRITICAL: SQL injection in /api/users. HIGH: Hardcoded credentials
    in config.js. MEDIUM: Missing rate limiting...
```

### Scan for Secrets

```
You: "Scan for hardcoded secrets and API keys"
AI: Found 3 secrets: AWS access key in config.ts (line 15),
    database password in .env.example (line 8)...
```

## API Reference

### Tool: `scan_file`

Scan a single file for security vulnerabilities including secrets, SQL injection, XSS, and OWASP Top 10 issues.

**Parameters:**
- `filePath` (required): Absolute path to the file to scan
- `config` (optional): Scan configuration
  - `minSeverity`: `'critical' | 'high' | 'medium' | 'low' | 'info'` (default: `'low'`)
  - `scanSecrets`: Include secret scanning (default: `true`)
  - `scanSQLInjection`: Include SQL injection scanning (default: `true`)
  - `scanXSS`: Include XSS scanning (default: `true`)
  - `scanOWASP`: Include OWASP Top 10 checks (default: `true`)

**Example:**
```typescript
{
  "filePath": "/path/to/auth.ts",
  "config": {
    "minSeverity": "medium",
    "scanSecrets": true,
    "scanSQLInjection": true,
    "scanXSS": true,
    "scanOWASP": true
  }
}
```

**Returns:**
```typescript
{
  "success": true,
  "findings": [
    {
      "severity": "critical",
      "type": "sql-injection",
      "message": "Potential SQL injection vulnerability",
      "line": 42,
      "column": 15,
      "code": "db.query('SELECT * FROM users WHERE id = ' + userId)",
      "fix": "Use parameterized queries: db.query('SELECT * FROM users WHERE id = ?', [userId])",
      "owaspCategory": "A03:2021 - Injection"
    }
  ],
  "summary": {
    "totalFindings": 5,
    "critical": 1,
    "high": 2,
    "medium": 2,
    "low": 0
  }
}
```

### Tool: `scan_project`

Recursively scan an entire project directory for security vulnerabilities.

**Parameters:**
- `projectPath` (required): Absolute path to the project directory
- `config` (optional): Scan configuration (same as `scan_file` plus:)
  - `excludePatterns`: Patterns to exclude (default: `["node_modules", ".git"]`)
  - `maxFileSize`: Maximum file size in bytes (default: `1048576` = 1MB)
  - `scanDependencies`: Scan package.json for vulnerabilities (default: `true`)
  - `verbose`: Enable verbose logging (default: `false`)

**Example:**
```typescript
{
  "projectPath": "/path/to/project",
  "config": {
    "minSeverity": "high",
    "excludePatterns": ["node_modules", "dist", "test"],
    "scanDependencies": true
  }
}
```

**Returns:**
```typescript
{
  "success": true,
  "filesScanned": 47,
  "findings": [
    {
      "filePath": "src/auth.ts",
      "findings": [...]
    },
    {
      "filePath": "src/database.ts",
      "findings": [...]
    }
  ],
  "summary": {
    "totalFindings": 23,
    "critical": 3,
    "high": 8,
    "medium": 12,
    "low": 0
  },
  "dependencies": {
    "vulnerable": [
      {
        "name": "lodash",
        "version": "4.17.15",
        "vulnerability": "CVE-2020-8203",
        "severity": "high"
      }
    ]
  }
}
```

### Tool: `scan_secrets`

Specifically scan for hardcoded secrets, API keys, passwords, and credentials.

**Parameters:**
- `targetPath` (required): Path to file or directory to scan
- `customPatterns` (optional): Custom secret patterns
  - `name`: Pattern name
  - `pattern`: Regex pattern as string
  - `description`: Pattern description
  - `severity`: Severity level

**Example:**
```typescript
{
  "targetPath": "/path/to/project",
  "customPatterns": [
    {
      "name": "custom-api-key",
      "pattern": "API_KEY_[A-Z0-9]{32}",
      "description": "Custom API key format",
      "severity": "critical"
    }
  ]
}
```

**Returns:**
```typescript
{
  "success": true,
  "secrets": [
    {
      "type": "aws-access-key",
      "value": "AKIA****************",
      "filePath": "config/aws.ts",
      "line": 15,
      "severity": "critical",
      "suggestion": "Use environment variables or AWS Secrets Manager"
    }
  ],
  "summary": {
    "totalSecrets": 8,
    "apiKeys": 3,
    "passwords": 2,
    "tokens": 3
  }
}
```

### Tool: `scan_vulnerabilities`

Scan for specific vulnerability types (SQL injection, XSS, path traversal, etc.).

**Parameters:**
- `targetPath` (required): Path to file or directory to scan
- `vulnerabilityTypes` (required): Array of vulnerability types
  - `'sql_injection'`
  - `'xss'`
  - `'path_traversal'`
  - `'command_injection'`
  - `'weak_crypto'`
  - `'insecure_deserialization'`

**Example:**
```typescript
{
  "targetPath": "/path/to/project",
  "vulnerabilityTypes": ["sql_injection", "xss", "command_injection"]
}
```

**Returns:**
```typescript
{
  "success": true,
  "vulnerabilities": [
    {
      "type": "sql_injection",
      "severity": "critical",
      "filePath": "src/database.ts",
      "line": 42,
      "description": "Potential SQL injection in query construction",
      "code": "db.query('SELECT * FROM users WHERE id = ' + userId)",
      "fix": "Use parameterized queries"
    }
  ]
}
```

### Tool: `generate_security_report`

Generate a comprehensive security report in markdown format from scan results.

**Parameters:**
- `projectPath` (required): Path to the project to scan and generate report for
- `outputPath` (optional): Path to save the report markdown file
- `config` (optional): Scan configuration (same as `scan_project`)

**Example:**
```typescript
{
  "projectPath": "/path/to/project",
  "outputPath": "reports/security-report.md",
  "config": {
    "minSeverity": "medium"
  }
}
```

**Returns:**
```typescript
{
  "success": true,
  "reportPath": "reports/security-report.md",
  "reportContent": "# Security Report\n\n## Summary\n...",
  "summary": {
    "totalFindings": 23,
    "critical": 3,
    "high": 8
  }
}
```

## OWASP Top 10 Coverage

### A01:2021 - Broken Access Control

Detects:
- Missing authentication checks
- Insecure direct object references
- Privilege escalation vulnerabilities

### A02:2021 - Cryptographic Failures

Detects:
- Weak encryption algorithms
- Hardcoded encryption keys
- Insecure password storage

### A03:2021 - Injection

Detects:
- SQL injection
- Command injection
- LDAP injection
- XPath injection

### A04:2021 - Insecure Design

Detects:
- Missing rate limiting
- Insecure default configurations
- Business logic flaws

### A05:2021 - Security Misconfiguration

Detects:
- Exposed debug endpoints
- Default credentials
- Verbose error messages

### A06:2021 - Vulnerable Components

Detects:
- Outdated dependencies
- Known CVEs in packages
- Unmaintained libraries

### A07:2021 - Authentication Failures

Detects:
- Weak password requirements
- Missing multi-factor authentication
- Session fixation

### A08:2021 - Software and Data Integrity

Detects:
- Insecure deserialization
- Unsigned updates
- CI/CD security issues

### A09:2021 - Logging Failures

Detects:
- Insufficient logging
- Log injection vulnerabilities
- Sensitive data in logs

### A10:2021 - Server-Side Request Forgery

Detects:
- SSRF vulnerabilities
- Unvalidated redirects
- URL injection

## Secret Detection Patterns

### Built-in Patterns

- **AWS Access Keys**: `AKIA[0-9A-Z]{16}`
- **AWS Secret Keys**: `[A-Za-z0-9/+=]{40}`
- **GitHub Tokens**: `ghp_[a-zA-Z0-9]{36}`
- **JWT Tokens**: `eyJ[A-Za-z0-9-_=]+\.eyJ[A-Za-z0-9-_=]+\.[A-Za-z0-9-_.+/=]*`
- **API Keys**: `api[_-]?key[_-]?[=:]\s*['"]\w+['"]`
- **Database URLs**: `(postgres|mysql|mongodb)://.*:.*@`
- **Private Keys**: `-----BEGIN (RSA|DSA|EC|OPENSSH) PRIVATE KEY-----`
- **OAuth Tokens**: `oauth[_-]?token[_-]?[=:]\s*['"]\w+['"]`

### Custom Patterns

Add your own secret patterns:

```typescript
{
  "customPatterns": [
    {
      "name": "company-api-key",
      "pattern": "COMPANY_[A-Z0-9]{32}",
      "description": "Company-specific API key",
      "severity": "critical"
    }
  ]
}
```

## Severity Levels

### Critical

Immediate action required:
- SQL injection vulnerabilities
- Hardcoded AWS/GCP credentials
- Remote code execution risks

### High

Urgent fix needed:
- XSS vulnerabilities
- Insecure authentication
- Weak cryptography

### Medium

Fix in next release:
- Missing rate limiting
- Verbose error messages
- Outdated dependencies

### Low

Nice to have:
- Security headers
- Cookie security
- CORS configuration

### Info

Informational only:
- Best practice suggestions
- Security recommendations
- Code style improvements

## Best Practices

### 1. Scan Before Every Commit

```
Run security scan on staged files:
"Scan my staged files for security issues"
```

### 2. Weekly Full Project Scans

```
Comprehensive security audit:
"Run a full security scan on the entire project"
```

### 3. Monitor Dependencies

```
Check for vulnerable packages:
"Scan package.json for security vulnerabilities"
```

### 4. Generate Regular Reports

```
Track security posture:
"Generate security report for the last sprint"
```

### 5. Set Minimum Severity Threshold

```
Focus on critical issues:
"Scan for critical and high severity issues only"
```

## Common Use Cases

### Pre-Commit Security Check

```
Scan before committing:
"Check my changes for security issues before commit"
```

### Pull Request Review

```
Security review for PRs:
"Scan all files in this PR for vulnerabilities"
```

### Compliance Audit

```
OWASP compliance check:
"Generate OWASP Top 10 compliance report"
```

### Secret Leak Prevention

```
Find accidentally committed secrets:
"Scan for any hardcoded secrets or API keys"
```

## Integration with Other Tools

### With Smart Reviewer

```
1. Security Scanner finds vulnerabilities
2. Smart Reviewer suggests code improvements
3. Apply fixes and re-scan
```

### With Refactor Assistant

```
1. Identify security issues
2. Use refactor-assistant to fix patterns
3. Verify fixes with re-scan
```

### With Orchestrator

```
Run security as part of pre-commit workflow:
"Use orchestrator to run security scan in pre-commit workflow"
```

## Advanced Features

### Exclude Patterns

Skip scanning certain directories:

```typescript
{
  "excludePatterns": [
    "node_modules",
    "dist",
    "**/*.test.ts",
    "**/*.mock.ts"
  ]
}
```

### Max File Size

Skip large files:

```typescript
{
  "maxFileSize": 1048576  // 1MB
}
```

### Dependency Scanning

Check package.json for vulnerabilities:

```typescript
{
  "scanDependencies": true
}
```

### Verbose Logging

Detailed scan information:

```typescript
{
  "verbose": true
}
```

## Fixing Common Vulnerabilities

### SQL Injection Fix

**Before:**
```javascript
db.query('SELECT * FROM users WHERE id = ' + userId);
```

**After:**
```javascript
db.query('SELECT * FROM users WHERE id = ?', [userId]);
```

### XSS Fix

**Before:**
```javascript
element.innerHTML = userInput;
```

**After:**
```javascript
element.textContent = userInput;
// Or use proper sanitization
element.innerHTML = DOMPurify.sanitize(userInput);
```

### Hardcoded Secret Fix

**Before:**
```javascript
const apiKey = 'AKIA1234567890ABCDEF';
```

**After:**
```javascript
const apiKey = process.env.AWS_API_KEY;
```

### Command Injection Fix

**Before:**
```javascript
exec('ls ' + userInput);
```

**After:**
```javascript
execFile('ls', [userInput]);
```

## Troubleshooting

### Too many false positives

- Increase minSeverity threshold
- Add exclude patterns for test files
- Review and refine custom patterns

### Missing vulnerabilities

- Lower minSeverity to 'low' or 'info'
- Enable all scan types
- Add custom patterns for domain-specific issues

### Scan is slow

- Increase maxFileSize limit
- Add exclude patterns for large directories
- Scan specific files instead of entire project

### Secrets not detected

- Verify pattern format
- Check file is not binary
- Review custom patterns

## Performance Tips

1. **Exclude build artifacts** (dist, node_modules)
2. **Set appropriate maxFileSize**
3. **Use specific vulnerability types** instead of full scan
4. **Cache scan results** for faster subsequent scans

## Related Tools

- [Smart Reviewer](Smart-Reviewer) - Code quality analysis
- [Architecture Analyzer](Architecture-Analyzer) - Dependency analysis
- [Orchestrator](Orchestrator) - Workflow automation
- [Refactor Assistant](Refactor-Assistant) - Security refactoring

## See Also

- [Quick Start Guide](Quick-Start)
- [Orchestrator](Orchestrator)
- [Usage Guide](https://github.com/j0KZ/mcp-agents/blob/main/USAGE_GUIDE.md)
- [Full Documentation](Home)

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues) or check the [Troubleshooting Guide](Troubleshooting)
