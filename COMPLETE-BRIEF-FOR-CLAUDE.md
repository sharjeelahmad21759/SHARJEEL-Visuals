# COMPLETE BRIEF FOR CLAUDE — Sharjeel Visuals Portfolio
## Copy everything below this line into Claude. It contains ALL context — no questions needed.

---

## ⬇️ COPY-PASTE PROMPT (paste this into Claude first) ⬇️

```
You are continuing a portfolio website project for Sharjeel Khan. Read this entire brief before doing anything. Do NOT ask questions that are already answered here. Do NOT invent client counts, testimonials, prices, or results.

PROJECT: A single-page portfolio website for "Sharjeel Visuals" — an AI Product Visual Designer who sells product ad visuals, AI fashion model images, and social designs on Fiverr/Pinterest/Instagram. The site must look like a Framer-level professional portfolio (NOT AI slop: no emojis, no gradient placeholder cards, no generic copy, real photography only).

OWNER:
- Name: Sharjeel Khan, brand: Sharjeel Visuals
- Title: AI Product Visual Designer
- Experience: 1+ year (state exactly this — no other numbers)
- Email: sharjeelahmad21759@gmail.com
- Fiverr: https://www.fiverr.com/s/wbDl2ko (@sakvisuals)
- Pinterest: https://pin.it/4LjWb1Awe (@sharjeelvisuals)
- Instagram: https://www.instagram.com/sak.visualsofficial/ (@sak.visualsofficial)
- Workflow: AI + Photoshop + Canva (transparent, honest)
- Does NOT appear on camera. Face photo: NOT YET PROVIDED — use a placeholder portrait slot, do not alter his identity when it arrives.

DECISIONS ALREADY MADE (do not re-ask):
- Site name: "Sharjeel Visuals"
- Pricing: "Contact for a quote" only — NO package prices shown
- Services: ONLY 3 — (1) Product Ad Visuals, (2) AI Fashion Model Images, (3) Static Ads & Social Designs. NO video/motion editing.
- Language: English only. Hosting: free (Netlify Drop / GitHub Pages). Single static HTML file.
- Real-brand work (Maggi, Dior, Pond's, Nike/Adidas/Chanel-style, Mogu Mogu, Polo/Pearlygates-style) STAYS in the gallery as labelled "Sample concepts — not affiliated with any brand." Invented brands (Viva Juice, Daksh, Tulip, Audionic, Jewelry) go FIRST in the gallery, big brands lower.
- Colors: Background #0A0A0A, Surface #161616, Borders rgba(255,255,255,.09), Text #F5F2EC, Muted #9A9A9A, Accent Amber #F59E0B (hover #FFB224, dark #0D0D0D text on amber buttons), Cream #F4EFE6 (About section only).
- Fonts: Syne 800 (headlines), Inter (body), Lora italic (one accent word per headline). No other fonts.
- Style: Dark editorial premium, film grain 5%, staggered work grid, accordion services, draggable Before/After slider, magnetic buttons, custom cursor, scroll reveals, 3D/parallax hero. Light vanilla JS, no libraries.

WORK: 42 pieces total, already analysed and optimized as images/01-42.jpg (see inventory below). Gallery must show ALL 42 with filters: All / Product Ads / AI Fashion Models / Lifestyle / Before-After. Hero uses real work (Gown Front, Black Tracksuit Night, Crafted Sandals). Process slider is a TRUE raw→final pair: Dior Raw → Dior Wild at Heart.

FLAWS ALREADY FOUND & HANDLED:
- FIXED: "Built to Move" [BRAND NAME] placeholder → replaced with "SAMPLE BRAND" (web copy only, original untouched).
- Gallery-size only (never hero-large): Maggi small-print garble, Daksh pack/poster small-print + text overlap, Mogu Mogu label garble, Varsity collar clips "R", Motion Refined tee garble, Tan Hoodie background garble, Dior Timeless Elegance headline covered by bottle (reads "TIM LESS / ELE ANCE").
- Clean as-is: 28 pieces. Full per-piece verdicts are in WORK-ANALYSIS.md / BATCH2 / BATCH3-FINAL.

YOUR TASK: [STATE YOUR TASK HERE — e.g. "Review the attached index.html + DESIGN.md + images and fix/improve X" / "Rebuild the site from this brief" / "Add my face photo which I am attaching now"].
Attach with this prompt: index.html, DESIGN.md, MASTER-INSTRUCTIONS.md, and the images/ folder (or sharjeel-visuals-COMPLETE.zip).
```

## ⬆️ END OF COPY-PASTE PROMPT ⬆️

---

# FULL CONTEXT (for Claude — everything, in detail)

## 1. Business & Audience
Sharjeel helps fashion, beauty, FMCG and e-commerce brands turn simple product photos into premium ad visuals without a photoshoot. Target: brand owners on Fiverr/Pinterest/Instagram who need scroll-stopping ads fast. Promise: fast turnaround, no photoshoot needed, ready-to-post files, honest raw→final process. Never promise invented results.

