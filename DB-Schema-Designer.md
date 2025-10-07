# DB Schema Designer

Design database schemas with migrations and relationship analysis.

[![npm version](https://img.shields.io/npm/v/@j0kz/db-schema-mcp)](https://www.npmjs.com/package/@j0kz/db-schema-mcp)
[![Version](https://img.shields.io/badge/version-1.0.35-blue.svg)](https://github.com/j0KZ/mcp-agents/blob/main/CHANGELOG.md)

## Overview

DB Schema Designer helps you design database schemas from plain text requirements, generate migrations, create ER diagrams, optimize indexes, and ensure normalization for PostgreSQL, MySQL, and MongoDB.

## Key Features

- **Schema Design** - Create optimized database structures from requirements
- **Migration Generation** - SQL migrations with up/down scripts
- **ER Diagrams** - Visual schema representation (Mermaid, PlantUML, DBML)
- **Index Optimization** - Automatic index suggestions
- **Normalization** - Ensure 1NF, 2NF, 3NF, BCNF compliance
- **Seed Data** - Generate realistic test data

## Installation

### Quick Install (All Tools)
```bash
npx @j0kz/mcp-agents@latest
```

### Install Only DB Schema Designer
**Claude Code:**
```bash
claude mcp add db-schema "npx @j0kz/db-schema-mcp" --scope user
```

## API Reference

### Tool: `design_schema`

Design a database schema from plain text requirements.

**Parameters:**
- `requirements` (required): Plain text description of data requirements
- `options` (required): Schema design options
  - `database`: `'postgres' | 'mysql' | 'mongodb'`
  - `normalForm`: Target normal form (`'1NF' | '2NF' | '3NF' | 'BCNF'`)
  - `useUUIDs`: Use UUIDs for primary keys
  - `includeTimestamps`: Add created_at/updated_at
  - `includeSoftDeletes`: Add deleted_at column
  - `addIndexes`: Automatically add common indexes
  - `addComments`: Add comments to tables/columns

### Tool: `generate_migration`

Generate database migration files (up/down) from a schema definition.

**Parameters:**
- `schema` (required): Complete database schema object
- `description` (required): Migration description

### Tool: `create_er_diagram`

Create an Entity-Relationship diagram from a schema.

**Parameters:**
- `schema` (required): Complete database schema object
- `options` (optional): Diagram generation options
  - `format`: `'mermaid' | 'plantuml' | 'dbml'`
  - `includeColumns`: Include column details
  - `includeRelationships`: Show relationships
  - `includeIndexes`: Show index information
  - `theme`: Diagram theme

### Tool: `optimize_indexes`

Analyze schema and suggest index optimizations.

**Parameters:**
- `schema` (required): Complete database schema object

### Tool: `normalize_schema`

Suggest schema normalizations to improve data integrity.

**Parameters:**
- `schema` (required): Complete database schema object

### Tool: `generate_seed_data`

Generate realistic seed data for testing.

**Parameters:**
- `schema` (required): Complete database schema object
- `recordsPerTable` (optional): Number of records per table (default: 10)

### Tool: `validate_schema`

Validate schema for errors and best practice violations.

**Parameters:**
- `schema` (required): Complete database schema object

### Tool: `analyze_schema`

Analyze schema complexity and characteristics.

**Parameters:**
- `schema` (required): Complete database schema object

## Supported Databases

### PostgreSQL

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
```

### MySQL

```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;
```

### MongoDB

```javascript
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      required: ["email"],
      properties: {
        email: { type: "string" }
      }
    }
  }
});

db.users.createIndex({ email: 1 }, { unique: true });
```

## Schema Normalization

### 1NF (First Normal Form)
- Atomic values (no arrays/sets)
- Unique column names
- Order doesn't matter

### 2NF (Second Normal Form)
- Must be in 1NF
- No partial dependencies
- All attributes depend on primary key

### 3NF (Third Normal Form)
- Must be in 2NF
- No transitive dependencies
- Non-key attributes depend only on primary key

### BCNF (Boyce-Codd Normal Form)
- Must be in 3NF
- Every determinant is a candidate key

## Related Tools

- [API Designer](API-Designer) - API design
- [Doc Generator](Doc-Generator) - Documentation
- [Architecture Analyzer](Architecture-Analyzer) - System architecture

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues)
