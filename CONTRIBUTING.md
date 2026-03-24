# Contributing to FasterClaw

Thank you for your interest in contributing to FasterClaw! This document provides guidelines and instructions for contributing to this project.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Development Setup](#development-setup)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Submitting Changes](#submitting-changes)
- [Recognition](#recognition)

## Code of Conduct

This project adheres to a Code of Conduct that all contributors are expected to follow. By participating, you are expected to:

- Be respectful and inclusive in all interactions
- Welcome newcomers and help them get started
- Focus on constructive feedback and collaboration
- Respect differing viewpoints and experiences

## Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/FasterClaw.git
   cd FasterClaw
   ```
3. **Set up the development environment** (see [Development Setup](#development-setup))
4. **Create a new branch** for your changes:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## How to Contribute

### Reporting Bugs

Before creating a bug report:

1. Check the [existing issues](../../issues) to avoid duplicates
2. Update to the latest version to see if the issue is already resolved
3. Collect information about the bug (steps to reproduce, expected vs actual behavior)

When submitting a bug report, include:

- Clear, descriptive title
- Steps to reproduce the issue
- Expected behavior
- Actual behavior
- Environment details (OS, version, etc.)
- Any error messages or logs

### Suggesting Enhancements

Enhancement suggestions are welcome! Please provide:

- Clear description of the proposed feature
- Use cases and benefits
- Possible implementation approach (if you have ideas)
- Willingness to contribute the implementation

### Pull Requests

1. Fork the repository and create your branch from `main`
2. Make your changes following our [coding standards](#coding-standards)
3. Add or update tests as necessary
4. Update documentation if needed
5. Ensure all tests pass
6. Submit a pull request with a clear description

## Development Setup

### Prerequisites

- Node.js 16 or higher
- npm or yarn package manager
- Git

### Installation

```bash
# Clone the repository
git clone https://github.com/Scottcjn/FasterClaw.git
cd FasterClaw

# Install dependencies
npm install

# Build the project
npm run build

# Run in development mode
npm run dev
```

## Coding Standards

### JavaScript/TypeScript Code Style

- Use TypeScript for all new code
- Follow ESLint configuration provided in the project
- Use meaningful variable and function names
- Keep functions focused and concise
- Add JSDoc comments to all public functions

Example:
```typescript
/**
 * Optimizes claw retrieval speed based on input parameters.
 * 
 * @param input - The input configuration object
 * @param options - Optional optimization settings
 * @returns Optimized retrieval result
 */
async function optimizeRetrieval(
  input: RetrievalInput,
  options?: OptimizationOptions
): Promise<RetrievalResult> {
  // Implementation here
}
```

### Code Organization

- Keep related functionality in the same module
- Separate concerns (API logic, business logic, utilities)
- Use consistent file naming conventions
- Avoid circular dependencies

### Documentation

- Update README.md if adding new features
- Add JSDoc comments to new functions and classes
- Include code examples for complex features
- Keep comments current with code changes

## Testing

### Running Tests

```bash
# Run all tests
npm test

# Run with coverage report
npm run test:coverage

# Run tests in watch mode
npm run test:watch
```

### Writing Tests

- Add tests for new functionality
- Test edge cases and error conditions
- Use descriptive test names
- Keep tests independent and isolated

Example:
```typescript
describe('optimizeRetrieval', () => {
  it('should return cached result for repeated calls', async () => {
    const input = { query: 'test', limit: 10 };
    const result1 = await optimizeRetrieval(input);
    const result2 = await optimizeRetrieval(input);
    expect(result1).toEqual(result2);
  });
});
```

## Submitting Changes

### Commit Messages

Use clear, descriptive commit messages:

- Use present tense ("Add feature" not "Added feature")
- Use imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit first line to 72 characters
- Reference issues and pull requests where appropriate

Examples:
```
Add caching layer for retrieval operations

Implement LRU cache for optimizeRetrieval function to
reduce redundant API calls. Includes tests and benchmarks.

Fixes #123
```

### Pull Request Process

1. Update your fork to the latest `main` branch
2. Push your branch to your fork
3. Open a Pull Request against the main repository
4. Fill out the PR template with:
   - Description of changes
   - Motivation and context
   - Testing performed
   - Screenshots (if applicable)
5. Wait for review and address feedback
6. Once approved, your PR will be merged

### Before Submitting

- [ ] Code follows the style guidelines
- [ ] Tests pass locally
- [ ] Documentation is updated
- [ ] Commit messages are clear
- [ ] PR description explains the changes

## Recognition

Contributors will be recognized in our README.md file and release notes. Significant contributions may be invited to become maintainers.

Thank you for contributing to FasterClaw!
