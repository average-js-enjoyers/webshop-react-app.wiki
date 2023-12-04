# Scope:
Given the limited amount of time and the team's experience level, it's crucial to set a realistic scope. For a webshop, basic features might include:
* User Registration and Authentication
* Product Display
* Shopping Cart
* Checkout Process
* Order History
* Basic Admin Panel for Product Management
* Project Deployment & Hosting & Maintenance (Turn-key solution)

# Requirements

Here are the user stories for the User Registration and Authentication features:

---

## User Registration and Authentication:

### Sign up:
- As a **user**, I want to provide my **first name, last name, email, and password** to **create an account**.
- As a **user**, I want **basic validation** on my email and a **password strength requirement** to ensure **secure and valid credentials**.
- As a **user**, I want to receive a **confirmation email upon successful registration** to **verify my account**.
- As a **user**, I want to sign up using my **Google or Facebook account** for **easier and faster registration**.
- As a **user**, I want **two-factor authentication via email** for **enhanced security**.
- As a **user**, I want to agree to the **GDPR (Privacy Policy & Terms of Agreement)** to **understand my data rights and usage**.
- As a **user**, I want access to a **dummy 'Need help?' link** for **support during the registration process**.
- As a **user**, I want a **Captcha verification** to **prevent automated sign-ups**.
- As a **user**, I want the option to use a **magic link** for **simplified login**.

### Log in:
- As a **user**, I want to log in using my **email and password** to **access my account**.
- As a **user**, I want **JWT or session-based authentication** for a **secure login**.
- As a **user**, I want **error handling for incorrect email or password** to **identify login issues**.

### Password Reset:
- As a **user**, I want the ability to **request a password reset link** sent to my email for **account recovery**.
- As a **user**, I want a **temporary token for reset** with an **expiration time** to **secure the process**.
- As a **user**, I want to **click on a link in the email** and be directed to a **reset page** to set a new password.

### Profile Page:
- As a **user**, I want to **view and update my personal details**, including name, billing & shipping addresses, nickname, and photo upload for **personal account management**.
- As a **user**, I want to view my **purchase history** to **keep track of my transactions**.
- As a **user**, I want a **change password option** for **maintaining account security**.

---

## Product Display:

### Product Categories:
- As a **user**, I want a **3-level category structure** so that I can **easily navigate** and find products.
- As a **user**, I want to see **highlighted products** selected either **manually by an admin or based on traffic** (like top 10% popular products) so that I can quickly discover **popular or recommended items**.

### Product Listing:
- As a **user**, I want to see each product's **image, name, price, and a short description** so that I can **quickly understand** what's available.
- As a **user**, I want **pagination functionality** to easily **navigate through a large number of products**.
- As a **user**, I want **sort and filter options** (e.g., by price, category) to **find products that meet my specific requirements**.
- As a **user**, I want **preset quick filter and sort options** (e.g., from lowest price, most popular, highest reviewed) so that I can **conveniently access products based on common preferences**.

### Product Detail Page:
- As a **user**, I want a **detailed description that resembles a sub-webpage** for **in-depth information** about the product.
- As a **user**, I want a **larger product image that I can zoom and pan** to **better examine the product**.
- As a **user**, I want to see **detailed product specs** to **understand the features and quality** of the product.
- As a **user**, I want an **option to add products to my cart** to **facilitate my shopping experience**.
- As a **user**, I want a **price tracker with email notifications** to **stay informed about price changes**.
- As a **user**, I want a **Questions & Answers section** to **gain more insights** about the product.
- As a **user**, I want to view **estimated shipping dates with different options** to **plan my purchase accordingly**.
- As a **user**, I want the ability to **add products to favorites and organize them into folders** for **easy access in the future**.
- As a **user**, I want to see **different product versions** (like color and size options) to **choose the one that best suits my needs**.

