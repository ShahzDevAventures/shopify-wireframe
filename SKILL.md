---
name: shopify-wireframe
description: >
  Generates grey-box HTML wireframes for Shopify stores built on the Dawn theme.
  Takes a CRO audit and finalized copy as inputs. Produces desktop (1280px) and
  mobile (390px) wireframes for Homepage and PDP pages. Each section is tagged
  with Dawn build complexity (Native / Custom Liquid / App Block) and a CRO
  rationale annotation. Output is human-readable for client approval and
  machine-readable for Figma Make and Claude Code / Cursor.
---

# Shopify Wireframe Skill

Generate grey-box HTML wireframes for Shopify Dawn theme stores. Every wireframe
translates a finalized copy document into a structured page layout — with section
order justified by the CRO audit, Dawn build complexity tagged on every section,
and real copy dropped into grey-box layouts for client approval.

**Pipeline position:** This skill runs AFTER the CRO audit and AFTER copy is
finalized. It is the handoff layer between copy and design/development.

---

## Inputs Required

Before generating any wireframe, confirm all three inputs are present.
If any are missing, ask for them before proceeding.

| Input | What it contains | Where it comes from |
|---|---|---|
| `[CRO_AUDIT]` | Priority fixes and layout mandates | Sirge CRO Audit output |
| `[COPY_DOC]` | Finalized section-by-section copy | Sirge Copywriting Skill output |
| `[PAGE_TYPE]` | Which page(s) to wireframe | Client brief or conversation |

**Supported page types:** Homepage, PDP
More page types (Collection, Cart, Landing Page) to be added in future versions.

---

## Core Workflow

1. **Parse the CRO audit** — Extract the top layout mandates. These are non-negotiable structural decisions that must be reflected in the wireframe. Example: "Oprah endorsement must appear above fold" becomes a hard constraint on section order.

2. **Confirm section scope** — List all sections found in the copy doc and confirm which will be wireframed. Flag any copy sections that have no corresponding wireframe section in the reference library and note how they will be handled.

3. **Map sections to Dawn architecture** — For each section, assign a Dawn build method (see Dawn Architecture Reference). Flag Custom Liquid and App Block sections explicitly — these affect dev scope and project pricing.

4. **Generate the HTML wireframe** — Use the boilerplate template exactly. Fill content slots with real copy from the copy doc. Do not invent copy. Do not omit sections.

5. **Self-review** — Run the quality checklist before delivering. Fix any failure before output.

6. **Deliver** — Output the HTML file with both desktop and mobile viewports in a single document.

---

## Step 1: Extract Layout Mandates from the CRO Audit

Read the CRO audit and extract every finding that has a direct layout implication.
These become **hard constraints** — the wireframe must resolve them structurally.

**Common layout mandates by audit finding type:**

| Audit Finding | Layout Mandate |
|---|---|
| Oprah / press endorsement underutilized | Credibility bar immediately below hero — above fold |
| No buyer journey architecture | Sections ordered: Problem → Solution → Proof → Purchase. No product grids above the fold. |
| Feature-first copy / text walls | Benefits as scannable pills or short callout cards — no paragraph blocks in buy box |
| Social proof buried | Star rating + review count above product title in buy box |
| Trust signals not near CTA | Guarantee badge directly below Add to Cart button — no gap |
| No comparison content | Comparison table section included on PDP |
| Choice paralysis | Nav simplified — max 5 primary items. Collection tiles with clear use-case labels. |
| Mobile ATC obscured | Sticky ATC bar on mobile — appears after user scrolls past buy box |

If the audit contains a layout mandate not listed above, derive the structural
implication and apply it. Every audit finding maps to at least one layout decision.

---

## Step 2: Confirm Section Scope

Before generating the wireframe, output a scope confirmation.

**Format:**

---
**Wireframe Scope — [BRAND_NAME] · [PAGE_TYPE]**

Sections to wireframe (from copy doc):
- [Section ID] · [Section Name] — [Always / Conditional]
- ...

Layout mandates applied (from CRO audit):
- [Audit finding] → [Structural decision]
- ...

Dawn build complexity summary:
- Native sections: [count]
- Custom Liquid required: [count] — [section names]
- App blocks required: [count] — [section names]

Ready to generate. Confirm or request changes.

---

Do not proceed until the user confirms scope.

---

## Step 3: Dawn Architecture Reference

