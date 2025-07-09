# **Coding Conventions and Guidelines**

## **Author:**
### _Mahabub Ahmed Kowsar (MA)_

### 1. Consistency
Code locality is very important in a project. Use the same naming, indentation (2 spaces), and formatting everywhere — it makes the file readable and easier to maintain.

### 2. Naming Conventions
**2.1 Variables**

• Use camelCase (e.g. userName, productList)

• Give a meaningful name that describes what the variable is storing.



![1](https://github.com/user-attachments/assets/9665ee0f-808c-427d-b703-b141c1170c73)

**2.2 Constants**

• Separate all uppercase letters with _ (e.g. MAX_LIMIT)

![image](https://github.com/user-attachments/assets/2ef5bd90-c38f-4419-b1e3-4009df929723)

**2.3 Functions**

• Use camelCase (e.g. getUserData)

• The name should be descriptive of the function's function.

![image](https://github.com/user-attachments/assets/a958afb9-9e9c-4451-acd6-82c609c553a1)

**2.4 Classes**

• Use PascalCase (e.g.: UserProfile)


![image](https://github.com/user-attachments/assets/7396ad49-95f3-457c-864b-4b3c6fde897a)

**2.5 Files and Modules**

• Name with lowercase o - (kebab-case), e.g.: user-profile.js

![image](https://github.com/user-attachments/assets/4529f1e3-1a18-4698-81ff-00a780c6ab11)

### 3. Comments and Documentation

• Explain complex logic or unclear parts.

• Using JSDoc makes it easy to document functions and classes.

![image](https://github.com/user-attachments/assets/6923af99-407f-4180-84c7-e7325bb9522b)

###  4. Formatting and Indentation

• Indent using 2 spaces.

• Make lines no longer than 100 characters.

![image](https://github.com/user-attachments/assets/c7aba1e0-c4a4-4954-82f4-812691130ae0)

### 5. Error Handling

• Handle exceptions with try-catch to prevent the code from crashing. 

![image](https://github.com/user-attachments/assets/b097adb7-f6a4-4a2a-8e05-27651689476d)

### 6. Import Formatting

• Standard libraries first

• Then third-party modules

• Lastly local files

![image](https://github.com/user-attachments/assets/6baf81f0-0f66-41b5-9fdf-c291dc68a169)

### 7. URL Formatting (for APIs or routes)

• Always use lowercase letters and - (e.g.: /user-profile)

![image](https://github.com/user-attachments/assets/12d6ace4-3441-4e98-a88c-ab16dd0399d0)

### 8.Template Style (HTML/JSX)

• Keep your code clean and indented

• Keep each section clean without writing mixed code

![image](https://github.com/user-attachments/assets/e61d5a51-b9c9-4def-9d7e-d70ce55ccd22)

### 9. Code Readability
• Break large or complex tasks into smaller functions

• Make function and variable names clear

![image](https://github.com/user-attachments/assets/f730abc9-c5ab-4177-9b2b-152a5c95da0e)

### 10. Code Reusability

• Reuse the same code instead of writing it over and over again. Put it in a function.

![image](https://github.com/user-attachments/assets/3f30c5fc-4d10-40cc-ab5a-aa2259f7123e)

### 11. Testing and Quality Assurance

• Code unit tests using frameworks like Jest or Mocha.

![image](https://github.com/user-attachments/assets/8fe49f72-2165-4c4e-805b-8e47febdbfb7)

### 12. Security

• Do input validation

• Use user input sanitization

![image](https://github.com/user-attachments/assets/67f7c937-3c99-425b-8f14-37468cba983f)


### References:

**1.[Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)**

**2.Google JavaScript Style Guide**

**3.[MDN - JS Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)**

**4.[JSDoc Documentation](https://jsdoc.app/)**

**5.ESLint Rules**