# RWAFA · Streetwear du Rif

Online store demo for a streetwear brand inspired by the Amazigh culture of the Rif: hoodies, t-shirts and socks with original designs (the ⵣ, Rif carpet patterns, Nador, Al Hoceima).

**[Open the live demo](https://elalamiz605-tech.github.io/rwafa-store/)**

[![RWAFA home page with the 3D product hero](docs/screenshots/home.jpg)](https://elalamiz605-tech.github.io/rwafa-store/)

| Product page | Cart |
| --- | --- |
| ![Nador Zip Hoodie product page](docs/screenshots/product.jpg) | ![Cart with free-shipping bar and promo code](docs/screenshots/cart.jpg) |

## What a shopper can do

- **Browse the collection** with filters (size, colour, fit, finish, price) and sorting
- **Product pages** with several views, colour and size pickers, size guide, delivery estimate and reviews
- **Cart** with quantities, free-shipping progress bar and promo codes (try `RWAFA10`)
- **Checkout** and order confirmation page (demo: no payment is taken)
- **Wishlist**, instant search, newsletter sign-up with a welcome code, countdown to the next drop
- **Four languages**: French, Spanish, English and Arabic (right-to-left layout)

<img src="docs/screenshots/mobile.jpg" alt="RWAFA on a phone" width="280" align="right">

## Built with

- HTML, CSS and vanilla JavaScript, no framework and no build step
- Three.js for the floating 3D product hero
- Hosted on GitHub Pages; the cart and wishlist are saved in the browser

## Notes

- The designs are original; no political flags.
- Product photos are AI-generated visuals, to be replaced by photos of real samples.
- Payment is a demo: nothing is charged until a provider (Stripe, PayPal or Shopify) is connected.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

<br clear="right">

---

Made by [Ziad El Alami](https://github.com/elalamiz605-tech), full-stack developer: websites, online shops and AI tools for small businesses. Need a store like this? [Get in touch](mailto:elalamiz605@gmail.com).
