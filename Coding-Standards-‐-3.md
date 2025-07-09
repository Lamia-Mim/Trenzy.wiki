JavaScript Coding Standards (Modern Development Style)
1. General Principles
- Follow DRY (Don’t Repeat Yourself) and KISS (Keep It Simple, Stupid) principles.
- Write declarative code where possible.
- Prioritize readability over cleverness.

![image](https://github.com/user-attachments/assets/510cfabc-597f-4d2a-a557-e9d1af0ae7da)


2. Naming Conventions

2.1 Variables
- Use camelCase for variables.
- Prefix booleans with is, has, or can.
Example: isLoggedIn, hasPermission

![image](https://github.com/user-attachments/assets/8d25dddb-8f22-422b-892a-45fd7aae89f4)


2.2 Constants
- Use camelCase if scoped locally, UPPER_SNAKE_CASE for global constants.

![image](https://github.com/user-attachments/assets/844f5660-68f0-41ad-b110-417a18e7f20b)


2.3 Functions
- Use verbNoun format.
Example: getUserData(), setUserPreferences()

![image](https://github.com/user-attachments/assets/c76bd76d-bc67-496c-b8c1-b88e4edec88e)


2.4 Classes & Components
- Use PascalCase.
Example: UserProfile, AuthService

![image](https://github.com/user-attachments/assets/16e43b38-a2e7-439d-9470-9209f0bc5211)


2.5 File & Folder Names
- Use PascalCase for React components.
- Use kebab-case for general files and folders.

![image](https://github.com/user-attachments/assets/957c771b-1bd9-4303-a2cf-6354eb9754cf)


3. Formatting Rules
- Use 4 spaces for indentation.
- Use semi-colons (;) consistently.
- Enforce single quotes ('') for strings (unless using template literals).
- Add trailing commas in multi-line objects/arrays.

![image](https://github.com/user-attachments/assets/cb7084cc-f0e5-41f8-b621-33e31b08ac62)


4. Code Structure
- Organize functions in logical groups.
- Place constants and helper functions at the top of the file.
- Use default exports sparingly; prefer named exports.

![image](https://github.com/user-attachments/assets/7ce85783-d60a-4e3c-b46a-12ee3e3a7dc8)


5. Comments & Documentation
- Use JSDoc for all exported functions.
- Write TODO/FIXME comments with your name and date.
- Avoid redundant comments — let the code speak.

![image](https://github.com/user-attachments/assets/1b55b320-a51d-453b-a389-5face9e3a525)


6. Error Handling
- Use try-catch-finally for async/await operations.
- Always log errors with context (use console.error or custom logger).

![image](https://github.com/user-attachments/assets/f61ffb05-0da9-4a64-9d66-b5f093dee042)


7. Best Practices
- Use const by default, let when reassignment is needed.
- Avoid using var.
- Avoid deeply nested structures; extract logic into utility functions.
- Never use magic numbers — define constants.

![image](https://github.com/user-attachments/assets/db28a28f-931f-420b-8931-26f04332e3b4)


8. Testing
- Use Jest or Vitest for unit testing.
- Name test files as *.test.js or *.spec.js.
- Aim for 80%+ coverage of critical business logic.

![image](https://github.com/user-attachments/assets/c4fc7cb0-cfb5-4491-9c87-5ba7d14971df)


9. Security
- Never trust user input — always sanitize and validate.
- Avoid using eval() or Function().

![image](https://github.com/user-attachments/assets/ab2c1a14-afe6-45f4-9ed3-67a3e0b045e4)


10. Linting & Tools
- Use ESLint with Airbnb or Standard rules.
- Use Prettier for consistent code formatting.
- Add Husky for pre-commit hooks to lint/test automatically.

![image](https://github.com/user-attachments/assets/8b49e6e7-fea7-4eae-a251-871324209de2)


References
- Airbnb JavaScript Style Guide
- Prettier Documentation
- ESLint Best Practices
- MDN JavaScript Reference 