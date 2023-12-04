## **Webshop Requirements: 'Initiative' Overview**

Our goal is to create a dynamic and user-friendly webshop that excels in customer experience and efficient management.

This initiative serves as a foundational guide for the upcoming development phases, focusing on creating an engaging and efficient online shopping environment. This initiative encompasses key areas:

1. **User Experience**: Streamline user registration, authentication, and profile management, ensuring ease of use and security.
2. **Product Interface**: Develop intuitive product categorization and detailed listings for easy navigation and informed purchasing.
3. **Shopping and Checkout**: Enhance the shopping cart experience with user-friendly features and a seamless checkout process.
4. **Administration**: Equip admins with robust tools for product, order, and user management, ensuring smooth backend operations.
5. **Feedback and Adaptation**: Continuously evolve based on user feedback to meet changing needs and improve functionality.

## 🚀 "USER" EPICS - User Registration and Authentication

### 🎯 EPIC - Sign Up
- [ ] As a **user**, I want to provide my **first name, last name, email, and password** to **create an account**.
- [ ] As a **user**, I want to receive a **confirmation email upon successful registration** to **verify my account**.
- [ ] As a **user**, I want to sign up using my **Google or Facebook account** for **easier and faster registration**.
- [ ] As a **user**, I want **two-factor authentication via email** for **enhanced security**.
- [ ] As a **user**, I want to agree to the **GDPR (Privacy Policy & Terms of Agreement)** to **understand my data rights and usage**.
- [ ] As a **user**, I want access to a **dummy 'Need help?' link** for **support during the registration process**.
- [ ] As a **user**, I want a **Captcha verification** to **prevent automated sign-ups**.
- [ ] As a **user**, I want the option to use a **magic link** for **simplified login**.

### 🎯 EPIC - Sign In
- [ ] As a **user**, I want to log in using my **email and password** to **access my account**.
- [ ] As a **user**, I want **JWT or session-based authentication** for a **secure login**.
- [ ] As a **user**, I want **error handling for incorrect email or password** to **identify login issues**.

### 🎯 EPIC - Password Reset
- [ ] As a **user**, I want the ability to **request a password reset link** sent to my email for **account recovery**.
- [ ] As a **user**, I want a **temporary token for reset** with an **expiration time** to **secure the process**.
- [ ] As a **user**, I want to **click on a link in the email** and be directed to a **reset page** to set a new password.

### 🎯 EPIC - Profile Page
- [ ] As a **user**, I want to **view and update my personal details**, including name, billing & shipping addresses, nickname, and photo upload for **personal account management**.
- [ ] As a **user**, I want to view my **purchase history** to **keep track of my transactions**.
- [ ] As a **user**, I want a **change password option** for **maintaining account security**.

## 📦 "PRODUCT" EPICS - Product Display and Management

### 🎯 EPIC - Product Categories
- [ ] As a **user**, I want a **3-level category structure** so that I can **easily navigate** and find products.
- [ ] As a **user**, I want to see **highlighted products** selected either **manually by an admin or based on traffic** so that I can discover **popular or recommended items**.

### 🎯 EPIC - Product Listing
- [ ] As a **user**, I want to see each product's **image, name, price, and a short description** so that I can **quickly understand** what's available.
- [ ] As a **user**, I want **pagination functionality** to easily **navigate through a large number of products**.
- [ ] As a **user**, I want **sort and filter options** to **find products that meet my specific requirements**.
- [ ] As a **user**, I want **preset quick filter and sort options** so that I can **access products based on common preferences**.

### 🎯 EPIC - Product Detail Page
- [ ] As a **user**, I want a **detailed description like a sub-webpage** for **in-depth information** about the product.
- [ ] As a **user**, I want a **larger product image to zoom and pan**.
- [ ] As a **user**, I want to see **detailed product specs**.
- [ ] As a **user**, I want an **option to add products to my cart**.
- [ ] As a **user**, I want a **price tracker with email notifications**.
- [ ] As a **user**, I want a **Questions & Answers section**.
- [ ] As a **user**, I want to view **estimated shipping dates with different options**.
- [ ] As a **user**, I want to **add products to favorites and organize them into folders**.
- [ ] As a **user**, I want to see **different product versions**.

