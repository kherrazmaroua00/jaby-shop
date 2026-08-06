# Use Cases

## 1. Introduction

This document describes the interactions between users and the **Jaby Shop – Women's Fashion E-commerce Platform**. It defines the actors, their goals, and the sequence of actions they perform while using the system.

---

# 2. System Actors

The platform has two primary actors:

- Guest Customer
- Administrator

---

# 3. Guest Customer Use Cases

---

## UC-01 Browse Products

### Actor

Guest Customer

### Description

The customer browses all available products displayed on the website.

### Preconditions

- The website is available.
- Products exist in the database.

### Main Flow

1. Customer opens the website.
2. The system displays the homepage.
3. Featured products and categories are displayed.
4. Customer navigates to the Shop page.
5. The system displays all available products.
6. Customer browses the catalog.

### Alternative Flow

- If no products exist, the system displays **"No Products Found."**

### Postconditions

The customer may continue browsing or select a product.

---

## UC-02 Search and Filter Products

### Actor

Guest Customer

### Description

The customer searches and filters products.

### Preconditions

Products exist.

### Main Flow

1. Customer enters a search keyword.
2. Customer optionally selects filters.
3. The system displays matching products.

### Alternative Flow

If no products match, the system displays **"No Results Found."**

### Postconditions

Matching products are displayed.

---

## UC-03 View Product Details

### Actor

Guest Customer

### Description

The customer views detailed information about a product.

### Preconditions

The selected product exists.

### Main Flow

1. Customer selects a product.
2. System displays:
   - Images
   - Name
   - Description
   - Price
   - Available sizes
   - Stock availability
3. Customer selects a size.
4. Customer selects quantity.

### Postconditions

The product can be added to the shopping cart.

---

## UC-04 Manage Shopping Cart

### Actor

Guest Customer

### Description

The customer manages products inside the shopping cart.

### Main Flow

1. View cart.
2. Add products.
3. Increase quantity.
4. Decrease quantity.
5. Remove products.
6. View subtotal.

### Postconditions

The cart is updated.

---

## UC-05 Checkout

### Actor

Guest Customer

### Description

The customer submits an order.

### Preconditions

The shopping cart contains at least one product.

### Main Flow

1. Customer opens Checkout.
2. Customer enters:
   - Full Name
   - Phone Number
   - Wilaya
   - Commune
   - Address
   - Notes (optional)
3. Customer selects a delivery company.
4. System calculates the shipping price.
5. System displays:
   - Products subtotal
   - Shipping price
   - Final total
6. Customer clicks **Place Order**.
7. System validates the information.
8. System stores the order.
9. System displays an order confirmation page.

### Alternative Flow

- Required fields are missing.
- Selected product is out of stock.
- Selected delivery company is unavailable.

### Postconditions

The order is successfully saved.

---

# 4. Administrator Use Cases

---

## UC-06 Login

### Actor

Administrator

### Preconditions

Administrator account exists.

### Main Flow

1. Administrator enters email.
2. Administrator enters password.
3. System validates credentials.
4. Dashboard opens.

### Alternative Flow

Invalid credentials.

### Postconditions

Administrator is authenticated.

---

## UC-07 View Dashboard

### Actor

Administrator

### Description

Administrator views store statistics.

### Main Flow

System displays:

- Total products
- Total categories
- Total orders
- Pending orders
- Delivered orders
- Recent orders
- Low-stock products
- Revenue statistics (optional)

---

## UC-08 Manage Products

### Actor

Administrator

### Main Flow

Administrator can:

- Add products
- Edit products
- Delete products
- Upload images
- Assign categories
- Configure sizes
- Configure stock
- Configure prices
- Mark products as featured
- Mark products as new arrivals

### Postconditions

Product information is updated.

---

## UC-09 Manage Categories

### Actor

Administrator

### Main Flow

Administrator can:

- Create categories
- Edit categories
- Delete categories
- Upload category images

---

## UC-10 Manage Orders

### Actor

Administrator

### Main Flow

1. Open Orders page.
2. View all orders.
3. Select an order.
4. View:
   - Customer information
   - Ordered products
   - Selected delivery company
   - Shipping price
5. Contact the customer.
6. Update order status.

### Postconditions

Order status is updated.

---

## UC-11 Manage Inventory

### Actor

Administrator

### Main Flow

Administrator can:

- Update stock.
- View remaining stock.
- View low-stock products.
- Mark products as unavailable.

---

## UC-12 Manage Delivery Companies

### Actor

Administrator

### Main Flow

Administrator can:

- View delivery companies.
- Add a company.
- Edit company information.
- Delete a company.
- Enable or disable a company.

### Postconditions

Only active delivery companies are visible to customers.

---

## UC-13 Configure Shipping Rates

### Actor

Administrator

### Main Flow

1. Open Shipping Rates.
2. Select a wilaya.
3. Select a delivery company.
4. Enter the shipping price.
5. Save changes.

### Postconditions

Shipping prices are updated.

---

## UC-14 Manage Store Settings

### Actor

Administrator

### Main Flow

Administrator can:

- Update the store logo.
- Update contact information.
- Update social media links.
- Enable or disable maintenance mode.
- Configure homepage banners.
- Update general website settings.

### Postconditions

Store settings are updated.

---

# 5. Overall Business Workflow

1. Administrator logs into the dashboard.
2. Administrator manages categories.
3. Administrator manages products and inventory.
4. Administrator configures delivery companies.
5. Administrator configures shipping rates.
6. Products become available on the website.
7. Customer browses products.
8. Customer adds products to the shopping cart.
9. Customer enters delivery information.
10. Customer selects a delivery company.
11. System calculates the shipping cost.
12. Customer submits the order.
13. The order is saved.
14. Administrator receives the order.
15. Administrator contacts the customer.
16. Administrator confirms the order.
17. Order is prepared.
18. Delivery company ships the order.
19. Order is delivered.

---

# 6. Use Case Diagram (Text Version)

## Guest Customer

- Browse Products
- Search Products
- Filter Products
- View Product Details
- Manage Shopping Cart
- Checkout
- Select Delivery Company
- Submit Order

---

## Administrator

- Login
- View Dashboard
- Manage Products
- Manage Categories
- Manage Inventory
- Manage Orders
- Manage Delivery Companies
- Configure Shipping Rates
- Manage Store Settings
- Update Order Status