Every section in the wireframe must be tagged with one of three build methods.
This is non-negotiable — it directly affects dev scope and project cost.

### Build Method Tags

| Tag | Meaning | Color code in wireframe |
|---|---|---|
| `Native` | Built entirely in Dawn theme editor — no code | Green badge |
| `Custom Liquid` | Requires custom .liquid file — Daniel / Claude Code / Cursor | Yellow badge |
| `App Block` | Requires a third-party Shopify app | Blue badge |

### Dawn Native Sections (no code required)

These sections exist in Dawn out of the box and can be configured in the theme editor:

| Dawn Section | Use case in wireframes |
|---|---|
| Image Banner | Hero section — full-width image with headline, subhead, CTA |
| Image with Text | Feature callout — image left or right, text opposite |
| Multicolumn | Value props — text-only columns (max 4). **Note: text blocks only natively** |
| Multirow | Alternating image + text rows — good for feature/benefit callouts with imagery |
| Featured Collection | Product grid — shows products from a named collection |
| Featured Product | Single product highlight with buy box |
| Product Information | PDP buy box — media gallery + title + price + variants + ATC |
| Collage | Mixed media grid — images, video, product cards |
| Rich Text | Body copy block — headline + paragraph + optional CTA |
| Collapsible Content | FAQ accordion — question + answer pairs |
| Email Signup | Newsletter capture — headline + email field + submit |
| Video | Embedded or hosted video section |
| Blog Posts | Recent posts grid |
| Custom Liquid | Escape hatch — any custom HTML/CSS/JS |
| Pages | Renders a Shopify page template inline |

### Requires Custom Liquid

Flag these as `Custom Liquid` — they cannot be achieved natively in Dawn:

- **Icon grid with 4+ icons** — Dawn's Product Information section supports max 3 icons natively
- **Comparison table** — No native table section in Dawn
- **Trust badge bar (logo lockup)** — No native logo/press bar section
- **Sticky ATC bar on mobile** — Requires JS + Liquid or theme setting not available in base Dawn
- **Feature callout cards with icon + heading + body in 2-col grid** — Multicolumn only supports text natively
- **Review highlight cards** (curated, not app-generated) — No native curated review section
- **Founder / brand story with image + quote layout** — Image with Text works but founder quote styling requires custom CSS
- **UGC grid with caption overlay** — Collage can approximate but custom styling needed

### Requires App Block

Flag these as `App Block` — they require a third-party Shopify app:

- **UGC / Instagram feed carousel** — Foursixty, Yotpo, or similar
- **Full review widget** (star aggregate + individual reviews + filters) — Judge.me, Okendo, Yotpo
- **Product quiz / guided shopping** — Octane AI, Typeform, or similar
- **Loyalty / referral program block** — Smile.io or similar
- **Live inventory / urgency signals** — Nudgify or similar

---

## Vertical-Specific Buy Box Components

The buy box right column must never end at the guarantee badge. Below the guarantee,
the right column always contains two additional components: a **vertical-specific
app block zone** and a **buy box accordion cluster**. These fill the white space
created by the image gallery on the left and serve real conversion functions.

**This applies to desktop only.** On mobile everything stacks and white space is
not an issue.

---

### App Block Zone (below guarantee, above accordions)

This zone sits between the guarantee badge and the accordion cluster. It is always
present on the PDP. What goes in it depends on the vertical.

| Vertical | App Block Zone Contents | Recommended App |
|---|---|---|
| Supplements | Subscription toggle (one-time vs. subscribe & save, default to subscribe) + Bundle upsell (e.g. "Buy 2, Save 15%") | Recharge / Skio (subscription) + Bundler / Bold Bundles (bundles) |
| Footwear / Apparel | Size finder widget OR fit guarantee callout block | Fit Quiz app or custom Liquid callout |
| Coffee / Consumables | Subscription toggle (one-time vs. subscribe & save, default to subscribe) | Recharge / Skio |
| Baby / Kids | Bundle upsell (starter pack, multi-buy) | Bundler / Bold Bundles |
| Luxury / Premium | None — white space is intentional for premium feel. Skip this zone. | — |

**Wireframe the app block zone as a dashed-border box** with a grey label inside
describing what the app renders. Example:

```html
<div style="border: 2px dashed #bbb; padding: 14px; margin: 12px 0; text-align:center; background:#f9f9f9;">
  <div class="wf-small" style="text-transform:uppercase; letter-spacing:0.08em; margin-bottom:6px;">App Block — Recharge / Skio</div>
  <div style="display:flex; gap:8px; justify-content:center; margin-bottom:10px;">
    <div class="wf-btn" style="padding:8px 16px; font-size:11px; background:#555; color:#fff;">Subscribe &amp; Save 15%</div>
    <div class="wf-btn" style="padding:8px 16px; font-size:11px;">One-time purchase</div>
  </div>
  <div class="wf-small">Ships every: [30 days ▾] &nbsp;·&nbsp; Cancel anytime</div>
</div>
```

Tag the entire app block zone as `App Block` in the section label — it does not
get its own section, it lives inside the buy box section.

---

### Buy Box Accordion Cluster (always present, below app block zone)

Every PDP has an accordion cluster directly below the app block zone (or directly
below the guarantee if no app block zone). This is part of the buy box section —
not a separate section.

**Vertical-specific accordion sets:**

#### Footwear / Apparel (including Fleks)
| Accordion | Always / Conditional | Content |
|---|---|---|
| Description | Always | Full product description from copy doc |
| Size Guide | Always | Sizing chart + brand-specific fit note (e.g. "runs long") |
| Care Instructions | Always | Material-specific care — washing, storage |
| Shipping & Returns | Always | Policy summary + guarantee highlight |

#### Supplements
| Accordion | Always / Conditional | Content |
|---|---|---|
| Description / Full Ingredients | Always | Supplement facts panel + ingredient explanations |
| How to Use / Dosage | Always | Serving size, timing, stacking guidance |
| Third-Party Testing / COA | Conditional — include if certifications exist | Lab results summary + link to COA |
| Shipping & Returns | Always | Policy summary |

#### Coffee / Consumables
| Accordion | Always / Conditional | Content |
|---|---|---|
| Tasting Notes / Description | Always | Full flavour profile from copy |
| How It's Made / Origin | Always | Process + sourcing story |
| Brewing Guide | Conditional — include if brand provides one | Grind, ratio, method |
| Shipping & Returns | Always | Policy + freshness guarantee |

#### Baby / Kids
| Accordion | Always / Conditional | Content |
|---|---|---|
| Description | Always | Full product description |
| Safety & Certifications | Always | BPA-free, CPSC, organic — pulled from proof points |
| Size / Age Guide | Conditional — include if product is sized | Chart + developmental stage guidance |
| Care Instructions | Always | Washing, storage, material guidance |
| Shipping & Returns | Always | Policy summary |

#### Luxury / Premium
| Accordion | Always / Conditional | Content |
|---|---|---|
| Description | Always | Full product description — elevated tone |
| Materials & Provenance | Always | Where materials come from, how they're sourced |
| Care Instructions | Always | White-glove care guidance |
| Shipping & Returns | Always | Extended returns, packaging detail |

---

### Wireframe the accordion cluster inside the buy box section body, after the guarantee badge:

```html
<!-- BUY BOX ACCORDION CLUSTER -->
<div style="margin-top: 16px; border-top: 1px solid #ccc; padding-top: 12px;">
  <div class="wf-small" style="text-transform:uppercase; letter-spacing:0.08em; margin-bottom:8px; color:#888;">Product Details</div>
  <div class="wf-accordion-item"><span>Description</span><span>﹢</span></div>
  <div class="wf-accordion-item"><span>Size Guide</span><span>﹢</span></div>
  <div class="wf-accordion-item"><span>Care Instructions</span><span>﹢</span></div>
  <div class="wf-accordion-item"><span>Shipping &amp; Returns</span><span>﹢</span></div>
</div>
```

**Rules for the accordion cluster:**
- Always collapsed by default in the wireframe — do not show any accordion open
- Use vertical-specific accordion set from the table above — do not use a generic set
- If the copy doc includes content for a conditional accordion, always include it
- If the copy doc does not include content for a conditional accordion, flag it as ⚠ in the annotation
- The accordion cluster is tagged as `Native — Collapsible Content` since Dawn handles this natively

---

## Step 4: HTML Wireframe Generation Rules

### Core Principles

