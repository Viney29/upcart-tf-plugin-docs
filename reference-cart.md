# Reference cart — worked example

The canonical example of the output the plugin is meant to produce: a full UpCart cart
customization delivered entirely as **paste-ready dashboard files + an implementation guide**,
with only a vestigial theme CSS file. Use it as the target shape for any UpCart cart task.

## Context

| Field | Value |
|---|---|
| Source PR | `Llama-Naturals/llama-naturals-shopify-site` #79 |
| Platform | UpCart (AfterSell), **V1**, rendered in the **light DOM** ("Render Cart in Shadow DOM" OFF) |
| Design | Figma `5201` (desktop + mobile, all cart states) |
| Subscriptions | Skio (selling-plan groups read from `/products/{handle}.js`) |
| Free shipping | `$75` threshold — a real Shopify rate must exist (the meter is visual only) |

## Deliverables — the paste map

Every artifact is a file the developer pastes into a specific UpCart field. Nothing is wired
into the theme.

| File | Paste into |
|---|---|
| `upcart-custom-css-field.css` | Settings → **Custom CSS** (whole file) |
| `upcart-before-load-scripts.html` | Settings → **custom code _before cart loads_** |
| `upcart-block-b-top-panel.html` | Custom HTML → **Below header/announcements/rewards** |
| `upcart-block-c-trust-row.html` | Custom HTML → **Below checkout button** |
| `upcart-block-e-empty-cart.html` | Custom HTML → **On empty cart screen** |
| `upcart-block-f-frequency-dropdown.html` | Custom HTML → **Bottom of cart** |
| `upcart-block-g-subtotal-was.html` | Custom HTML → **Bottom of cart** (below Block F) |
| `upcart-cart-design-implementation.md` | the implementation guide — not pasted |

Blocks F and G are global scripts, so two separate block files target the **same** slot
("Bottom of cart"), one after the other.

## What each block does

- **Block B — smart top panel.** Cart-driven 3-way region: pink panel (free-shipping meter +
  Subscribe box) when the cart is all one-time-purchase; green "Savings Applied" banner when any
  subscription line is present; nothing when empty (Block E handles empty).
- **Block C — trust row.** "100 Days Guarantee" + "Secure Checkout" below the checkout button.
- **Block E — empty-cart band + header fix.** Pink free-shipping band on the empty screen, and a
  script that strips a trailing "(0)" from the header so the empty cart reads "Your Cart".
- **Block F — per-line frequency `<select>`.** Replaces UpCart's native subscribe CTA / native
  select with one styled native `<select>` per line; options come from the product JSON; change
  → `POST /cart/change.js` → `upcartRefreshCart()`.
- **Block G — footer savings.** Injects a "Discount −$X" row and the struck-through subtotal
  "was", summed from the rendered line prices so the footer always matches the lines.

## Dashboard settings that aren't code (in the guide)

- **Module on/off matrix** — e.g. Announcements OFF (Block B owns the top), Tiered Rewards OFF
  (the meter is Block B), Trust Badges OFF (Block C), Discount Codes OFF (footer shows an applied
  Discount row). Leaving a native module ON next to a custom block causes duplicates.
- **Translations** — footer label `Discounts` → `Discount`; checkout button plain `CHECKOUT`
  (padlock drawn by CSS).
- **Design tokens** — background/cart-text/button colors, pill corner radius, "Strikethrough
  Price" + "Enable Subtotal Line" ON.
- **Shopify Admin** — a real `$75` free-shipping rate.

## Maintenance notes

- **V1 → V2 breaks selectors.** All hooks are V1 (`styles_*__` + `.upcart-*`); a V2 migration
  renames them (`.upcart-public-*` / `data-*`) and every block + the CSS field must be re-audited.
- **Light DOM.** Scripts root at `window.upcartDocumentOrShadowRoot || document`; if Shadow DOM
  is ever turned ON, theme/field CSS stops reaching the drawer and queries must be re-rooted.
- **Don't set `window.upcartOnCartLoaded` / `upcartOnCartUpdated`** from more than one place —
  they are single-assignment. Blocks use `MutationObserver` + `aftersell-upcart:public-events:*`.
