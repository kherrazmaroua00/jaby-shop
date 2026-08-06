# Database Design

## 1. Introduction

This document describes the database design of the **Jaby Shop – Women's Fashion E-commerce Platform**.

The application uses a relational database implemented with **PostgreSQL** and **Prisma ORM**.

The database is designed to support the complete business workflow of the platform, including:

- Administrator authentication
- Product catalog management
- Product categories
- Product images
- Product variants (sizes and inventory)
- Delivery companies
- Shipping rates
- Algerian wilayas
- Customer orders
- Store settings

The database follows the principles of normalization to reduce data redundancy, maintain data integrity, and support future scalability.

Money values are stored as **Int** representing whole Algerian Dinars (DZD). Since the project is built using JavaScript, this avoids floating-point and Decimal arithmetic issues.

---

# 2. Database Entities

The platform contains the following entities:

- Admin
- Category
- Product
- ProductImage
- Size
- ProductVariant
- Wilaya
- DeliveryCompany
- ShippingRate
- StoreSettings
- Order
- OrderItem

---

# 3. Entity Descriptions

## 3.1 Admin

Stores administrator accounts.

Only administrators can authenticate and access the dashboard.

Passwords are hashed using **bcrypt** with a **cost factor of 12** before being stored in the database.

| Field | Type | Description |
|--------|------|-------------|
| id | UUID | Primary Key |
| name | String | Administrator name |
| email | String | Unique email address |
| password | String | bcrypt hashed password |
| createdAt | DateTime | Account creation date |
| updatedAt | DateTime | Last update date |

---

## 3.2 Category

Stores clothing categories.

Examples:

- Dresses
- Blazers
- Tops
- Shirts
- Pants
- Skirts
- Accessories

| Field | Type | Description |
|--------|------|-------------|
| id | UUID | Primary Key |
| name | String | Category name |
| slug | String | Unique SEO-friendly URL |
| image | String | Category image |
| createdAt | DateTime | Creation date |
| updatedAt | DateTime | Last update |

### Relationships

One Category can contain many Products.

---

## 3.3 Product

Stores all clothing products displayed on the customer website.

| Field | Type | Description |
|--------|------|-------------|
| id | UUID | Primary Key |
| title | String | Product title |
| slug | String | Unique SEO-friendly URL |
| description | Text | Product description |
| price | Int | Product price (whole DZD) |
| discountPrice | Int | Discounted price (optional) |
| featured | Boolean | Featured product |
| newArrival | Boolean | New collection |
| published | Boolean | Determines whether the product is visible on the customer website |
| categoryId | UUID | Foreign Key |
| createdAt | DateTime | Creation date |
| updatedAt | DateTime | Last update |

### Relationships

- One Product belongs to one Category.
- One Product has many ProductImages.
- One Product has many ProductVariants.

---

## 3.4 ProductImage

Stores multiple images for every product.

A product can have several images displayed in the product gallery.

| Field | Type | Description |
|--------|------|-------------|
| id | UUID | Primary Key |
| productId | UUID | Foreign Key |
| imageUrl | String | Image URL |
| displayOrder | Int | Image display order |
| createdAt | DateTime | Upload date |

The image with the lowest `displayOrder` value is used as the primary product image on the shop page.

### Relationships

One Product can have many ProductImages.

---

## 3.5 Size

Stores available clothing sizes.

Examples:

- XS
- S
- M
- L
- XL
- XXL

| Field | Type | Description |
|--------|------|-------------|
| id | UUID | Primary Key |
| name | String | Size name |
| sortOrder | Int | Display order of sizes |

Examples

XS → 1
S  → 2
M  → 3
L  → 4
XL → 5
XXL → 6

### Relationships

One Size can belong to many ProductVariants.

---

## 3.6 ProductVariant

Stores stock information for every product size.

Example:

Black Dress

- Size S → 10 pieces
- Size M → 5 pieces
- Size L → 0 pieces

