1. Consistency:
Consistent coding style ensures readability and maintainability across the codebase.

2. Naming Conventions:
2.1 Variables:
camelCase, always. If your variable names look like a puzzle, just… stop. Nobody wants to play “Guess That Variable.” Also, var is dead to us. It’s const or let, end of story.

![image](https://github.com/user-attachments/assets/179207df-02c4-4877-8858-66a851bf1822)

2.2 Constants
ALL_CAPS_WITH_UNDERSCORES for anything that’s never gonna change. Put them at the top or in a config file. Don’t make people dig through your spaghetti.

![image](https://github.com/user-attachments/assets/46a57db0-e8f1-4ad7-9afe-9da7d6f3b289)

2.3 Functions
camelCase again. Naming something doThing is like labeling a sandwich “food”—technically correct, but totally useless. Say what it does.

![image](https://github.com/user-attachments/assets/5b1cd175-cb7c-478f-8d0b-27e3f9440300)

2.4 Classes
PascalCase. Basically, UpperCamelCase. Think Pokémon names.

![image](https://github.com/user-attachments/assets/94832b4e-7fca-490a-982c-a76f2fdd5cdd)

2.5 Files & Modules
kebab-case or camelCase, whatever floats your boat. Just, please, no filenames that look like a cat walked on your keyboard.

![image](https://github.com/user-attachments/assets/8f8a2fcc-390e-478b-a406-99bfb9015b36)

3.Comments & Docs
JSDoc is for “wait, what does this even do?” Inline comments are for when the code gets weird. Don’t write a whole novel—nobody’s scrolling through War and Peace to find your function.

![image](https://github.com/user-attachments/assets/0634db95-156c-45ff-ba7b-bbc2f6cfcdd0)

4.Formatting & Indentation
Pick 2 spaces or 4 and stay loyal. Also, keep your lines under 100 chars—horizontal scrolling should be illegal.

![image](https://github.com/user-attachments/assets/cd8d319a-ceda-43db-b0ca-d90950552157)

5.Error Handling
try-catch is your safety net. Actually use it. Don’t just catch errors and shrug. At least log it.

![image](https://github.com/user-attachments/assets/552a9bd5-0342-4782-a078-62b76448303c)

6.Import Formatting
Always ES6 imports. Third-party stuff at the top, your code underneath. And if you’re importing from a file that’s four folders deep, just… don’t.

![image](https://github.com/user-attachments/assets/a2b88c82-238f-40b4-9596-2cadf0c3511f)

7URL Formatting
REST endpoints: lowercase, hyphens. Make it readable, not a cryptic scavenger hunt.

![image](https://github.com/user-attachments/assets/68650983-e750-43cf-8486-54a2640bde82)

8Template Style
HTML should be tidy and indented. Inline styles are for desperate moments only—like the server’s on fire and you’ve got five minutes.

![image](https://github.com/user-attachments/assets/0f96f3c8-9cb0-4b94-8338-9e8ea4a82655)

9.Code Readability
Break up monster logic into chunks. If it’s confusing, split it up. x and y are fine for math, but not for everything else.

![image](https://github.com/user-attachments/assets/3512ea36-5589-4acf-9e55-974c4ec9618f)

10.Code Reusability
Copy-paste is a shortcut to bug city. Wrap code in functions or classes and use it everywhere.

![image](https://github.com/user-attachments/assets/e322570f-663c-4fe3-9582-0928cf1a8196)

11.Testing & QA
Skipping tests? Nah. Jest, Mocha, whatever you like—just write some and cover the important stuff.

![image](https://github.com/user-attachments/assets/b18d9639-88f6-4b25-8ede-5128aac8370e)

12.Security
Never trust user input. Ever. Sanitize, validate—otherwise, congrats, your app just became a hacker’s playground. DOMPurify is clutch for frontend stuff.

![image](https://github.com/user-attachments/assets/9b90571c-fdbf-4586-bf78-b2759e5ed00e)

Refereces:
Want to nerd out more? Here you go:

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide

https://google.github.io/styleguide/jsguide.html

https://airbnb.io/javascript/

https://eslint.org/docs/latest/rules/

https://prettier.io/docs/en/index.html

