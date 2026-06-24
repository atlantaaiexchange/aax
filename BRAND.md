# Atlanta AI Exchange — Brand Guide

A reference for colors, typography, and visual style. Drop this into a Claude project, share with Iris, or hand to anyone making graphics, slides, or social posts.

---

## Brand At a Glance

- **Tone:** Warm, grounded, confident. Operators, not theorists.
- **Vibe:** Atlanta tech with a hand-built feel — cream paper, gold ink, vivid signal dots.
- **Visual hooks:** Four colored "node" dots (one per founder), an Atlanta skyline silhouette, and gold accent rules.
- **Tagline:** *A collective of innovators.*
- **Long form:** *An Atlanta collective of AI innovators, building AI solutions for real-world operations.*

---

## Color Palette

### Core / Neutral

| Token | Hex | RGB | Use |
|---|---|---|---|
| Cream (background) | `#f5efe3` | 245, 239, 227 | Primary page background |
| Cream Soft (cards) | `#faf6ec` | 250, 246, 236 | Cards, raised surfaces |
| Cream Warm (alt) | `#ede5d3` | 237, 229, 211 | Footer, alt sections, pillars |
| Ink (text) | `#1a1511` | 26, 21, 17 | Primary text, dark CTAs |
| Ink Soft | `#4a423a` | 74, 66, 58 | Body text, secondary |
| Ink Muted | `#7a7164` | 122, 113, 100 | Captions, meta, placeholders |
| Border | `#dcd2be` | 220, 210, 190 | Card borders, dividers |
| Border Soft | `#ebe3d1` | 235, 227, 209 | Subtle dividers |

### Gold (accent)

| Token | Hex | RGB | Use |
|---|---|---|---|
| Gold | `#a67a2e` | 166, 122, 46 | Accent, links, eyebrow text, accent borders |
| Gold Bright | `#c89938` | 200, 153, 56 | Highlight, hover, glow |

### Member Colors (each founder gets one)

These are the signature dots in the nav, hero, and dividers. Use a member's color when their name, profile, or work is featured.

| Member | Color Name | Hex | RGB |
|---|---|---|---|
| **Nina Thomas** | Magenta | `#D40090` | 212, 0, 144 |
| **Iris Omokhodion** | Violet | `#6B3FC4` | 107, 63, 196 |
| **John Thomas** | Orange | `#E04A20` | 224, 74, 32 |
| **Dave Smith** | Teal | `#0094A0` | 0, 148, 160 |

> **Order matters:** When showing all four together (nav strip, hero nodes, dividers, footer), keep the order: **Magenta → Violet → Orange → Teal**.

### Guest Speaker Color

Used only when a guest speaker is featured (e.g., on an event landing page). Not part of the four-node collective identity.

| Guest | Color Name | Hex | RGB |
|---|---|---|---|
| **Alicia Graham** | Gold | `#b8863a` | 184, 134, 58 |

### Status / UI Colors

| Use | Hex | Notes |
|---|---|---|
| Confirmed (green) | `#1f8050` | Badge text on `rgba(34,139,90,0.10)` background |
| Tentative (gold) | `#a67a2e` | Same as gold accent |
| Error (red) | `#ef4444` | Form validation only |

---

## Typography

Three families, each with a clear job.

### 1. Bebas Neue — Display

Big condensed headlines. The brand voice when it speaks loudly.

- **Use for:** H1, H2, hero title, section headers, member names, event dates, brand mark
- **Weight:** Regular only (Bebas ships single-weight)
- **Letter-spacing:** `0.03em – 0.10em`
- **Line-height:** `0.9 – 1.1`
- **Google Font:** `Bebas Neue`

### 2. DM Sans — Body

Clean, readable, modern. Does the heavy lifting.

- **Use for:** Body copy, paragraphs, nav links, buttons, card details, form inputs
- **Weights:** 300 (light), 400 (regular), 500 (medium), 600 (semibold), 700 (bold)
- **Line-height:** `1.5 – 1.7`
- **Google Font:** `DM Sans`

### 3. Space Mono — Mono / Eyebrow

Used sparingly for eyebrow labels, technical details, dates as data.

- **Use for:** Eyebrow text ("THE COLLECTIVE"), small monospace labels, dates in event meta
- **Weights:** 400 (regular), 700 (bold)
- **Letter-spacing:** `0.12em – 0.20em` — always tracked out
- **Style:** UPPERCASE with letter-spacing
- **Google Font:** `Space Mono`

### Embed (Google Fonts)

```html
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@300;400;500;600;700&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
```

---

## Type Scale

Base font size: **17px**. Scale uses `rem` so it stays proportional.