| Field | Type | Description |
|--------|------|-------------|
| id | UUID | Primary Key |
| productId | UUID | Foreign Key |
| sizeId | UUID | Foreign Key |
| stock | Integer | Available quantity |

### Relationships

- One Product has many ProductVariants.
- One Size can belong to many ProductVariants.

### Business Rule

Each **Product + Size** combination must be unique.

This is enforced using a **unique composite constraint** on:

(productId, sizeId)

This prevents duplicate stock records for the same product size.

---

## 3.7 Wilaya

Stores the official list of the **58 Algerian Wilayas**.

These records are seeded once during application setup and are considered reference data.

| Field | Type | Description |
|--------|------|-------------|
| id | UUID | Primary Key |
| code | Int | Official Algerian wilaya code (01–58) |
| name | String | Wilaya name |

The `code` field stores the official Algerian wilaya number (01–58). It is used for sorting wilayas in the correct order and for compatibility with delivery company APIs.

Examples:

- Alger
- Oran
- Chlef
- Constantine
- Annaba

### Relationships

One Wilaya can have many ShippingRates.

One Wilaya can appear in many Orders.

---

## 3.8 DeliveryCompany

Stores the delivery companies used by the store.

The administrator can enable or disable companies at any time.

Examples:

- Yalidine
- ZR Express
- EMS
- Ecotrack

| Field | Type | Description |
|--------|------|-------------|
| id | UUID | Primary Key |
| name | String | Company name |
| logo | String | Company logo |
| phone | String | Contact number |
| isActive | Boolean | Indicates whether customers can select this company |
| createdAt | DateTime | Creation date |
| updatedAt | DateTime | Last update |
---

## 3.9 ShippingRate

Stores the shipping price for every Wilaya and Delivery Company combination.

The administrator can configure different shipping prices depending on the selected delivery company.

Example:

| Wilaya | Delivery Company | Price |
|---------|------------------|------:|
| Alger | Yalidine | 400 |
| Alger | ZR Express | 350 |
| Oran | Yalidine | 600 |

| Field | Type | Description |
|--------|------|-------------|
| id | UUID | Primary Key |
| wilayaId | UUID | Foreign Key |
| deliveryCompanyId | UUID | Foreign Key |
| price | Int | Shipping price (whole DZD) |
| createdAt | DateTime | Creation date |
| updatedAt | DateTime | Last update |

### Relationships

- One Wilaya has many ShippingRates.
- One DeliveryCompany has many ShippingRates.

---

## 3.10 StoreSettings

Stores the general configuration of the online store.

Unlike other tables, this table is intended to contain **only one record** representing the store configuration.

The singleton behavior is enforced at the **application/service layer** using a fixed known ID, rather than by a database constraint.

| Field | Type | Description |
|--------|------|-------------|
| id | UUID | Primary Key |
| storeName | String | Store name |
| logo | String | Store logo |
| phone | String | Contact phone |
| email | String | Contact email |
| facebook | String | Facebook page |
| instagram | String | Instagram page |
| tiktok | String | TikTok page |
| maintenanceMode | Boolean | Maintenance mode status |
| guestCheckoutEnabled | Boolean | Enable or disable guest checkout |
| createdAt | DateTime | Creation date |
| updatedAt | DateTime | Last update |

---

## 3.11 Order

Stores customer orders.

Customers do **not** create accounts.

Their delivery information is stored directly inside the Order table.

| Field | Type | Description |
|--------|------|-------------|
| id | UUID | Primary Key |
| customerName | String | Customer full name |
| phone | String | Customer phone number |
| wilayaId | UUID | Selected wilaya |
| deliveryCompanyId | UUID | Selected delivery company |
| commune | String | Customer commune |
| address | String | Delivery address |
| note | String | Optional customer note |
| shippingPrice | Int | Shipping cost (whole DZD) |
| subtotal | Int | Products total before shipping |
| totalPrice | Int | Final order total |
| status | Enum | Order status |
| createdAt | DateTime | Order date |
| updatedAt | DateTime | Last update |

