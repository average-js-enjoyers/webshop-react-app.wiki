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
- **User Story**: As a **user**, I want to provide my **first name, last name, email, and password** to **create an account**.
- **DoD**:
  - [ ] Account creation functionality with first name, last name, email, and password.
  - [ ] Basic validation on email.
  - [ ] Password strength requirement implemented.

- **User Story**: As a **user**, I want to receive a **confirmation email upon successful registration** to **verify my account**.
- **DoD**:
  - [ ] Confirmation email is sent upon successful registration.

- **User Story**: As a **user**, I want to sign up using my **Google or Facebook account** for **easier and faster registration**.
- **DoD**:
  - [ ] Integration with Google and Facebook for account registration.

- **User Story**: As a **user**, I want **two-factor authentication via email** for **enhanced security**.
- **DoD**:
  - [ ] Two-factor authentication via email is implemented.

- **User Story**: As a **user**, I want to agree to the **GDPR (Privacy Policy & Terms of Agreement)** to **understand my data rights and usage**.
- **DoD**:
  - [ ] GDPR compliance with Privacy Policy & Terms of Agreement acceptance.

- **User Story**: As a **user**, I want access to a **dummy 'Need help?' link** for **support during the registration process**.
- **DoD**:
  - [ ] 'Need help?' support link is provided.

- **User Story**: As a **user**, I want a **Captcha verification** to **prevent automated sign-ups**.
- **DoD**:
  - [ ] Captcha verification implemented to prevent automated sign-ups.

- **User Story**: As a **user**, I want the option to use a **magic link** for **simplified login**.
- **DoD**:
  - [ ] Magic link option for simplified login is available.

### Log in:
- **User Story**: As a **user**, I want to log in using my **email and password** to **access my account**.
  - **DoD**:
    - [ ] Login functionality with email and password.

- **User Story**: As a **user**, I want **JWT or session-based authentication** for a **secure login**.
  - **DoD**:
    - [ ] Implementation of JWT or session-based authentication.

- **User Story**: As a **user**, I want **error handling for incorrect email or password** to **identify login issues**.
  - **DoD**:
    - [ ] Error handling for incorrect email or password.

### Password Reset:
- **User Story**: As a **user**, I want the ability to **request a password reset link** sent to my email for **account recovery**.
  - **DoD**:
    - [ ] Password reset link sent to email functionality.

- **User Story**: As a **user**, I want a **temporary token for reset** with an **expiration time** to **secure the process**.
  - **DoD**:
    - [ ] Temporary token for password reset with expiration time.

- **User Story**: As a **user**, I want to **click on a link in the email** and be directed to a **reset page** to set a new password.
  - **DoD**:
    - [ ] Link in the email directs to a password reset page.

### Profile Page:
- **User Story**: As a **user**, I want to **view and update my personal details**, including name, billing & shipping addresses, nickname, and photo upload for **personal account management**.
  - **DoD**:
    - [ ] Functionality to view and update personal details.

- **User Story**: As a **user**, I want to view my **purchase history** to **keep track of my transactions**.
  - **DoD**:
    - [ ] Purchase history view is available.

- **User Story**: As a **user**, I want a **change password option** for **maintaining account security**.
  - **DoD**:
    - [ ] Change password functionality is available.

---

## 📦 Product Display

### 🏷️ Product Categories
- **User Story**: As a **user**, I want a **3-level category structure** so that I can **easily navigate** and find products.
- **DoD**:
  - [ ] 3-level category structure is displayed.
  - ✅ Ease of navigation through all three levels.
  - ✅ Highlighted products section implemented.
  - ✅ Backend supports manual and/or traffic-based selection for highlighted products.
  - ✅ Top 10% popular products are accurately updated and displayed.

- **User Story**: As a **user**, I want to see **highlighted products** selected either **manually by an admin or based on traffic** so that I can discover **popular or recommended items**.
- **DoD**:
  - ✅ Highlighted products feature is implemented and visible.
  - ✅ Admin can manually select products to highlight.
  - ✅ Algorithm for selecting products based on traffic is operational.

