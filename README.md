# QUICK SHOPPING DATA

This repository is reserved for the QUICK SHOPPING application's JSON data files and uploaded pictures.

## Structure

- `data/` — JSON files for users, admins, products, categories, carts, wishlists, orders, order items, payments, addresses, reviews, coupons, inventory, delivery, notifications and settings.
- `pictures/products/` — product images.
- `pictures/users/` — customer profile images.
- `pictures/banners/` — homepage banners.
- `backups/` — server-managed backups (do not commit live customer backups).

## Security warning

This repository is public. Do not put real customer details, addresses, password hashes, orders, payment records, private uploads, API keys or production backups here. Use private/server-side storage with restricted permissions for production data.

The browser frontend must call the PHP backend. Do not expose protected JSON data by fetching raw repository files directly from JavaScript.