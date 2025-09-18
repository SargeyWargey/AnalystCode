# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Basic Development
- `npm run compile` - Compile TypeScript to JavaScript
- `npm run watch` - Run both client and extension watch tasks in parallel
- `npm run watch-client` - Watch and compile client code
- `npm run watch-extensions` - Watch and compile built-in extensions

### Testing
- `scripts/test.sh` - Run unit tests (use `--grep <pattern>` to filter)
- `scripts/test-integration.sh` - Run integration tests
- `npm run test-node` - Run Node.js unit tests
- `npm run test-browser` - Run browser unit tests (installs Playwright)
- `npm run smoketest` - Run smoke tests

### Code Quality
- `npm run eslint` - Run ESLint linter
- `npm run valid-layers-check` - Check architectural layer violations
- `npm run hygiene` - Run code hygiene checks

### Running VS Code
- `scripts/code.sh` - Run VS Code from source (development build)
- `scripts/code-web.sh` - Run VS Code in browser mode
- `scripts/code-server.sh` - Run VS Code server

## Architecture Overview

This is the Visual Studio Code (Code - OSS) repository with a layered TypeScript architecture:

### Core Structure
- **src/vs/base/** - Foundation utilities and cross-platform abstractions
- **src/vs/platform/** - Platform services and dependency injection infrastructure
- **src/vs/editor/** - Text editor implementation with language services and editing features
- **src/vs/workbench/** - Main application workbench
  - `workbench/browser/` - Core workbench UI components
  - `workbench/services/` - Service implementations
  - `workbench/contrib/` - Feature contributions (git, debug, search, terminal, etc.)
  - `workbench/api/` - Extension host and VS Code API implementation
- **src/vs/code/** - Electron main process implementation
- **src/vs/server/** - Server implementation

### Built-in Extensions
- **extensions/** - First-party extensions that ship with VS Code
  - Language support (typescript-language-features, html-language-features, etc.)
  - Core features (git, debug-auto-launch, emmet, markdown-language-features)
  - Themes and development tools

### Key Principles
- **Layered architecture** - Dependencies flow from base → platform → editor → workbench
- **Dependency injection** - Services injected through constructor parameters
- **Contribution model** - Features contribute to registries and extension points
- **Cross-platform compatibility** - Platform abstractions separate OS-specific code

## Development Guidelines

### TypeScript Compilation
- **ALWAYS** monitor the `VS Code - Build` watch task for compilation errors
- **NEVER** run tests or scripts if compilation errors exist
- Use tabs for indentation, not spaces
- Follow existing naming conventions (PascalCase for types, camelCase for functions/variables)

### Code Style
- Use "double quotes" for user-facing strings that need localization
- Use 'single quotes' for internal strings
- All user-facing strings must be externalized using `vs/nls` module
- Use arrow functions over anonymous function expressions
- Always use curly braces for loops and conditionals
- Include Microsoft copyright header in all files

### Finding Code
1. Use semantic search for general concepts
2. Use grep for exact strings (error messages, function names)
3. Follow imports to understand dependencies
4. Check test files for usage patterns

### Testing
- Unit tests are in `src/vs/*/test/` folders alongside source code
- Integration tests end with `.integrationTest.ts` or are in `/extensions/`
- Use existing test patterns and describe/test structure consistently