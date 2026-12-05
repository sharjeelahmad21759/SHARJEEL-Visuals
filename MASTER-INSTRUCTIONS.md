# SHARJEEL VISUALS — Complete Portfolio Package
## Master Instructions, Code, Design & Work — Everything In One Place

**Owner:** Sharjeel Khan — Sharjeel Visuals, AI Product Visual Designer
**Email:** sharjeelahmad21759@gmail.com
**Fiverr:** https://www.fiverr.com/s/wbDl2ko (@sakvisuals)
**Pinterest:** https://pin.it/4LjWb1Awe (@sharjeelvisuals)
**Instagram:** https://www.instagram.com/sak.visualsofficial/ (@sak.visualsofficial)
**Experience:** 1+ year · **Portfolio:** 42 pieces · **Date:** December 2026

---

## 1. What Is In This Package

```
sharjeel-visuals/
├── index.html                  ← THE WEBSITE (complete code, single file)
├── MASTER-INSTRUCTIONS.md      ← THIS FILE (every instruction)
├── DESIGN.md                   ← Full design system (TypeUI blueprint)
├── README.md                   ← Quick start + free hosting steps
├── WORK-ANALYSIS.md            ← Deep analysis: Batch 1 (20 pieces)
├── WORK-ANALYSIS-BATCH2.md     ← Deep analysis: Batch 2 (20 pieces)
├── WORK-ANALYSIS-BATCH3-FINAL.md ← Batch 3 (2 pieces) + 42-piece inventory
└── images/
    ├── 01–42 *.jpg             ← ALL 42 work images (web-optimized, max 1200px)
    └── README.txt
```

**To use it:** Unzip, open `index.html` in any browser — the site works instantly. To put it online free, see Section 7.

---

## 2. The Website — Section by Section (Code Guide)

`index.html` is a single self-contained file: all CSS in `<style>`, all JavaScript at the bottom in `<script>`. No build step, no framework, no database. Works on any free static host.

| Section | What it does | Key code |
|---|---|---|
| Loader | Percentage counter 0–100%, then fades out | `#loader`, JS interval |
| Nav | Fixed, blurred on scroll, scroll progress bar (amber) | `nav.scrolled`, `#progress` |
| Hero | Centered giant headline with real work photos embedded as pills, 3-photo strip below | `.hero`, `.pill-img`, `.hstrip` |
| Marquee | Infinite scrolling strip: PRODUCT ADS ✦ AI FASHION MODELS… | `.marquee-track` animation |
| Stats | Animated counters: 1+ Year · 42+ Concepts · 3 Services · 100% Original | `[data-count]` + IntersectionObserver |
| Work Gallery | 42 real pieces, staggered editorial grid, filters, click → lightbox | `WORK` array + `render()` + `#lightbox` |
| Services | Interactive accordion (01 Product Ads / 02 AI Models / 03 Social Designs) | `.acc` expand/collapse JS |
| Process | 4 steps (Raw → AI → Photoshop → Canva) + draggable Before/After slider | `.proc-grid`, `#ba` drag JS |
| About (cream) | Portrait + story + checklist + signature | `.about` section |
| Benefits | 2×2 bordered table: Save Cost / Faster / More Sales / Premium Look | `.bene-grid` |
| CTA (amber) | "Let's create something people can't scroll past." + giant outline wordmark | `.cta` |
| Contact | Underline-style quote form (opens email pre-filled) + 4 contact links | `#quoteForm` → `mailto:` |
| Footer | Links + giant outlined SHARJEEL VISUALS + sample disclaimer | `footer` |

**Interactions included:** custom cursor (dot + trailing ring), magnetic buttons, scroll reveals, hero parallax, image hover zoom, filter fade, lightbox, accordion, before/after drag, counters, marquee, reduced-motion support. All vanilla JS — zero libraries.

---

## 3. Design System (Summary — full detail in DESIGN.md)

**Colors (tokens — never invent new ones):**
- Background `#0A0A0A` · Surface `#161616` · Borders `rgba(255,255,255,.09)`
- Text `#F5F2EC` · Muted `#9A9A9A` · Accent Amber `#F59E0B` (hover `#FFB224`)
- Cream `#F4EFE6` (About section only) · Ink `#0D0D0D` (text on amber/cream)

**Typography (3 fonts only):**
- Syne 800 — headlines · Inter 400–700 — body/UI · Lora italic — one accent word per headline

**Rules (from DESIGN.md — must always follow):**
- No emojis in UI (SVG icons only) · No gradient fake-images (real photography only)
- Amber is the ONLY accent · Dark text on amber buttons (never white)
- No invented testimonials, client counts, or results
- Real-brand work = labelled "Sample concept — not affiliated…"
- No package prices ("Contact for a quote") · No video/motion editing service
- WCAG 2.2 AA contrast · Keyboard + focus-visible support · Reduced-motion support

**Spacing/radius/motion:** 8pt scale · Radius 12/18/22/99px · Ease `cubic-bezier(.22,1,.36,1)` · Film-grain overlay 5%

---

## 4. Your Work — Complete 42-Piece Inventory

### Product Ad Posters (19)
Maggi Flavour in Every Twist · EarBuds Dark · EarBuds Pure Cream · Form Move Repeat · Keep Moving · Crafted to Move Sandals · Daksh Raw Pack · Daksh Potato Poster · Dior Wild at Heart · Dior Timeless Elegance · Chanel Slippers · Viva Juice (White) · Viva Freshness · Viva Splash · Pond's Detox the Day · Pond's Reset Your Skin · Audionic Sound in Motion · Jewelry Love in Every Detail · Tulip Soap · Camel Hoodie Hanging · Varsity Never Fades

