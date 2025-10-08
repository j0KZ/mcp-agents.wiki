# Test Generator

Generate comprehensive test suites with edge cases and mocks.

[![npm version](https://img.shields.io/npm/v/@j0kz/test-generator-mcp)](https://www.npmjs.com/package/@j0kz/test-generator-mcp)
[![Version](https://img.shields.io/badge/version-1.0.35-blue.svg)](https://github.com/j0KZ/mcp-agents/blob/main/CHANGELOG.md)

## Overview

Test Generator is an intelligent test suite generation tool that automatically creates comprehensive test files with edge cases, error handling, mocks, and high coverage. It supports Jest, Vitest, Mocha, and AVA frameworks.

## Key Features

- **Smart Test Generation** - Creates complete test suites automatically
- **Edge Case Detection** - Finds boundary conditions you might miss
- **Mock Generation** - Auto-creates mocks for dependencies
- **Coverage Optimization** - Targets high coverage with minimal tests
- **Multiple Frameworks** - Jest, Vitest, Mocha, AVA support
- **TypeScript Support** - Full TypeScript type coverage

## Installation

### Quick Install (All Tools)

```bash
npx @j0kz/mcp-agents@latest
```

### Install Only Test Generator

**Claude Code:**
```bash
claude mcp add test-generator "npx @j0kz/test-generator-mcp@latest" --scope user
```

**Cursor/Windsurf:** Add to `mcp_config.json`:
```json
{
  "mcpServers": {
    "test-generator": {
      "command": "npx",
      "args": ["-y", "@j0kz/test-generator-mcp@latest"]
    }
  }
}
```

## Usage Examples

### Generate Tests for a Function

```
You: "Generate tests for calculatePrice function"
AI: *Creates test file* Generated 15 tests covering: happy path, edge cases
    (negative prices, zero), error handling, boundary conditions...
```

### Generate Tests for a Class

```
You: "Add tests for the UserService class"
AI: Created UserService.test.js with: 8 unit tests, 4 integration tests,
    mocked dependencies, 95% coverage...
```

### Find Missing Test Cases

```
You: "What test cases am I missing for login.js?"
AI: Missing: Invalid email format, expired tokens, rate limiting,
    concurrent sessions, SQL injection attempts...
```

### Batch Generate Tests

```
You: "Generate tests for all files in src/services/"
AI: Generated test suites for 12 files. Total: 87 tests, estimated
    coverage: 92%...
```

## API Reference

### Tool: `generate_tests`

Generate comprehensive test suite for a source file with edge cases and error handling.

**Parameters:**
- `sourceFile` (required): Path to the source file to generate tests for
- `config` (optional): Test generation configuration
  - `framework`: `'jest' | 'mocha' | 'vitest' | 'ava'` (default: `'jest'`)
  - `coverage`: Target coverage percentage (default: `90`)
  - `includeEdgeCases`: Include edge case tests (default: `true`)
  - `includeErrorCases`: Include error handling tests (default: `true`)

**Example:**
```typescript
{
  "sourceFile": "src/utils/calculator.ts",
  "config": {
    "framework": "jest",
    "coverage": 95,
    "includeEdgeCases": true,
    "includeErrorCases": true
  }
}
```

**Returns:**
```typescript
{
  "success": true,
  "testCode": "import { describe, it, expect } from '@jest/globals';\n...",
  "testCount": 15,
  "estimatedCoverage": 95,
  "testCases": [
    "should calculate price correctly",
    "should handle zero price",
    "should throw error for negative prices",
    "should handle null input"
  ]
}
```

### Tool: `write_test_file`

Generate tests and write directly to a test file.

**Parameters:**
- `sourceFile` (required): Path to the source file
- `testFile` (optional): Path where test file should be written (auto-generated if not provided)
- `config` (optional): Test generation configuration (same as `generate_tests`)

**Example:**
```typescript
{
  "sourceFile": "src/auth.ts",
  "testFile": "tests/auth.test.ts",
  "config": {
    "framework": "vitest",
    "coverage": 90
  }
}
```

**Returns:**
```typescript
{
  "success": true,
  "testFilePath": "tests/auth.test.ts",
  "testCount": 12,
  "message": "Test file created successfully with 12 test cases"
}
```

### Tool: `batch_generate`

Generate tests for multiple files at once.

**Parameters:**
- `sourceFiles` (required): Array of source file paths
- `config` (optional): Test generation configuration (same as `generate_tests`)

**Example:**
```typescript
{
  "sourceFiles": [
    "src/auth.ts",
    "src/user.ts",
    "src/database.ts"
  ],
  "config": {
    "framework": "jest",
    "coverage": 90
  }
}
```

**Returns:**
```typescript
{
  "success": true,
  "results": [
    {
      "sourceFile": "src/auth.ts",
      "testFile": "src/auth.test.ts",
      "testCount": 12,
      "estimatedCoverage": 92
    },
    {
      "sourceFile": "src/user.ts",
      "testFile": "src/user.test.ts",
      "testCount": 8,
      "estimatedCoverage": 95
    }
  ],
  "summary": {
    "totalTests": 35,
    "averageCoverage": 93,
    "filesProcessed": 3
  }
}
```

## Supported Test Frameworks

### Jest (Default)

```javascript
import { describe, it, expect } from '@jest/globals';

describe('UserService', () => {
  it('should create user successfully', () => {
    const service = new UserService();
    const result = service.createUser({ name: 'John' });
    expect(result).toBeDefined();
  });
});
```

### Vitest

```javascript
import { describe, it, expect } from 'vitest';

describe('UserService', () => {
  it('should create user successfully', () => {
    const service = new UserService();
    const result = service.createUser({ name: 'John' });
    expect(result).toBeDefined();
  });
});
```

### Mocha

```javascript
const { expect } = require('chai');

describe('UserService', function() {
  it('should create user successfully', function() {
    const service = new UserService();
    const result = service.createUser({ name: 'John' });
    expect(result).to.exist;
  });
});
```

### AVA

```javascript
import test from 'ava';

test('UserService should create user successfully', t => {
  const service = new UserService();
  const result = service.createUser({ name: 'John' });
  t.truthy(result);
});
```

## Test Generation Features

### Automatic Edge Cases

Test Generator automatically identifies edge cases:

- **Null/undefined inputs**
- **Empty strings/arrays/objects**
- **Boundary values** (min/max, zero, negative)
- **Invalid types**
- **Large inputs** (performance testing)

### Error Handling Tests

Generates tests for:

- **Expected errors** (validation failures)
- **Unexpected errors** (network failures, timeouts)
- **Error messages** (correct error text)
- **Error types** (correct exception types)

### Mock Generation

Automatically creates mocks for:

- **Database connections**
- **HTTP requests** (fetch, axios)
- **File system operations**
- **External APIs**
- **Dependencies** (imported modules)

### Coverage Optimization

Targets specific coverage goals:

- **Branch coverage** - Tests all if/else paths
- **Statement coverage** - Executes all statements
- **Function coverage** - Calls all functions
- **Line coverage** - Executes all lines

## Configuration Options

### Framework Selection

Choose your preferred testing framework:

```typescript
{
  "framework": "jest" | "vitest" | "mocha" | "ava"
}
```

### Coverage Target

Set target coverage percentage:

```typescript
{
  "coverage": 90  // Generates tests to achieve ~90% coverage
}
```

### Edge Cases

Include/exclude edge case tests:

```typescript
{
  "includeEdgeCases": true  // Generates boundary condition tests
}
```

### Error Cases

Include/exclude error handling tests:

```typescript
{
  "includeErrorCases": true  // Generates exception tests
}
```

## Best Practices

### 1. Generate Tests Early

```
Generate tests when writing new features:
"Generate tests for this new authentication function"
```

### 2. Review Generated Tests

Always review generated tests:
- Verify test logic is correct
- Ensure mocks are appropriate
- Add domain-specific test cases

### 3. Maintain High Coverage

```
Target 80-90% coverage for production code:
"Generate tests with 90% coverage for src/core/"
```

### 4. Use Batch Generation

```
Generate tests for entire modules:
"Batch generate tests for all files in src/services/"
```

### 5. Combine with Code Review

```
1. Use smart-reviewer to analyze code
2. Generate tests for uncovered areas
3. Re-review to verify improvement
```

## Common Use Cases

### Unit Testing

```
Generate unit tests for pure functions:
"Generate unit tests for the calculator utility functions"
```

### Integration Testing

```
Generate integration tests for services:
"Create integration tests for UserService with database mocks"
```

### API Testing

```
Generate API endpoint tests:
"Generate tests for the /api/users endpoint with all HTTP methods"
```

### Component Testing

```
Generate React component tests:
"Create tests for the LoginForm component with user interactions"
```

## Advanced Features

### Parametrized Tests

Generates data-driven tests:

```javascript
describe.each([
  [1, 2, 3],
  [10, 20, 30],
  [-5, 5, 0]
])('add(%i, %i)', (a, b, expected) => {
  it(`should return ${expected}`, () => {
    expect(add(a, b)).toBe(expected);
  });
});
```

### Async Testing

Handles async/await and promises:

```javascript
it('should fetch user data', async () => {
  const user = await fetchUser(1);
  expect(user).toBeDefined();
  expect(user.id).toBe(1);
});
```

### Snapshot Testing

Generates snapshot tests for complex objects:

```javascript
it('should render correctly', () => {
  const result = generateReport(data);
  expect(result).toMatchSnapshot();
});
```

### Performance Testing

Creates performance benchmarks:

```javascript
it('should process large dataset efficiently', () => {
  const start = Date.now();
  processData(largeDataset);
  const duration = Date.now() - start;
  expect(duration).toBeLessThan(1000);
});
```

## Integration with Other Tools

### With Smart Reviewer

```
1. Review code to identify untested functions
2. Generate tests for those functions
3. Re-review to verify coverage improvement
```

### With Refactor Assistant

```
1. Refactor code to improve testability
2. Generate tests for refactored code
3. Verify behavior hasn't changed
```

### With Doc Generator

```
1. Generate tests to understand API
2. Use doc-generator to create API documentation
3. Keep tests and docs in sync
```

## Error Handling

Test Generator handles errors gracefully:

- **File not found**: Returns clear error message
- **Parse errors**: Reports syntax issues in source file
- **Unsupported syntax**: Skips complex patterns with warning
- **Large files**: Automatically chunks files over 100KB

## Performance Tips

1. **Use batch generation** for multiple files
2. **Target realistic coverage** (80-90% is ideal)
3. **Generate tests incrementally** as you code
4. **Review and refine** generated tests

## Troubleshooting

### Generated tests don't compile

- Verify source file syntax is valid
- Check import paths are correct
- Ensure framework is properly installed

### Tests fail when run

- Review test assertions
- Verify mocks are configured correctly
- Check async/await handling

### Coverage is lower than expected

- Increase coverage target
- Enable includeEdgeCases
- Enable includeErrorCases
- Review uncovered branches manually

### Too many redundant tests

- Lower coverage target
- Disable edge case generation
- Manually remove duplicates

## Related Tools

- [Smart Reviewer](Smart-Reviewer) - Code quality analysis
- [Doc Generator](Doc-Generator) - API documentation
- [Refactor Assistant](Refactor-Assistant) - Code refactoring
- [Security Scanner](Security-Scanner) - Security testing

## See Also

- [Quick Start Guide](Quick-Start)
- [Orchestrator](Orchestrator)
- [Usage Guide](https://github.com/j0KZ/mcp-agents/blob/main/USAGE_GUIDE.md)
- [Full Documentation](Home)

---

**Need help?** [Open an issue](https://github.com/j0KZ/mcp-agents/issues) or check the [Troubleshooting Guide](Troubleshooting)
