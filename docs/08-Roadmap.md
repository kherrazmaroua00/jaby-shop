# Roadmap

## 1. Introduction

This roadmap outlines the planned development phases of the **Jaby Shop – Women's Fashion E-commerce Platform**.

The project will be developed incrementally, with each phase delivering a complete and testable set of features. The roadmap prioritizes the core business requirements first, followed by management tools, optimization, deployment, and future enhancements.

---

# Phase 1 – Project Foundation

## Objective

Establish the technical foundation of the application.

## Tasks

- Create GitHub repositories
- Configure project structure
- Initialize Next.js frontend (JavaScript)
- Initialize Express.js backend (JavaScript ES Modules)
- Configure PostgreSQL database
- Configure Prisma ORM
- Configure environment variables
- Configure Cloudinary
- Connect frontend to backend
- Configure Git workflow
- Create the first Prisma migration
- Seed reference data (Sizes and 58 Algerian Wilayas)

## Deliverables

- Functional development environment
- Connected PostgreSQL database
- Prisma configured
- Initial project architecture
- Ready for feature development

---

# Phase 2 – Administrator Authentication

## Objective

Implement secure administrator authentication.

## Features

- Administrator login
- JWT Authentication
- Password hashing using bcrypt
- Protected routes
- Authentication middleware
- Logout
- Current administrator endpoint

## Deliverables

- Secure administrator access
- Protected dashboard

---

# Phase 3 – Product & Catalog Management

## Objective

Allow administrators to manage the store catalog.

## Features

- Categories CRUD
- Products CRUD
- Product images
- Product variants (sizes)
- Stock management
- Featured products
- New arrivals
- Product publishing
- SEO-friendly product slugs

## Deliverables

- Complete catalog management system

---

# Phase 4 – Customer Website

## Objective

Develop the customer shopping interface.

## Features

- Homepage
- Categories
- Product catalog
- Search
- Product filters
- Product details
- Responsive layout

## Deliverables

- Fully functional customer website

---

# Phase 5 – Shopping Cart

## Objective

Allow customers to prepare their order before checkout.

## Features

- Add products to cart
- Remove products
- Update quantities
- Cart summary
- Persistent cart using Zustand + localStorage (client-side only)
- Calculate subtotal

## Deliverables

- Fully functional shopping cart

> **Note:** Because customers do not create accounts, there is **no Cart table in the database**. The shopping cart exists only in the browser using Zustand and localStorage.

---

# Phase 6 – Checkout & Orders

## Objective

Allow customers to submit orders.

## Features

- Checkout form
- Customer information
- Wilaya selection
- Delivery company selection
- Shipping calculation
- Order creation
- Order confirmation page

## Deliverables

- Complete checkout workflow
- Orders stored in PostgreSQL

---

# Phase 7 – Order Management

## Objective

Allow administrators to process customer orders.

## Features

- View orders
- Search orders
- Filter by status
- Update order status
- View customer information
- View purchased products

## Deliverables

- Complete order management dashboard

---

# Phase 8 – Shipping Management

## Objective

Allow administrators to manage shipping.

## Features

- Delivery Companies CRUD
- Shipping Rates CRUD
- Enable / Disable delivery companies
- Configure shipping prices for every wilaya

## Deliverables

- Flexible shipping configuration

---

# Phase 9 – Store Settings

## Objective

Allow administrators to customize the online store.

## Features

- Store logo
- Contact information
- Social media links
- Homepage banners
- Maintenance mode
- Guest checkout settings

## Deliverables

- Configurable store settings

---

# Phase 10 – Dashboard & Analytics

## Objective

Provide business insights.

## Features

- Total products
- Total orders
- Pending orders
- Confirmed orders
- Delivered orders
- Cancelled orders
- Revenue overview
- Low-stock products
- Recent orders

## Deliverables

- Complete administration dashboard

---

# Phase 11 – Testing & Quality Assurance

## Objective

Ensure reliability and application quality.

## Tasks

- API testing
- UI testing
- Authentication testing
- Form validation
- Performance testing
- Responsive testing
- Bug fixing

## Deliverables

- Stable production-ready application

---

# Phase 12 – Deployment

## Objective

Deploy the application.

## Tasks

- Deploy frontend
- Deploy backend
- Configure production database
- Configure Cloudinary
- Configure environment variables
- Configure domain
- Final production testing

## Deliverables

- Live production website

---

# Future Versions

## Version 2

- Customer accounts
- Login & Registration
- Wishlist
- Favorite products
- Order history

---

## Version 3

- Online payments
- Coupons
- Discount campaigns
- Product reviews
- Product ratings

---

## Version 4

- Email notifications
- SMS notifications
- Push notifications
- Order tracking

---

## Version 5

- Mobile application
- Multi-language support
- Multi-currency support
- Advanced analytics
- AI-powered product recommendations

---

# Success Criteria

The first production release will be considered successful when:

- Administrators can securely manage the store.
- Customers can browse products without creating an account.
- Customers can place orders successfully.
- Shipping costs are calculated correctly.
- Orders are stored reliably.
- Inventory is updated automatically.
- Product stock remains consistent.
- The website is fully responsive.
- The application is deployed and publicly accessible.