1. **Use the boilerplate CSS exactly** — do not add colors, custom fonts, gradients, or decorative elements. Grey boxes only.
2. **Drop in real copy** — every text slot uses the exact copy from the copy doc. No placeholders like "[headline here]" — use the actual headline.
3. **Grey boxes for all media** — images, videos, icons, and logos are always grey boxes with a descriptive label inside.
4. **Buttons are outlined rectangles** — primary CTA buttons are filled dark grey. Secondary CTAs are outlined/dashed.
5. **Icons are circles** — simple grey circles with a short label (2–3 chars or a symbol).
6. **Both viewports in one file** — desktop (1280px) first, mobile (390px) second, separated by a dark divider bar.
7. **Section label bar on every section** — shows section ID, section name, and build tag.
8. **Annotation block on every section** — yellow left-border block below section body. Contains CRO rationale (one sentence) and any client action items flagged as ⚠.

### Desktop Layout Rules (1280px)

- Max content width: 1280px, centered, 24px horizontal padding
- Buy box: 50% media gallery / 50% product info — side by side
- Feature callouts: 2-col grid for 4 items, 3-col grid for 3 or 6 items
- Trust icon bar: 4-col grid, centered
- Reviews: 3-col grid for highlighted reviews
- Upsells: 3-col grid
- Navigation: logo left, links center, icons right

### Mobile Layout Rules (390px)

- Max content width: 390px, 16px horizontal padding
- **Stack everything vertically** — no side-by-side layouts except where noted
- Buy box: full-width image gallery (swipe) → product info below
- Feature callouts: single column, icon left + text right
- Trust icon bar: 2×2 grid
- Reviews: single column stack
- Upsells: horizontal scroll (cards fixed width 150px, overflow visible)
- Comparison table: horizontal scroll (min-width 420px inside overflow-x:auto wrapper). Include annotation suggesting 2-col simplification if table has 3+ comparison columns.
- Navigation: hamburger left, logo center, cart right
- Sticky ATC bar: fixed bottom, product name + size + ATC button. Annotate as Custom Liquid.

### Section Order Rules

**These section order rules override copy doc order if the copy doc sequence conflicts with CRO principles:**

**Homepage section order:**
1. Nav (global — not counted as a wireframe section)
2. Hero (always first — no exceptions)
3. Credibility / Press bar (immediately below hero if brand has press/endorsements)
4. Most Loved Products
5. Core Value Feature Section
6. Featured Collections
7. Founder / Brand Story (if applicable)
8. UGC Carousel (if applicable)
9. Problem/Solution Reviews
10. FAQ
11. Email Signup / Footer CTA (before footer)

**PDP section order:**
1. Nav
2. Buy Box (always first — no exceptions)
3. Trust Icons Row (immediately below buy box)
4. Feature / Benefit Callouts
5. Comparison Chart (if applicable)
6. UGC Carousel (if applicable)
7. Highlighted Reviews (curated)
8. Full Reviews Widget (app block)
9. Upsells / "Pairs Well With"
10. FAQ

**Hard rules:**
- The buy box ATC button must always be visible on mobile without scrolling past the image gallery
- Trust signals (guarantee, return policy) must appear within the buy box section — not in a separate section below
- Star rating and review count must appear above the product title in the buy box
- The primary CTA must be the only solid-fill button above the fold
- The buy box right column must always end with the accordion cluster — never end at the guarantee badge
- The app block zone (subscription / bundle) must appear between the guarantee badge and the accordion cluster on all applicable verticals
- Accordions must use the vertical-specific set from the Vertical-Specific Buy Box Components section — never use a generic set
- On desktop: the accordion cluster fills white space created by the image gallery height — this is intentional and required
- Add to Cart buttons on product grid cards, PDP buy box, and sticky ATC bar must always include the price in the button label: "Add to Cart — $[PRICE]"

---

## Boilerplate CSS Template

Use this CSS block verbatim in every wireframe. Do not modify it.
Paste it inside `<style>` tags in the `<head>`.

