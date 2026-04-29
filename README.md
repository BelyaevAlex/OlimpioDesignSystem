# Olimpio Design System

**Olimpio** is a web platform for discovering, saving, and tracking academic and professional contests — olympiads, hackathons, research challenges, coding sprints. The product surfaces upcoming deadlines, recommends new contests by subject interest, and lets users save and register for events. Categories span STEM subjects (Physics, Math, Chemistry, Biology), programming languages & paradigms (Python, Go, Algorithms), and applied fields (AI/ML, Data Science).

Think *Kaggle + Luma* for the contest world, with an olympiad-era name and a friendly-but-serious academic vibe.

---

## Source materials

- **Figma file** — `Untitled.fig` (mounted as VFS). One page, two frames: the dashboard at `/Page-1/Html-Body` and a stray text node at `/Page-1/4562`. The dashboard is the design source of truth for this system — every token in `colors_and_type.css` traces back to a concrete value in that frame.
- No codebase was attached.

## Index

| File / folder | What it is |
|---|---|
| `README.md` | This document — brand context, content + visual foundations, iconography |
| `SKILL.md` | Agent-invocable skill wrapper (Claude Code compatible) |
| `colors_and_type.css` | All color, type, radius, shadow, spacing tokens. Import this first. |
| `assets/` | Logos, avatars, and the full SVG icon set copied from Figma |
| `assets/icons/` | 8 SVG icons (search, bell, bookmark, timer, close, arrow-right, plus, calendar) |
| `preview/` | Small HTML cards that populate the Design System tab (one concept per card) |
| `ui_kits/olimpio-web/` | High-fidelity recreation of the Olimpio dashboard — JSX components + click-thru index.html |

---

## Content fundamentals

**Voice.** Warm, direct, slightly energetic. First-person *you* (not *we*), greeting by name (*"Hello, Alex!"*). Messages are short and active.

**Tone.** Event-driven, slightly gamified. The product is about deadlines and discovery, so copy leans into novelty (*"New day – new competitions"*) and light urgency (*"Deadline for 'Kangur 2026' in 2 days!"*) without ever feeling shouty.

**Casing.** Title Case for section headers (`New Contests For You`, `Most Popular Now`, `My Interests`, `Saved Contests`, `Upcoming Deadlines`). Sentence case for alert bodies and captions. Buttons are Title-Case short verbs (`Review Now`, `Register`, `Add`, `View All`, `GO`).

**Copy patterns (verbatim from Figma):**
- Greeting: *"Hello, Alex!"* + subtitle *"New day – new competitions"*
- Alert: *"Deadline for 'Kangur 2026' in 2 days!"* → CTA *"Review Now"*
- Card body: three lines — chip(s) → bold title → organizer → `📅 Ends in N days`
- Deadline mini-card: chips → title → one-sentence task (*"Submit final paper on string theory applications."*) → progress bar → right-aligned `Ends in X days` in the bar's status color
- Empty secondary: *"View All"* as a tiny plain-text link in the header

**Typographic sentences.** Uses the typographic curly apostrophe `'Kangur 2026'` — not straight quotes. Em dash / en dash usage is loose; an en dash with spaces acts as a separator (*"New day – new competitions"*).

**Emoji.** None. The system leans on colored chips and SVG glyphs (📅 is rendered from `calendar.svg`, not the emoji).

**Numbers.** Bare integers for counts (`2 items`), short duration forms (`2h`, `2 days`, `14 days`).

---

## Visual foundations

### Palette
Warm off-white paper background (`rgb(241,241,239)`) with pure white cards floating on top. The brand accent is a single **deep brick red (`rgb(179,27,37)`)** reserved for urgency — 2-day alerts, the notification badge, the red-bordered deadline banner. Neutrals are near-black on warm-paper. Subject categories get their own saturated flat color — amber, cerulean, violet, forest, clay, magenta, brick — which appear as **pill chips with off-white text** on contest cards.

There is no gradient use anywhere. No dark mode.

### Type
Two families, clearly divided:
- **Plus Jakarta Sans** (700, 500) for display/headings: the greeting, section titles, card titles, nav. Always with negative letter-spacing (`-0.4px` to `-1px` at scale).
- **Inter** (400, 500, 700) for everything else: body, captions, chips, buttons, the wordmark itself. The wordmark "Olimpio" is Inter 700 / 26 / -1px.

### Surfaces & cards
Three elevation tiers:
1. **Bento panels** (the big cards) — `rgb(255,255,255)`, 24px radius, generous shadow (`2px 4px 15px rgba(13,15,14,0.2)`).
2. **Contest cards** (nested inside bentos) — white, 16px radius, hairline border `rgba(172,173,172,0.2)`, softer shadow (`2px 4px 15px rgba(0,0,0,0.2)`).
3. **Dense deadline cards** — white, 12px radius, same softer shadow, no border.

Shadows are always **offset down-right (2px 4px)** — never centered. This gives the UI a consistent light-from-upper-left feeling. One hero panel (`My Interests`) uses a wider 40px blur for a gentler glow.

