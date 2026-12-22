# Development Guidelines

This document contains critical information about working with this codebase. Follow these guidelines precisely.

## Core Development Rules

- **Package Management**: ONLY use npm, NEVER yarn or pnpm; Installation: `npm install package`; Dev dependencies: `npm install -D package`; Running scripts: `npm run <script>` (e.g. `npm run test`); Running binaries: `npx tool`; Upgrading: `npm update package`; Commit `package-lock.json`; FORBIDDEN: `yarn add`, `pnpm add`, global installs (`-g`), pinning to `@latest` in `package.json`
- **Code Quality**: `strict: true` in `tsconfig.json` — non-negotiable; Type annotations required for all public APIs; rely on inference internally; NEVER use `any` — use `unknown` plus narrowing, or a precise type; Explicit return types on all exported functions; Public APIs must have TSDoc comments; Functions must be focused and small; Follow existing patterns exactly; Line length: 100 chars maximum
- **Testing Requirements**: Framework: `npx vitest`; Async testing: native `async`/`await`; Coverage: test edge cases and errors; New features require tests; Bug fixes require regression tests; Co-locate tests as `*.test.ts` beside source, or under `__tests__/`
- **Code Style**: camelCase for functions/variables; PascalCase for classes, interfaces, type aliases, enums, and components; PascalCase for enum values; camelCase for property names and local variables; No `I` prefix on interface names; No `_` prefix on private properties; Use whole words in names when possible; UPPER_SNAKE_CASE for constants; Document with TSDoc; Use template literals for string formatting; Prefer `const`; use `let` only when reassigned; never `var`

- For commits fixing bugs or adding features based on user reports add:

  ```bash
  git commit --trailer "Reported-by:<name>"
  ```

  Where `<name>` is the name of the user.

- For commits related to a Github issue, add
  ```bash
  git commit --trailer "Github-Issue:#<number>"
  ```
- NEVER ever mention a `co-authored-by` or similar aspects. In particular, never
  mention the tool used to create the commit message or PR.

## Development Philosophy

- **Simplicity**: Write simple, straightforward code
- **Readability**: Make code easy to understand
- **Performance**: Consider performance without sacrificing readability
- **Maintainability**: Write code that's easy to update
- **Testability**: Ensure code is testable
- **Reusability**: Create reusable components and functions
- **Type Safety**: Let the compiler catch errors; model invalid states as unrepresentable
- **Less Code = Less Debt**: Minimize code footprint

## Coding Best Practices

- **Early Returns**: Use to avoid nested conditions
- **Descriptive Names**: Use clear variable/function names (prefix handlers with "handle")
- **Constants Over Functions**: Use constants where possible
- **DRY Code**: Don't repeat yourself
- **Functional Style**: Prefer functional, immutable approaches when not verbose (`readonly`, `const`, `map`/`filter`/`reduce` over mutation)
- **Discriminated Unions**: Model variant data with tagged unions over optional-field grab-bags
- **Minimal Changes**: Only modify code related to the task at hand
- **Function Ordering**: Define composing functions before their components
- **TODO Comments**: Mark issues in existing code with "TODO:" prefix
- **Simplicity**: Prioritize simplicity and readability over clever solutions
- **Build Iteratively**: Start with minimal functionality and verify it works before adding complexity
- **Run Tests**: Test your code frequently with realistic inputs and validate outputs
- **Build Test Environments**: Create testing environments for components that are difficult to validate directly
- **Functional Code**: Use functional and stateless approaches where they improve clarity
- **Clean logic**: Keep core logic clean and push implementation details to the edges
- **File Organisation**: Balance file organization with simplicity — use an appropriate number of files for the project scale

## TypeScript Conventions

### Types

- Don't export types/functions unless shared across multiple components
- Don't add new types/values to the global namespace
- Define shared types in `types.ts`
- Within a file, type definitions come first

### null and undefined

- Use `undefined`, not `null`

### Immutability

- Don't mutate objects (e.g. Nodes, Symbols) outside the component that created them
- Treat arrays as immutable after creation

### Flags

- Turn more than 2 related boolean properties on a type into a flag

### Comments

- JSDoc-style comments for functions, interfaces, enums, and classes

### Strings

- Use double quotes
- Localize all user-visible strings (add an entry in `diagnosticMessages.json`)

