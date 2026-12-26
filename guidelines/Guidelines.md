# BrandInk — Design & Brand Guide

Source: the **BrandInk Design System** artifact (Claude, last updated 2026-07-19):
https://claude.ai/artifact/N2cjkLYRrm3rkXZwTRFGGU

That system was inferred from the logo files, not from written brand rules, so treat
it as a well-reasoned starting point. Where the live site already does something
different, the differences are listed under **Site vs. guide** at the end.

---

## Brand in one line

BrandInk Creative Agency builds websites for local businesses. The mark is a custom
**"B" fused with a fountain-pen nib**: craft, writing and authorship.
Voice line: **"Ideas worth the ink."**

## Voice & copy

- **Warm, confident, craft-proud.** Takes ideas seriously, never stiff.
- **"We" for the studio, "you" for the reader** ("Tell us what you're building").
- **Sentence case** for headlines and copy. UPPERCASE only for small eyebrow labels
  and badges, tracked out (~0.08–0.12em), e.g. `WHAT WE DO`.
- **Headlines:** short, one idea each, may play on the ink/pen idea
  ("Let's make a mark together", "Six ways we make a mark").
- **Body:** plain, benefit-led, medium-length sentences. Light wit, never jokey.
- **Punctuation:** curly quotes and apostrophes, em dashes for asides, few
  exclamation points.
- **No emoji** in brand copy.
- **Numbers** are shown big and proud in stat bands.

## Color

Two colors do almost all the work: **royal blue** is the ground, **lime** is the
spark. Aim for roughly 70% blue / 25% neutral / 5% lime. Don't put large lime fields
next to large blue fields except in deliberate split blocks.

| Role | Token | Hex |
|---|---|---|
| Brand blue (core) | `--blue-500` | `#2E52A4` |
| Blue hover / dark | `--blue-600` / `--blue-700` | `#2A4A92` / `#24417F` |
| Blue deepest | `--blue-900` | `#16264C` |
| Blue tint | `--blue-100` / `--blue-050` | `#DBE3F4` / `#EEF2FB` |
| Lime (core, patterns) | `--lime-400` | `#E0F161` |
| Lime (soft, lockups) | `--lime-300` | `#DFEB6F` |
| Lime (electric / hover) | `--lime-500` | `#CFE05A` |
| Paper (page background) | `--paper` | `#F8F9F2` |
| Ink (near-black, blue-tinted) | `--ink` | `#1B2540` |
| Body text | `--gray-700` | `#33362F` |
| Muted text | `--gray-500` | `#676B60` |
| Borders | `--gray-100` / `--gray-200` | `#E7E9E1` / `#D4D7CD` |
| Success / Warning / Danger | | `#4B9B5E` / `#E0A83A` / `#D0503F` |

Pairings: white text on blue; **blue text on lime** (never white on lime).
Neutrals are warm and paper-leaning, never cold grey.

## Typography

- Design system typeface: **Darker Grotesque** (Google Fonts) for display and body.
  It reads light, so headlines run **800–900** with tight tracking (−0.01 to −0.02em)
  and body sits at **500–600**, line-height ~1.45–1.5.
- Scale (rem): 0.75 · 0.875 · 1 · 1.125 · 1.375 · 1.75 · 2.25 · 3 · 4 · 5.5.

## Shape, depth & layout

- **Radii:** inputs 14px, cards 20px, big feature blocks 28px+, buttons, badges and
  tags fully **pill** (999px). Icon buttons are circles.
- **Shadows:** soft and **blue-tinted** (`rgba(27,37,64,…)`), never harsh black.
  Brand-blue elements may use a blue glow: `0 12px 28px rgba(46,82,164,0.28)`.
- **Borders:** 1px subtle grey on default cards; a confident **2px blue** line for
  secondary buttons, focused inputs and outline treatments.
- **Layout:** max width 1200px, narrow column 780px, 24px gutters, ~96px section
  padding. Spacing on a 4px base (4, 8, 12, 16, 24, 32, 48, 64, 96, 128).
- **Backgrounds:** solid blue hero, lime stat band, paper for content. The B-nib
  pattern as a ~10–12% wash over blue is the signature texture. No photo backgrounds,
  no loud gradients.

## Buttons & interaction

- Primary: solid blue, white text. Accent: solid lime, blue text. Secondary: white
  with 2px blue border. Plus ghost and danger.
- Hover: filled buttons darken slightly (`brightness(0.94)`); nav links grey → blue;
  cards and tags lift a little.
- Press: buttons `scale(0.96)`, icon buttons `scale(0.92)`.
- Motion: quick, 120 / 200 / 360ms, `ease-out`; toggles use a small bounce
  (`cubic-bezier(0.34,1.56,0.64,1)`). Nothing slow or floaty.
- Sticky header: translucent paper + `backdrop-filter: blur(10px)`.

## Logo & icons

- Use the official lockup via `BrandLogo` (`src/app/components/BrandLogo.tsx`,
  image `src/assets/logo.png`). Never redraw or recolor the mark.
- Mark, lockup and pattern variants (blue-on-lime, lime-on-blue, transparent marks,
  two patterns) live in the design system artifact's `project/assets/`.
- UI icons: **Lucide**, 2px stroke. No emoji as icons.

---

## Site vs. guide (as of 2026-12-26)

The live site was built before this guide was written down and differs in a few ways:

| | Design system | Live site today |
|---|---|---|
| Fonts | Darker Grotesque only | **Inter** for text, **Instrument Serif italic** for accent words (e.g. "Built to convert."), JetBrains Mono for small mono labels (`src/styles/fonts.css`) |
| Lime | `#E0F161` | **`#D7E84C`** |
| Ink / dark | `#1B2540` (blue-tinted) | **`#1B1D1E`** |
| Blue | `#2E52A4` | `#2E52A4` (matches) |
| Colors in code | CSS tokens | Mostly hard-coded Tailwind values like `bg-[#2E52A4]` |

**Rule for now:** when editing or adding to the existing site, match what the site
already uses (the right-hand column) so pages stay consistent. Use this guide for
voice, layout, shape, color balance and interaction. Don't switch fonts or swap the
lime/ink values site-wide unless the owner asks for that migration.
