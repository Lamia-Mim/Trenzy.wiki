# 📋 Software Requirements Specification (SRS)
- Project Name : Trenzy - A Bangladeshi E-Commerce Website
- Institution : North South University
- Course : CSE327
- Section : 5

## 1. Introduction

#### 1.1 Purpose
This software requirement specification document is about the ‘Trenzy’- A 
Bangladeshi E-Commerce website, a full-stack web application providing online 
shopping with users able to view, filter and purchase a variety of products, and 
administrators being able to manage product listing, monitor customer orders and 
update order status. The system has covered the basic e-commerce features such 
as user authentication, cart management, different payment options and image 
handling through Cloudinary. The main goal of the system is to deliver a scalable, 
secure and intuitive online store experience for both the administrators and the 
customers using the MERN stack and Tailwind CSS for responsive design the 
design. The system accommodates modern deployment practices using GitHub 
and Vercel. This is a detailed description of the system's purpose, performance 
requirements, constraints, and integrations to enable its development, 
deployment, and the maintenance. Also, the document provides a complete view 
of the entire e-commerce solution rather than addressing some specific 
components. 
#### 1.2 Intended Audience 
The Software Requirements Specification (SRS) is for a wide range of 
stackholders who are involved in the development, operation and evaluation of 
the MERN e-commerce website which includes: 
-  Project Manager (PMs): Overseeing the project life cycle and ensuring 
timely delivery. 
-  Developers: Creating and maintaining  frontend, backend and admin panel 
functionalities. 
-   UI/UX Designers: Enhancing the visual and interactive attractiveness of 
the website. 
-   Quality Assurance (QA) Engineers: Testing and validating system 
features. 
-   Business Analysts (BAs): Defining business requirements and translating 
them into technical requirements. 
-   System Administrators: Overseeing server setup, deployment, and 
environment configuration. 
-   Marketing Staff: Promoting the website and analyzing user behavior 
optimization. 
-   End users (Admin and Customers): Using the platform to shop, manage 
products, or manages operations. 
-   Investors or Stackholders: Reading the project’s potential and technical 
basis. 
This document is structured to provide so that each group of audience have the 
clarity and detailed understanding and be able to contribute to the fruitful 
implementation of the E-Commerce platform. 
#### 1.3 Intended Use
The Software Requirements Specification (SRS) is being prepared as part of our 
project for the CSE327(Software Engineering) course. It is an official guide to 
plan, develop, and test the Trenzy e-commerce site, and it will simulate a live 
full-stack web application with the latest technology. 
The use of this document is to provide: 
-  A shared understanding of system operation among all involved, such as 
academic sponsors and project evaluators. 
-  A reference point for the development team (us, the students) to 
guarantee design, coding, and testing agree with the desired purpose. 
-  A guide for future students or researchers aiming to expand or study the 
system architecture. 
-  A structure to support evaluation by teachers or examiners on the level of 
depth, practical relevance, and technical correctness of the project. 
This SRS captures all the expected features, user roles, workflows, and 
technical specifications in order to ensure that development is accomplished in a 
sequential and professional fashion suitable for a final-year academic project. 
#### 1.4 Product Scope
Trenzy is a modern, full-stack e-commerce web application developed as our 
final year project based on the MERN stack (MongoDB, Express.js, React.js, 
and Node.js) with Stripe for secure payment and Cloudinary for image 
management. The system mimics the actual online shopping experience tailored 
for the Bangladeshi user and business environment. 
Primary Goals: 
-  To create and deploy a scalable, responsive, and user-friendly e-commerce 
platform. 
-  To make it easy for customers to browse, filter, and purchase products. 
-  To make it easy for administrators to manage product listings, orders, and 
users. 
-  To demonstrate advanced web development capabilities through industry
standard technologies. 
-  To include third-party services such as Stripe and Cloudinary to provide real
world relevance. 