```css
/* ── RESET & BASE ── */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: monospace; font-size: 13px; background: #f0f0f0; color: #222; }

/* ── VIEWPORT WRAPPER ── */
.viewport-label { background: #222; color: #fff; padding: 8px 16px; font-size: 11px; letter-spacing: 0.1em; text-transform: uppercase; position: sticky; top: 0; z-index: 100; }
.viewport-desktop { max-width: 1280px; margin: 0 auto; padding: 0 24px; }
.viewport-mobile  { max-width: 390px; margin: 0 auto; padding: 0 16px; }

/* ── SECTION SHELL ── */
.wf-section { background: #fff; border: 1.5px solid #ccc; margin: 12px 0; }
.section-label { background: #e8e8e8; border-bottom: 1.5px solid #ccc; padding: 6px 12px; font-size: 10px; letter-spacing: 0.08em; text-transform: uppercase; color: #555; display: flex; justify-content: space-between; align-items: center; }
.section-label .build-tag { font-size: 9px; padding: 2px 6px; border-radius: 2px; font-weight: bold; letter-spacing: 0.05em; }
.native  { background: #d4edda; color: #155724; }
.custom  { background: #fff3cd; color: #856404; }
.app     { background: #cce5ff; color: #004085; }
.section-body { padding: 16px; }

/* ── GREY BOX ── */
.grey-box { background: #d0d0d0; border: 1.5px solid #bbb; display: flex; align-items: center; justify-content: center; color: #666; font-size: 11px; text-align: center; padding: 8px; }

/* ── BUTTONS ── */
.wf-btn { display: inline-block; border: 2px solid #555; padding: 10px 24px; font-size: 12px; font-family: monospace; text-transform: uppercase; letter-spacing: 0.05em; background: transparent; color: #333; margin: 4px 2px; }
.wf-btn.primary { background: #555; color: #fff; width: 100%; text-align: center; padding: 14px; font-size: 13px; }
.wf-btn.secondary { border-style: dashed; }

/* ── ICON ── */
.wf-icon { width: 36px; height: 36px; border-radius: 50%; background: #d0d0d0; border: 1.5px solid #bbb; display: inline-flex; align-items: center; justify-content: center; font-size: 9px; color: #666; flex-shrink: 0; }

/* ── TYPOGRAPHY ── */
.wf-h1   { font-size: 22px; font-weight: bold; line-height: 1.2; margin-bottom: 8px; font-family: serif; }
.wf-h2   { font-size: 17px; font-weight: bold; margin-bottom: 8px; }
.wf-h3   { font-size: 14px; font-weight: bold; margin-bottom: 4px; }
.wf-body { font-size: 12px; line-height: 1.6; color: #444; margin-bottom: 8px; }
.wf-small { font-size: 10px; color: #666; }
.wf-price { font-size: 20px; font-weight: bold; margin: 8px 0; }
.wf-stars { color: #888; font-size: 13px; margin-bottom: 4px; }
.wf-breadcrumb { font-size: 10px; color: #888; margin-bottom: 12px; }

/* ── LAYOUT ── */
.row   { display: flex; gap: 16px; align-items: flex-start; }
.col   { flex: 1; }
.col-2 { flex: 2; }
.col-3 { flex: 3; }
.grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
.grid-3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 12px; }
.grid-4 { display: grid; grid-template-columns: 1fr 1fr 1fr 1fr; gap: 12px; }
.center { text-align: center; }

/* ── COMPONENTS ── */
.trust-badge { border: 1.5px solid #ccc; padding: 8px 12px; display: flex; align-items: center; gap: 8px; font-size: 11px; }
.wf-pill { display: inline-block; border: 1px solid #bbb; padding: 3px 10px; font-size: 10px; margin: 2px; border-radius: 2px; background: #f5f5f5; }
.wf-divider { border: none; border-top: 1px dashed #ccc; margin: 12px 0; }
.wf-table { width: 100%; border-collapse: collapse; font-size: 11px; }
.wf-table th, .wf-table td { border: 1px solid #ccc; padding: 7px 10px; text-align: center; }
.wf-table th { background: #e8e8e8; font-weight: bold; }
.wf-table td.check { color: #2d7a2d; font-weight: bold; }
.wf-table td.cross { color: #999; }
.wf-table td:first-child { text-align: left; font-weight: bold; }
.wf-accordion-item { border: 1px solid #ccc; margin-bottom: -1px; padding: 10px 12px; display: flex; justify-content: space-between; font-size: 12px; }
.review-card { border: 1px solid #ccc; padding: 12px; font-size: 11px; line-height: 1.5; }
.review-card .reviewer { font-weight: bold; margin-top: 8px; color: #555; }
.upsell-card { border: 1px solid #ccc; overflow: hidden; font-size: 11px; }
.upsell-card .upsell-img { height: 100px; }
.upsell-card .upsell-info { padding: 8px; }
.sticky-atc { position: sticky; bottom: 0; background: #fff; border-top: 2px solid #555; padding: 10px 16px; display: flex; gap: 8px; align-items: center; z-index: 50; font-size: 11px; }

/* ── ANNOTATION ── */
.annotation { background: #fffbe6; border-left: 3px solid #f0c040; padding: 6px 10px; font-size: 10px; color: #555; margin-top: 8px; line-height: 1.4; }

/* ── DIVIDERS ── */
.page-break { background: #333; color: #fff; text-align: center; padding: 12px; font-size: 11px; letter-spacing: 0.1em; text-transform: uppercase; margin: 32px 0 8px; }
```

