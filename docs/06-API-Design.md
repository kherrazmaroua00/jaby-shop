# API Design

## 1. Introduction

This document defines the REST API design for the **Jaby Shop – Women's Fashion E-commerce Platform**.

The API acts as the communication layer between the frontend application and the backend server.

It enables:

- Customers to browse products and place orders without creating an account.
- Administrators to securely manage the entire online store.

The API follows RESTful principles and exchanges data using **JSON**.

---

# 2. Base URL

## Development

```
http://localhost:5000/api
```

## Production

```
https://your-domain.com/api
```

---

# 3. Authentication

Only administrators authenticate.

Authentication is implemented using **JSON Web Tokens (JWT)**.

Protected endpoints require a valid JWT.

Guest customers can:

- Browse products
- View product details
- Search products
- Filter products
- Place orders

without authentication.

---

# 4. API Modules

The API is divided into the following modules:

- Authentication
- Categories
- Products
- Sizes
- Wilayas
- Orders
- Delivery Companies
- Shipping Rates
- Store Settings
- Dashboard

---

# 5. Authentication API

## Login

**POST**

```
/auth/login
```

### Request

```json
{
  "email": "admin@example.com",
  "password": "password123"
}
```

### Response

```json
{
  "token": "...",
  "admin": {
    "id": "uuid",
    "name": "Admin",
    "email": "admin@example.com"
  }
}
```

---

## Logout

**POST**

```
/auth/logout
```

Protected Route

### Response

```json
{
  "message": "Logged out successfully."
}
```

---

## Get Current Administrator

**GET**

```
/auth/me
```

Protected Route

---

# 6. Categories API

## Get All Categories

**GET**

```
/categories
```

Public Route

---

## Get Category

**GET**

```
/categories/:slug
```

Public Route

---

## Create Category

**POST**

```
/categories
```

Protected Route

---

## Update Category

**PUT**

```
/categories/:id
```

Protected Route

---

## Delete Category

**DELETE**

```
/categories/:id
```

Protected Route

---

# 7. Products API

## Get All Products

**GET**

```
/products
```

Public Route

Supports:

- Search
- Category
- Size
- Price
- Pagination
- Featured Products
- New Arrivals

Example

```
/products?search=dress&page=1
```

---

## Get Product

**GET**

```
/products/:slug
```

Public Route

---

## Create Product

**POST**

```
/products
```

Protected Route

---

## Update Product

**PUT**

```
/products/:id
```

Protected Route

---

## Delete Product

**DELETE**

```
/products/:id
```

Protected Route

---

## Publish / Unpublish Product

**PATCH**

```
/products/:id/publish
```

Protected Route

Example

```json
{
  "published": true
}
```

---

## Upload Product Images

**POST**

```
/products/:id/images
```

Protected Route

---

## Delete Product Image

**DELETE**

```
/products/images/:imageId
```

Protected Route

---

## Product Variants

### Add Product Variant

**POST**

```
/products/:id/variants
```

Protected Route

Example

```json
{
  "sizeId": "uuid",
  "stock": 15
}
```

---

### Update Product Variant

**PATCH**

```
/products/variants/:variantId
```

Protected Route

Example

```json
{
  "stock": 10
}
```

---

# 8. Sizes API

Sizes are reference data managed by administrators.

## Get All Sizes

**GET**

```
/sizes
```

Public Route

---

## Create Size

**POST**

```
/sizes
```

Protected Route

---

## Update Size

**PUT**

```
/sizes/:id
```

Protected Route

---

## Delete Size

**DELETE**

```
/sizes/:id
```

Protected Route

---

# 9. Wilayas API

Wilayas are seeded reference data.

Customers use them during checkout.

## Get All Wilayas

**GET**

```
/wilayas
```

Public Route

Returns all 58 Algerian wilayas.

---
# 10. Orders API

Customers do not create accounts.

Orders are placed as guests.

---

## Create Order

**POST**

```
/orders
```

Guest Route

### Request

