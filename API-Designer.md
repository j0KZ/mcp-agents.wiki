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
claude mcp add api-designer "npx @j0kz/api-designer-mcp@latest" --scope user
```

**Cursor/Windsurf:** Add to `mcp_config.json`:
```json
{
  "mcpServers": {
    "api-designer": {
      "command": "npx",
      "args": ["-y", "@j0kz/api-designer-mcp@latest"]
    }
  }
}
```

## Usage Examples

### Design a REST API

```
You: "Design a REST API for a blog with users, posts, and comments"
AI: *Creates OpenAPI spec* Generated complete API with endpoints:
    - GET/POST /users, GET/PUT/DELETE /users/{id}
    - GET/POST /posts, GET/PUT/DELETE /posts/{id}
    - GET/POST /posts/{postId}/comments...
```

### Generate Client Code

```
You: "Generate TypeScript client for this API"
AI: Created TypeScript SDK with full type definitions, axios integration,
    error handling, and async/await support...
```

### Create GraphQL Schema

```
You: "Design a GraphQL schema for an e-commerce platform"
AI: Generated schema with: Product, Category, Order, User types,
    queries, mutations, and subscriptions...
```

### Validate API Design

```
You: "Check if this API follows REST best practices"
AI: Found 3 issues: Missing versioning, inconsistent naming (camelCase vs
    snake_case), pagination not implemented...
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

## Best Practices

### 1. Version Your API

```
Always include versioning:
"/v1/users" or via headers "Accept: application/vnd.api.v1+json"
```

### 2. Use Proper HTTP Methods

```
GET - Read data
POST - Create new resource
PUT - Update entire resource
PATCH - Update partial resource
DELETE - Remove resource
```

### 3. Implement Pagination

```
GET /users?page=1&limit=20
GET /users?offset=0&limit=20
GET /users?cursor=abc123
```

### 4. Document Everything

```
Use OpenAPI 3.0 for complete API documentation
Include request/response examples
Document error responses
```

## Troubleshooting

### Generated API not RESTful

- Verify resource names are plural nouns
- Check HTTP methods match CRUD operations
- Ensure proper use of nested resources

### Client code doesn't compile

- Verify OpenAPI spec is valid
- Check target language compatibility
- Ensure all types are defined

### Mock server not working

- Check port is not already in use
- Verify spec format is correct
- Ensure framework dependencies are installed

## Related Tools

- [DB Schema Designer](DB-Schema-Designer) - Database design
- [Doc Generator](Doc-Generator) - API documentation
- [Test Generator](Test-Generator) - API tests
- [Smart Reviewer](Smart-Reviewer) - Code quality

## See Also

- [Quick Start Guide](Quick-Start)
- [Orchestrator](Orchestrator)
- [Usage Guide](https://github.com/j0KZ/mcp-agents/blob/main/USAGE_GUIDE.md)
- [Full Documentation](Home)

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues) or check the [Troubleshooting Guide](Troubleshooting)