---

## HTML Document Structure

Every wireframe follows this exact document structure:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Wireframe — [BRAND_NAME] [PAGE_TYPE]</title>
  <style>
    [PASTE BOILERPLATE CSS HERE — VERBATIM]
  </style>
</head>
<body>

<!-- DESKTOP -->
<div class="viewport-label">🖥 Desktop Wireframe — 1280px · [BRAND_NAME] [PAGE_TYPE]</div>
<div style="background:#f0f0f0; padding: 16px 0;">
<div class="viewport-desktop">
  [DESKTOP SECTIONS]
</div>
</div>

<!-- MOBILE -->
<div class="page-break">📱 Mobile Wireframe — 390px · [BRAND_NAME] [PAGE_TYPE]</div>
<div style="background:#f0f0f0; padding:16px 0;">
<div class="viewport-mobile">
  [MOBILE SECTIONS]
</div>
</div>

</body>
</html>
```

---

## Section Block Structure

Every section uses this exact structure:

```html
<div class="wf-section">
  <div class="section-label">
    [SECTION_ID] · [SECTION_NAME]
    <span class="build-tag [native|custom|app]">[Native — Dawn section name | Custom Liquid — reason | App Block — app name]</span>
  </div>
  <div class="section-body">
    [SECTION CONTENT]
  </div>
  <div class="annotation">
    CRO Rationale: [One sentence tying this layout decision to the CRO audit finding it resolves.]
    [⚠ Client action needed: [specific action] — if applicable]
  </div>
</div>
```

**Build tag class rules:**
- `class="build-tag native"` — green badge
- `class="build-tag custom"` — yellow badge
- `class="build-tag app"` — blue badge

**Annotation rules:**
- Always one sentence of CRO rationale — cite the audit finding by name if possible
- Add ⚠ client action item if the section requires content the team doesn't have yet (e.g., "Pull 2 reviews naming a specific activity")
- Keep annotations factual and brief — this is a dev/design handoff note, not copy

---

## Section Component Library

Use these pre-built components. Do not invent new HTML patterns.

### Grey Box (image / video / logo placeholder)
```html
<div class="grey-box" style="height:[Xpx];">[Description of what goes here]</div>
```

### Primary CTA Button
Always include the product price in the button label on product cards and PDP buy box buttons.
```html
<div class="wf-btn primary">Add to Cart — $[PRICE]</div>
```

**Price-in-CTA rule:** Price must appear inside the Add to Cart button whenever it appears on:
- Product grid cards (Collection and Homepage featured products)
- PDP buy box ATC button
- Sticky ATC bar on mobile

Price is omitted from the button label only in non-product contexts (hero CTA, email signup, collection browse buttons, upsell secondary buttons).

### Secondary CTA Button
```html
<div class="wf-btn secondary">[Button label]</div>
```

### Benefit Pill
```html
<div class="wf-pill">✓ [Benefit text]</div>
```

### Icon Placeholder
```html
<div class="wf-icon">[2-char label or symbol]</div>
```

### Trust Badge (icon + text)
```html
<div class="trust-badge">
  <div class="wf-icon">[symbol]</div>
  <div><strong>[Headline]</strong><br>[Subtext]</div>
</div>
```

### Icon + Heading + Body (feature callout)
```html
<div class="row" style="align-items:flex-start; gap:12px;">
  <div class="wf-icon" style="flex-shrink:0;">[symbol]</div>
  <div>
    <div class="wf-h3">[Feature title]</div>
    <div class="wf-body">[Feature description]</div>
  </div>
</div>
```

### FAQ Accordion
```html
<div class="wf-accordion-item"><span>[Question]</span><span>﹢</span></div>
<!-- First item shown open: -->
<div style="background:#f9f9f9; border:1px solid #ccc; border-top:none; padding:10px 12px; font-size:11px; color:#444; margin-bottom:-1px;">[Answer text]</div>
```

### Review Card
```html
<div class="review-card">
  <div class="wf-stars">★★★★★</div>
  "[Review text]"
  <div class="reviewer">— [Name]</div>
