# Scope:
Given the limited amount of time and the team's experience level, it's crucial to set a realistic scope. For a webshop, basic features might include:
* User Registration and Authentication
* Product Display
* Shopping Cart
* Checkout Process
* Order History
* Basic Admin Panel for Product Management
* Project Deployment & Hosting & Maintenance (Turn-key solution)

# Roadmap

# Sprint Roadmap

## Project Basics

- **Start:** October 2, 2023
- **End:** October 23, 2023

## User Management

- **Start:** October 23, 2023
- **End:** November 13, 2023

## BACKLOG + Admin Functionality

- **Start:** November 13, 2023
- **End:** December 4, 2023

## Product Functionality Pt. 1

- **Start:** December 4, 2023
- **End:** December 25, 2023

## Product Functionality Pt. 2, Shopping Cart

- **Start:** December 25, 2023
- **End:** January 15, 2024

## Checkout, Order Management & History + {MVP Launch}

- **Start:** January 15, 2024
- **End:** February 5, 2024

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

## Product Display:

### Product Categories:
- 3 level category structure
- Highlighted products (manually from admin or based on traffic (e.g. top 10% of products are highlighted))

### Product Listing:
- Display product image, name, price, and a short description.
- Pagination functionality.
- Sort and filter options (e.g., by price, category).
- Preset quick filter & sort (e.g. from lowest price / most popular / highest reviewed)

### Product Detail Page:
- Detailed description that looks like a sub webpage
- Larger product image that can be zoomed & panned
- Product specs
- Option to add to cart.
- Price tracker (email notification) as a routine script (e.g. 3x daily)
- Questions & Answers
- Estimated shipping date (different options)
- Add to favorites (with folders)
- Product versions (red/black, 16/64GB)

### Product Reviews
- Users can submit reviews (up to 5 stars)
- Pagination
- Average rating
- 1-5 scale (how many 1’s, 5’s etc.)
- How many people recommend the product (%)
- Attach photo
- Filter & sort reviews
- Text search

### Search Functionality:
- Allow users to search products by name or category.
- Display search results in the product listing format.
- Real time results.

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