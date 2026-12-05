# Sharjeel Visuals — Design System

> Generated following the TypeUI DESIGN.md blueprint (bergside/design-md-chrome).
> This file is the single source of truth for every visual decision on this site.
> No style may be introduced that is not defined here.

## Mission

Create a premium, Framer-level portfolio for Sharjeel Visuals that converts visitors into quote requests by proving — through real work, a transparent AI + Photoshop + Canva process, and editorial design — that a simple product photo can become a scroll-stopping ad.

## Brand

- Product/brand: Sharjeel Visuals — Sharjeel Khan, AI Product Visual Designer
- Audience: Fashion, beauty, FMCG and e-commerce brand owners (Pakistan + worldwide)
- Product surface: Marketing / portfolio website (single-page, free static hosting)
- Contact: sharjeelahmad21759@gmail.com · Fiverr @sakvisuals · Pinterest @sharjeelvisuals · Instagram @sak.visualsofficial
- Experience claim: 1+ year. No invented client counts, testimonials, or results.

## Style Foundations

### Visual style
Editorial, dark, premium, confident. Large display type, real photography, generous whitespace, one warm accent. Feels like a Framer portfolio template — never like a generic AI template.

### Color palette (semantic tokens — use tokens, never raw hex in components)

| Token | Value | Usage |
|---|---|---|
| `--bg` | `#0A0A0A` | Page background |
| `--bg-2` | `#111111` | Alternating sections |
| `--surface` | `#161616` | Cards, rows on hover |
| `--line` | `rgba(255,255,255,.09)` | Borders, dividers |
| `--text` | `#F5F2EC` | Headings, primary text |
| `--text-muted` | `#9A9A9A` | Body copy, descriptions |
| `--text-faint` | `#6B6B6B` | Footer, captions |
| `--accent` | `#F59E0B` | CTAs, kickers, highlights, focus |
| `--accent-hover` | `#FFB224` | CTA hover |
| `--cream` | `#F4EFE6` | About section background (contrast break) |
| `--ink` | `#0D0D0D` | Text on accent / cream |
| `--ink-muted` | `#44403C` | Body text on cream |

Rules: Amber is the ONLY accent. No additional brand colors. Cream appears in exactly one section (About) to create rhythm. Text on amber must be `--ink`, never white (contrast).

### Typography scale

| Token | Font | Size / Weight | Usage |
|---|---|---|---|
| `display-xl` | Syne 800 | clamp(48px, 6.2vw, 84px), lh 0.98, ls -0.02em | Hero headline |
| `display-lg` | Syne 800 | clamp(36px, 4.5vw, 58px), lh 1.02 | Section headlines |
| `display-md` | Syne 700 | 24–36px | Service / card titles |
| `serif-accent` | Lora italic 500 | 0.92em of parent | One italic word per headline, always `--accent` (or `#B45309` on cream) |
| `body-lg` | Inter 400 | 18px, lh 1.7 | Hero sub-copy |
| `body` | Inter 400 | 15–16px, lh 1.65 | Descriptions |
| `label` | Inter 700 | 12px, ls 0.14em, uppercase | Kickers, field labels |
| `caption` | Inter 500 | 13–14px | Meta, footer |

Rules: Maximum 3 font families (Syne, Inter, Lora). Headlines are Syne only. No other fonts, no system-font fallbacks for headlines.

### Spacing scale (8pt system)
`8 · 16 · 24 · 32 · 48 · 64 · 80 · 110` — section padding is 110px desktop / 80px mobile. Container max-width 1280px, side padding 32px desktop / 20px mobile. No one-off spacing values.

### Radius / Shadow / Motion tokens

| Token | Value |
|---|---|
| `radius-sm` | 12px (tags, inputs) |
| `radius-md` | 18px (work items, collage) |
| `radius-lg` | 22px (portrait, before/after, lightbox) |
| `radius-pill` | 99px (buttons, filters, badges) |
| `shadow-card` | `0 40px 80px rgba(0,0,0,.6)` (hero collage) |
| `shadow-cta` | `0 16px 36px rgba(245,158,11,.28)` (amber button hover) |
| `motion-ease` | `cubic-bezier(.22,1,.36,1)` — all transitions |
| `motion-fast` | 250–300ms (hover states) |
| `motion-slow` | 800ms (image zoom, reveals) |

### Texture
Film grain overlay at 5% opacity (SVG noise, fixed, pointer-events none). One texture only — no patterns, no gradients-as-decoration.

## Accessibility

