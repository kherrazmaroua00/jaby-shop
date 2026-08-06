# Project Architecture

## 1. Introduction

This document describes the software architecture of the **Jaby Shop – Women's Fashion E-commerce Platform**.

The application follows a **three-tier architecture**, separating the presentation layer, business logic layer, and data layer. This architecture improves maintainability, scalability, security, and code organization.

The system consists of two primary interfaces:

- Customer Website
- Administrator Dashboard

Both interfaces communicate with a single backend REST API.

---

# 2. High-Level Architecture

```text
                    Customer
                        │
                        │
                        ▼
        ┌────────────────────────────┐
        │      Next.js Frontend      │
        │                            │
        │ - Customer Website         │
        │ - Admin Dashboard          │
        └─────────────┬──────────────┘
                      │
                 HTTP / REST API
                      │
                      ▼
        ┌────────────────────────────┐
        │      Express.js API        │
        │                            │
        │ Authentication             │
        │ Business Logic             │
        │ Validation                 │
        │ File Upload                │
        └─────────────┬──────────────┘
                      │
                Prisma ORM
                      │
                      ▼
        ┌────────────────────────────┐
        │ PostgreSQL Database        │
        └────────────────────────────┘
                      ▲
                      │
                 Cloudinary
             (Product Images)
```

---

# 3. System Components

The application consists of five major components.

---

## Frontend

Built using:

- Next.js
- React
- Tailwind CSS

Responsibilities:

- Display the customer website
- Display the administrator dashboard
- Manage application state
- Handle user interactions
- Consume REST APIs
- Display server responses

---

## Backend API

Built using:

- Express.js
- JavaScript (ES Modules)

Responsibilities:

- Process HTTP requests
- Authenticate administrators
- Validate incoming requests
- Execute business logic
- Manage products
- Manage orders
- Manage shipping
- Manage inventory
- Return JSON responses

The backend uses **JSDoc comments** to document functions and improve editor autocomplete instead of relying on TypeScript.

---

## Database

Built using:

- PostgreSQL

Responsibilities:

- Store products
- Store categories
- Store inventory
- Store orders
- Store delivery companies
- Store shipping rates
- Store settings

---

## ORM

Built using:

- Prisma ORM

Responsibilities:

- Map database tables to JavaScript models
- Execute SQL queries
- Handle relationships
- Simplify CRUD operations

---

## Image Storage

Built using:

- Cloudinary

Responsibilities:

- Store product images
- Optimize images
- Deliver images efficiently
- Reduce backend storage requirements

---

# 4. Client Architecture

The frontend contains two independent applications.

---

## Customer Website

Accessible without authentication.

Main pages:

- Home
- Shop
- Categories
- Product Details
- Shopping Cart
- Checkout
- Order Confirmation

---

## Administrator Dashboard

Accessible only after administrator authentication.

Main pages:

- Dashboard
- Products
- Categories
- Orders
- Delivery Companies
- Shipping Rates
- Store Settings

---

# 5. Backend Architecture

The backend follows a **feature-based architecture**.

Each feature contains everything related to that module:

- Routes
- Controller
- Service
- Validation Schemas

This keeps features isolated and makes the application easier to scale.

```text
Request

↓

Route

↓

Controller

↓

Service

↓

Prisma ORM

↓

PostgreSQL

↓

JSON Response
```

---

## Responsibilities

### Routes

- Define API endpoints
- Connect endpoints to controllers

Example:

```
GET /api/products
```

---

### Controllers

Responsibilities:

- Receive requests
- Read request parameters
- Validate request using Zod
- Call services
- Return HTTP responses

---

### Services

Contain the application's business logic.

Examples:

- Create order
- Calculate shipping
- Authenticate administrator
- Update inventory
- Publish products

---

### Prisma

Responsible for communication with PostgreSQL.

Services never execute raw SQL directly unless absolutely necessary.

---

# 6. Authentication Flow

Only administrators authenticate.

Authentication uses JWT.

```text
Administrator Login

↓

Email + Password

↓

Express API

↓

bcrypt Password Verification

↓

JWT Generated

↓

JWT Returned

↓

Frontend Stores Token

↓

Protected Requests

↓

JWT Verification

↓

Access Granted
```
---

# 7. Product Management Flow

```text
Administrator

        │
        ▼

Login to Dashboard

        │
        ▼

Create / Edit Product

        │
        ▼

Upload Images

        │
        ▼

Cloudinary

        │
        ▼

Image URLs Returned

        │
        ▼

Save Product + Variants

        │
        ▼

PostgreSQL

        │
        ▼

Published Product

        │
        ▼

Visible on Customer Website
```

