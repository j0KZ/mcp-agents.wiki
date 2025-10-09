# DB Schema Designer

Design database schemas with migrations and relationship analysis.

[![npm version](https://img.shields.io/npm/v/@j0kz/db-schema-mcp)](https://www.npmjs.com/package/@j0kz/db-schema-mcp)

## Overview

DB Schema Designer helps you design database schemas from plain text requirements, generate migrations, create ER diagrams, optimize indexes, and ensure normalization.

**Key Features:**
- Schema design - Create optimized database structures from requirements
- Migration generation - SQL migrations with up/down scripts
- ER diagrams - Visual schema representation (Mermaid, PlantUML, DBML)
- Index optimization - Automatic index suggestions
- Normalization - Ensure 1NF, 2NF, 3NF, BCNF compliance

---

## 💡 How to Use

Just ask naturally in your editor - works in **English and Spanish**:

### Design Schema from Requirements (English / Español)
```
"Design a database schema for a blog with users, posts, comments, and tags"
"Diseñar un esquema de base de datos para un blog con usuarios, posts, comentarios y etiquetas"
```

### What You Get
```sql
✓ PostgreSQL Schema Generated:

-- Users table
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  username VARCHAR(50) UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Posts table
CREATE TABLE posts (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  content TEXT NOT NULL,
  published_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Comments table
CREATE TABLE comments (
  id SERIAL PRIMARY KEY,
  post_id INTEGER REFERENCES posts(id) ON DELETE CASCADE,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
  content TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Tags table (many-to-many with posts)
CREATE TABLE tags (
  id SERIAL PRIMARY KEY,
  name VARCHAR(50) UNIQUE NOT NULL
);

CREATE TABLE post_tags (
  post_id INTEGER REFERENCES posts(id) ON DELETE CASCADE,
  tag_id INTEGER REFERENCES tags(id) ON DELETE CASCADE,
  PRIMARY KEY (post_id, tag_id)
);

-- Indexes
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_posts_published_at ON posts(published_at);
CREATE INDEX idx_comments_post_id ON comments(post_id);

✅ Schema in 3NF
📊 5 tables, 8 indexes, 4 relationships
```

### Generate Migration Files (English / Español)
```
"Generate migration for this schema"
"Generar migración para este esquema"
```

### What You Get
```sql
✓ Migration Files Generated:

-- 001_create_users.up.sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 001_create_users.down.sql
DROP TABLE IF EXISTS users;

-- 002_create_posts.up.sql
CREATE TABLE posts (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  title VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 002_create_posts.down.sql
DROP TABLE IF EXISTS posts;

📦 Generated 5 migration pairs (up/down)
✅ Safe rollback enabled
```

### Create ER Diagram (English / Español)
```
"Generate ER diagram in Mermaid format"
"Generar diagrama ER en formato Mermaid"
```

### What You Get
```mermaid
erDiagram
    users ||--o{ posts : creates
    users ||--o{ comments : writes
    posts ||--o{ comments : has
    posts }o--o{ tags : tagged_with

    users {
        int id PK
        string email UK
        string username UK
        timestamp created_at
    }

    posts {
        int id PK
        int user_id FK
        string title
        text content
        timestamp published_at
    }

    comments {
        int id PK
        int post_id FK
        int user_id FK
        text content
    }

    tags {
        int id PK
        string name UK
    }
```

### Optimize Indexes (English / Español)
```
"What indexes should I add to this schema?"
"¿Qué índices debería agregar a este esquema?"
```

### What You Get
```typescript
💡 Index Optimization Suggestions:

🔴 High Priority (Add Immediately):
  1. posts(user_id) - Foreign Key Index
     Impact: 10x faster user post queries

  2. users(email) - Unique + Lookup Index
     Impact: Login queries 50x faster

🟡 Medium Priority (Consider Adding):
  3. posts(published_at, user_id) - Compound Index
     Impact: 5x faster "recent posts by user" queries

  4. comments(created_at) - Time-based queries
     Impact: Faster pagination and sorting

🟢 Nice to Have:
  5. posts(title) - Full-text search
     Use: CREATE INDEX idx_posts_title_fts
          ON posts USING gin(to_tsvector('english', title));

📊 Estimated Performance Gain: 15x average query speedup
```

---

## 🔧 Available Tools

### `design_schema`
Design a database schema from plain text requirements.

**Parameters:**
- `requirements` (required) - Plain text description
- `options` (required) - Schema design options
  - `database` - `'postgres'` | `'mysql'` | `'mongodb'`
  - `normalForm` - `'1NF'` | `'2NF'` | `'3NF'` | `'BCNF'`
  - `useUUIDs` - Use UUIDs for primary keys
  - `includeTimestamps` - Add created_at/updated_at
  - `addIndexes` - Auto-add common indexes

### `generate_migration`
Generate database migration files (up/down).

**Parameters:**
- `schema` (required) - Complete database schema object
- `description` (required) - Migration description

### `create_er_diagram`
Create Entity-Relationship diagram from schema.

**Parameters:**
- `schema` (required) - Complete database schema object
- `options` (optional) - Diagram generation options
  - `format` - `'mermaid'` | `'plantuml'` | `'dbml'`
  - `includeColumns` - Include column details

### `optimize_indexes`
Analyze schema and suggest index optimizations.

**Parameters:**
- `schema` (required) - Complete database schema object

### `normalize_schema`
Suggest schema normalizations.

**Parameters:**
- `schema` (required) - Complete database schema object

### `generate_seed_data`
Generate realistic seed data for testing.

**Parameters:**
- `schema` (required) - Complete database schema object
- `recordsPerTable` (optional) - Records per table (default: 10)

### `validate_schema`
Validate schema for errors and best practices.

**Parameters:**
- `schema` (required) - Complete database schema object

### `analyze_schema`
Analyze schema complexity and characteristics.

**Parameters:**
- `schema` (required) - Complete database schema object

---

## 💡 Best Practices

### Start with Normalization
```
"Design schema in 3NF for a customer orders system"
"Diseñar esquema en 3NF para un sistema de pedidos de clientes"
```

### Add Indexes Strategically
```
"Optimize indexes for this schema"
"Optimizar índices para este esquema"
```

### Include Audit Columns
```
"Always add created_at, updated_at, and deleted_at"
"Siempre agregar created_at, updated_at y deleted_at"
```

---

## 🔗 Related Tools

Combine with other tools for powerful workflows:

- **[API Designer](API-Designer)** - Design API matching database schema
- **[Doc Generator](Doc-Generator)** - Document database architecture
- **[Architecture Analyzer](Architecture-Analyzer)** - Analyze data layer architecture

---

## 📚 Learn More

- [Quick Start Guide](Quick-Start) - Get started in 5 minutes
- [Troubleshooting](Troubleshooting) - Common issues
- [Full Documentation](Home) - All tools

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues) | [View documentation](Home)
