# Orange — Mini Orange (static site, Netlify)

Arabic RTL dark storefront for the Mini Orange pocket power bank.
Live: https://orange-sa.netlify.app  |  Store (Salla): https://orange-sa.com/ar

## Stack
Plain HTML + CSS + vanilla JavaScript. No framework, no build step, no backend.
Everything (markup, CSS, JS) is in `index.html`. Deploy = upload the whole folder.

## Structure
- `index.html`  the whole site (home + product views, cart sheet, video coverflow, music toggle)
- `img/`        images (hero, product, logo, card tags)
- `video/`      5 videos + poster jpgs used by the page (`video/v1..v5.mp4`)
- `audio/`      background music (`music.mp3`)
- `fonts/`      Tajawal + IBM Plex Sans Arabic (woff2, self-hosted)
- `media/`      lighter copies of video/audio (optional CDN path, only referenced by netlify.toml headers)
- `netlify.toml` response headers / caching

## Design tokens (in :root of index.html)
--bg #07070a, --card #111116, --ink #f4f1ec, --mut #9a958d, --o #ff5a1f, --o2 #ff7a45
Fonts: Taj (Tajawal 800/900) for headings and buttons, Plex (IBM Plex Sans Arabic 400/500/700) for body.
Primary button: `.btn.p` (gradient #ff6a2e -> #f0480f, radius 16px, height 56px).

## Current buy flow (index.html, search for `const PAY`)
1. User picks a bundle (1/2/3 units), can raise the quantity with `+` (switching bundles resets quantity to 1) and presses add -> the cart is saved in localStorage (`orange_cart`) as a total unit count (`{u}`); adding again accumulates units (max 10). Old `{pick,qty}` carts are migrated on load.
2. The cart sheet shows the order summary and one button: `ادفع الآن`. No phone field, no signup, no form post.
3. Pressing it fires the TikTok `InitiateCheckout` event, then redirects straight to the Salla checkout
   link matching the unit count (utm_/ttclid/fbclid/gclid/sclid/ref params are carried over). Salla opens its
   own checkout (shipping step) — no product page, no page "flash".
   Price and link depend only on total units (1..10): `OFFER` = 99, 149, 199, 298, 397, 398, 497, 596, 597, 696
   and `PAY_QTY` holds the matching checkout link per unit count (`PAY` is index 0 / the fallback).
There is NO REST API call and no server code in this site. Leads are no longer collected (the Netlify `lead` form was removed with the phone step).

## Plans / options note
Under the add-to-cart button (`.buybar`), a muted line (`.inst`) reads:
`يتوفر التقسيط ابتداءً من X SAR/شهر • حتى 4 أشهر • متوافق مع الشريعة الإسلامية`.
`X` changes with the selected bundle via the `INST` array in `index.html` (currently 24.75 / 39.96 / 52.60).

## Tracking
TikTok Pixel `D5SARARC77U2HKOKSEDG` (head). Events: AddToCart, InitiateCheckout.

## Footer (trust marks)
- Payment methods are listed in the footer `.pay` block as white logo tiles (logos normalized to a uniform
  content height in `img/pay/`, originals in `img/pay/src/`). The list was pulled from the
  store's own Salla product page data (`payments` array): `mada, credit_card, stc_pay, apple_pay, samsung_pay,
  tabby_installment, tamara_installment, emkan_installment, customer_wallet, cod`. Icons are Salla's mini
  logos, normalized to PNG in `img/pay/`: `mada, credit-card, apple-pay, samsung-pay, stc-pay, tabby, tamara,
  emkan, wallet, cod` (originals kept in `img/pay/src/`). Re-check the list whenever payment methods change in Salla.
- Free-work document (وثيقة العمل الحر) badge with `FL-461315925` (matches `freelance_number` in the same Salla
  data). It is an inline SVG shield in `.lic`/`.flic` — swap in the official badge image if the platform gives one.

## Buy flow status
Done: the buy button goes straight to the selected bundle's Salla checkout link (checkout-next), which opens
Salla's own checkout with no product page and no flash. No server code needed.

Per-bundle links: the payment link is per bundle (`PAY_BUNDLE` in index.html) — all three (1/2/3 units) are
configured. The "prices are demo only" footer note was removed.

## Known TODOs
- Prices/bundles shown in the site (99 / 149 / 199 SAR) must match Salla.
- Product spec: 20 W, 5000 mAh, 98 g, Type-C, LCD, 2-year warranty.
