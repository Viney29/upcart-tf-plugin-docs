# UpCart × Theme Factory — plugin docs

Documentation for the **upcart** Theme Factory (TF) integration plugin. The plugin teaches TF
that a store's cart is **UpCart (AfterSell)** — so TF extends UpCart instead of building a
competing native cart, and delivers cart customizations as **paste-ready UpCart dashboard
files**, not theme code.

- **Plugin source:** https://github.com/Viney29/upcart-tf-plugin
- **The golden rule:** [output-contract.md](output-contract.md) — a copy of the plugin's
  [`knowledge/output-contract.md`](https://github.com/Viney29/upcart-tf-plugin/blob/main/knowledge/output-contract.md);
  the `gotchas.md` it references lives in the plugin repo:
  [`knowledge/gotchas.md`](https://github.com/Viney29/upcart-tf-plugin/blob/main/knowledge/gotchas.md)
  (see also [`knowledge/overview.md`](https://github.com/Viney29/upcart-tf-plugin/blob/main/knowledge/overview.md)
  and [`knowledge/customization.md`](https://github.com/Viney29/upcart-tf-plugin/blob/main/knowledge/customization.md))
- **Worked example (reference cart):** [reference-cart.md](reference-cart.md)

> **Note:** TF may not deliver the whole cart in one pass. Getting to 100% often takes a few
> follow-up chat sessions to refine, correct, and fill in the remaining pieces — treat the first
> output as a strong starting point, not necessarily the finished product.

---

## 0. Prerequisites (once per store)

- **UpCart app installed** from the Shopify App Store (it adds its own app-embed to the theme;
  the drawer is served by the app).
- **Know your Shadow DOM setting** — UpCart → Settings → Advanced Settings → "Render Cart in
  Shadow DOM". Default is OFF (light DOM). If ON, cart CSS must live in UpCart's Custom CSS
  field and scripts must root at `window.upcartDocumentOrShadowRoot`.
- **A real free-shipping rate exists in Shopify** if you show a free-shipping meter — the meter
  is visual only and does not grant shipping at checkout by itself.

## 1. What TF produces (automatic — as `docs/` paste files, not theme code)

| What | How |
|---|---|
| **The deliverable** | Paste-ready files under `docs/` — Custom CSS field, "before cart loads" scripts, one Custom HTML block per named slot — plus an implementation guide (paste-map, module on/off matrix, dashboard settings, gotchas). See [output-contract.md](output-contract.md). |
| Avoids building a native cart | Recognizes UpCart owns the drawer; won't scaffold/restyle a competing theme cart or mini-cart |
| Avoids theme-wiring the cart | Won't add a `snippets/upcart-*.liquid` in `theme.liquid`, a `settings_schema.json` panel, a `frontend/` entrypoint/lib, or compiled `assets/sc--*` for cart UI |
| Doesn't duplicate cart features | Won't add a second rewards bar, in-cart upsell, or subscription selector |
| Correct cart JS patterns | Roots queries at `upcartDocumentOrShadowRoot`; uses `upcartSubscribe*` / `aftersell-upcart:public-events:*`; re-applies injected DOM on re-render; verified `.upcart-*` selectors |

## 2. What TF does NOT do (manual — in the UpCart dashboard)

TF produces the CSS/HTML/JS **content** and tells you exactly which field/location to paste it
into — but the paste itself is a manual dashboard step.

| Task | Where |
|---|---|
| Paste Custom CSS (restyle native cart) | UpCart → Settings → Custom CSS |
| Add Custom HTML modules (banners, trust rows, custom controls) | UpCart → Custom HTML (pick a location) |
| Setup-before-load scripts (upsell filters, subscribe callbacks) | UpCart → Settings → custom code before cart loads |
| Turn native modules on/off (Rewards, Upsells, Subscription Upgrades, Discount Codes) | UpCart dashboard modules |
| Edit button/label text | UpCart → Settings → Translations |

## 3. Custom HTML locations (reference)

`Above announcements/rewards` · `Below header/announcements/rewards` · `Between each line item`
· `Above footer/add-ons` · `Above checkout button` · `Below checkout button` · `Bottom of cart`
· `On empty cart screen` · `Scripts (Before Load)`

Custom HTML supports `<script>`/`<style>` but **not Liquid** — fetch data via `/cart.js`.

## 4. Confirm the plugin engaged

```bash
tf run <task.md> --with-plugin /path/to/upcart-tf-plugin
# look for "[plugins] Engaged: upcart" in the run output, plus an
# INTEGRATION PLUGINS section in logs/<runId>.log
```

## Grounded in UpCart docs

- Getting Started with Customizations — https://docs.aftersell.com/upcart/getting_started_with_upcart_customizations
- Custom HTML (locations) — https://intercom.help/as-upcart/en/articles/9455952-custom-html
- Custom CSS — https://intercom.help/as-upcart/en/articles/9455929-custom-css
- Render Cart in Shadow DOM — https://intercom.help/as-upcart/en/articles/12658102-render-cart-in-shadow-dom-setting
- Public API — https://aftersell.notion.site/Upcart-Public-API-7a0f6d75cb044871bdb6da5d99cfc755
