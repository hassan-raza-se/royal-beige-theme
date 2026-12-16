# Royal Beige: a fast, mobile-first Shopify theme

Royal Beige is a free Shopify theme for cash-on-delivery stores, built on Shopify's Dawn and tuned for phone shoppers. It adds an app-style bottom menu, arch-shaped category cards, product cards with WhatsApp enquiry, infinite scroll, a wishlist that needs no account, and a store-visit page with Google Maps directions.

It was first made for [samaan.shop](https://samaan.shop), a home, kitchen, hair and beauty store in Pakistan, where about 80% of visitors shop on a phone.

## Speed on a phone

Measured on samaan.shop on 16 Dec 2026, cold load, Pixel 7 emulation over 4G (9 Mbps, 80 ms) with a 4x slower CPU, using Chromium and Playwright. "Before" is the store's previous Minimog theme.

| Page | First paint before | First paint after | Main image before | Main image after |
|---|---|---|---|---|
| Home | 1.40 s | 0.88 s | 1.40 s | 1.04 s |
| Collection | 1.22 s | 0.96 s | 1.40 s | 1.20 s |
| Product | 0.81 s | 0.86 s | 1.18 s | 1.10 s |

The product page is about the same; most of what it still downloads is Shopify's own checkout and analytics scripts and the COD app, which a theme cannot remove.

## Features

- Floating bottom menu on phones: Home, Categories, Cart, Wishlist, Help (WhatsApp)
- Swipe hero slider and small arch-shaped category cards
- Product cards with a heart, sale and sold-out badges, a WhatsApp button and a one-tap add to cart that turns into a tick once the product is in the cart
- Infinite scroll on collections and search, with no "Load more" button
- Product descriptions reshaped into "About this product" plus fold-out feature rows
- Cart and drawer show a free-delivery note and a single cash-on-delivery button (works with the EasySell COD app)
- Images show a soft diagonal light sweep while they load
- Wishlist saved on the shopper's phone, no account needed
- "Visit our shop" page with map, satellite view, 3D view link and directions
- Self-hosted Cormorant Garamond and Manrope fonts

## Quickstart

With the [Shopify CLI](https://shopify.dev/docs/api/shopify-cli):

```bash
git clone https://github.com/hassan-raza-se/royal-beige-theme.git
cd royal-beige-theme
shopify theme dev --store your-store.myshopify.com
shopify theme push --unpublished --store your-store.myshopify.com
```

Or connect it from Shopify admin: Online Store, Themes, Add theme, Connect from GitHub.

On a new store, upload the fonts and photos the theme expects to Settings, Files (`sm-manrope-var.woff2`, `sm-cormorant-500.woff2`, `sm-cormorant-600.woff2`, `sm-cormorant-500i.woff2`, plus the slide and category images named in `templates/index.json`), turn on the EasySell COD app embed in the theme editor, and fill in Theme settings, Store contact (WhatsApp number, phone, email, shop address and map search) and your social links. The code holds no store's contact details.

## Where the custom code lives

Everything Royal Beige adds to Dawn is prefixed `sm-`: sections such as `sm-hero-cards`, `sm-category-rail`, `sm-product-tabs`, `sm-promise`, `sm-footer` and `sm-visit-shop`; snippets such as `sm-card`, `sm-quick-add-script`, `sm-desc`, `sm-instant` and `sm-bottom-nav`; and the styles in `assets/sm-dawn.css` and `assets/sm-loader.css`.

Brand colours: plum `#430B2D`, ink `#2B0F21`, gold `#D9AC68`, ivory `#FFF7F0`.

## Short product intro

Each product can have a short "About this product" text in the product metafield `custom.about` (shown in Shopify admin on the product page as **About this product (short)**). When it is filled in, the product page shows it instead of the first paragraphs of the description; the full description stays untouched for search engines.

## Author

Designed and built by Hassan Raza. To discuss the theme, email mrhassanraza.se@gmail.com.

## License and contributing

Royal Beige is built on [Dawn](https://github.com/Shopify/dawn) by Shopify, used under the MIT License. See [LICENSE](LICENSE) and [LICENSE-dawn.md](LICENSE-dawn.md). Contributions are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). Security reports: see [SECURITY.md](SECURITY.md).