### Style

- Arrow functions over anonymous function expressions
- Parenthesize arrow function parameters only when necessary:
  - Wrong: `(x) => x + x`
  - Right: `x => x + x`, `(x, y) => x + y`, `<T>(x: T, y: T) => x === y`
- Always use curly braces around loop and conditional bodies
- Opening curly brace goes on the same line as whatever necessitates it
- No surrounding whitespace inside parenthesized constructs
- Single space after commas, colons, and semicolons, e.g.:
  - `for (let i = 0; i < 10; i++) { }`
  - `if (x < 10) { }`
  - `function f(x: number, y: string): void { }`
- One declaration per variable statement (`const x = 1; const y = 2;`, not `const x = 1, y = 2;`)
- `else` goes on a separate line from the closing curly brace
- Indent with 4 spaces

## Compiler Codebase Rules

### Components and Files

- 1 file per logical component (e.g. parser, scanner, emitter, checker)
- Don't add new files
- `.generated.*` files are auto-generated; don't hand-edit

### Constructs

- No classes in the core compiler pipeline; use function closures
- Don't use ECMAScript 5 functions; use those in `core.ts`
- No `for..in`; use `ts.forEach`, `ts.forEachKey`, `ts.forEachValue` (semantics differ slightly)
- Prefer `ts.forEach`, `ts.map`, `ts.filter` over loops unless strongly inconvenient

### Diagnostic Messages

- End sentences with a period
- Use indefinite articles for indefinite entities
- Name definite entities (variable name, type name, etc.)
- State rules with a singular subject ("An external module cannot...", not "External modules cannot...")
- Use present tense

### Diagnostic Message Codes

New message: use the next integer after the last used one in its range.

| Range | Category |
| ----- | -------- |
| 1000 | Syntactic |
| 2000 | Semantic |
| 4000 | Declaration emit |
| 5000 | Compiler options |
| 6000 | Command line compiler |
| 7000 | `noImplicitAny` |

## System Architecture

[fill in here]

## Core Components

- `config.ts`: Configuration management
- `index.ts`: Entry point
  [etc... fill in here]

## Pull Requests

- Create a detailed message of what changed. Focus on the high level description of
  the problem it tries to solve, and how it is solved. Don't go into the specifics of the
  code unless it adds clarity.

- Always add `ArthurClune` as reviewer.

- NEVER ever mention a `co-authored-by` or similar aspects. In particular, never
  mention the tool used to create the commit message or PR.

## TypeScript Tools

## Code Formatting

- **Prettier**: Format: `npx prettier --write .`; Check: `npx prettier --check .`; Config: `.prettierrc`; Owns: line length, quotes, semicolons, trailing commas; Do NOT hand-format what Prettier owns
- **Linting**: Tool: ESLint (flat config `eslint.config.js` + `typescript-eslint`); Check: `npx eslint .`; Fix: `npx eslint . --fix`; Critical rules: `@typescript-eslint/no-explicit-any`, `@typescript-eslint/no-unused-vars`, `@typescript-eslint/no-floating-promises`, import sorting / no unused imports
- **Type Checking**: Tool: `npx tsc --noEmit`; Requirements: Explicit null/undefined checks for optional values, Type narrowing before use (`typeof`, `in`, discriminated unions), No `@ts-ignore` — use `@ts-expect-error` with a reason if unavoidable, Version warnings can be ignored if checks pass
- **Pre-commit**: Tooling: husky + lint-staged; Runs: on git commit; Steps: Prettier (format) → ESLint (`--fix`) → `tsc --noEmit`; Tool updates: Check npm versions, Update config / dependency, Commit config first

## Error Resolution

- **CI Failures**: Fix order: 1. Formatting (Prettier) 2. Type errors (`tsc`) 3. Linting (ESLint); Type errors: Get full line context, Check optional / nullable types, Add type narrowing or guards, Verify function signatures and generics
- **Common Issues**: Line length: Let Prettier wrap; don't fight it; Types: Add null/undefined checks, Narrow before access, Match existing patterns; Floating promises: `await` it, or `void` it explicitly
- **Best Practices**: Check git status before commits; Run formatter before type checks; Keep changes minimal; Follow existing patterns; Document public APIs; Test thoroughly
