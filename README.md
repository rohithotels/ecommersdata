# QUICK SHOPPING DATA

This repository stores sample JSON catalog data and product picture assets for the QUICK SHOPPING frontend.

## Structure
- data/ — JSON collections for users, admins, products, categories, carts, wishlists, orders, order items, payments, addresses, reviews, coupons, inventory, delivery, notifications and settings.
- pictures/products/ — generated product-category photographs.
- pictures/users/ — reserved for profile pictures.
- pictures/banners/ — reserved for homepage banner assets.
- backups/ — placeholder only; do not commit production backups here.

## Current sample catalogue
- data/products.json contains exactly 50 active demo product records.
- data/categories.json contains eight categories: Men's Clothing, Women's Clothing, Smartphones, Electronics, Sports, Books, Home & Kitchen and Accessories.
- pictures/products/ contains fashion.jpg, mobile.jpg, electronics.jpg, sports.jpg and books.jpg.

## Security
This repository is public. The JSON files contain demo data only. Never commit real customer names, contact details, addresses, password hashes, payment details, private profile images, API keys or production backups.

In production, keep live JSON files and uploaded customer images in protected GoDaddy server storage outside the public web root. The PHP backend should read/write those files and expose validated API endpoints. Browser JavaScript must not write directly to protected JSON data.

## Product catalogue and images

- The catalogue contains 10 men's clothing products, 10 women's clothing products, 10 smartphones and 20 other products.
- Each active product has a distinct image URL, descriptive alt text, price, MRP, discount, rating and category assignment.
- Product images are checked before appearing on the homepage, search results, product details and virtual try-on wardrobe.
- Sample prices, ratings and discounts are illustrative demo catalogue values and should be replaced with verified store inventory before launch.
- To self-host photographs, download images permitted by their source license into `pictures/products/` and replace each `image` URL with the corresponding repository path.
