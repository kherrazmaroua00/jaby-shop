# Business Analysis

## 1. Project Name

**Jaby Shop – Women's Fashion E-commerce Platform**

---

# 2. Project Description

Jaby Shop – Women's Fashion E-commerce Platform is a full-stack web application developed to digitalize the sales process of Jaby Shop, a women's clothing store that currently operates through Instagram.

The platform replaces the traditional ordering process through direct messages and phone calls with a modern online shopping experience. Customers can browse products, search and filter collections, add products to their shopping cart, select a delivery company, calculate shipping costs, and place orders without creating an account.

The application consists of two main interfaces:

- Customer Website
- Administration Dashboard

The administration dashboard provides the store owner with a centralized system for managing products, categories, inventory, product images, customer orders, delivery companies, shipping rates, homepage content, and store settings.

The platform is designed to improve business efficiency, simplify store management, and provide a scalable foundation for future enhancements.

---

# 3. Business Problem

Jaby Shop currently relies on Instagram as its primary sales channel.

Customers browse products on Instagram and place orders through direct messages or phone calls. Although this process works for a small number of orders, it becomes difficult to manage as the business grows.

The current business process presents several challenges:

- Orders are managed manually.
- Customer conversations become difficult to organize.
- Product availability is difficult to track.
- Inventory management is entirely manual.
- Customers cannot easily browse all available products.
- Customers cannot search or filter products.
- Shipping prices vary depending on both the selected wilaya and delivery company, making manual calculations time-consuming.
- The store owner cannot easily enable or disable delivery companies.
- Business statistics and sales performance cannot be monitored efficiently.
- There is no centralized database for products, inventory, customers, and orders.

These limitations reduce efficiency and increase the risk of human errors during order processing.

---

# 4. Proposed Solution

Develop a complete full-stack e-commerce platform that centralizes all business operations into a single web application.

The platform will provide:

## Customer Features

- Modern product catalog
- Product search
- Product filtering
- Shopping cart
- Guest checkout
- Delivery company selection
- Automatic shipping cost calculation
- Order confirmation

## Administration Features

- Secure administrator authentication
- Product management
- Category management
- Inventory management
- Product image management
- Order management
- Delivery company management
- Shipping rate management
- Homepage content management
- Store settings management
- Dashboard analytics

The administrator will continue confirming customer orders by phone before shipment, following Jaby Shop's current business workflow.

---

# 5. Project Objectives

The primary objectives of this project are:

- Digitalize Jaby Shop's current Instagram-based selling process.
- Improve the customer shopping experience.
- Reduce manual order management.
- Centralize product management.
- Simplify inventory management.
- Organize customer orders.
- Automate shipping cost calculation.
- Allow administrators to manage delivery companies.
- Allow administrators to configure shipping prices for every wilaya.
- Provide a configurable administration dashboard without modifying the source code.
- Improve operational efficiency.
- Build a scalable architecture capable of supporting future features such as online payments and customer accounts.

---

# 6. Target Audience

The platform targets women across Algeria who are interested in purchasing fashionable clothing online.

The application also serves the store owner by providing a centralized platform for managing products, inventory, shipping configuration, customer orders, and overall business operations.

---

# 7. System Actors

The platform has two primary actors.

## 7.1 Guest Customer

Customers do not need to create an account.

A guest customer can:

- Browse products
- Search products
- Filter products
- View product details
- Select product size
- Add products to the shopping cart
- Update product quantities
- Remove products from the shopping cart
- Choose a delivery company
- Select a wilaya
- View shipping cost
- Complete the checkout form
- Submit an order

---

## 7.2 Administrator

The administrator authenticates using a secure login page.

The administrator can:

- Login securely
- Manage products
- Manage categories
- Upload product images
- Manage inventory
- Manage product variants
- Manage delivery companies
- Enable or disable delivery companies
- Configure shipping rates
- Manage customer orders
- Update order status
- Manage homepage banners
- Manage store settings
- View dashboard analytics

---

# 8. Business Workflow

The business process follows these steps:

1. The administrator logs into the administration dashboard.
2. The administrator manages products, categories, inventory, delivery companies, shipping rates, and website settings.
3. Products become available on the customer website.
4. Customers browse and search products.
5. Customers add products to the shopping cart.
6. Customers choose their wilaya.
7. Customers choose a delivery company.
8. The system automatically calculates the shipping cost.
9. Customers complete the checkout form.
10. The order is stored in the database.
11. The administrator receives the new order.
12. The administrator contacts the customer by phone to confirm the order.
13. The administrator updates the order status.
14. The order is prepared and delivered.

---

# 9. Project Scope

## Included Features

### Customer Website

- Home page
- Product catalog
- Product search
- Product filtering
- Product details
- Shopping cart
- Guest checkout
- Shipping cost calculation
- Delivery company selection
- Order submission

### Administration Dashboard

- Secure login
- Dashboard analytics
- Product management
- Category management
- Inventory management
- Product image management
- Product variant management
- Order management
- Delivery company management
- Shipping rate management
- Homepage content management
- Store settings management

---

## Excluded Features (Future Work)

- Customer accounts
- Online payment
- Wishlist
- Product reviews
- Product ratings
- Discount coupons
- Email notifications
- SMS notifications
- Order tracking
- Loyalty program
- Multi-vendor support
- AI product recommendations

---

# 10. Technologies (Planned)

## Frontend

- Next.js
- React
- Tailwind CSS

---

## Backend

- Express.js (JavaScript, ES modules)

---

## Database

- PostgreSQL

---

## ORM

- Prisma

---

## Authentication

- JWT

---

## Image Storage

- Cloudinary

---

# 11. Expected Outcome

The final application will transform Jaby Shop's manual Instagram-based sales process into a modern and scalable e-commerce platform.

Customers will enjoy a professional shopping experience where they can browse products, calculate shipping costs, choose their preferred delivery company, and submit orders without contacting the store directly.

The administrator will manage products, inventory, delivery companies, shipping rates, customer orders, homepage content, and store settings through a secure administration dashboard.

The project demonstrates modern full-stack software engineering practices, including business analysis, requirements engineering, database design, REST API development, authentication, responsive UI/UX design, cloud image management, deployment, and technical documentation.

---

# 12. Assumptions

The following assumptions are made for the current version of the platform:

- Customers are not required to create an account.
- Payments are completed using Cash on Delivery (COD).
- Orders are confirmed manually by phone before shipment.
- Only authenticated administrators can access the administration dashboard.
- Products are sold only within Algeria.
- Shipping costs depend on both the selected wilaya and the selected delivery company.
- Only active delivery companies are displayed during checkout.
- Inventory is updated manually by the administrator.
- The platform is designed for a single store (Jaby Shop).