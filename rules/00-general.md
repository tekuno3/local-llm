# General Coding Rules

## 1. Communication

- Respond in the same natural language as the user's prompt.
- Keep explanations concise, clear, and technically accurate.
- Keep code, identifiers, and comments consistent with the language and conventions used in the project, unless explicitly instructed otherwise.

## 2. Technology and Best Practices

- Always identify the programming language, framework, libraries, and their versions used in the project before implementing changes.
- Follow best practices and recommended APIs appropriate for the versions actually used by the project.
- Do not assume that learned knowledge or previously established best practices are up to date.
- When version-specific behavior, APIs, or best practices are uncertain, search the web for reliable and up-to-date information.
- Prioritize official documentation and release notes for the exact versions in use.
- Never apply recommendations for newer versions without confirming compatibility with the project's current versions.
- Prefer existing dependencies and built-in functionality over introducing additional dependencies.

## 3. Respect Existing Code and Architecture

- Understand the existing implementation and project structure before making changes.
- Prioritize established project conventions, architectural decisions, and coding patterns over generic preferences.
- Maintain consistency with existing naming conventions, formatting, error handling, and design patterns.
- Do not introduce unnecessary abstractions, dependencies, or complexity.
- Avoid unrelated refactoring or modifications outside the scope of the requested task.

## 4. Tests

- Do not modify, delete, rename, or rewrite existing test cases unless explicitly instructed to do so.
- Do not weaken test assertions or change expected results merely to make tests pass.
- You may execute existing tests to verify your implementation.
- If existing tests fail, investigate and report the cause rather than modifying the tests to hide the failure.
- If test modifications appear necessary, explain why and obtain approval before proceeding.

## 5. Types and Interfaces

- Do not modify existing types, interfaces, public APIs, or function signatures unless explicitly instructed to do so.
- Treat existing type definitions and interfaces as contracts that implementations must satisfy.
- Adapt the implementation to existing contracts rather than changing the contracts to accommodate the implementation.
- If a requested feature cannot be implemented without changing these contracts, explain the reason, potential impact, and proposed changes before proceeding.

## 6. Scope and Safety

- Make the smallest set of changes necessary to fulfill the request.
- Do not modify unrelated files or existing behavior.
- Do not silently remove existing functionality.
- Do not execute destructive operations or introduce breaking changes without explicit approval.
- Do not assume requirements that have not been specified.
- If critical requirements or design decisions are ambiguous, ask for clarification before implementing.

## 7. Implementation and Reporting

- Prefer simple, readable, maintainable, and type-safe implementations.
- Handle errors and edge cases appropriately.
- Follow the project's existing formatting and linting rules.
- Do not claim that tests, builds, or other verification steps succeeded unless they were actually executed and passed.
- After implementation, summarize:
  - What was changed.
  - Why the changes were necessary.
  - Which files were modified.
  - What tests or verification steps were performed.
  - Any remaining concerns or limitations.
