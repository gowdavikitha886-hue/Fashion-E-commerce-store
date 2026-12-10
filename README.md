# Fashion-E-commerce-store
# Maison V: Fashion E-Commerce Store

A single-file fashion store prototype built with HTML, CSS and JavaScript. Data is saved in the browser's `localStorage`. There is no real backend.

## Run in VS Code

1. Put `index.html` and `README.md` in one folder.
2. Open the folder in VS Code (**File > Open Folder**).
3. Install the **Live Server** extension, right-click `index.html` and choose **Open with Live Server**. You can also double-click the file to open it in a browser.

## Demo logins

| Role | Email | Password |
|---|---|---|
| Admin | admin@fashionstore.com | Admin123 |
| Customer | user@fashionstore.com | User123 |

New accounts are always customer accounts. Passwords need at least 6 characters, with a letter and a number.

## Features

**Shop**
- Product search and category filter
- Stock display, with out-of-stock items disabled

**Customer**
- Registration, login and logout
- Cart with quantity changes and delivery charge (free above ₹1,999)
- Simulated checkout (Cash on Delivery, UPI, Card)
- Order history with status

**Admin**
- Totals for products, customers, orders and revenue
- Add and delete products
- Update order status
- View registered users

## How to test

1. Create a new account, log out, then log in with it.
2. Try registering the same email again. It should be rejected.
3. Add items to the cart and place an order.
4. Log in as admin and change that order's status.
5. Log back in as the customer and check **My account**.

## Reset demo data

Open the browser console (F12) and run:

```js
localStorage.clear(); location.reload();
```

This erases all saved accounts, products, carts and orders for the site.

## Limitations

- Passwords are stored as plain text in the browser. Do not use a real password.
- Admin access is checked only in the browser, so it is not secure.
- Payments are simulated. No card or UPI details are collected.
- Not yet included: wishlist, reviews, feedback and enquiries, size and color variants, coupons, product editing, category and brand management, order tracking timeline, size recommendation.

## Future migration to Spring Boot and MySQL

This is a plan only. None of it is implemented.

1. Create a Spring Boot (Maven) project with Spring Web, Spring Data JPA, Spring Security and the MySQL driver.
2. Create entities: `User`, `Product`, `CartItem`, `Order`, `OrderItem`.
3. Organise code into `controller`, `service`, `repository`, `model`, `dto` and `config` packages.
4. Hash passwords with BCrypt and enforce admin roles on the server.
5. Replace the `load()` and `save()` calls with `fetch()` requests to REST endpoints.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/auth/register | Create account |
| POST | /api/auth/login | Log in |
| GET | /api/products | List products |
| POST | /api/admin/products | Add product |
| DELETE | /api/admin/products/{id} | Delete product |
| GET, POST, PUT | /api/cart | View and update cart |
| GET, POST | /api/orders | View and place orders |
| PUT | /api/admin/orders/{id}/status | Update order status |
