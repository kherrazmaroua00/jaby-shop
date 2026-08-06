# Functional Requirements

## 1. Introduction

This document defines the functional requirements of the **Jaby Shop – Women's Fashion E-commerce Platform**.

The purpose of this document is to describe all functional capabilities that the system must provide for both customers and administrators.

The platform consists of two interfaces:

- Customer Website
- Administration Dashboard

---

# 2. Customer Functional Requirements

Customers can browse the website and place orders without creating an account.

---

## 2.1 Home Page

The system shall allow customers to:

- View the homepage.
- View promotional banners.
- View featured products.
- View new arrivals.
- Browse products by category.
- View the latest collections.
- Navigate to all website sections.

---

## 2.2 Product Catalog

The system shall allow customers to:

- Browse all available products.
- View product images.
- View product names.
- View product prices.
- View discounted prices (if available).
- View available sizes.
- View product descriptions.
- View stock availability.

---

## 2.3 Search

The system shall allow customers to:

- Search products by name.
- Display matching search results.
- Display an empty-state message when no products are found.

---

## 2.4 Product Filtering

The system shall allow customers to:

- Filter products by category.
- Filter products by price range.
- Filter products by size.
- Filter products by availability.

---

## 2.5 Product Details

The system shall allow customers to:

- View multiple product images.
- Read product descriptions.
- View available sizes.
- View stock for each size.
- Select a size.
- Select product quantity.
- Add products to the shopping cart.

---

## 2.6 Shopping Cart

The system shall allow customers to:

- View all cart items.
- Increase product quantity.
- Decrease product quantity.
- Remove products from the cart.
- View the subtotal.
- Continue shopping.
- Proceed to checkout.

---

## 2.7 Checkout

The system shall allow customers to enter:

- Full name
- Phone number
- Wilaya
- Commune
- Delivery address
- Additional notes (optional)

The system shall also allow customers to:

- Select a delivery company.
- View the shipping cost.
- View the order subtotal.
- View the final total price.
- Submit the order.

The system shall:

- Validate all required fields.
- Verify product availability.
- Save the order.
- Save the selected delivery company.
- Save the shipping price used during checkout.
- Display an order confirmation message.

---

# 3. Administrator Functional Requirements

Only authenticated administrators can access the Administration Dashboard.

---

## 3.1 Authentication

The system shall allow administrators to:

- Log in using email and password.
- Log out securely.
- Access protected dashboard pages.
- Prevent unauthorized access.

---

## 3.2 Dashboard

The dashboard shall display:

- Total products
- Total categories
- Total orders
- Pending orders
- Confirmed orders
- Processing orders
- Delivered orders
- Cancelled orders
- Low-stock products
- Recent orders
- Total sales (optional)
- Revenue statistics (optional)

---

## 3.3 Product Management

The administrator shall be able to:

- Add new products.
- Edit product information.
- Delete products.
- Upload multiple product images.
- Assign products to categories.
- Set product prices.
- Configure discounted prices.
- Manage product sizes.
- Configure stock for each size.
- Mark products as featured.
- Mark products as new arrivals.
- Hide unavailable products.

---

## 3.4 Category Management

The administrator shall be able to:

- Create categories.
- Edit categories.
- Delete categories.
- Upload category images.
- View all categories.

---

## 3.5 Inventory Management

The administrator shall be able to:

- Update stock quantities.
- View stock availability.
- Identify low-stock products.
- Mark products as out of stock.

---

## 3.6 Order Management

The administrator shall be able to:

- View all orders.
- View complete order details.
- View customer information.
- View ordered products.
- View selected delivery company.
- View shipping price.
- Search orders.
- Filter orders by status.
- Sort orders by date.
- Update order status.

---

## 3.7 Delivery Company Management

The administrator shall be able to:

- View all delivery companies.
- Add delivery companies.
- Edit delivery company information.
- Delete delivery companies.
- Enable delivery companies.
- Disable delivery companies.
- Upload company logos.
- Configure default delivery company (optional).

---

## 3.8 Shipping Rate Management

The administrator shall be able to:

- View shipping rates.
- Configure shipping prices.
- Update shipping prices.
- Associate shipping prices with wilayas.
- Associate shipping prices with delivery companies.

---

## 3.9 Homepage Management

The administrator shall be able to:

- Manage homepage banners.
- Update promotional announcements.
- Configure featured products.
- Configure new arrivals.
- Update homepage sections.

---

## 3.10 Store Settings

The administrator shall be able to:

- Update store information.
- Update store logo.
- Update contact information.
- Update social media links.
- Enable or disable maintenance mode.
- Enable or disable guest checkout.
- Configure store currency.
- Configure general website settings.

---

# 4. System Requirements

The system shall:

- Store all products in the database.
- Store all product images.
- Store all categories.
- Store all product variants.
- Store all orders.
- Store all order items.
- Store all delivery companies.
- Store all shipping rates.
- Store store settings.
- Protect administrator pages.
- Validate all user inputs.
- Display meaningful validation errors.
- Display success messages after successful operations.
- Prevent unauthorized dashboard access.

---

# 5. Business Rules

The platform shall follow these business rules:

- Customers are not required to create an account.
- Only administrators can access the dashboard.
- Every order must contain at least one product.
- Every order must contain customer information.
- Every order must reference one delivery company.
- Every order must reference one wilaya.
- Shipping cost depends on both the selected wilaya and the selected delivery company.
- The shipping price used during checkout shall be stored with the order.
- Products cannot be purchased when stock reaches zero.
- Every product belongs to exactly one category.
- Only enabled delivery companies shall be visible during checkout.
- Orders are confirmed manually by the administrator through a phone call.
- Payment is completed using Cash on Delivery (COD).

---

# 6. Non-Functional Requirements

The system should:

- Be responsive on desktop, tablet, and mobile devices.
- Provide fast page loading.
- Secure administrator authentication using JWT.
- Store passwords using hashing.
- Protect sensitive routes.
- Provide a user-friendly interface.
- Maintain data consistency.
- Support future scalability.

---

# 7. Future Features

The following features are outside the current project scope but may be implemented in future versions:

- Customer accounts
- Wishlist
- Online payment
- Product reviews
- Product ratings
- Discount coupons
- Order tracking
- SMS notifications
- Email notifications
- Push notifications
- Loyalty program
- AI product recommendations
- Multi-language support
- Multi-currency support
- Mobile application