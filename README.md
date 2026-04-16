# Avenue Homes — Agent Presentation Library

A bilingual (English / Spanish) one-pager that gives Avenue Homes agents quick access to the core client presentation decks in Canva: **Buyer**, **Seller**, and **Offer**.

Built on the Avenue Homes email HTML blueprint (forest green, copper, cream, Lato).

---

## 🌐 Live Preview

If GitHub Pages is enabled on this repo, the page will be live at:

```
https://<your-username>.github.io/<repo-name>/
```

See **Deployment** below to enable Pages.

---

## 📁 File Structure

```
avenue-homes-presentations/
├── index.html       → The one-pager (single-file, self-contained)
├── README.md        → This file
└── .gitignore
```

No build step, no dependencies — just open `index.html` in a browser.

---

## ✏️ Canva Presentation Links

The three presentations live in Canva. Each card on the page toggles between the English and Spanish version automatically when the language is switched (except Offer, which is English-only).

| Presentation | English | Spanish |
|---|---|---|
| **Buyer** | [canva.link/o54yuzglroc305d](https://canva.link/o54yuzglroc305d) | [canva.link/926068fzj6epx12](https://canva.link/926068fzj6epx12) |
| **Seller** | [canva.link/vsmfn564xpewbll](https://canva.link/vsmfn564xpewbll) | [canva.link/izux9l9mhjktyvh](https://canva.link/izux9l9mhjktyvh) |
| **Offer** | [canva.link/mb8zqbdzlfbi8ca](https://canva.link/mb8zqbdzlfbi8ca) | *English only* |

### To update a link

Open `index.html`, find the relevant card's `<a>` tag, and update both the `href` and the matching `data-link-en` / `data-link-es` attributes. Example:

```html
<a href="https://canva.link/YOUR-NEW-LINK"
   data-link-en="https://canva.link/YOUR-NEW-LINK"
   data-link-es="https://canva.link/YOUR-SPANISH-LINK"
   class="card-cta" target="_blank" rel="noopener">
```

**Recommendation:** use Canva's **"Use as template"** share link (Share → More → Template link) so agents are forced into their own copy instead of editing the master.

---

## 🌍 Bilingual Toggle

The page loads in English by default. A toggle in the top-right of the header switches the entire page between English and Spanish without a reload.

To edit translations, find each `<span data-lang="en">…</span>` and its sibling `<span data-lang="es">…</span>` in `index.html`.

The `<strong>` bold and italic copper `<em>` accent styling carries across both languages automatically.

---

## 🎨 Brand System

This page uses the Avenue Homes email HTML blueprint:

- **Forest green** `#044236` — primary
- **Copper** `#9b6b43` — secondary / accents
- **Creams** `#faf8f5` · `#f2efe9` · `#e8e4dc` — backgrounds
- **Charcoal** `#1a1a18` — body text
- **Typography** — Lato (300, 400, 700); weight-300 headlines with `<strong>` bold + italic copper `<em>` accents
- **Eyebrows** — 11px / 700 / 0.28em letter-spacing, uppercase
- **Buttons** — 12px / 700 / 0.12em letter-spacing, uppercase

---

## 🚀 Deployment

### Option 1: GitHub Pages (recommended)
1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Source**, select `main` branch, `/ (root)` folder.
4. Save. Your page will be live at `https://<your-username>.github.io/<repo-name>/`.

### Option 2: GoHighLevel (GHL)
1. Open `index.html` and copy the full contents.
2. In GHL, create a new Custom Page or Funnel Step → Custom Code / Raw HTML block.
3. Paste and save.

### Option 3: Direct Share
Host `index.html` anywhere (Netlify, Vercel, S3) or email it as an attachment.

---

## 🛠 Maintenance

- **Single file:** All HTML, CSS, and JS are inline in `index.html`. No build step.
- **Browser support:** All modern browsers. No IE support needed.
- **Mobile:** Fully responsive, breakpoint at 720px.

---

## 📬 Contact

Questions, updates, or a new presentation to add to the library?

**Kaitlyn Quesada** — kaitlyn@avenuehomes.net
Avenue Homes · Tampa · Cape Coral · Miami
