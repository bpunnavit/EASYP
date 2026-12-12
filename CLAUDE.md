# Baylo: Gundam model kit shop

## What this project is
A one-page website that sells Gundam (Gunpla) model kits in Thailand. The shop name is **Baylo**. The goal is to turn a visitor into a LINE order. Customers are beginners, gift buyers, and collectors.

## Files
- `index.html` is the whole site (HTML, CSS and a tiny bit of layout only, no framework, no build step). It was first created as `gundam-shop.html`; rename it to `index.html` for hosting.
- The product image is embedded in the file as a base64 JPEG (474 x 335). To change it, replace the `src="data:image/jpeg;base64,..."` in the hero `<img>`.
- Fonts load from Google Fonts: Barlow Condensed (headings) and Barlow (body).

## Page structure (fixed order, do not reorder)
1. Image (hero with product photo and Buy now button)
2. Details (price, grade, size, parts, tools, build time, stock)
3. Pros
4. Cons
5. Review
6. How to buy
7. Contact (always last)

The top menu mirrors these sections: Image, Details, Pros, Cons, Review, Buy, Contact. Each menu item links to a section `id` (`#image`, `#details`, `#pros`, `#cons`, `#review`, `#buy`, `#contact`). Keep menu and section ids in sync.

## Design rules
- Theme: clean white with blue and red. Light mode only. No dark mode.
- Colors: white `#ffffff`, ink navy `#10234d`, blue `#1f4fa8`, red `#d0283a`, light blue tint `#eef3ff`, light red tint `#fff0f1`.
- Red is for buying actions only ("Buy now", "Order on LINE"). Blue is for everything else.
- Sections alternate white and tinted backgrounds. Cons uses the light red tint.
- Keep it simple and easy to read. Short sentences, sentence case, plain verbs.
- Must work on mobile. Keep the viewport meta tag and safe-area padding.
- Keep visible keyboard focus on links and buttons.

## Copywriting rules
- Sell the experience: "Build it tonight." The customer is the pilot.
- Buttons say exactly what happens: "Buy now", "Order on LINE".
- Put build time and difficulty up front ("About 1 hour, no glue, no paint").
- Keep Cons honest. It builds trust.
- Never fake stock levels or reviews.

## Sample content to replace before going live
All of this is placeholder text and must be replaced with real information:
- Product name and details (price shows as ฿590)
- LINE ID (`@baylo`), email (`hello@example.com`), Facebook page, opening hours
- The three reviews (marked "Sample review"). Use real customer reviews and photos.
- The note lines under the hero image, Details, Cons and Review (class `note`). Delete them when the real content is in.

## Legal
Gundam is owned by Bandai Namco and Sunrise. Sell genuine kits only. Do not use their logos as the Baylo brand. Confirm the right to use the hero artwork, or replace it with your own product photos.

## Deploying
1. Rename the file to `index.html`.
2. Drag it onto app.netlify.com/drop (or use Cloudflare Pages or GitHub Pages).
3. Optional: connect a domain such as `baylo.shop` in the host's domain settings.

## Ideas for later
- More product photos or a small gallery
- A product list with several kits and a "Starter bundle" (kit, nipper, panel-line marker)
- A Thai-language version (`lang="th"`)
- A "Build photo contest" section using customer photos
- Price and stock per kit, with a link that opens LINE with a pre-filled message
