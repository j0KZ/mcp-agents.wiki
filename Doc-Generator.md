# Doc Generator

Auto-generate JSDoc, README, and API documentation from code.

[![npm version](https://img.shields.io/npm/v/@j0kz/doc-generator-mcp)](https://www.npmjs.com/package/@j0kz/doc-generator-mcp)

## Overview

Doc Generator automatically creates comprehensive documentation from your code, including JSDoc comments, README files, API documentation, and changelogs from git history.

**Key Features:**
- JSDoc generation - Complete function and class documentation
- README creation - Professional project documentation
- API docs - Comprehensive API reference from code
- Changelog generation - From git commit history
- Full suite - Generate all docs at once

---

## 💡 How to Use

Just ask naturally in your editor - works in **English and Spanish**:

### Generate JSDoc Comments (English / Español)
```
"Add JSDoc comments to all functions in auth.ts"
"Agregar comentarios JSDoc a todas las funciones en auth.ts"
```

### What You Get
```typescript
✓ JSDoc Comments Generated:

/**
 * Authenticate user with email and password
 * @param {string} email - User email address
 * @param {string} password - Plain text password
 * @returns {Promise<User>} Authenticated user object
 * @throws {AuthError} If credentials are invalid
 * @throws {NetworkError} If database connection fails
 * @example
 * const user = await authenticateUser('user@example.com', 'password123');
 */
async function authenticateUser(email: string, password: string): Promise<User> {
  // ... implementation
}

/**
 * Generate JWT token for authenticated user
 * @param {User} user - Authenticated user object
 * @param {TokenOptions} options - Token configuration options
 * @returns {string} Signed JWT token
 * @todo Add token refresh logic
 */
function generateToken(user: User, options: TokenOptions): string {
  // ... implementation
}

📝 Generated JSDoc for 12 functions, 3 classes
✅ All parameters documented
✅ Return types specified
✅ Error cases documented
```

### Create README (English / Español)
```
"Generate README for this project"
"Generar README para este proyecto"
```

### What You Get
```markdown
✓ README.md Generated:

# Project Name
Professional README with complete sections

## Installation
```bash
npm install project-name
```

## Usage
```javascript
import { function } from 'project-name';
```

## API Reference

### `authenticateUser(email, password)`
Authenticate user with email and password...

## Features
- Feature 1
- Feature 2
- Feature 3

## Contributing
Guidelines for contributors...

## License
MIT License

---

✅ Sections: Installation, Usage, API, Features, Contributing
📊 Table of Contents included
🏷️  Badges added
📚 Examples included
```

### Generate API Documentation (English / Español)
```
"Create API docs from all TypeScript files in src/"
"Crear documentación API de todos los archivos TypeScript en src/"
```

### What You Get
```markdown
✓ API Documentation Generated:

# API Reference

## Authentication

### `authenticateUser(email, password)`
Authenticate user with email and password.

**Parameters:**
- `email` (string) - User email address
- `password` (string) - Plain text password

**Returns:** `Promise<User>` - Authenticated user object

**Throws:**
- `AuthError` - If credentials are invalid
- `NetworkError` - If database connection fails

---

## User Management

### `createUser(data)`
Create a new user account...

---

📚 Documented 47 functions across 12 modules
✅ All exports documented
✅ Type definitions included
✅ Examples for each API
```

### Create Changelog from Git (English / Español)
```
"Generate changelog from v1.0.0 to v1.1.0"
"Generar changelog desde v1.0.0 hasta v1.1.0"
```

### What You Get
```markdown
✓ Changelog Generated:

# Changelog

## [1.1.0] - 2025-10-09

### Features ✨
- Add user authentication system (#42)
- Implement password reset flow (#45)
- Add email verification (#47)

### Bug Fixes 🐛
- Fix login timeout issue (#43)
- Resolve session handling bug (#46)

### Performance Improvements ⚡
- Optimize database queries (20% faster) (#44)
- Cache user sessions (#48)

### Documentation 📝
- Update API documentation (#49)

---

📊 Total: 5 features, 2 bug fixes, 2 performance improvements
👥 Contributors: 3 developers
📅 32 commits between versions
```

---

## 🔧 Available Tools

### `generate_jsdoc`
Generate JSDoc comments for TypeScript/JavaScript file.

**Parameters:**
- `filePath` (required) - Path to source file
- `config.style` (optional) - `'standard'` | `'google'` | `'typescript'`
- `config.inferTypes` (optional) - Infer types from TypeScript
- `config.includePrivate` (optional) - Include private members
- `config.addTodoTags` (optional) - Add @todo tags for missing docs

### `generate_readme`
Generate comprehensive README.md from project.

**Parameters:**
- `projectPath` (required) - Path to project root
- `config` (optional) - README configuration
  - `projectName` - Project name
  - `includeTOC` - Include table of contents
  - `includeInstallation` - Include installation section
  - `includeAPI` - Include API reference
  - `includeBadges` - Include badges

### `generate_api_docs`
Generate API documentation from source files.

**Parameters:**
- `projectPath` (required) - Path to project source directory
- `config` (optional) - API documentation configuration
  - `includeTOC` - Include table of contents
  - `sortAlphabetically` - Sort members alphabetically
  - `includeTypes` - Include type definitions
  - `includeSourceLinks` - Include source code links

### `generate_changelog`
Generate changelog from git commit history.

**Parameters:**
- `projectPath` (required) - Path to git repository
- `config` (optional) - Changelog configuration
  - `fromTag` - Starting version tag
  - `toTag` - Ending version tag
  - `conventionalCommits` - Parse conventional commit format
  - `groupByType` - Group by type (feat, fix, etc.)
  - `includeAuthors` - Include commit authors

### `generate_full_docs`
Generate complete documentation suite.

**Parameters:**
- `projectPath` (required) - Path to project root
- `sourceFiles` (optional) - Array of source files for JSDoc
- `config` (optional) - Combined configuration for all doc types

---

## 💡 Best Practices

### Document Public APIs
```
"Add JSDoc comments to all exported functions"
"Agregar comentarios JSDoc a todas las funciones exportadas"
```

### Keep README Updated
```
"Update README with new features"
"Actualizar README con nuevas características"
```

### Maintain Changelog
```
"Create changelog for each release"
"Crear changelog para cada versión"
```

---

## 🔗 Related Tools

Combine with other tools for powerful workflows:

- **[API Designer](API-Designer)** - Design API, then generate documentation
- **[Test Generator](Test-Generator)** - Generate tests and documentation together
- **[Smart Reviewer](Smart-Reviewer)** - Review code, then add missing docs

---

## 📚 Learn More

- [Quick Start Guide](Quick-Start) - Get started in 5 minutes
- [Troubleshooting](Troubleshooting) - Common issues
- [Full Documentation](Home) - All tools

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues) | [View documentation](Home)