Key Features: 
-  User authentication (sign-up/login). 
-  Filtering and searching product browsing. 
-  Add to cart and safe checkout system. 
-  Admin dashboard for order and inventory management. 
-  Responsive UI with Tailwind CSS. 
-  Payment processing via Stripe. 
-  Cloudinary image upload and management. 
-  Continuous integration deployment with GitHub and Vercel. 
This project shows the skills and knowledge we've acquired throughout our 
undergraduate program. It also shows our competence in creating, deploying, 
and implementing a complete web-based application, putting academic 
knowledge into practical implementation. 
#### 1.5 Risk Definitions 
The possible risks involved in developing and deploying the MERN E
Commerce Website are: 
##### 1.5.1 User Inactivity 
There is a risk that users (buyers or sellers) do not use the platform actively 
once they are registered, especially after sign-up. Poor usage would affect 
growth, sales, and viability of the platform overall. 
##### 1.5.2 Administrator Overload 
As the site grows, the managers may be overwhelmed with tasks like managing 
products, resolving disputes, processing refunds, and monitoring fraudulent 
activities. 
##### 1.5.3 Communication Breakdown 
Inadequate communication between developers, project managers, stakeholders, 
or QA teams can result in misinterpreted requirements, feature deficits, and 
postponed projects. 
##### 1.5.4 Poor User Feedback 
Inadequate feedback from users may retard early bug detection, UX problems, 
or requested features, affecting the ongoing development of the platform. 
##### 1.5.5 Scope Creep 
There is a risk of adding functionality beyond the initial scope, i.e., additional 
payment gateways or logistics functionality, that will cause delay, cost overrun, 
and resource constraint. 
##### 1.5.6 Stakeholder Requirements Changing 
Stakeholders can alter requirements quite often according to market trend, 
customer reviews, or competitor changes, which affect the development process 
and delivery schedule. 
##### 1.5.7 Security Vulnerabilities 
Since various sensitive data like payment details and user credentials are 
processed, any exposure in authentication, authorization, payment gateway, or 
encryption will lead to data breaches, fraud, and legal issues. 
## 2. Overall Description  
#### 2.1 User Classes and Attributes 
The system will have several different user roles with different duties, 
expectations, and usage modes. The primary user classes are listed below: 
##### 2.1.1 General Users (Customers) 
-  Shoppers who browse products, add to cart, and place an order. 
-  Integrate payment gateways like Stripe or Razor pay to process transactions. 
-  Able to view order history, track orders, and leave reviews or ratings. 
-  Expect a responsive, fast, and secure user experience on devices. 
##### 2.1.2 Admin Users 
-  Control the whole platform, i.e., handling users (buyers and sellers), products, 
and orders. 
-  Resolving conflicts, monitoring fraudulent activity, and enforcing 
compliance with policy. 
-  Product listing management, i.e., adding, editing, and deleting products, 
payment disputes, refunds, and site configuration, monitor sales, inventory, and 
customer reviews. 
-  Develop and maintain security controls, system backups, and operating 
integrity. 
##### 2.1.3 Developers/Project Team (Internal Users) 
-  Developers do frontend and backend service coding, deployment, and 
maintenance. 
-  QA engineers prioritize things such as checkout, cart functionality, payment 
processing, and API reliability. 
-  Project Managers align timelines, feature releases, and stakeholder buy-in. 
This user segmentation ensures the platform is effectively serving the 
requirements of both end-users (customers) and backend users (admins and 
developers). 
#### 2.2 User Needs 
The system will be designed to meet the needs of administrators and customers 
in an e-commerce environment. 
##### 2.2.1 Customer Needs 
Product Discovery: Users should be able to browse, search, and filter products 
efficiently. 

Seamless Checkout: Easy, secure checkout process with multiple payment 
options (Stripe, Razorpay, COD).
 
Account Management: Users should have access to their profile, order history, 
and be able to update cart items.
 
Responsiveness: The application must function properly on mobile and desktop 
devices. 

Support & Help: Access to FAQs or contact forms for support queries. 
##### 2.2.2 Admin Requirements 
Product Management: Should be able to add, update, and delete products.
 