## 2. Services (exact wording for the site)
1. **Product Ad Visuals** — studio lighting, lifestyle scenes, luxury staging. Niches: streetwear/fashion, FMCG food, e-commerce hero banners, luxury staging.
2. **AI Fashion Model Images** — flat-lay → realistic model-wearing, front/back, Instagram/story crops.
3. **Static Ads & Social Designs** — social posts, Pinterest pins, ad creatives, editorial typography.
Every service ends with "Contact for a quote →". No prices. No video/motion editing.

## 3. Website Structure (top to bottom)
Loader (0–100%) → Nav (fixed, blur, progress bar) → Hero (centered giant headline with real photos as inline pills + 3-photo strip) → Marquee → Stats (1+ Year / 42+ Concepts / 3 Services / 100% Original) → Work Gallery (42 pieces, staggered grid, filters, lightbox) → Services (accordion 01/02/03) → Process (4 steps + draggable Before/After slider: Dior Raw→Wild at Heart) → About (cream section, portrait placeholder, checklist, signature) → Benefits (Save Cost / Faster / More Sales / Premium Look) → Amber CTA → Contact (underline quote form → mailto + 4 links) → Footer (giant outline wordmark + sample disclaimer).

## 4. Design Tokens (from DESIGN.md — follow exactly)
| Token | Value | Use |
|---|---|---|
| --bg | #0A0A0A | Page |
| --bg2 | #111111 | Alt sections |
| --surface | #161616 | Cards/hover |
| --line | rgba(255,255,255,.09) | Borders |
| --text | #F5F2EC | Headings |
| --muted | #9A9A9A | Body |
| --accent | #F59E0B | CTAs/kickers |
| --accent-hover | #FFB224 | CTA hover |
| --cream | #F4EFE6 | About only |
| --ink | #0D0D0D | Text on amber/cream |

Typography: Syne 800 headlines (clamp 48–118px hero), Inter body 15–18px, Lora italic accent word. Spacing 8pt scale, section padding 110px/80px, container 1280px. Radius 12/18/22/99px. Motion ease cubic-bezier(.22,1,.36,1). Grain overlay 5%. WCAG 2.2 AA, keyboard + focus-visible, reduced-motion support.

**Anti-AI-slop rules:** No emojis (SVG icons only) · No gradient fake-images · No identical card grids · No second accent color/font · No white text on amber · No generic hype copy · No invented claims.

