# Shopify theme: single-product funnel store

Instructions for Claude (Claude Code or Cowork) working on this theme. The human you work with may not read code: explain in plain words, show the result, and reply in their language.

The theme was built for "Nurve", a vibrating wristband alarm sold in Spain. Its copy is an example: the owner will replace brand, product, copy and images with their own. Setup for the human is in `README.md`.

## How the theme is built

- Plain Shopify Online Store 2.0 theme, no build step: Liquid, JSON templates, vanilla CSS/JS. Edit the files, push, done.
- **Almost all copy lives in the template JSON, not in Liquid**:
  - `templates/product.funnel.json`: the product page (the main page). `templates/product.json` is a copy of it, so any product shows the funnel even without a template assigned. When you change one, make the other identical (`cp templates/product.funnel.json templates/product.json`).
  - `templates/index.json`: home page. `templates/page.*.json`: about, contact, cookies, legal notice, withdrawal form, order tracking.
  - `sections/header-group.json` (scrolling promo bar, header) and `sections/footer-group.json` (footer, cart drawer settings).
  - `locales/es.json`: short interface strings (buttons, cart). `locales/en.default.json` is the fallback.
- Product page order (`order` in `product.funnel.json`): story hero, hero with buy box and packs (`product-hero`), how it works (video), three "feature story" sections, listicle, testimonials, comparison, reviews, FAQ, feature showcase. Sections with `"disabled": true` are hidden.
- `sections/product-hero.liquid` is about 65 KB. Search it for the setting you need instead of reading it whole.
- Rich text in copy: `[words]` underlines a phrase, `{wave}`, `{moon}`, `{bed}`, `{person}`, `{shield}` insert icons (`snippets/inline-icon.liquid`, `snippets/keyword-text.liquid`).
- Fonts: the two families in `assets/*.woff2` (display + text). Keep to those two.
- Collection pages redirect to the product (`sections/redirect-to-product.liquid`): the store sells one product.

## Hard-coded names to change when the product changes

The product handle `nurve-wristband` appears in `templates/index.json`, `templates/collection.json`, `sections/cart-drawer.liquid` and `sections/main-cart.liquid` (the cart shows `assets/package-band.webp` for that product). The add-on product handle `3d-sleep-eye-mask` is `addon_product_1` in `product.funnel.json`. If the owner's product has another handle, change all of them, or set the product's URL handle in the admin to match.

## Packs and discounts

- Packs are blocks in the `product-hero` section of `product.funnel.json`. Each has `discount_amount` (cents off per unit) and `free_units`.
- The real discount must exist in the Shopify admin (Discounts → automatic "Amount off products", minimum quantity). The theme only displays it. The number in the theme and the one in the admin must match, or the page price won't match checkout.
- A fixed per-unit discount does not follow a price change: after changing the price, recheck the pack totals and the "% saved" label.
- Test any offer change with a real cart (`/cart/add.js`, then `/cart.js`), not by reading the code. Shopify rounds percentage discounts down to the cent per unit; `snippets/package-price.liquid` does the same.

## Making a change

1. Before editing a template JSON, **pull the live copy**. The owner may have changed text in the Shopify theme editor, and pushing an old local file overwrites it:
   `shopify theme pull --store <store>.myshopify.com --theme <theme id> --only templates/product.funnel.json --path /tmp/live-check`
   Compare with `diff` (not `cmp`: Shopify reorders JSON keys). If live differs, copy the live file in first.
2. Change only what was asked.
3. **Push in two steps**: first `sections/`, `snippets/`, `assets/`, then `templates/`. One combined push can drop template values for settings the store hasn't seen yet.
   `shopify theme push --store <store>.myshopify.com --theme <theme id> --only <file>` (add `--allow-live` only for the published theme, and only after the owner says yes).
4. Check the change on the real page (open the preview link, or fetch the HTML) and say how you checked.
5. Commit with git: `type: short description` (`copy`, `fix`, `style`, `feat`).

If the store is connected to GitHub (Online Store → Themes → Connect from GitHub), pushing to the connected branch updates the theme by itself; edits made in the theme editor come back as commits, so `git pull` before you start.

## Things that live in the admin, not the theme

Products, prices, discounts, the header menu (Content → Menus), pages and their templates, policies, images uploaded through the theme editor (`shopify://shop_images/...`), apps, payments and shipping. You can't change these with the CLI: tell the owner exactly where to click.

## Copy rules

- Spanish (Spain) by default: EUR, "envío", "tú".
- No placeholder text in what goes live. Buttons say what happens on click.
- No invented reviews, customer counts or medical claims. The example reviews and "más de 10.000 clientes" belong to Nurve and must be replaced or removed before selling.
- Spanish law: only strike through a price that was really charged in the last 30 days (Ley 7/1996 art. 20).
- Avoid words that sound AI-written ("revolucionario", "innovador", "sin esfuerzo") and long dashes.
- Placeholders still to fill: `[TU NOMBRE O EMPRESA]`, `[TU NIF]`, `[TU DIRECCIÓN COMPLETA]`, `[TU TELÉFONO]`, `hola@tudominio.com`. Search for them and remind the owner before going live.

## Code rules

- Smallest change that works: first check whether a section setting already does it, then CSS, then a few lines. Reuse beats new.
- Images as WebP, lazy-loaded below the fold. Videos square, small (under ~1 MB), in `assets/`, with a new file name for each version so the CDN doesn't serve the old one.
- Keep accessibility (alt text, contrast, focus states).
- If three attempts at a fix fail, stop, go back to the last good commit and explain what you tried.