---

# 8. Customer Shopping Flow

```text
Customer

        │
        ▼

Browse Products

        │
        ▼

Search / Filter

        │
        ▼

View Product Details

        │
        ▼

Select Size

        │
        ▼

Add to Cart

        │
        ▼

Shopping Cart

        │
        ▼

Checkout

        │
        ▼

Enter Delivery Information

        │
        ▼

Select Wilaya

        │
        ▼

Select Delivery Company

        │
        ▼

Shipping Calculated

        │
        ▼

Place Order

        │
        ▼

Order Saved

        │
        ▼

Administrator Receives Order
```

---

# 9. Order Processing Flow

```text
Customer Places Order

        │
        ▼

Status = Pending

        │
        ▼

Administrator Reviews Order

        │
        ▼

Phone Confirmation

        │
        ▼

Status = Confirmed

        │
        ▼

Prepare Package

        │
        ▼

Delivery Company Ships Package

        │
        ▼

Status = Delivered
```

---

# 10. Image Upload Flow

```text
Administrator

        │
        ▼

Upload Image

        │
        ▼

Express API

        │
        ▼

Cloudinary

        │
        ▼

Receive Image URL

        │
        ▼

Save URL in Database

        │
        ▼

Image Displayed on Website
```

---

# 11. Project Folder Structure

## Frontend

```text
frontend/
│
├── app/
│
├── components/
│
├── features/
│
├── hooks/
│
├── lib/
│
├── services/
│
├── store/
│
├── utils/
│
├── public/
│
└── package.json
```

---

## Backend

The backend follows a **feature-based architecture**.

```text
backend/
│
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.js
│
├── src/
│
│   ├── config/
│   │
│   ├── lib/
│   │
│   ├── middleware/
│   │
│   ├── utils/
│   │
│   ├── modules/
│   │
│   │   ├── auth/
│   │   │      auth.routes.js
│   │   │      auth.controller.js
│   │   │      auth.service.js
│   │   │      auth.schemas.js
│   │
│   │   ├── products/
│   │   │      product.routes.js
│   │   │      product.controller.js
│   │   │      product.service.js
│   │   │      product.schemas.js
│   │
│   │   ├── categories/
│   │   ├── sizes/
│   │   ├── wilayas/
│   │   ├── delivery-companies/
│   │   ├── shipping-rates/
│   │   ├── orders/
│   │   ├── dashboard/
│   │   └── settings/
│   │
│   ├── app.js
│   └── server.js
│
├── .env
├── package.json
└── README.md
```

Each feature module is responsible for its own routes, controllers, services, and Zod validation schemas.

This structure improves scalability and keeps related files together.

---

# 12. Security Architecture

The application implements multiple security layers.

Authentication

- JWT Authentication
- bcrypt Password Hashing (Cost Factor 12)

Authorization

- Protected Administrator Routes
- Role-based access (Administrator only)

Validation

- Zod Request Validation
- Input Sanitization

Infrastructure

- CORS Configuration
- Environment Variables
- Secure HTTP Headers
- Prisma ORM against SQL Injection

---

# 13. Scalability

The architecture is designed to support future enhancements without major structural changes.

Future improvements include:

- Customer accounts
- Online payments
- Wishlist
- Product reviews
- Coupons
- Email notifications
- SMS notifications
- Push notifications
- Mobile application
- Multi-language support
- Multi-currency support
- Analytics
- AI-powered product recommendations

---

# 14. Technology Stack

| Layer | Technology |
|--------|------------|
| Frontend | Next.js |
| UI Library | React |
| Styling | Tailwind CSS |
| Backend | Express.js |
| Language | JavaScript (ES Modules) |
| Database | PostgreSQL |
| ORM | Prisma |
| Authentication | JWT |
| Password Hashing | bcrypt |
| Validation | Zod |
| Image Storage | Cloudinary |
| Version Control | Git & GitHub |
| Deployment | Vercel (Frontend), Render/Railway (Backend), Neon PostgreSQL |

---

# 15. Architecture Summary

The Jaby Shop architecture separates the presentation layer, business logic layer, and data layer into independent components.

The backend follows a **feature-based architecture**, making every business feature self-contained and easy to maintain.

Customers can browse products and place orders without creating an account, while administrators securely manage products, inventory, shipping, and orders through a protected dashboard.

By combining **Next.js**, **Express.js**, **PostgreSQL**, **Prisma ORM**, **Cloudinary**, **JWT**, and **Zod**, the platform provides a modern, scalable, and production-ready architecture suitable for future growth and additional features.