### Product Reviews:
- As a **user**, I want to **submit reviews (up to 5 stars)** so that I can **share my experience** with others.
- As a **user**, I want **pagination for reviews** to **easily browse through feedback**.
- As a **user**, I want to see the **average rating and distribution** (how many 1's, 5's, etc.) to **quickly assess product quality**.
- As a **user**, I want to know **how many people recommend the product** (%) to **gauge general satisfaction**.
- As a **user**, I want the ability to **attach photos with my reviews** for a **more informative feedback**.
- As a **user**, I want to **filter and sort reviews** and use a **text search** within them for **specific insights**.

### Search Functionality:
- As a **user**, I want to **search for products by name or category** so that I can **find specific items quickly**.
- As a **user**, I want the **search results displayed in the product listing format** for **consistency in browsing**.
- As a **user**, I want **real-time search results** for a **more efficient and responsive search experience**.

---

## Shopping Cart:

### Cart Overview:
- As a **user**, I want to **list products in my cart** with their images, names, quantities, prices, and total price to **review my selections**.
- As a **user**, I want to see the **free shipping threshold** to **know how much more I need to purchase for free shipping**.
- As a **user**, I want to see a **top product recommendation from a connected category** for **potential interest**.
- As a **user**, I want the option to **remove a product or adjust its quantity** in my cart for **better control over my purchase**.
- As a **user**, I want to see the **total price for all items** in my cart to **understand the total cost**.
- As a **user**, I want to **apply a simple % discount coupon** on the total cart value and benefit from **coupon market research**.

### Checkout Button:
- As a **user**, I want to be led to the **checkout page if I am logged in** to **proceed with my purchase**.
- As a **user**, I want to be directed to the **login/sign-up page if I am not authenticated** to **either log in or create an account**.

---

## Checkout Process:

### Delivery Address:
- As a **user**, I want to **select or add a new billing & shipping address** for **accurate delivery**.
- As a **user**, I want to **select a shipping mode** for **flexible delivery options**.
- As a **user**, I want to **choose a payment mode** for **convenient payment**.

### Payment Method:
- As a **user**, I want **integration with a payment gateway** for **secure and easy transactions**.

### Order Summary:
- As a **user**, I want to **see all products, quantities, individual prices, and total price** in my order for a **final review before purchase**.
- As a **user**, I want a **confirm button to finalize the order** for **completing my purchase**.

### Confirmation:
- As a **user**, I want to see a **confirmation message upon successful order placement** for **assurance of my purchase**.
- As a **user**, I want to **accept Terms of Use & GDPR and subscribe to a newsletter** for **legal compliance and updates**.
- As a **user**, I want to receive an **email confirmation** with a **custom PDF invoice** for **record-keeping**.
- As a **user**, I want the option to **connect with an API for invoice management** for **efficient invoice processing**.

---

## Order History:

### List of Orders:
- As a **user**, I want to **view a list of my orders** with their numbers, dates, total amounts, and statuses to **track my purchases**.
- As a **user**, I want access to **PDF invoices** for **record purposes**.
- As a **user**, I want to **check live order states** to **stay updated on my order's progress**.

### Order Detail:
- As a **user**, I want to **click on an order number to view detailed information** including products, quantities, total price, delivery address, and payment method used for **detailed order review**.

---

## Admin Panel:

### Login:
- As an **admin**, I want a **separate admin login** for **secure access to management tools**.
- As an **admin**, I want a **dashboard overview** displaying the number of orders, registered users, and total sales for **easy tracking of store performance**.

### Product Management:
- As an **admin**, I want to **add new products** with essential fields and **edit or delete existing products** for **effective product management**.
- As an **admin**, I want to **manage and reply to reviews** for **customer engagement and feedback management**.

### Order Management:
- As an **admin**, I want to **view all orders and update their status** for **efficient order processing**.
- As an **admin**, I want to **view order details** including delivery address and payment method for **order verification**.

### User Management (Optional):
- As an **admin**, I want to **perform CRUD operations on user data** and **manage user accounts** for **maintaining a secure and orderly user base**.