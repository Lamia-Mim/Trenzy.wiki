JavaScript Coding Standards (Modern Development Style)
1. General Principles
- Follow DRY (Don’t Repeat Yourself) and KISS (Keep It Simple, Stupid) principles.
- Write declarative code where possible.
- Prioritize readability over cleverness.
2. Naming Conventions
2.1 Variables
- Use camelCase for variables.
- Prefix booleans with is, has, or can.
Example: isLoggedIn, hasPermission
2.2 Constants
- Use camelCase if scoped locally, UPPER_SNAKE_CASE for global constants.
2.3 Functions
- Use verbNoun format.
Example: getUserData(), setUserPreferences()
2.4 Classes & Components
- Use PascalCase.
Example: UserProfile, AuthService
2.5 File & Folder Names
- Use PascalCase for React components.
- Use kebab-case for general files and folders.
3. Formatting Rules
- Use 4 spaces for indentation.
- Use semi-colons (;) consistently.
- Enforce single quotes ('') for strings (unless using template literals).
- Add trailing commas in multi-line objects/arrays.
4. Code Structure
- Organize functions in logical groups.
- Place constants and helper functions at the top of the file.
- Use default exports sparingly; prefer named exports.
5. Comments & Documentation
- Use JSDoc for all exported functions.
- Write TODO/FIXME comments with your name and date.
- Avoid redundant comments — let the code speak.
6. Error Handling
- Use try-catch-finally for async/await operations.
- Always log errors with context (use console.error or custom logger).
7. Best Practices
- Use const by default, let when reassignment is needed.
- Avoid using var.
- Avoid deeply nested structures; extract logic into utility functions.
- Never use magic numbers — define constants.
8. Testing
- Use Jest or Vitest for unit testing.
- Name test files as *.test.js or *.spec.js.
- Aim for 80%+ coverage of critical business logic.
9. Security
- Never trust user input — always sanitize and validate.
- Avoid using eval() or Function().
10. Linting & Tools
- Use ESLint with Airbnb or Standard rules.
- Use Prettier for consistent code formatting.
- Add Husky for pre-commit hooks to lint/test automatically.
References
- Airbnb JavaScript Style Guide
- Prettier Documentation
- ESLint Best Practices
- MDN JavaScript Reference 