Order Management: Track, update, and manage user orders.
 
Authentication & Roles: Secure role-based login (admin vs. user). 

Performance Monitoring: Sales, performance, and system health monitoring 
tools. 
#### 2.3 Operating Environment 
The system will be deployed and operated in a contemporary web-based 
environment, with cloud deployment optimization and cross-device 
compatibility. 
##### 2.3.1 Hardware Environment 
Client Devices: Desktop, laptop, tablet, and mobile devices with up-to-date 
specifications. 

Server Requirements: Node.js server with MongoDB support, hosted on a 
cloud platform (e.g., Render, Railway). 

##### 2.3.2 Software Environment 
Frontend: Built using React.js, Tailwind CSS, deployed using Vercel.
 
Backend: Built using Express.js and MongoDB, with Node.js runtime.
 
Database: MongoDB Atlas (cloud-hosted). 

Authentication: JSON Web Token (JWT) based authentication. 

Image Handling: Multer and Cloudinary for image upload handling. 

Payment Gateways: Stripe and Razorpay for online payment. 
##### 2.3.3 Network Environment 
Internet Access: Required for all core functionality like browsing, checkout, 
and admin operations.
 
Security Protocols: HTTPS, TLS/SSL for secure data transmission. 
##### 2.3.4 Development Tools 
Version Control: Git and GitHub for collaborative team development.
 
CI/CD: Vercel with GitHub for automated deployment. 

Testing: Manual browser-based testing and Postman for backend API testing. 
#### 2.4 Constraints

The development and operation of this Full Stack E-Commerce Website project 
will be completed under the following constraints: 
1. Technology Usage Restrictions: The project must be built using the 
MERN Stack (MongoDB, Express.js, React.js, Node.js). As a result, 
there will be restrictions on the use of other technologies. 

2. Payment Gateway Limitations: Only Stripe and Razorpay payment 
gateway integration will be implemented. This may have limited payment 
support for users in some countries.
 
3. Image Hosting Platform: All product image uploads will be done 
exclusively using Cloudinary. There will be reduced flexibility in using 
other hosting solutions. 

4. Hosting Budget Limit: Vercel will be used for Frontend, Backend and 
Admin Panel deployment. However, it must be within the specified 
budget, which may introduce some limitations in scalability and 
performance tuning. 

5. Security limitations: While JWT and bcrypt are used, enterprise-grade 
security like OAuth2 or PCI-DSS is not included in the initial scope of 
this project. 

#### 2.5 Assumptions
The following assumptions have been made while preparing this SRS: 

1. User Preparation: Buyer, Seller and Admin users will have internet access 
and basic skills in using web applications. 

2. Team Collaboration: All team members will complete assigned tasks on 
time and collaborate as needed. 

3. API Sustainability: Stripe and Razorpay APIs will remain sustainable and 
accessible during development and beyond. 

4. Cloudinary Reliability: The Cloudinary service will be available and 
reliable for hosting product images. 

5. Backend Access: The backend server will be hosted in a way that the 
APIs are accessible 24/7. 

6. No Scope Change: There will be no major changes to the project's 
features or scope after development begins. 

7. Client Consent: The client will agree to the features and modules listed in 
this SRS and will not request any major new feature additions during 
development. 

8. Access Method: The application will be primarily used from desktop and 
mobile web browsers, not as a native mobile app. 

## 3. Requirements
#### 3.1 Functional Requirements

##### 3.1.1 User Authentication (Login/Signup with JWT) 
As a user, I want to sign up and login securely using JWT-based 
authentication so that I am authenticated and my session is secure. 
Success 
-     User can sign up through name, email, and password. 
-     On successful sign up, an email confirmation is sent, and a JWT token is 
generated upon login. 
-     Upon successful login, the JWT is stored securely and used to 
authenticate the subsequent API requests. 

Failure 
-     If credentials are invalid or user is not authenticated, a valid error 
message is displayed. 
-     If JWT token is expired or compromised, the system rejects the request 
and asks for re-authentication. 
-     If signup information is missing or invalid, the system prohibits account 
creation and shows suitable warnings. 

