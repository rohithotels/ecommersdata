# QUICK SHOPPING DATA

This repository stores sample JSON catalog data and product picture assets for the QUICK SHOPPING frontend.

## Structure
- data/ — JSON collections for users, admins, products, categories, carts, wishlists, orders, order items, payments, addresses, reviews, coupons, inventory, delivery, notifications and settings.
- pictures/products/ — generated product-category photographs.
- pictures/users/ — reserved for profile pictures.
- pictures/banners/ — reserved for homepage banner assets.
- backups/ — placeholder only; do not commit production backups here.

## Current sample catalogue
- data/products.json contains 49 active demo product records after duplicate-image cleanup.
- data/categories.json contains Fashion, Mobile, Electronics, Sports and Books.
- pictures/products/ contains fashion.jpg, mobile.jpg, electronics.jpg, sports.jpg and books.jpg.

## Security
This repository is public. The JSON files contain demo data only. Never commit real customer names, contact details, addresses, password hashes, payment details, private profile images, API keys or production backups.

In production, keep live JSON files and uploaded customer images in protected GoDaddy server storage outside the public web root. The PHP backend should read/write those files and expose validated API endpoints. Browser JavaScript must not write directly to protected JSON data.

## Product catalogue and images

- The catalogue currently contains 49 unique-image sample products across Fashion, Mobile, Electronics, Sports and Books.
- Each active product has a distinct image URL in `data/products.json`; repeated product photographs have been removed.
- Product images are checked by the storefront before products appear; products whose primary image cannot load are excluded from the homepage, results and product-detail page.
- Sample prices and demo ratings are illustrative and should be replaced with actual store inventory and verified prices before launch.
- To self-host photographs, download images permitted by their source license into `pictures/products/` and replace each `image` URL with the corresponding repository path.
