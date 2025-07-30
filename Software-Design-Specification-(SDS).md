# 📋 Software Design Specification (SDS)
- Project Name : Trenzy - A Bangladeshi E-Commerce Website
- Institution : North South University
- Course : CSE327
- Section : 5

This document outlines the core design elements of **Trenzy**, including visual representations of system structure and flow.

---

## 🎯 1. Use Case Diagram

<div align="center">
<img width="1000" height="1200" alt="Project_Usecase_Diagram" src="https://github.com/user-attachments/assets/54ab8a42-8eeb-44f8-9692-c05d15e07ca3" />

🖊️ ***Created by: Lamia Islam Mim***
</div>


### 🧍 Actors:
- **Customer**: General user of the platform who can browse, filter, search, add products to cart, place orders, and view order history.
- **Admin**: Platform manager who can log in, add/delete products, view all orders, and update order statuses.

---

### 🛒 Customer Use Cases:
| Use Case           | Details                                                                 |
|--------------------|-------------------------------------------------------------------------|
| Register           | User registration                                                       |
| Log In             | Log in to the system 
| Browse Products    | View list of available products                                          |
| Filter Products    | Narrow down products by category/type (extends Browse)                  |
| Search Products    | Search products by keyword (extends Browse)                             |
| Add to Cart        | Add selected products to cart (extends Browse)                          |
| View  Cart         | View selected items                                                     |
| Update Cart        | Modify quantities or remove items
| Checkout           | Enter delivery info and proceed to payment                              |
| Make Payment       | Choose between **Stripe**, **Razorpay**, or **Cash on Delivery**        |
| View Order History | View previously placed orders                                            |
| Track Order        | View live status of specific orders (extends Order History)             |

---

### 🧑‍💼 Admin Use Cases:
| Use Case            | Description                                       |
|---------------------|---------------------------------------------------|
| Admin Log In        | Access admin dashboard                           |
| Add Product         | Upload new products                              |
| Delete Product      | Remove existing products                         |
| View Orders         | See all customer orders                          |
| Update Order Status | Change status (Processing, Shipped, Delivered)   |



> 📌 **Notes**:  
> - `<<include>>` relationships are used where one use case always triggers another ( Checkout → Make Payment).  
> - `<<extend>>` relationships are used when a use case optionally adds functionality (Track Order extends View Order History).  
> - The diagram helps identify which actions are performed by each type of user.
---

## 🧩 2. Class Diagram

<div align="center">
<img width="1000" height="1000" alt="Class Diagram" src="https://github.com/user-attachments/assets/fce91339-5ea8-4282-ab59-329ad4e0c2fb" />

🖊️ ***Created by: Mahmudul Hasan***

</div>

---

###  Overview of Main Classes

#### 🧑 User
- `id`, `name`, `email`, `password`, `role` (user/admin)
- Methods: `signUp()`, `login()`

#### 🛒 Cart
- Belongs to a `userId`
- Contains a list of `CartItem`s
- Methods: `addItem()`, `removeItem()`, `updateItem()`, `getTotal()`

#### 📦 Order
- Fields: `orderId`, `userId`, `items`, `totalAmount`, `deliveryAddress`, `paymentMethod`, `status`, `orderDate`
- Methods: `placeOrder()`, `viewOrderHistory()`

#### 💳 Payment
- Related to an `orderId`
- Handles fields like: `amount`, `method` (Stripe, Razorpay, COD), `status`
- Method: `processPayment()`

#### 🧾 CartItem
- Holds product reference and quantity
- Method: `updateQuantity()`

#### 📚 Product
- Describes each item with fields like: `id`, `name`, `description`, `price`, `category`, `brand`, `stock`, `imageUrl`

#### 👨‍💼 Admin
- Admins are a type of user with additional methods:
- `addProduct()`, `deleteProduct()`, `updateOrderStatus()`

---
> 📌 **Notes**:
  Relationships include: 
> - 1-to-many between `User` and `Cart` / `Order`
> - `Cart` contains many `CartItem`s 
> - `CartItem` maps to individual `Product`s
> - Each `Order` has one related `Payment`
---

## 🔁 3. Sequence Diagram


<div align="center">
<img width="1000" height="1800" alt="sequence digaram drawio" src="https://github.com/user-attachments/assets/55916b17-a22e-4655-a554-f47464fbc216" />
</div>

---

### 💡 Modules Covered:

#### 1. 🔐 Authentication
- Customers and Admins initiate login or registration
- Credentials are validated and access is granted or denied

#### 2. 🛒 Product Interaction
- Users browse product list
- Apply filters or perform search queries
- Add selected products to cart

#### 3. 🧺 Cart Management
- Users view or update their cart
- Changes are saved in the backend and synced with the database

#### 4. 📦 Checkout & Delivery
- On checkout, users submit delivery details
- Info is stored and confirmed

#### 5. 💳 Payment (Stripe / COD)
- Payment is processed via Stripe or stored as Cash on Delivery
- Order is saved and inventory updated accordingly

#### 6. 🚚 Track Order
- Users click to track orders
- Order status is fetched and shown

#### 7. 🧑‍💼 Admin Functionalities
- Admin login and dashboard access
- Add/Delete Products
- Update Order Status
- View all Orders

---
## 🗄️ 4. Database Schema 
🖊️ ***Created by: Syed Tashriful Alam***

This document outlines the database schema design for the **Trenzy** system using **MongoDB**, focusing on four main collections: Users, Products, Orders, and Admins.

---

### 👤 User Schema


| Field     | Type     | Required | Description                    |
|-----------|----------|----------|--------------------------------|
| name      | String   | Yes      | Full name of the user          |
| email     | String   | Yes      | User’s email address           |
| password  | String   | Yes      | User password (hashed)         |
| cartData  | Object   | No       | Stores items added to cart     |

---

### 🛍️ Product Schema

| Field        | Type    | Required | Description                                 |
|--------------|---------|----------|---------------------------------------------|
| name         | String  | Yes      | Name of the product                         |
| description  | String  | Yes      | Detailed information about the product      |
| price        | Number  | Yes      | Price of the product                        |
| image        | Array   | Yes      | Array of image URLs                         |
| category     | String  | Yes      | Main category                               |
| subcategory  | String  | Yes      | Sub-category of the product                 |
| sizes        | Array   | Yes      | Available sizes                             |
| bestseller   | Boolean | No       | Indicates if the product is a bestseller    |
| date         | Number  | Yes      | Product creation or upload date (timestamp) |

---

### 📦 Order Schema

| Field          | Type     | Required | Description                               |
|----------------|----------|----------|-------------------------------------------|
| userId         | String   | Yes      | ID of the user who placed the order       |
| items          | Array    | Yes      | List of ordered items                     |
| amount         | Number   | Yes      | Total price of the order                  |
| address        | Object   | Yes      | Delivery address details                  |
| status         | String   | Yes      | Current status (e.g., Processing, Shipped)|
| paymentMethod  | String   | Yes      | Method used (Stripe, Razorpay, COD)       |
| payment        | Boolean  | Yes      | Payment completed or not                  |
| date           | Number   | Yes      | Order date (timestamp)                    |

---

### 🧑‍💼 Admin Schema

| Field     | Type    | Required | Description              |
|-----------|---------|----------|--------------------------|
| email     | String  | Yes      | Admin login email        |
| password  | String  | Yes      | Admin login password     |

---