### Order Status

- Pending
- Confirmed
- Processing
- Shipped
- Delivered
- Cancelled

### Relationships

- One Wilaya can have many Orders.
- One DeliveryCompany can have many Orders.
- One Order contains many OrderItems.

---

## 3.12 OrderItem

Stores every product included in an order.

Historical order information must remain unchanged even if products are later edited or deleted.

For this reason, product information is copied into the OrderItem at the time of purchase.

| Field | Type | Description |
|--------|------|-------------|
| id | UUID | Primary Key |
| orderId | UUID | Foreign Key |
| productVariantId | UUID | Foreign Key |
| productTitle | String | Product title at purchase time |
| sizeName | String | Selected size |
| quantity | Int | Purchased quantity |
| unitPrice | Int | Product price at purchase time |
| createdAt | DateTime | Creation date |

### Relationships

- One Order has many OrderItems.
- One ProductVariant can appear in many OrderItems.

---

# 4. Database Relationships

```
Category
1 ─────────────── N Product

Product
1 ─────────────── N ProductImage

Product
1 ─────────────── N ProductVariant

Size
1 ─────────────── N ProductVariant

Wilaya
1 ─────────────── N ShippingRate

DeliveryCompany
1 ─────────────── N ShippingRate

Wilaya
1 ─────────────── N Order

DeliveryCompany
1 ─────────────── N Order

Order
1 ─────────────── N OrderItem

ProductVariant
1 ─────────────── N OrderItem
```

---

# 5. Entity Relationship Diagram (Text Version)

```text
Admin

Category
    │
    ▼
Product
    │
    ├────────► ProductImage
    │
    └────────► ProductVariant
                     │
                     ▼
                   Size

Wilaya
      │
      └────────► ShippingRate ◄──────── DeliveryCompany

Order
    │
    ├────────► Wilaya
    ├────────► DeliveryCompany
    └────────► OrderItem
                     │
                     ▼
              ProductVariant

StoreSettings
```

---

# 6. Database Constraints

The database enforces the following rules:

- Administrator email addresses must be unique.
- Category names must be unique.
- Category slugs must be unique.
- Product slugs must be unique.
- Every product belongs to one category.
- Every product must contain at least one image.
- Every ProductVariant must reference a valid Product.
- Every ProductVariant must reference a valid Size.
- Each Product + Size combination must be unique.
- Product stock cannot be negative.
- Every ShippingRate must reference one Wilaya and one DeliveryCompany.
- Every Order must contain at least one OrderItem.
- Every Order must reference one Wilaya.
- Every Order must reference one DeliveryCompany.
- Deleted products must never affect historical order data.

---

# 7. Recommended Database Indexes

To improve query performance, the following indexes are recommended:

- Product.slug
- Product.categoryId
- Product.featured
- Product.newArrival
- Product.published
- Category.slug
- ProductVariant.productId
- ProductVariant.sizeId
- ShippingRate.wilayaId
- ShippingRate.deliveryCompanyId
- Order.status
- Order.createdAt
- Order.phone

---

# 8. Future Database Extensions

The database is designed to support future features without major structural changes.

Possible future extensions include:

- Customer accounts
- Online payment
- Wishlist
- Product reviews
- Product ratings
- Coupons
- Discount campaigns
- Favorite products
- Push notifications
- SMS notifications
- Email notifications
- AI product recommendations
- Multi-language supportƒ
- Multi-currency support

---

# 9. Database Summary

The Jaby Shop database is designed around a guest checkout workflow, where customers can browse products and place orders without creating an account.

The design separates products, inventory, shipping configuration, and orders into independent entities, making the system scalable, maintainable, and easy to extend.

By using PostgreSQL, Prisma ORM, UUID primary keys, normalized relationships, whole-DZD integer pricing, and proper database constraints, the platform provides a solid foundation for a modern e-commerce application while remaining flexible for future enhancements.