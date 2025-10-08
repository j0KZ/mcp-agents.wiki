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
claude mcp add db-schema "npx @j0kz/db-schema-mcp@latest" --scope user
```

**Cursor/Windsurf:** Add to `mcp_config.json`:
```json
{
  "mcpServers": {
    "db-schema": {
      "command": "npx",
      "args": ["-y", "@j0kz/db-schema-mcp@latest"]
    }
  }
}
```

## Usage Examples

### Design Schema from Requirements

```
You: "Design a database schema for a blog with users, posts, comments, and tags"
AI: Created PostgreSQL schema with:
    - users table (id, email, password_hash, created_at)
    - posts table (id, user_id, title, content, published_at)
    - comments table (id, post_id, user_id, content)
    - tags table with many-to-many relationship...
```

### Generate Migration Files

```
You: "Generate migration for this schema"
AI: Created up/down migrations:
    - 001_create_users.sql
    - 002_create_posts.sql
    - 003_add_indexes.sql...
```

### Create ER Diagram

```
You: "Generate ER diagram in Mermaid format"
AI: [Shows Mermaid diagram] Users --< Posts --< Comments,
    Posts >--< Tags (many-to-many)...
```

### Optimize Indexes

```
You: "What indexes should I add?"
AI: Recommended indexes:
    - posts(user_id) - foreign key
    - posts(published_at) - frequently filtered
    - users(email) - unique + lookups...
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

## Best Practices

### 1. Start with Normalization

```
Always design to at least 3NF:
"Design schema in 3NF for a customer orders system"
```

### 2. Use Proper Data Types

```
- Use TIMESTAMP for dates
- Use VARCHAR with appropriate limits
- Use ENUM for fixed value sets
- Use UUID for distributed systems
```

### 3. Add Indexes Strategically

```
Index foreign keys, frequently queried columns:
"Optimize indexes for this schema"
```

### 4. Include Audit Columns

```
Always add: created_at, updated_at, deleted_at (soft deletes)
```

### 5. Document Relationships

```
Use ER diagrams to visualize:
"Create ER diagram showing all relationships"
```

## Common Use Cases

### E-commerce Schema

```
Design schema with: products, categories, orders, customers,
inventory, payments, shipping
```

### SaaS Multi-Tenant

```
Design schema with tenant isolation:
- Shared schema with tenant_id
- Separate schemas per tenant
- Separate databases per tenant
```

### Social Media Platform

```
Design schema with: users, posts, comments, likes, follows,
messages, notifications
```

## Troubleshooting

### Schema not normalized

- Run `normalize_schema` tool
- Check for repeating groups
- Verify no partial dependencies
- Ensure no transitive dependencies

### Poor query performance

- Add indexes on foreign keys
- Index frequently filtered columns
- Consider denormalization for read-heavy tables
- Use `optimize_indexes` tool

### Migration errors

- Check foreign key constraints
- Verify data type compatibility
- Ensure proper column order
- Test migrations on dev environment first

### ER diagram too complex

- Focus on specific subsystems
- Group related tables
- Use simplified notation
- Generate multiple diagrams for different views

## Related Tools

- [API Designer](API-Designer) - API design
- [Doc Generator](Doc-Generator) - Documentation
- [Architecture Analyzer](Architecture-Analyzer) - System architecture
- [Smart Reviewer](Smart-Reviewer) - Code quality

## See Also

- [Quick Start Guide](Quick-Start)
- [Orchestrator](Orchestrator)
- [Usage Guide](https://github.com/j0KZ/mcp-agents/blob/main/USAGE_GUIDE.md)
- [Full Documentation](Home)

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues) or check the [Troubleshooting Guide](Troubleshooting)