##### 3.1.2  Admin Authentication & Role-Based Access 
As an admin, I want to log in with admin credentials and access admin 
features so that I can manage the platform. 
As a system, I want to restrict access based on roles for users so that only 
authorized users are permitted into secured areas. 

Success 

-     Admin logs in with proper credentials and receives a JWT having admin 
permissions. 
-     By role (admin, user), some pages or actions are hidden or made visible 
(product management, user control). 
-     Non-authorized users attempting to view admin routes are redirected or 
shown an access denied screen. 

Failure 
-    When a non-admin user attempts to view admin routes, the system 
shows: "Access denied: insufficient permissions." 
-     When admin login details are incorrect, the system shows: "Invalid admin 
login details." 
-     If role information is not present or is misconfigured, access is denied 
and an error message is presented. 

##### 3.1.3 Product Listing, Filtering & Search 
To view all products, filter them according to category, price, or brand, and 
search by keyword so that I can quickly find what I am looking for. 
Success 

-  The system displays all available products in a scrollable or paginated list.

-  Users may utilize filters such as category, price range, brand, and 
ratings. 
-    Users may search according to product name or keyword. 
-    The listing is updated in real-time based on filters or search input used.
Failure 

-    If no products are discovered meeting the search or filters, the system 
shows: "No products found matching your criteria." 
-    In case of blank search input, the system shows: "Please enter a search 
term." 
-    Upon server or data fetch failure, the system shows: "Unable to load 
products. Please try again later." 

##### 3.1.4 Product Details Page with Add to Cart 
As a consumer, I must view rich product details and add the product into my 
shopping cart in order to make a final choice to purchase or not 
Success 
-    User clicks on the product to load a stand-alone product details page. 
-   The page shows product image(s), name, price, description, stock status, 
reviews, and size/variant options. 
-    User selects desired quantity and clicks "Add to Cart". 
-   The system updates the product is added to cart and updates the cart 
icon/count. 

Failure 
-    If the product is not in stock, the "Add to Cart" button will be greyed out 
with the message: "This product is currently out of stock." 
-    If the user selects an invalid quantity (e.g., more than available stock), 
the system shows: "Only X items available in stock." 
-    If server error happens while adding to cart, the system shows: "Failed 
to add to cart. Please try again later." 

##### 3.1.5 Cart Management with Quantity Controls 
As a shopper, I want to manage items in my cart with quantity controls so 
that I can easily update the number of products before checking out. 

Success: 
-   User may add items to the cart from the product page or product listing 
-     The cart page shows all chosen products, showing quantity, price and all 
other relevant information 
-     The user is able to increase or decrease the quantity of each product, if 
the quantity is set to null, the product is removed from the cart. 
-     The cart is updated in real-time with reflect any quantity adjustments. 
 
Failure: 
-     If the chosen product is out of stock, the system shows an error: “This 
product is currently unavailable.” 
-     If the user tries to add more items than available stock, the system 
shows:” only these items are available.” 
-     Sometimes cart shows quantity update fails due to stock unavailable. 
##### 3.1.6 Checkout page with Delivery Info. 
As a shopper, I want to enter my delivery information on the checkpoint 
page so that I can be sure that my order will be delivered to the correct 
address. 

Success: 
-    The user accesses the checkpoint page after reviewing the cart. 
-    A delivery information form is shown with fields such as name, phone, 
number, address, city and so on.  
-    The system validates all field to ensure correct and complete information. 
-    Once delivery info is submitted, the user can proceed to payment 
successfully. 

Failure: 
-   If any required field (name, phone, number, address, city) is left empty, 
the system displays warning to please complete al required fields. 
-    If the user enters invalid phone number, it displays warning: “please enter 
valid phone number.” 
-    If a server or network error occurs, the user sees: “Please try again later 
or failed to save delivery information.” 
##### 3.1.7 Payment Gateway Integration (Stripe, Razorpay, COD) 
As a user, I want to pay securely using Stripe, Razorpay, or Cash on 
Delivery so that I can place an order using my preferred payment method.
 
