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

## User Registration and Authentication:

### Sign up:
- Fields: First name, Last name, Email (unique), Password (hashed and stored securely), Confirm Password.
- Basic validation: Email format check. Password strength requirements (e.g., minimum 8 characters, at least one uppercase, one lowercase, one number).
- Confirmation email upon successful registration
- Google + Facebook Authentication
- Two Factor Authentication with Email
- GDPR (Privacy Policy & Terms of Agreement)
- Dummy “Need help?” link
- ( Captcha )
- ( Magic link )

### Log in:
- Fields: Email, Password.
- JWT (JSON Web Token) or session-based authentication upon successful login.
- Error handling for incorrect email or password.

### Password Reset:
- Users can request a password reset link sent to their email.
- Temporary token generated for reset, with an expiration time.
- Users click on the link in the email, are directed to a reset page to provide a new password.

### Profile Page:
- Users can view and update their personal details.
- Name, list of billing & shipping addresses, nickname, photo upload
- Purchase history
- Change password option.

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
- List products added to the cart with image, name, quantity, price, and total price.
- Show free shipping threshold
- Show top product as recommendation from connected category
- Option to remove a product or adjust quantity.
- Display total price for all items.
- Apply simple % discount coupon on total cart value + coupon market research

### Checkout Button:
- Leads to the checkout page if the user is logged in.
- Leads to the login/sign-up page if the user is not authenticated.

## Checkout Process:

### Delivery Address:
- Select or add new billing & shipping address
- Select shipping mode (in store, shipping, GLS pont)
- Select payment mode (credit card / bank transfer / on receipt)

### Payment Method:
- Integration with a payment gateway (Barion / Simple).

### Order Summary:
- Display all products, quantities, individual prices, and total price.
- Confirm button to finalize the order.

### Confirmation:
- Display a confirmation message upon successful order placement.
- Accepts Terms of Use & GDPR & subscribe to newsletter
- Send an email confirmation.
- Invoice generation
- Custom PDF invoice sent in email
- Optionally connect with   / Billingo API

## Order History:

### List of Orders:
- Display order number, date, total amount, and status (e.g., processing, shipped, delivered).
- PDF invoice
- Check live order states (e.g. gathering from supplier, under shipping)

### Order Detail:
- Click on an order number to view detailed information including products, quantities, total price, delivery address, and payment method used.

## Admin Panel:

### Login:
- Separate admin login (different from users).
- Dashboard overview displaying number of orders, registered users, and total sales.

### Product Management:

- Add new products with fields: name, description, price, image upload, category.
- Edit existing product details.
- Delete products.
- Manage and reply to reviews.

### Order Management:
- View all orders.
- Update order status.
- View order details including delivery address and payment method.
- User Management (optional, if time permits):
- CRUD user data
- Ban/unban or deactivate user accounts.