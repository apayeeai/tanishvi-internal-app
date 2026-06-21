# tanishvi-internal-app

Mobile-first caption builder for Tanishvi staff.

Live URL (once Pages is enabled): https://apayeeai.github.io/tanishvi-internal-app/

## What staff sees

A single page on the phone. Fill in product details for the batch
you're submitting (category, gender, ages, colors, prices). Tap
**📋 Copy caption** at the bottom, switch to your group chat, start
a new message, paste the caption, attach 1–10 photos, send.

The Copy button is disabled until the required fields are filled,
and the page shows what's still missing so you know what to tap.

## How to use

1. Open the live URL on your phone (bookmark it).
2. Pick **🆕 New product** or **📦 Add to existing** at the top.
3. Tap your gender, then category.
4. Tap one or more ages (multi-select — for a stack that spans sizes).
5. Tap one or more colors. Tap **+** to add a custom color.
6. Type MRP and selling price (only required for new products).
7. Adjust stock per variant if it's not 1.
8. Add free-text notes if useful (cotton, season, etc.).
9. Tap **📋 Copy caption**. A pulse animation confirms the copy worked.
10. Switch to the group chat, start a new message, paste, attach
    photos, send.

Each submission gets a short auto-generated ID shown at the top
(e.g. `7a9b3`). Reference it if you need to ask about a specific
submission later.

## When to start a fresh ID

Tap **🆕 New batch** in the top-right whenever you're switching to a
different physical stack on the rack. The product-level fields stay
sticky; ages, colors, and notes clear so you don't accidentally
carry them across stacks.

## Tap targets and offline use

- All buttons and inputs are at least 44px high — easy on a phone
  with one thumb.
- Once the page has loaded, it works fully offline; no network
  request is made when you tap Copy.
- Gender, category, and prices are remembered across batches via
  the browser's local storage. Variant fields (ages, colors, notes)
  are cleared on each new batch.

## Print a QR code

Generate a QR code of the live URL with any free generator and
stick it on the wall near the rack. Staff scans → opens the form.

## Hosting

Static HTML served by GitHub Pages. The repo contains exactly two
files:

```
tanishvi-internal-app/
  index.html       ← the entire app, single file
  README.md        ← this file
```

No build step, no dependencies tracked locally. Tailwind v3 and
Alpine.js are loaded via public CDN.

## Enabling GitHub Pages

1. Push the repo (public — GitHub Pages requires public on free
   plans).
2. **Settings** → **Pages** (left sidebar).
3. **Source**: `Deploy from a branch`. **Branch**: `main` → folder:
   `/ (root)` → **Save**.
4. Pages typically deploys in 30–60 seconds. Visit the live URL to
   verify.