| Role | Size | Weight | Family |
|---|---|---|---|
| Hero title | `clamp(3.5rem, 10vw, 9rem)` | 400 | Bebas Neue |
| Hero sub | `clamp(1.4rem, 4vw, 2.8rem)` | 400 | Bebas Neue |
| Page H1 | `clamp(3rem, 7vw, 5rem)` | 400 | Bebas Neue |
| H2 | `clamp(2.2rem, 5vw, 3.8rem)` | 400 | Bebas Neue |
| H3 / card title | `1.7rem – 2.6rem` | 400 | Bebas Neue |
| Section lead | `1.1rem – 1.15rem` | 400 | DM Sans |
| Body | `1rem – 1.05rem` | 400 | DM Sans |
| Small / meta | `0.85rem – 0.95rem` | 500 | DM Sans |
| Eyebrow | `0.78rem – 0.82rem` | 700, UPPERCASE | Space Mono |
| Button | `0.9rem – 0.95rem` | 600 | DM Sans |

**Minimum body text:** never below `0.78rem` (~13px). Old micro-mono labels at 0.5rem are off-limits.

---

## Layout & Spacing

- **Max content width:** `1100px`
- **Section padding:** `5rem – 6rem` vertical, `2rem` horizontal (desktop)
- **Mobile padding:** `3rem – 4rem` vertical, `1.2rem` horizontal
- **Card border-radius:** `8px – 10px`
- **Button border-radius:** `4px`
- **Pill / badge border-radius:** `100px` for pills, `4px` for badges

---

## Visual Elements

### Node Strip / Four-Color Bar

The four founder colors strung together with thin connecting lines. Appears in:
- Nav (small dots)
- Hero (large dots with glow)
- Section dividers (dot + line + dot pattern)
- Footer (small dots)

Always in the order Magenta → Violet → Orange → Teal.

### Atlanta Skyline

Custom SVG silhouette in the hero. Warm dark tone (`#5a4a38`) on cream sky. Four member-colored building outlines and connecting "network" lines mark each founder's "tower."

### Gold Rule

A short horizontal bar `48px × 3px` in gold sits between an H2 and supporting copy. Used as a visual breath, not decoration.

### Noise Texture

Subtle SVG fractal noise overlay at `0.05` opacity, `multiply` blend mode. Adds tactile paper feel — never visible as obvious grain.

---

## Buttons

### Primary (dark)
- Background: `#1a1511` (Ink)
- Text: `#f5efe3` (Cream)
- Hover: background → `#a67a2e` (Gold), `translateY(-1px)`
- Padding: `0.95rem 2rem`

### Outline
- Border: `1.5px solid #1a1511`
- Text: `#1a1511`
- Hover: filled with Ink, text becomes Cream

### Luma / Link button
- Border: `1.5px solid rgba(166,122,46,0.35)` (Gold Line)
- Text: `#a67a2e` (Gold)
- Hover: gold fill, cream text

---

## Voice & Copy

- **Direct.** No hype, no jargon.
- **Operator-first.** "We build, we ship" beats "we ideate, we strategize."
- **Specific.** Say "ATDC" not "a venue downtown." Say "five talks, one afternoon" not "a multi-speaker event."
- **Short sentences.** Read it out loud. If you run out of breath, cut it.

Words to use: *exchange, collective, operators, build, ship, real-world, leverage.*
Words to avoid: *synergy, ecosystem, disruptive, visionary, holistic.*

---

## The Four Founders

| Member | Business | Industry | Color |
|---|---|---|---|
| Nina Thomas | People in the Loop, LLC | Brand Marketing & Community | Magenta `#D40090` |
| Iris Omokhodion | Me3 AI Consulting LLC | Real Estate & Construction | Violet `#6B3FC4` |
| John Thomas | VendorCall | Education & Curriculum | Orange `#E04A20` |
| Dave Smith, DTM | Brand It Live | Entertainment & Network | Teal `#0094A0` |

### Guest Speakers

| Guest | Business | Industry | Color | Appears |
|---|---|---|---|---|
| Alicia Graham | AMDR Automate AI | Government & Automation | Gold `#b8863a` | June 2 workshop |

---

## Quick Hex List (for design tools)

```
Cream         #f5efe3
Cream Soft    #faf6ec
Cream Warm    #ede5d3
Ink           #1a1511
Ink Soft      #4a423a
Ink Muted     #7a7164
Gold          #a67a2e
Gold Bright   #c89938
Border        #dcd2be

Nina (Magenta) #D40090
Iris (Violet)  #6B3FC4
John (Orange)  #E04A20
Dave (Teal)    #0094A0

Guest speaker
Alicia (Gold)  #b8863a
```

---

*Atlanta, Georgia · Founded 2026*
