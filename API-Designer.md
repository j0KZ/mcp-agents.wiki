# API Designer

Design REST and GraphQL APIs with OpenAPI generation.

[![npm version](https://img.shields.io/npm/v/@j0kz/api-designer-mcp)](https://www.npmjs.com/package/@j0kz/api-designer-mcp)
[![Version](https://img.shields.io/badge/version-1.0.35-blue.svg)](https://github.com/j0KZ/mcp-agents/blob/main/CHANGELOG.md)

## Overview

API Designer helps you design REST and GraphQL APIs following best practices, generate OpenAPI 3.0 specifications, create API client code, and validate API designs against industry standards.

## Key Features

- **API Design** - Create REST and GraphQL APIs from requirements
- **OpenAPI Generation** - Auto-generate Swagger/OpenAPI specs
- **Best Practices** - RESTful conventions, versioning, error handling
- **Design Review** - Check API consistency and completeness
- **Client Generation** - Generate client code in multiple languages
- **Mock Server** - Create mock servers for testing

## Installation

### Quick Install (All Tools)
```bash
npx @j0kz/mcp-agents@latest
```

### Install Only API Designer
**Claude Code:**
```bash
claude mcp add api-designer "npx @j0kz/api-designer-mcp" --scope user
```

**Cursor/Windsurf:** Add to `mcp_config.json`:
```json
{
  "mcpServers": {
    "api-designer": {
      "command": "npx",
      "args": ["@j0kz/api-designer-mcp"]
    }
  }
}
```

## API Reference

### Tool: `generate_openapi`

Generate OpenAPI 3.0 specification from API configuration.

**Parameters:**
- `config` (required): API design configuration
  - `name`: API name
  - `version`: API version (e.g., "1.0.0")
  - `description`: API description
  - `style`: `'REST' | 'GraphQL' | 'gRPC' | 'WebSocket'`
  - `baseUrl`: Base URL
  - `resources`: Resource names array
  - `auth`: Authentication configuration
  - `conventions`: Naming and versioning conventions
- `endpoints` (optional): Custom REST endpoints

### Tool: `design_rest_api`

Design RESTful API endpoints following best practices.

**Parameters:**
- `resources` (required): Resource names to generate endpoints for
- `config` (required): API configuration

### Tool: `create_graphql_schema`

Create GraphQL schema with types, queries, mutations, and subscriptions.

**Parameters:**
- `config` (required): API configuration
- `customTypes` (optional): Custom GraphQL type definitions

### Tool: `generate_client`

Generate API client code in various languages.

**Parameters:**
- `spec` (required): OpenAPI specification or GraphQL schema
- `options` (required): Client generation options
  - `language`: Target language (TypeScript, Python, Java, etc.)
  - `outputFormat`: HTTP client library
  - `includeTypes`: Include type definitions
  - `includeTests`: Generate test files
  - `asyncStyle`: Async programming style

### Tool: `validate_api`

Validate API design against best practices and standards.

**Parameters:**
- `spec` (required): OpenAPI specification or GraphQL schema

### Tool: `generate_mock_server`

Generate mock server code for testing and development.

**Parameters:**
- `spec` (required): OpenAPI specification
- `config` (optional): Mock server configuration
  - `framework`: Web framework to use
  - `port`: Server port
  - `dataGeneration`: Mock data generation method
  - `includeCORS`: Enable CORS middleware
  - `responseDelay`: Artificial delay

## REST API Design

### Resource-Based Endpoints

```
GET    /users              # List users
POST   /users              # Create user
GET    /users/{id}         # Get user
PUT    /users/{id}         # Update user
DELETE /users/{id}         # Delete user
```

### Nested Resources

```
GET    /users/{id}/posts           # Get user's posts
POST   /users/{id}/posts           # Create post for user
GET    /users/{id}/posts/{postId}  # Get specific post
```

### Best Practices

- Use plural nouns for resources
- Use HTTP methods correctly (GET, POST, PUT, DELETE)
- Version your API (`/v1/users`)
- Use proper status codes
- Implement pagination
- Support filtering and sorting

## GraphQL Schema Design

### Type Definitions

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
}
```

### Queries

```graphql
type Query {
  user(id: ID!): User
  users(limit: Int, offset: Int): [User!]!
  post(id: ID!): Post
}
```

### Mutations

```graphql
type Mutation {
  createUser(input: CreateUserInput!): User!
  updateUser(id: ID!, input: UpdateUserInput!): User!
  deleteUser(id: ID!): Boolean!
}
```

## Related Tools

- [DB Schema Designer](DB-Schema-Designer) - Database design
- [Doc Generator](Doc-Generator) - API documentation
- [Test Generator](Test-Generator) - API tests

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues)