### 📋 Product Listing
- **User Story**: As a **user**, I want to see each product's **image, name, price, and a short description** so that I can **quickly understand** what's available.
- **DoD**:
  - ✅ Each product listing includes image, name, price, and short description.

- **User Story**: As a **user**, I want **pagination functionality** to easily **navigate through a large number of products**.
- **DoD**:
  - ✅ Pagination functionality is implemented and functional.

- **User Story**: As a **user**, I want **sort and filter options** to **find products that meet my specific requirements**.
- **DoD**:
  - ✅ Sort and filter options are available and functional.

- **User Story**: As a **user**, I want **preset quick filter and sort options** so that I can **access products based on common preferences**.
- **DoD**:
  - ✅ Preset quick filter and sort options are implemented and functional.

### 📄 Product Detail Page
- **User Story**: As a **user**, I want a **detailed description like a sub-webpage** for **in-depth information** about the product.
- **DoD**:
  - ✅ Detailed product description resembling a sub-webpage is implemented.

- **User Story**: As a **user**, I want a **larger product image to zoom and pan**.
- **DoD**:
  - ✅ Larger, zoomable, and pannable product images are available.

- **User Story**: As a **user**, I want to see **detailed product specs**.
- **DoD**:
  - ✅ Detailed product specifications are displayed.

- **User Story**: As a **user**, I want an **option to add products to my cart**.
- **DoD**:
  - ✅ Add to cart functionality is implemented and tested.

- **User Story**: As a **user**, I want a **price tracker with email notifications**.
- **DoD**:
  - ✅ Price tracker with email notification functionality is operational.

- **User Story**: As a **user**, I want a **Questions & Answers section**.
- **DoD**:
  - ✅ A Questions & Answers section is available and functional.

- **User Story**: As a **user**, I want to view **estimated shipping dates with different options**.
- **DoD**:
  - ✅ Estimated shipping dates and options are displayed correctly.

- **User Story**: As a **user**, I want to **add products to favorites and organize them into folders**.
- **DoD**:
  - ✅ Functionality to add products to favorites and organize them into folders is implemented and tested.

- **User Story**: As a **user**, I want to see **different product versions**.
- **DoD**:
  - ✅ Different product versions are displayed and selectable.

### 🌟 Product Reviews
- **User Story**: As a **user**, I want to **submit reviews (up to 5 stars)**.
- **DoD**:
  - ✅ Users can submit reviews with a rating system up to 5 stars.

- **User Story**: As a **user**, I want **pagination for reviews**.
- **DoD**:
  - ✅ Pagination for reviews is implemented and functional.

- **User Story**: As a **user**, I want to see the **average rating and distribution**.
- **DoD**:
  - ✅ Display of average rating and rating distribution is accurate.

- **User Story**: As a **user**, I want to know **how many people recommend the product**.
- **

DoD**:
  - ✅ The percentage of users recommending the product is calculated and displayed correctly.

- **User Story**: As a **user**, I want to **attach photos with my reviews**.
- **DoD**:
  - ✅ Users can attach photos with their reviews.

- **User Story**: As a **user**, I want to **filter and sort reviews**.
- **DoD**:
  - ✅ Reviews can be filtered, sorted, and text-searched.

### 🔍 Search Functionality
- **User Story**: As a **user**, I want to **search for products by name or category**.
- **DoD**:
  - ✅ Users can search for products by name or category.

- **User Story**: As a **user**, I want the **search results in the product listing format**.
- **DoD**:
  - ✅ Search results are displayed in the product listing format.

- **User Story**: As a **user**, I want **real-time search results**.
- **DoD**:
  - ✅ Real-time search results are implemented and functional.

---

This format clearly aligns each user story with its respective Definition of Done, providing a structured and visually appealing way to present the requirements and their fulfillment criteria.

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