</div>
```

### Comparison Table
```html
<table class="wf-table">
  <thead>
    <tr><th></th><th>[Brand]</th><th>[Competitor 1]</th><th>[Competitor 2]</th></tr>
  </thead>
  <tbody>
    <tr><td>[Attribute]</td><td class="check">✓</td><td class="cross">✗</td><td class="cross">✗</td></tr>
  </tbody>
</table>
```

### Upsell Card
```html
<div class="upsell-card">
  <div class="grey-box upsell-img">[Product name]</div>
  <div class="upsell-info">
    <div class="wf-h3">[Product name]</div>
    <div class="wf-small">[Subtitle from copy]</div>
    <div style="font-weight:bold; margin-top:4px;">$[price]</div>
    <div class="wf-btn" style="margin-top:6px; padding:6px 10px; font-size:10px;">Shop</div>
  </div>
</div>
```

### Sticky ATC Bar (mobile only)
```html
<div class="sticky-atc">
  <div style="flex:1;"><strong>[Product name]</strong><br><span style="font-size:10px;">$[price] · [Selected variant]</span></div>
  <div class="wf-btn primary" style="width:auto; padding:10px 18px; font-size:11px; margin:0;">Add to Cart</div>
</div>
```

### Subscription Toggle App Block (supplements / coffee)
```html
<div style="border: 2px dashed #bbb; padding: 14px; margin: 12px 0; text-align:center; background:#f9f9f9;">
  <div class="wf-small" style="text-transform:uppercase; letter-spacing:0.08em; margin-bottom:8px;">App Block — Recharge / Skio</div>
  <div style="display:flex; gap:8px; justify-content:center; margin-bottom:10px;">
    <div class="wf-btn" style="padding:8px 16px; font-size:11px; background:#555; color:#fff;">Subscribe &amp; Save 15%</div>
    <div class="wf-btn" style="padding:8px 16px; font-size:11px;">One-time purchase</div>
  </div>
  <div class="wf-small">Ships every: [30 days ▾] &nbsp;·&nbsp; Cancel anytime</div>
</div>
```

### Bundle Upsell App Block (supplements / baby)
```html
<div style="border: 2px dashed #bbb; padding: 14px; margin: 12px 0; background:#f9f9f9;">
  <div class="wf-small" style="text-transform:uppercase; letter-spacing:0.08em; margin-bottom:8px;">App Block — Bundler / Bold Bundles</div>
  <div style="display:flex; gap:10px; align-items:center;">
    <div class="grey-box" style="height:60px; width:60px; flex-shrink:0;">Qty 1</div>
    <div class="grey-box" style="height:60px; width:60px; flex-shrink:0;">Qty 2</div>
    <div class="grey-box" style="height:60px; width:60px; flex-shrink:0;">Qty 3</div>
    <div class="col">
      <div class="wf-h3" style="font-size:12px;">Buy 2, Save 10% · Buy 3, Save 15%</div>
      <div class="wf-small">Most popular: 2-pack</div>
    </div>
  </div>
</div>
```

### Buy Box Accordion Cluster (all verticals — inside buy box section)
```html
<div style="margin-top: 16px; border-top: 1px solid #ccc; padding-top: 12px;">
  <div class="wf-small" style="text-transform:uppercase; letter-spacing:0.08em; margin-bottom:8px; color:#888;">Product Details</div>
  <!-- Replace accordion items with vertical-specific set from skill reference -->
  <div class="wf-accordion-item"><span>[Accordion 1 — e.g. Description]</span><span>﹢</span></div>
  <div class="wf-accordion-item"><span>[Accordion 2 — e.g. Size Guide]</span><span>﹢</span></div>
  <div class="wf-accordion-item"><span>[Accordion 3 — e.g. Care Instructions]</span><span>﹢</span></div>
  <div class="wf-accordion-item"><span>[Accordion 4 — e.g. Shipping &amp; Returns]</span><span>﹢</span></div>
