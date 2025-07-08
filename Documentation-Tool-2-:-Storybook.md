# 📘 Storybook Documentation 
## 📌 Introduction
![logo (1)](https://github.com/user-attachments/assets/6cc4fbd4-4a81-433e-bb4e-5a0704f03f11)

> `What is Storybook?` 

[Storybook](https://storybook.js.org/docs) is an open-source tool for developing and documenting UI components in isolation. It enables developers to visualize components individually, interact with different states, and verify how they behave with various props or conditions- all outside the main application, also enhances fronted documentation, team collaboration, and component reliability.This documentation can be used to understand the functionality of the code, its parameter, return values, and more.

## ✍️ Basic Syntax
It involves adding special comments to code using a specific format. Here’s an example

![image](https://github.com/user-attachments/assets/f2a12cf5-06e5-4ba3-b08e-bbe67bd4cb9a)

Example:

![image](https://github.com/user-attachments/assets/9f96875b-af2b-45a7-bf52-8fee2c2f62b0)

## 🏷️Storybook Tags 
•	@component: Marks the comment as describing a component

•	@example: Provides usage example

•	@param: Describe function parameters

•	@returns: Describe what a function return

•	@typedef: Defines a custom type

•	@title: Sets the title of the component story in the sidebar

•	@status: Describes development status 

•	@preview: Marks code for preview in documentation tabs

##  ⚙️Installation
> `How to install Storybook`

![image](https://github.com/user-attachments/assets/7ba41725-0659-4ed7-af7a-f842b78185a0)

This sets up Storybook in React project. 
After installation, start Storybook locally:

![image](https://github.com/user-attachments/assets/b5e4e3e5-62cb-4640-9c05-260df3c951f3)

YouTube Video - Installation Guide:

> Watch the instructional video [Here](https://youtu.be/CtfU1UnizHU)

## 🚀Usage 
To start documenting code, a comment has to be added starting with /** over each block of code the user wants to document: Methods, classes, functions etc.

![image](https://github.com/user-attachments/assets/456ba6e1-203b-45ab-a6f5-1e499bec1eab)

The more info you add to comment, the more detailed your documentation will be. It is less complicated to have all of your methods completely documented with only a few tags than having only a few of your methods completely documented with all the tags because it was too much and you couldn't maintain it.

![image](https://github.com/user-attachments/assets/03838d2a-4539-4fe0-980a-a48276e5c7a7)

##  ✅ Advantages
•	Components Isolation: Develop and test UI components independently

•	Live Preview: View real-time updates and changes to UI

•	Designer-Developer Sync: Useful for sharing components with designers and stakeholders.

•	Use Cases Visualization: Show how components behave with different props or state.

•	Addons & Integration: Supports theming, accessibility testing, docs pages, knobs, and more.

## ⚠️ Disadvantages
•	Performance Overhead: Adds setup and some build time overhead for large component libraries

•	Requires Maintenance: Stories must be updates alongside components to stay relevant.

•	Not for Backend Logic: It only documents UI, not backend or other API functionality

•	Limited Styling Preview: May not perfectly reflect global styles without setup