Success 
-    Stripe and Razorpay provide secure online payments using encrypted 
APIs. 
-    Cash on Delivery feature is offered based on the delivery region. 
-    Confirmation of order is shown after successful payment. 
-    Confirmation email with invoice is sent to the user. 

Failure 
-    If payment fails (timeout, bad card), error message with retry is 
presented. 
-    If Razorpay/Stripe is down, fallback message is presented. 
-    COD not supported for specific areas presents the proper notice. 
 
##### 3.1.8 Placing an Order & Order History 
As a customer, I would like to place orders from my cart and view my order 
history so that I can view what I've purchased and view delivery information.

Success 
-    User completes placing order once checkout and payment have been 
finished. 
-    Order saved with ID and updated in order history. 
-    Email confirmation sent along with order details. 
-    History page displays date of order, items, total cost, and status (e.g., 
"Processing", "Shipped", "Delivered"). 

Failure 
-    If order fails because of invalid address or stock discrepancy, error 
message shown. 
-    If payment is incomplete, order is not made. 
-    If history is not fetched, user is displayed friendly error message with 
retry possibility. 
##### 3.1.9 Admin product management  
As an admin I want to add or delete products so that I can manage the product 
catalogs. 
 
Success  
- Admin can create or delete listings with image upload 
 
Failure  
- Invalid inputs or image upload errors are handled . 
##### 3.1.10 Admin order dashboard  
As an admin I want to view and update order statuses so that I can process 
customer orders.
  
Success  
- Admin marks orders as shipped / delivered 
 
Failure  
- Status update fails due to database error. 
#### 3.2 Non-Functional Requirements
Non-functional requirements establish the quality characteristics of the system 
and ensure a smooth, secure, and maintainable experience for both developers 
and users. 
##### 3.2.1 Performance Requirements 
- Response Time: Pages should load in 2 seconds under normal conditions. 
Checkout and cart usage should respond in 3 seconds. 
- Scalability: The application should be able to support up to 1,000 
concurrent users without any noticeable decrease in performance. 
- Uptime: The system should be up and running at least 99% of the time in 
a production environment (hosted via Vercel). 
### 3.2.2 Usability Requirements 
- User Interface: The interface should be intuitive and coherent, using 
Tailwind CSS to implement responsive design on desktop and mobile 
platforms. 
- Accessibility: The system should be accessible to users with limited 
computer literacy and run flawlessly across modern browsers (Chrome, 
Firefox, Safari, Edge). 
- Navigation: Customers will be able to complete standard tasks (e.g., 
ordering) in 5 clicks or fewer. 
##### 3.2.3 Security Requirements 
- Authentication & Authorization: Access control based on roles will be 
used to distinguish admin and customer privileges. 
- Payment Security: Stripe is used for secure payment processing; all 
payments will be processed using encrypted HTTPS channels. 
- Mention of Data Protection: Sensitive user data (passwords, personal 
data) will be stored securely with hashing (e.g., bcrypt) and encrypted 
links (TLS/SSL). 
##### 3.2.4 Maintainability Requirements 
- Code Structure: The system shall follow MVC architecture and 
modularity in programming to facilitate debugging and future upgrade. 
- Version Control: Versioning and collaboration will be facilitated with Git 
and GitHub. 
- Deployment: Vercel will be utilized for frontend deployment with CI/CD 
pipeline support. 
##### 3.2.5 Portability Requirements 
- Browser Compatibility: The system must function on all popular 
browsers (newest Chrome, Firefox, Safari, Edge). 
- Device Support: The site must function well on desktops, tablets, and 
smartphones. 
##### 3.2.6 Legal and Compliance Requirements 
• Data Privacy: The system will adhere to standard data privacy practices, 
such as not selling user data to third parties. 
• Terms and Conditions: Terms of Service have to be accepted by users 
before they create an account or buy.