```json
{
  "customerName": "Sara Ahmed",
  "phone": "0550123456",
  "wilayaId": "550e8400-e29b-41d4-a716-446655440000",
  "deliveryCompanyId": "3f1bb57f-95d2-4d85-a6e0-f5c09a123456",
  "commune": "Bab Ezzouar",
  "address": "Rue Ahmed Zabana",
  "note": "Please call before delivery.",
  "items": [
    {
      "productVariantId": "4d4d85d0-0d76-4d43-b42d-7dfbc53d5b3f",
      "quantity": 2
    },
    {
      "productVariantId": "aa3ef54f-8c11-49f3-bbaf-9d1ab6c48f42",
      "quantity": 1
    }
  ]
}
```

---

## Get All Orders

**GET**

```
/orders
```

Protected Route

Supports:

- Search
- Status
- Date
- Pagination

---

## Get Order Details

**GET**

```
/orders/:id
```

Protected Route

---

## Update Order Status

**PATCH**

```
/orders/:id/status
```

Protected Route

Example

```json
{
  "status": "Confirmed"
}
```

---

## Delete Order (Optional)

**DELETE**

```
/orders/:id
```

Protected Route

---

# 11. Delivery Companies API

## Get All Delivery Companies

**GET**

```
/delivery-companies
```

Public Route

Returns only active companies.

---

## Create Delivery Company

**POST**

```
/delivery-companies
```

Protected Route

---

## Update Delivery Company

**PUT**

```
/delivery-companies/:id
```

Protected Route

---

## Delete Delivery Company

**DELETE**

```
/delivery-companies/:id
```

Protected Route

---

## Enable / Disable Delivery Company

**PATCH**

```
/delivery-companies/:id/status
```

Protected Route

Example

```json
{
  "isActive": true
}
```

---

# 12. Shipping Rates API

## Get Shipping Rates

**GET**

```
/shipping-rates
```

Protected Route

---

## Calculate Shipping Price

**GET**

```
/shipping-rates/calculate
```

Example

```
/shipping-rates/calculate?wilayaId=<uuid>&deliveryCompanyId=<uuid>
```

### Response

```json
{
  "shippingPrice": 600
}
```

---

## Create Shipping Rate

**POST**

```
/shipping-rates
```

Protected Route

---

## Update Shipping Rate

**PUT**

```
/shipping-rates/:id
```

Protected Route

---

## Delete Shipping Rate

**DELETE**

```
/shipping-rates/:id
```

Protected Route

---

# 13. Store Settings API

## Get Store Settings

**GET**

```
/settings
```

Public Route

---

## Update Store Settings

**PUT**

```
/settings
```

Protected Route

The administrator can update:

- Store name
- Logo
- Contact information
- Social media links
- Maintenance mode
- Guest checkout settings

---

# 14. Dashboard API

## Dashboard Statistics

**GET**

```
/dashboard
```

Protected Route

Returns:

- Total Products
- Published Products
- Total Orders
- Pending Orders
- Confirmed Orders
- Delivered Orders
- Cancelled Orders
- Revenue
- Low Stock Products
- Recent Orders

---

# 15. HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | Success |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Validation Error |
| 500 | Internal Server Error |

---

# 16. Error Response Format

Example

```json
{
  "success": false,
  "message": "Product not found."
}
```

---

# 17. Success Response Format

Example

```json
{
  "success": true,
  "message": "Product created successfully.",
  "data": {}
}
```

---

# 18. API Security

The API implements the following security measures:

- JWT Authentication
- Password Hashing using bcrypt
- Protected Administrator Routes
- Input Validation
- Input Sanitization
- Secure HTTP Headers
- CORS Configuration
- Environment Variables

Since the backend is implemented using **JavaScript (ES Modules)** and does **not** use static type checking, **Zod validation is required on every write endpoint** (`POST`, `PUT`, `PATCH`).

Zod acts as the primary defense against malformed or invalid client input and is considered a core part of the API architecture, not an optional enhancement.

---

# 19. Future API Extensions

Future versions of the API may include:

- Customer Authentication
- Wishlist API
- Payment API
- Reviews API
- Ratings API
- Coupons API
- Notifications API
- Analytics API
- Mobile API
- AI Recommendation API

---

# 20. API Design Summary

The Jaby Shop API is designed around a **guest checkout workflow**, allowing customers to browse products and place orders without creating an account while providing administrators with a secure dashboard for managing the business.

The API follows RESTful principles, separates public and protected endpoints, uses JWT for administrator authentication, validates all incoming data with Zod, and supports future expansion without requiring major architectural changes.