### 🎯 EPIC - Product Reviews
- [ ] As a **user**, I want to **submit reviews (up to 5 stars)**.
- [ ] As a **user**, I want **pagination for reviews**.
- [ ] As a **user**, I want to see the **average rating and distribution**.
- [ ] As a **user**, I want to know **how many people recommend the product**.
- [ ] As a **user**, I want to **attach photos with my reviews**.
- [ ] As a **user**, I want to **filter and sort reviews**.

### 🎯 EPIC - Search Functionality
- [ ] As a **user**, I want to **search for products by name or category**.
- [ ] As a **user**, I want the **search results in the product listing format**.
- [ ] As a **user**, I want **real-time search results**.

## 🛒 "SHOPPING" EPICS - Shopping Cart and Checkout Process

### 🎯 EPIC - Cart Overview
- [ ] As a **user**, I want to **list products in my cart** with their images, names, quantities, prices, and total price to **review my selections**.
- [ ] As a **user**, I want to see the **free shipping threshold** to **know how much more I need to purchase for free shipping**.
- [ ] As a **user**, I want to see a **top product recommendation from a connected category** for **potential interest**.
- [ ] As a **user**, I want the option to **remove a product or adjust its quantity** in my cart for **better control over my purchase**.
- [ ] As a **user**, I want

 to see the **total price for all items** in my cart to **understand the total cost**.
- [ ] As a **user**, I want to **apply a simple % discount coupon** on the total cart value and benefit from **coupon market research**.

### 🎯 EPIC - Checkout Button
- [ ] As a **user**, I want to be led to the **checkout page if I am logged in** to **proceed with my purchase**.
- [ ] As a **user**, I want to be directed to the **login/sign-up page if I am not authenticated** to **either log in or create an account**.

### 🎯 EPIC - Checkout Process
- [ ] As a **user**, I want to **select or add a new billing & shipping address** for **accurate delivery**.
- [ ] As a **user**, I want to **select a shipping mode** for **flexible delivery options**.
- [ ] As a **user**, I want to **choose a payment mode** for **convenient payment**.

### 🎯 EPIC - Payment Method
- [ ] As a **user**, I want **integration with a payment gateway** for **secure and easy transactions**.

### 🎯 EPIC - Order Summary
- [ ] As a **user**, I want to **see all products, quantities, individual prices, and total price** in my order for a **final review before purchase**.
- [ ] As a **user**, I want a **confirm button to finalize the order** for **completing my purchase**.

### 🎯 EPIC - Confirmation
- [ ] As a **user**, I want to see a **confirmation message upon successful order placement** for **assurance of my purchase**.
- [ ] As a **user**, I want to **accept Terms of Use & GDPR and subscribe to a newsletter** for **legal compliance and updates**.
- [ ] As a **user**, I want to receive an **email confirmation** with a **custom PDF invoice** for **record-keeping**.
- [ ] As a **user**, I want the option to **connect with an API for invoice management** for **efficient invoice processing**.

## 📦 "ADMIN" EPICS - Admin Panel and Management Tools

### 🎯 EPIC - Admin Login
- [ ] As an **admin**, I want a **separate admin login** for **secure access to management tools**.
- [ ] As an **admin**, I want a **dashboard overview** displaying the number of orders, registered users, and total sales for **easy tracking of store performance**.

### 🎯 EPIC - Product Management
- [ ] As an **admin**, I want to **add new products** with essential fields and **edit or delete existing products** for **effective product management**.
- [ ] As an **admin**, I want to **manage and reply to reviews** for **customer engagement and feedback management**.

### 🎯 EPIC - Order Management
- [ ] As an **admin**, I want to **view all orders and update their status** for **efficient order processing**.
- [ ] As an **admin**, I want to **view order details** including delivery address and payment method for **order verification**.

### 🎯 EPIC - User Management (Optional):
- [ ] As an **admin**, I want to **perform CRUD operations on user data** and **manage user accounts** for **maintaining a secure and orderly user base**.