### Borders
Hairlines are `1px rgb(232,232,230)` (progress-bar outlines, dividers) or the tinted `rgba(172,173,172,0.2)` (card strokes). The alert banner breaks the rule with a bold **4px solid brand-red border + full pill radius** — this is the only "loud" border in the system.

### Corner radii
`6` chips · `12` dense card · `16` contest card · `24` bento · `9999` pills & CTAs. Everything round is *fully* round (`9999`), never almost-round.

### Chips & pills
- **Subject chips**: 6px radius, 8px horizontal padding, 4px vertical, flat saturated color, off-white Inter 700/12 text.
- **Outline interest chips**: transparent fill, 2px border in the subject color, matching text color, 99px radius. Used in "My Interests" to indicate these are *your* tags, not applied filters.
- **Dark CTAs**: `rgb(63,63,63)` pill, white Inter 500 text, same drop shadow as cards. This is the default action.
- **Alert CTA**: brand-red pill, white text. Only the urgent alert uses this color button.

### Layout
- Desktop grid: **1440 × 917** content area, 32px outer padding, 32px gutter between the main column (991px wide) and the sidebar (386px wide).
- **Fixed 72px top nav** with a 24px backdrop blur, background `rgb(241,241,239)` (same as page so the blur reads as a subtle separation), bottom shadow `0 4px 15px rgba(0,0,0,0.1)`.
- Main content: `H1 greeting` → `urgent alert` (conditional) → `bento: New Contests` → `bento: Most Popular`.
- Sidebar: `Upcoming Deadlines` (tall) → `Saved Contests` (short widget) → `My Interests` (pills).

### Imagery
Minimal. One circular avatar in the nav. No photography, no illustrations, no hero images. The design leans on typography, color chips, and generous whitespace.

### Animation, hover, press
The Figma source has no hover/press states specified. For recreations, use:
- **Hover on cards**: lift shadow slightly, no background change.
- **Hover on dark CTAs**: lighten to `rgb(80,80,80)`.
- **Hover on red CTAs**: darken to `rgb(155,20,30)`.
- **Press**: 0.98 scale, 80ms ease-out.
- **No entry animations** — the product reads as static and deliberate.

### Transparency & blur
The top nav uses `backdrop-filter: blur(24px)`. Everywhere else is opaque. Low-opacity colors exist only for borders (`rgba(172,173,172,0.2)`) and shadows.

### Progress bars
Height 6px, fully-round, track is `rgb(240,241,239)` with a 1px black outline, fill matches the status color (red = urgent, orange = warning). The numeric "Ends in N days" label is right-aligned below in the same status color, `Inter 500 / 10px`.

---

## Iconography

Olimpio uses **a small custom SVG icon set** — no icon font, no icon library, no emoji. Every icon is monochrome and rendered as a Figma vector. Copied into `assets/icons/`:

| File | Usage |
|---|---|
| `search.svg` | Search pill in top nav |
| `bell.svg` | Notifications button (paired with red `1` badge) |
| `bookmark.svg` | Save-contest button on each contest card |
| `timer.svg` | "Ends in" indicator on deadline cards |
| `close.svg` | Dismiss the alert banner |
| `arrow-right.svg` | Section header arrows + "GO" button glyph |
| `plus.svg` | "+ Add" button in My Interests |
| `calendar.svg` | "Ends in N days" row on contest cards |

**Style.** Solid/filled monochrome, ~16–20px at use-size, drawn to inherit via `currentColor` in the consuming CSS (the Figma export carries a `backgroundColor`/`color` hint pointing to `rgb(0,0,0)` or the accent — treat these as design intent and color them with CSS at render time).

**Substitutions.** If you need an icon not in the set (e.g., a heart, filter, share), match with **Material Symbols Rounded — Filled** from CDN (`material-symbols:close-rounded` is already in use per the Figma `data-name`). Keep the same filled, rounded, solid aesthetic. Flag any substitution in commit/PR notes.

**Never emoji. Never unicode as iconography.** The one exception: numeric badges (`1` in the bell) are real text in a red pill, not an icon.

---

## Font availability

**Plus Jakarta Sans** is shipped as a variable TTF at `fonts/PlusJakartaSans-VariableFont_wght.ttf` (wired via `@font-face` in `colors_and_type.css`). **Inter** is loaded from Google Fonts CDN — if you need offline bundling, download the `latin` + `latin-ext` subsets from [fonts.google.com](https://fonts.google.com) and add a matching `@font-face`.

---

## Caveats

- The Figma file contained **only the logged-in dashboard**. Login, contest detail, profile, search results, empty states, and mobile layouts are not specified — UI-kit screens for those are **extrapolations from the dashboard's visual vocabulary**, not recreations, and should be treated as directional.
- Hover, focus, press, disabled, and loading states were not in the Figma — the values in this README are informed guesses consistent with the static design.
- The avatar is a 1KB placeholder JPEG from the Figma — don't ship it as a real asset.
