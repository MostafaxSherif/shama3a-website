# SHMAعA | Fashion Storefront Website

A multipage fashion storefront frontend with product browsing, brand information, shopping page layouts and contact pages.

## Highlights

- Home, shop, single-product, cart and checkout page layouts.
- About, contact, login and signup pages.
- jQuery and Bootstrap-based navigation and UI effects.
- Product filtering, carousels, popup and search overlay behavior in the shared script.

## Run locally

Serve the repository root with a local HTTP server. With Python installed:

```bash
python -m http.server 8000
```

Open `http://localhost:8000/index.html`. This is a static frontend; there is no package installation or build command in this repository.

## Project structure

- `index.html` — storefront home page
- `shop.html` — product listing
- `single-product.html` — product details layout
- `cart.html` — cart page layout
- `checkout.html` — checkout page layout
- `assets/js/main.js` — shared frontend interactions
- `mail.php` — PHP contact handler

## Current scope

- The Python server previews the HTML/CSS/JavaScript only. To inspect the PHP contact handler locally, use `php -S localhost:8000` from the root instead.
- Storefront, authentication and checkout page layouts do not establish a complete commerce backend or payment integration.
- Email delivery requires a suitably configured PHP/mail environment.

## Credits

Retain bundled library, asset and template notices when reusing the frontend.
