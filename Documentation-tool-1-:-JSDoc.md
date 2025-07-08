# 📘 JSDoc Documentation

## 📌 _Introduction_
<div align="center">
<img src="https://github.com/user-attachments/assets/e67caf3f-ee51-46de-931a-2209871677bc" width="600" height="300">
</div>

[JSDoc](https://jsdoc.app/) is a popular documentation tool for Javascript. Similar to JavaDoc for Java, it allows to do document functions, classes, methods and other code elements which are then can be used to generate HTML documentation files or provide inline documentation in code editors. This documentation helps the developers to understand the purpose, parameters, return types of the function within the code and improves the code readability.

## ✍️ _Basic Syntax_
 JSDoc comments start with /**  and end with */ . You can include different tags within these comments to explain various aspects of the code.
 
**Example:**

<img src="https://github.com/user-attachments/assets/4da4ace0-8053-4e70-af78-16a12b949649"  width="600" height="300">

In this example, @param tag is used to describe function parameters and @returns tag is used to describe the return value. 

## 📚 _JSDoc Tags_
* 	@param : Describes a function parameter.
* 	@returns or @return : Describes the return value of a function.
* 	@type : Specifies the type of a variable.
* 	@typedef : Create a custom type definition.
* 	@example : Provides a usage example. 
* 	@see : Provides a reference to related information.
* 	@description : Provides a detailed description of the code.
* 	@constant : Document an object as constant.
* 	@function : Describes e function method. 
* 	@module : Document a JavaScript module.
* 	@static : Document a static member.
* 	Inline Tags : @link , @tutorial 

## 🚀 _Usage_
1.	JSDoc is useful for documenting class and describes its purpose.
<img src="https://github.com/user-attachments/assets/19a57756-804d-4ade-aff3-8a01a22528dd"  width="600" height="300">

2.	Documenting methods are similar to functions. Include @param, @returns and add a description.
<img src="https://github.com/user-attachments/assets/aaa6aaba-33fe-431f-b72c-5b8563acfa08"  width="600" height="300">

  
3.	JSDoc lets you define and document call back  using @callback , then reference them using @param.
 <img src="https://github.com/user-attachments/assets/891c0aee-514b-4d6b-b8ea-c0d3172a2748"  width="600" height="300">


4.	Use @async to indicate a function returns a promise. You can still use @returns with a {Promise<Type>} return type
 <img src="https://github.com/user-attachments/assets/70f083bb-df45-4d47-965a-59c95c0eee01"  width="600" height="300">



5.	Define reusable object shapes using @typedef.
 <img src="https://github.com/user-attachments/assets/dda6d216-8aaf-4a24-8fe9-38632506f822"  width="600" height="300">


6.	In JSDoc, you can document multiple possible return types using the union type syntax ( Type1 | Type2 ).
 <img src="https://github.com/user-attachments/assets/08d94918-1f59-4620-888a-73843a91721d"  width="600" height="300">


7.	NamepathS in JSDOC:
Namepaths are a way to refer identifiers such as functions, classes, methods or properties within your code in a structured and hierarchical way. Including:
* Object and property (MyNamespace.MyFunction)
* Class and instance member (MyClass#method)
* Class and static member (MyClass.method)
* Module exports (module:myModule~myExport)

**Example**

<img src="https://github.com/user-attachments/assets/56a94ebb-34e0-4eb8-99d8-c4ce990d29c6"  width="600" height="500">



## 🛠️ _Installation_

### How to install JSDoc:
You can install JSDOC in your project using npm ( Node Package Manager )
```bash
npm install --save-dev jsdoc
```

 Or, install it globally 
```bash
npm install -g jsdoc
```
After installation, you can run it by using:

```bash
npx jsdoc yourFile.js
```
## ✅ Advantages of Using JSDoc
* Automatic Documentation Generation:

JSDoc can create a comprehensive HTML documentation webpage from properly annotated JavaScript code. This is great for sharing API references with your team or users without having to manually create separate documentation.

*   Improves code readability:

 Well-documented code is easier to read and comprehend. JSDoc allows people (or your future self) to easily understand what a function performs, what parameters it accepts, and what it returns.

*   Supports type checking:

Even though JavaScript is dynamically typed, JSDoc lets you annotate types. This allows code editors (such as VS Code) to offer type checking, autocompletion, and improved IntelliSense capabilities.

*  Standardized Format:

 JSDoc uses a popular and consistent tag-based format (@param, @returns, @type, etc.) that works well with a variety of tools and editors.

* Good IDE and tooling support:

Modern IDEs, such as VS Code, WebStorm, and others, recognize JSDoc comments and provide documentation popups, parameter suggestions, and code navigation to improve development efficiency.

 
## ⚠️ Disadvantages of Using JSDoc

* Manual Maintenance Overhead:

 If you refactor your code but fail to update the comments, your documentation will become wrong. Maintaining documentation in step with code changes needs discipline.

*  Learning curve for beginners:
 
Developers new to JSDoc may struggle to remember and apply the proper syntax and tags, particularly when describing complicated types, callbacks, or async code.

*  Does Not Replace Logical Comments:

JSDoc focuses on structure (what the code does), not why the logic is done in a specific manner. Inline comments remain necessary for explaining sophisticated algorithms or business logic.

*  No Built-In Enforcement:

 JSDoc does not require that the described parameters match the actual code behavior. Unless used in conjunction with TypeScript or ESLint plugins, it is descriptive rather than prescriptive.