</div>
```

---

## Self-Review Checklist

Run every item before delivering. Fix any failure before output.

**Inputs**
- [ ] CRO audit present and layout mandates extracted
- [ ] Copy doc present and all section copy used verbatim — no invented copy
- [ ] Page type confirmed (Homepage / PDP)

**Structure**
- [ ] Both viewports present in one file — desktop first, mobile second
- [ ] All sections from copy doc are wireframed — none skipped without a note
- [ ] Section order follows the wireframe section order rules — not the copy doc order
- [ ] No copy doc section order used that violates a CRO section order rule

**Dawn build tags**
- [ ] Every section has a build tag (Native / Custom Liquid / App Block)
- [ ] All 4+ icon grids flagged as Custom Liquid
- [ ] All comparison tables flagged as Custom Liquid
- [ ] All logo/press bars flagged as Custom Liquid
- [ ] All review widgets flagged as App Block
- [ ] All UGC carousels flagged as App Block
- [ ] Sticky ATC (mobile) flagged as Custom Liquid

**Layout rules**
- [ ] Desktop: buy box is 50/50 split — gallery left, product info right
- [ ] Desktop: trust icons are 4-col grid
- [ ] Desktop: buy box right column ends with accordion cluster — not at the guarantee badge
- [ ] Mobile: everything stacked vertically except upsells (horizontal scroll) and comparison table (horizontal scroll)
- [ ] Mobile: sticky ATC bar present below buy box section
- [ ] Star rating and review count appear above product title in buy box
- [ ] Trust badge / guarantee appears directly below ATC button — not in a separate section
- [ ] Primary CTA is the only solid-fill button above the fold
- [ ] App block zone present in buy box for supplements, footwear/apparel, coffee, baby — positioned between guarantee and accordions
- [ ] App block zone omitted for luxury/premium vertical
- [ ] Subscription toggle defaulted to "Subscribe & Save" for supplements and coffee
- [ ] Accordion cluster present in every PDP buy box section
- [ ] Accordion set matches the vertical (footwear / supplements / coffee / baby / luxury) — not a generic set
- [ ] All conditional accordions either included (with copy) or flagged as ⚠ client action needed
- [ ] Accordions all shown collapsed in wireframe
- [ ] Add to Cart buttons on product cards, PDP buy box, and sticky ATC bar include price in label: "Add to Cart — $[PRICE]"

**Visual language**
- [ ] No colors used anywhere — grey boxes, white backgrounds, dark borders only
- [ ] No custom fonts — monospace only
- [ ] No decorative elements — no gradients, no shadows, no rounded corners (except .wf-icon circles)
- [ ] All images are grey boxes with descriptive labels
- [ ] All icons are grey circles with short labels or symbols
- [ ] Boilerplate CSS used verbatim — no additions or overrides

**Annotations**
- [ ] Every section has an annotation block
- [ ] Every annotation includes a CRO rationale sentence
- [ ] All ⚠ client action items are called out explicitly

**Copy**
- [ ] All copy is pulled from the copy doc — exact wording, not paraphrased
- [ ] No [BRACKET] placeholders remaining in output
- [ ] No lorem ipsum or generic placeholder text

---

## Figma Make Handoff Notes

When passing the wireframe to Figma Make, prepend this instruction block:

```
This is a grey-box wireframe for [BRAND_NAME] [PAGE_TYPE].
Convert this wireframe into a high-fidelity Figma design.

Rules:
- Maintain all section order exactly as shown
- Replace grey boxes with actual product images / lifestyle photography
- Replace grey icon circles with brand-appropriate icons
- Apply brand color palette and typography
- Maintain all layout proportions and grid structures from the wireframe
- The section annotations (yellow blocks) are for reference only — do not include in the design
- Build tags (green/yellow/blue badges) are for developer reference — do not include in the design
- Both desktop (1280px) and mobile (390px) layouts must be produced
```

---

## Claude Code / Cursor Handoff Notes

When passing the wireframe to Claude Code or Cursor for Liquid development,
prepend this instruction block:

```
This is a grey-box wireframe for [BRAND_NAME] [PAGE_TYPE] built on Shopify Dawn theme.
Generate Shopify Liquid section files based on this wireframe.

Rules:
- Sections tagged [Native] → configure in Dawn theme editor, no custom code needed
- Sections tagged [Custom Liquid] → generate a .liquid section file with schema
- Sections tagged [App Block] → note the recommended app and placeholder app block schema
- Follow Dawn OS 2.0 section schema conventions
- Generate schema settings for all editable content slots
- Mobile-first CSS — desktop styles in @media (min-width: 990px) overrides
- Use Dawn's existing CSS variables where possible (--color-base-text, --color-background-1, etc.)
```