- Target: WCAG 2.2 AA
- Body text contrast on `--bg` must be ≥ 4.5:1 (`--text-muted` #9A9A9A passes; never use `--text-faint` for body copy)
- All interactive elements must have a visible `:focus-visible` state (2px `--accent` outline)
- Keyboard-first: gallery items, filters, before/after slider and lightbox must be operable without a mouse
- `prefers-reduced-motion`: disable parallax, marquee, magnetic buttons and reveals
- All images must have descriptive `alt` text; decorative images use `alt=""`
- Touch targets minimum 44px (buttons, filters, slider knob 52px)

## Writing Tone

Concise, confident, implementation-focused. Short sentences. Specific over hype. First person in About. No exclamation marks in headlines. No invented numbers, reviews, or client names.

## Rules: Do

- Use semantic tokens (`--accent`, `--surface`) — never raw hex inside component styles.
- Define every required state: default, hover, focus-visible, active, disabled, loading.
- Use real photography for all work imagery. Placeholder stock is temporary only and must be replaced with the owner's real work before launch.
- Show the process honestly: raw → AI concept → Photoshop polish → Canva layout.
- Label real-brand pieces as "Sample concepts — not affiliated with any brand."
- Keep one italic serif word per headline for editorial rhythm.
- Specify responsive behavior for every component (desktop → 1000px → 600px breakpoints).

## Rules: Don't

- Do NOT use emojis anywhere in the UI. Icons are inline SVG only.
- Do NOT use gradient blocks as fake imagery. No purple/blue AI gradients.
- Do NOT use identical card grids for different content types (services are rows, work is an editorial mixed-size grid, benefits are bordered columns).
- Do NOT introduce a second accent color, a second texture, or a fourth font.
- Do NOT use white text on amber buttons (fails contrast).
- Do NOT invent testimonials, client counts, "100+ projects", or results.
- Do NOT use generic AI copy ("unlock your potential", "elevate your brand", "in today's digital landscape").
- Do NOT add video/motion editing as a service (owner decision).
- Do NOT show package prices — "Contact for a quote" only (owner decision).
- Do NOT crop or alter the owner's identity in their portrait photo.

## Guideline Authoring Workflow

1. Restate design intent in one sentence.
2. Define foundations and tokens (this file, above).
3. Define component anatomy, variants, and interactions.
4. Add accessibility acceptance criteria.
5. Add anti-patterns and migration notes (Rules: Don't).
6. End with QA checklist (Quality Gates).

## Required Output Structure

- Context and goals (Mission / Brand)
- Design tokens and foundations (Style Foundations)
- Component-level rules (anatomy, variants, states, responsive behavior)
- Accessibility requirements and testable acceptance criteria
- Content and tone standards with examples
- Anti-patterns and prohibited implementations
- QA checklist

## Component Rule Expectations

### Buttons
- Primary: `--accent` bg, `--ink` text, pill radius, arrow SVG right. Hover: `--accent-hover` + translateY(-2px) + `shadow-cta`. Focus-visible: 2px `--accent` outline offset 3px.
- Outline: transparent bg, 1px `rgba(255,255,255,.22)` border. Hover: white bg, ink text.
- Magnetic effect on desktop pointer only; disabled under reduced-motion.

### Work items
- Mixed-size grid: `wide` (8 cols, 16/10), standard (4 cols, 4/5), `tall` (4 cols, 3/4). Image zooms 1.07 on hover over 800ms `motion-ease`. Bottom gradient shade, index badge top-left, arrow circle appears on hover. Click opens lightbox with title, description, tools and CTA.

### Service rows
- Full-width rows, top border only. Grid: number / title+tags / description / arrow. Hover: surface bg, 32px left padding, arrow rotates 45° into amber circle. Description hides below 1000px to prevent crowding.

### Before / After slider
- Single image, two treatments: before = `saturate(.15) contrast(.82) brightness(.88)`, after = `saturate(1.15) contrast(1.05)`. Draggable handle (pointer + keyboard), 52px knob, labels "RAW PHOTO" / "FINAL AD".

### Forms
- Underline style only (bottom border, no boxes). Label above in `label` token. Focus: border becomes `--accent`. Submit opens a pre-filled email to the owner — no backend required on free hosting.

### Navigation
- Fixed, transparent → blurred `--bg` at 82% opacity after 40px scroll. Scroll progress bar (3px, `--accent`) at very top. Links underline-animate on hover.

## Quality Gates

- [ ] Every color on the page maps to a token in this file — no stray hex values.
- [ ] Zero emojis in UI. All icons are inline SVG.
- [ ] Zero gradient placeholder images. All imagery is photography.
- [ ] Headlines use Syne; italic accent word uses Lora; body uses Inter. Nothing else.
- [ ] All interactive elements pass keyboard + focus-visible checks.
- [ ] Body text contrast ≥ 4.5:1 on every background (dark, cream, amber).
- [ ] No invented claims: no fake reviews, counts, or results anywhere.
- [ ] Real-brand work labeled as sample concepts with non-affiliation note.
- [ ] Layout verified at 1280px, 1000px and 600px — no overflow, no overlap.
- [ ] Reduced-motion mode disables parallax, marquee and magnetic effects.
- [ ] Owner's real face photo and work images replace all placeholders before launch.
- [ ] Known image flaws fixed: `[BRAND NAME]` placeholder, headline overlap, garbled text, soft small print, collar clipping, spelling/typography/distortion.

## Reference Extraction (how to use the Chrome extension)

If you want this site to match a specific Framer/WordPress site you admire:

1. Install the extension: Chrome Web Store → "DESIGN.md Style Extractor" (or load unpacked from the GitHub repo: `chrome://extensions` → Developer mode → Load unpacked).
2. Open the reference site in Chrome, click the extension → **Auto-extract** → **Generate DESIGN.md** → **Download**.
3. Upload that `DESIGN.md` here in chat. I will merge its tokens into this file and rebuild Sharjeel Visuals to match that exact design system.