### AI Fashion Models (12)
Gown Front · Gown Back · Built to Move · Motion Refined · Black Tracksuit Night · Tan Hoodie Night · Cable-Knit Sweater · Plaid Shirt · Café Terrace Quarter-Zip · White Hoodie Sunset · + Triptych models

### Lifestyle (5)
Café Headphones · Sandals on Feet · Mogu Mogu Mango · Triptych Collage · Tan Hoodie Night

### Before/After + Raw (7)
Pond's BA · Audionic BA · Pink Sneaker BA · Dior Raw · Earbuds Raw · Flat-Lay Raw · Pond's Raw

**Gallery order on the site:** Invented/neutral brands first (Viva, Jewelry, Tulip, Audionic, Gown, Sandals…), big-brand samples lower (Dior, Maggi, Nike/Adidas/Chanel-style, Pond's, Mogu Mogu, Polo/Pearlygates-style).

**Raw → Final pairs proven on the site:** Dior Raw→Wild at Heart (slider) · Flat-Lay→Café Terrace · Camel Hanging→Tan Hoodie Night · Daksh Pack→Daksh Poster · Sandals Product→Sandals on Feet · EarBuds Dark↔Cream · Gown Front↔Back.

**Full per-piece analysis (strengths, spelling, typography, distortion, verdicts):** see `WORK-ANALYSIS.md`, `WORK-ANALYSIS-BATCH2.md`, `WORK-ANALYSIS-BATCH3-FINAL.md`.

### Flaws — What Was Fixed & What To Know
- ✅ **FIXED:** Built to Move `[BRAND NAME]` → `SAMPLE BRAND` (web copy; original untouched)
- 🟠 **Gallery-size only (never hero-large):** Maggi small-print · Daksh pack/poster small-print · Mogu Mogu label · Varsity collar clips `R` · Motion Refined tee text · Tan Hoodie background · Dior Timeless headline covered by bottle
- 🟢 **Clean as-is:** 28 pieces

---

## 5. How To Add / Replace Images

1. Put new images in `images/` with clean names (`43-new-piece.jpg`, etc.)
2. In `index.html`, find `const WORK=[ … ];` and add one line:
   `{t:"Title", c:"Product Ads", img:"images/43-new-piece.jpg", tools:"AI + Photoshop", d:"Description…", size:""},`
   - `c` must be one of: `Product Ads` · `AI Fashion Models` · `Lifestyle` · `Before/After`
   - `size:"wide"` for landscape feature pieces, `""` for standard
3. Optimize new images first: max width 1200px, JPG quality ~85 (keeps the site fast on mobile data).
4. **Face photo (still needed):** Send your portrait — it goes in the About section (`<div class="portrait">` in `index.html`), replacing the placeholder. Identity must not be altered.

---

## 6. How To Edit Text / Links / Colors

- **Headline, services, about text:** search the text in `index.html` and replace it.
- **Email / social links:** search `sharjeelahmad21759@gmail.com`, `fiverr.com/s/wbDl2ko`, `pin.it/4LjWb1Awe`, `sak.visualsofficial` — replace everywhere.
- **Colors:** change only the `:root` tokens at the top of `<style>` (see Section 3). Every component updates automatically.
- **Fonts:** Google Fonts link in `<head>` — Syne / Inter / Lora. Do not add a 4th font (DESIGN.md rule).

---

## 7. Put It Online — FREE (2 Minutes, Netlify)

1. Unzip this package.
2. Go to **https://app.netlify.com/drop**
3. Drag the `sharjeel-visuals` folder onto the page.
4. You instantly get a free live link like `https://sharjeel-visuals-xxxx.netlify.app`
5. Optional: Netlify → Site Settings → Change site name to `sharjeel-visuals`.
6. Optional custom domain later: buy a domain anywhere, add it in Netlify → Domain Management (free HTTPS included).

**Alternative — GitHub Pages (also free):** Create a repo → upload `index.html` + `images/` → Settings → Pages → Deploy from branch `main` → your site is live at `https://yourname.github.io/repo`.

**Important:** Upload the whole folder (including `images/`), not just `index.html` — the gallery images live in `images/`.

---

## 8. Launch Checklist (Before Sharing The Link)

- [ ] Face photo added to About section
- [ ] All 42 gallery pieces load (scroll the gallery, click a few for the lightbox)
- [ ] Before/After slider drags correctly (Dior Raw → Wild at Heart)
- [ ] Filters work (Product Ads / AI Fashion Models / Lifestyle / Before-After)
- [ ] Quote form opens email pre-filled to sharjeelahmad21759@gmail.com
- [ ] Fiverr / Pinterest / Instagram links open correctly
- [ ] Test on mobile (gallery becomes 1 column, nav links hide, buttons stay tappable)
- [ ] No placeholder text remains (`[BRAND NAME]` — already fixed ✅)

---

## 9. Support Notes

- The site needs **no server, no database, no paid tools** — it is static HTML/CSS/JS.
- The quote form uses the visitor's own email app (`mailto:`) — this is intentional so it works on free hosting with zero backend.
- If you later want a real form backend, Netlify Forms or Formspree can be added without changing the design.
- Keep `DESIGN.md` with the project — it is the rulebook for any future edits. Any designer or AI can rebuild/extend the site from it without guessing.

**— End of Master Instructions —**
*Sharjeel Visuals · AI + Photoshop + Canva · 1+ Year Experience · 42 Pieces*
