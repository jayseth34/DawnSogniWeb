# Dawn Sogni — static site

Live at https://jayseth34.github.io/DawnSogniWeb/ (served from this `gh-pages` branch).

## Admin
Open https://jayseth34.github.io/DawnSogniWeb/admin.html, paste a GitHub fine-grained access key
(only this repository, permission **Contents: Read and write**), and you can:
- add, edit, reorder and delete products (name, code, description, colour, prices per fit, sizes, a Front and/or Back image, which side shows on the shop card, zoom point),
- change the WhatsApp number, Instagram handle and size charts.

Nothing goes live until you press **Publish to site**. Publishing commits the images and `products.js` to this branch and
refreshes the cache tag in `index.html`; GitHub Pages updates about a minute later.

T-shirt images: a cut-out with a transparent background (PNG/WebP) gives the floating look. The admin trims, centres and
compresses images automatically.

## Catalogue file
`products.js` is `window.DS = { ...JSON... };` — keep it valid JSON if you edit by hand.
- `products[]`: `id`, `name`, `description`, `colorName`, `print` (`back`/`front`), `prices` (`regular`/`oversized`), `sizes`,
  `front` / `back` (image paths), `cover` (`front`/`back`, the side shown on the card), optional `printFocus`, optional `drop`.
  (`tee`/`teeFront`/`print` are also written for older code and mirror the above.)
- `sizeCharts`, `drops`, `whatsapp`, `instagram`.

## WhatsApp
Every "Order" button and the bag open WhatsApp with the design, fit, size, colour, price (and total) filled in.

## Credits
Music: "Nocturne", an original track made for Dawn Sogni (audio/nocturne.mp3).
Fonts: Chakra Petch and Grenze Gotisch (SIL Open Font License).

## Order numbers and link previews
- Every WhatsApp order carries an order number: `DS-<ddmm>-XXXX` from the shop, `DS-C-<ddmm>-XXXX` from the Design Studio.
- `p/<id>.html` + `images/og/<id>-*.jpg`: one link-preview page per product (made by `share-pages.js`). Publishing from the admin rebuilds a product's preview only when its name, description, price or cover image changed.
- `sitemap.xml` can be submitted in Google Search Console.

## Product types
Tees, shirts, hoodies, trousers and trackpants (`categories.js` lists each type's fits and sizes; add a type there).
- In the admin, pick **Type** on a product; the fits, prices and sizes change to suit it.
- A product without `category` is a tee, so all older products stay exactly as they were.
- Size charts: `regular` / `oversized` are the tee charts. Other types use `trousers`, `shirts`, `trackpants` (all fits) or e.g. `trousers-baggy` (one fit). Add them under Settings → "Add a size chart for".
- Once more than one type is in the shop, the filter tabs become All / Tees / Shirts / Hoodies / Trousers / Trackpants.

## Sold out
- Products list → **Mark sold out** / **Back in stock** (whole product), or Edit → Stock → tick single sizes.
- Stored as `soldOut: true` and `soldOutSizes: ["M"]`. The shop greys the card, moves it to the end, blocks "Add to bag", and turns the WhatsApp button into "Ask about a restock". Sold-out lines already in someone's bag are left out of their order.

## Size charts per fit
Each type has one chart per fit (`shirts-regular`, `shirts-slim`, `trousers-baggy`, …). The shop only shows charts for fits that a product actually sells.