## 5. Complete 42-Piece Work Inventory
| # | File | Title | Category | Notes |
|---|---|---|---|---|
| 01 | 01-maggi-flavour-twist.jpg | Maggi Flavour in Every Twist | Product Ads | Sample. Small-print garble — gallery size |
| 02 | 02-dior-sauvage-raw.jpg | Dior Sauvage Raw | Before/After | RAW input |
| 03 | 03-earbuds-raw.jpg | Earbuds Raw Cutout | Before/After | RAW (checker bg) |
| 04 | 04-quarterzip-cargo-flatlay.jpg | Quarter-Zip Flat-Lay | Before/After | RAW → Café Terrace |
| 05 | 05-black-tracksuit-night.jpg | Black Tracksuit Night | AI Fashion Models | ⭐ Publish |
| 06 | 06-ponds-before-after.jpg | Pond's Before/After | Before/After | ⭐ Publish |
| 07 | 07-audionic-before-after.jpg | Audionic Before/After | Before/After | ⭐ Publish |
| 08 | 08-gown-front.jpg | Gown Front | AI Fashion Models | ⭐ Hero |
| 09 | 09-gown-back.jpg | Gown Back | AI Fashion Models | Pair with 08 |
| 10 | 10-pink-sneaker-before-after.jpg | Pink Sneaker BA | Before/After | ⭐ Publish |
| 11 | 11-built-to-move.jpg | Built to Move | AI Fashion Models | Sample. Placeholder FIXED |
| 12 | 12-cafe-headphones.jpg | Café Headphones | Lifestyle | ⭐ Publish |
| 13 | 13-motion-refined.jpg | Motion Refined | AI Fashion Models | Tee garble — gallery size |
| 14 | 14-earbuds-dark-poster.jpg | EarBuds Dark | Product Ads | Pair with 39 |
| 15 | 15-dior-wild-at-heart.jpg | Dior Wild at Heart | Product Ads | ⭐ Sample. Slider final |
| 16 | 16-form-move-repeat.jpg | Form Move Repeat | Product Ads | Sample |
| 17 | 17-crafted-to-move-sandals.jpg | Crafted Sandals | Product Ads | ⭐ Pair with 33 |
| 18 | 18-tan-hoodie-night.jpg | Tan Hoodie Night | Lifestyle | Bg garble — gallery size |
| 19 | 19-keep-moving-sneaker.jpg | Keep Moving | Product Ads | Sample, lowest |
| 20 | 20-ponds-raw.jpg | Pond's Raw | Before/After | RAW |
| 21 | 21-cable-knit-sweater.jpg | Cable-Knit Sweater | AI Fashion Models | ⭐ Sample (Polo-style) |
| 22 | 22-plaid-shirt.jpg | Plaid Shirt | AI Fashion Models | Publish |
| 23 | 23-camel-hoodie-hanging.jpg | Camel Hoodie Hanging | Product Ads | Pair with 18 |
| 24 | 24-daksh-raw-pack.jpg | Daksh Raw Pack | Product Ads | Text overlap — gallery size |
| 25 | 25-cafe-terrace-quarterzip.jpg | Café Terrace | AI Fashion Models | ⭐ Pair with 04 |
| 26 | 26-dior-timeless-elegance.jpg | Dior Timeless | Product Ads | Sample. Headline covered — gallery only |
| 27 | 27-chanel-slippers.jpg | Chanel Slippers | Product Ads | Sample, lowest |
| 28 | 28-mogu-mogu-mango.jpg | Mogu Mogu Mango | Lifestyle | Sample. Label garble |
| 29 | 29-triptych-collage.jpg | Triptych Collage | Lifestyle | Publish |
| 30 | 30-white-hoodie-sunset.jpg | White Hoodie Sunset | AI Fashion Models | Sample |
| 31 | 31-varsity-never-fades.jpg | Varsity Never Fades | Product Ads | Sample. Collar clips R |
| 32 | 32-viva-juice.jpg | Viva Juice White | Product Ads | ⭐ Invented |
| 33 | 33-sandals-on-feet.jpg | Sandals on Feet | Lifestyle | Pair with 17 |
| 34 | 34-daksh-potato-poster.jpg | Daksh Potato Poster | Product Ads | Pair with 24 |
| 35 | 35-ponds-detox-the-day.jpg | Pond's Detox the Day | Product Ads | ⭐ Sample |
| 36 | 36-jewelry-love-detail.jpg | Jewelry Love Detail | Product Ads | ⭐ Luxury |
| 37 | 37-ponds-reset-skin.jpg | Pond's Reset Skin | Product Ads | Sample |
| 38 | 38-audionic-sound-motion.jpg | Audionic Sound Motion | Product Ads | ⭐ Pair with 07 |
| 39 | 39-earbuds-pure-design.jpg | EarBuds Pure Cream | Product Ads | Pair with 14 |
| 40 | 40-tulip-soap.jpg | Tulip Soap | Product Ads | ⭐ Invented |
| 41 | 41-viva-freshness.jpg | Viva Freshness | Product Ads | ⭐ Invented |
| 42 | 42-viva-splash.jpg | Viva Splash Red | Product Ads | ⭐ Invented |

**Gallery order on site:** Invented first (Viva×3, Jewelry, Tulip, Audionic, Gown, Sandals, Plaid, Cable-Knit, Café Terrace, Daksh…), big-brand samples lower (Dior, Maggi, Nike/Adidas/Chanel-style, Pond's, Mogu Mogu, Polo/Pearlygates-style). Every brand piece: "Sample concept — not affiliated with any brand."

## 6. Files & Hosting
- `index.html` — complete site (single file, vanilla HTML/CSS/JS, no build)
- `images/01–42.jpg` — optimized work (max 1200px)
- `DESIGN.md` — full design system · `MASTER-INSTRUCTIONS.md` — deployment + editing guide · `WORK-ANALYSIS*.md` — per-piece verdicts
- **Deploy free:** drag the folder onto app.netlify.com/drop → live link in 2 min. Or GitHub Pages.
- **Quote form:** `mailto:` to sharjeelahmad21759@gmail.com (works on free hosting, no backend).
- **Still missing:** Owner's face photo for About section (placeholder in place — replace without altering identity).

## 7. What Claude Previously Got Wrong (avoid repeating)
- Asked questions already answered in memory (name, email, links, pricing, hosting, colors) — all answered above.
- Claimed image files from old chats were available — they were not; owner has now supplied all 42.
- First site versions looked like AI slop (gradient cards, emojis, generic copy) — owner rejected them. Use DESIGN.md rules strictly.
- Left `[BRAND NAME]` placeholder in Built to Move — now fixed. Check every image for placeholders/garbles before publishing.
- Response failed to load mid-build — deliver complete files, not partial promises.

## 8. Quality Gates (must pass before calling it done)
- [ ] All 42 images load, filters + lightbox + slider + accordion + form all work
- [ ] Zero emojis, zero gradient placeholders, zero invented claims
- [ ] Sample labels on every real-brand piece · No package prices · No video service
- [ ] Mobile responsive (600px/1000px breakpoints) · Reduced-motion respected
- [ ] Face photo slot ready (placeholder until owner sends it)

---
*End of brief. Owner: Sharjeel Khan · Sharjeel Visuals · sharjeelahmad21759@gmail.com · 1+ Year · 42 Pieces · AI + Photoshop + Canva*
