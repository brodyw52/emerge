# Emerge Career Design System

> **One identity, two registers.** Institutional-grade for government. Bold and direct for students. Cinnabar orange with the confidence of a Palantir, the warmth of a platform that speaks to hardworking adults who've been counted out.

---

## Company

**Emerge Career** recruits, trains, and places low-income Americans — with a focus on people who have experienced arrest or incarceration — into life-changing careers in the trades (starting with CDL / trucking).

**Mission.** Break the cycle of poverty and incarceration.

**The product.** An all-in-one, AI-powered workforce-development platform that replaces disjointed job centers and fragmented training providers. Three stakeholders, one platform:

1. **Students** — a mobile-first web app that walks them from signup through online CDL training, hands-on skills training, exams, and job placement. Coach chat, study plans, eligibility/background check, reimbursement, success-plan onboarding.
2. **Admin / Coaches / Government partners** — an ops console (MUI DataGrid-based) for caseload management, AI action review, cohort management, analytics, reimbursement approvals, and engagement health scoring.
3. **Employers & Partners** — registration flows for hiring partners and community referral partners.

**Brand positioning.** Emerge is a **govtech company that happens to change lives**. No charity energy. No contractor energy. No "bootcamp for felons" energy. It speaks directly to adults who've been counted out and to the agencies that fund their outcomes — with the measured confidence of infrastructure software.

---

## Sources

| Source | Path / link |
| --- | --- |
| Codebase (mounted) | `emerge-career-dev/` — React + Create-React-App + MUI v5, Firebase, GraphQL |
| Theme source of truth | `emerge-career-dev/src/theme.ts` |
| Brand tokens reference | `emerge-career-dev/.claude/commands/paper-to-mui.md` (the "Token Mapping" table) |
| Logo | `assets/logo.svg` — the single cinnabar wave mark |
| Fonts | `emerge-career-dev/src/fonts/{SpaceGrotesk,NotoSans}-*.ttf` |
| Student app key screens | `src/pages/DashboardPage/`, `src/pages/SignupScreen/`, `src/pages/OnboardingScreen/` |
| Admin key screens | `src/pages/Admin/`, `src/pages/ClientScreen/` |
| Shared layout | `src/shared/components/{Layout,Typography,Card,Button,Tabs,Input}` |

The reader of this design system is not assumed to have access to the codebase — everything load-bearing has been lifted into this folder.

---

---

## Content fundamentals

### Voice

- **Direct. Practical. Second-person.** "You" and "we," never "the user" or "clients."
- **No corporate hedging.** "We help you get your CDL license and land a trucking job paying $65–85K/year" — not "We partner with individuals to explore career transitions."
- **Outcome-first.** Numbers carry the message: "$75K average graduate salary," "100% free for you."
- **Earned warmth, not performative warmth.** Cheerleading feels like charity; we don't do that. But we are allowed to be encouraging: "New beginnings start here." "Let's get you started with your job search."

### Examples pulled from the product

| Surface | Copy |
| --- | --- |
| Login title | "New beginnings start here." |
| Signup carousel | "Welcome to Emerge / A government-funded job training program. 100% free for you." |
| On-hold alert | "Let's clear a few things first!" / "While you complete the online course, there are 2 barrier(s) to clear before hands-on training." |
| Partner outreach | "Our program is designed to keep partners like you—whether corrections staff, government agencies, or community ambassadors—connected to participant progress in a secure, easy-to-follow way." |
| Mental-health faq | "We have special grant funding designated for people who've experienced mental health or substance use challenges. Think of it like qualifying for any other scholarship." |
| Pitch one-liner | "Looking for a real second chance? Our program is designed to help you get back on your feet and start a new career. Our average graduates makes $75K." |

### Casing and punctuation

- **Sentence case** for buttons, tabs, headings, and menu items. Never Title Case.
  - ✅ "Continue," "Review plan," "Job search," "Create your account"
  - ❌ "Continue Now," "Job Search"
- **UPPERCASE** is reserved for:
  - Small action affordances inside alerts — `GET IN TOUCH`, `REVIEW`
  - `.ec-eyebrow` labels (letter-spaced 0.12em, 11px)
- **Em-dash (`—`)**, not hyphen, for mid-sentence breaks.
- **Exclamation points are allowed but rationed** — used to mark genuine encouragement ("Congrats on clearing the barriers!"), never sales energy.
- **Numbers as numerals**, always: "100% free," "$65–85K/year," "2 barrier(s)."
- **Lists use compact leading** — "lessons" and "exams" are lowercase, unless sentence-starting.

### I vs. You

- **"You"** = the student/partner/employer reading the screen. Always.
- **"We"** = Emerge, the team behind the platform. Use sparingly, mostly in onboarding and support contexts.
- **"Emerge"** is used in the third person only when speaking to external stakeholders (government buyers, employers). Inside the product, it's "we."

### Emoji

- The existing signup carousel uses emoji (`👋 🚛 🤝 🔍 💯`) as slide decorations. These read as warm and celebratory for the student audience — keep them **only in full-bleed welcome/onboarding moments**.
- **Do not use emoji inside cards, tables, chips, or admin UI.** Use real iconography (Material Icons) instead. An internal design audit explicitly flagged emoji-as-decoration as an AI-slop risk.

### Bilingual

- The app uses `react-i18next` with English and Spanish (`es`) translation monoliths. All user-facing strings in production are wrapped in `t()`. Copy written here should translate cleanly — avoid idiom-heavy phrasing.

---

## Visual foundations

### Color philosophy

One palette, two themes. **Only the colors in the shared palette may be used** — no new tints, shades, or warm neutrals (beige, cream, off-white). If a design seems to need a color that isn't defined, revisit the layout before reaching for a new value.

| Theme | When to use | Surfaces |
| --- | --- | --- |
| **Student (light)** — default | Any student-facing screen (signup, dashboard, onboarding, coach) | White background + surface · near-black text · cinnabar CTA · brown for elevated cards |
| **Government / Admin (dark)** | Agency dashboards, partner portals, coach/admin views | Near-black background + surface · white text · white CTA · white borders @ 20% |

Core palette: `cinnabar #D03A14` · `brown #432D2B` · `near-black #110A09` · `white #FFFFFF` · `momentum #1B6B4A` · `inputChrome #5C5450`. Semantic: `error #B91C1C` · `success #1B6B4A` (= momentum) · `warning #D97706` · `info #1D4ED8`, each with a `-light` callout surface.

**Cinnabar (`#D03A14`) is the primary action color** — it signals "do this." It is not a semantic indicator, status color, or decorative accent. Spend it only on actions and emphasis: contained/outlined buttons and inline links (student), emphasis tags, active bottom-nav, the current-step dot, selected radios. Never on ghost buttons, destructive surfaces (use `error`), nav links, toggle active states, progress (use `momentum`), body text, or **any** government-theme element.

**Backgrounds are flat color, not gradients or warm neutrals.** Student background is pure white; hierarchy comes from cards, borders, and spacing — not background color shifts. Government background is near-black. The cinnabar cover gradient is reserved for the deck/slide hero register, not product surfaces.

### Typography system

- **Display (PP Fragment — Glare Light, weight 300 ONLY).** Hero headlines, page titles, section headers — `display` / `h1` / `h2` only. Never for body, labels, buttons, or UI. Only weight 300 is licensed; never request a heavier weight (it would faux-synthesize).
- **Body / UI (PP Neue Montreal — Book 400, Medium 500).** Everything else, including `h3` and `card-title`: sub-headings, prose, inputs, buttons, captions, metadata. Book for body, Medium for labels and headings.
- **Two typefaces, never more.** No third family. Space Grotesk / Noto Sans are gone; only their names linger in fallback stacks.
- **Never mix display styles** within one card or block. A card gets one display headline, everything else is body.
- **Body stays 16px minimum** — critical on mobile to prevent iOS auto-zoom. Never below 14px for readable text.

### Spacing & layout

- **8px base grid.** `xs 4 · sm 8 · md 16 · lg 24 · xl 32 · 2xl 48 · 3xl 64`.
- **Max content width.** `1200px` (`lg`) for admin dashboards, `900px` (`md`) for student flows. Center with `mx: auto`.
- **Student pages** lean generous (`lg`+ between sections); **government pages** can be tighter (`md` baseline) for data density.
- **Student app is mobile-first** — dashboard, onboarding and signup are designed at `xs` first. Admin is desktop-first (`lg` first).
- **Fixed elements.** The app-bar is `AppBar position="static"` (scrolls), not sticky. Tabs beneath it are scrollable on mobile. Fixed elements are limited to modals and drawers.

### Corner radii

Low radii, on purpose — the brand reads institutional and grounded, not soft or playful.

| Element | Radius |
| --- | --- |
| Buttons | 4px |
| Inputs, selects | 4px |
| Chips, tags | 4px |
| Cards, modals, containers | 8px |
| Avatars, circular only | 9999px (full) |

### Shadow & elevation

- **No shadows anywhere in the product** — not on cards, modals, hover, or dropdowns. Both themes rely on borders, surface color, and spacing to create hierarchy. Shadow tokens exist only as `none`.
- **Elevation is a surface swap, not a shadow** — a `brown` card on the student theme, or a bordered near-black card on government, reads as "raised" without any drop shadow.
- **Cards do not nest.** If a layout seems to need a card inside a card, flatten the hierarchy.

### Borders

- **Student:** `1px solid` the `border` token (`#E5E7EB`) on white surfaces.
- **Government:** `1px solid` white @ 20% (`rgba(255,255,255,0.2)`) on near-black; 8px radius for separation.
- **No colored left-border accent cards.** Explicitly flagged as an AI-slop pattern; status lives in chips, dots, and semantic-container borders, not a decorative left rule.

### Backgrounds

- **Pure white** for student app shells and pages. No beige, cream, off-white, or warm-tinted surface as a background or divider.
- **Near-black** for all government/admin surfaces.
- **White cards** on white (separated by border), **brown cards** for elevated student surfaces.
- The **cinnabar cover gradient** belongs to the deck/slide hero register only — never a product surface.
- **No repeating patterns, no textures, no noise, no illustrations as wallpaper.** The palette does the work.
- **Imagery is warm-toned.** Documentary style — real students, real yards, real trucks. Never stock-studio portraits. Never black-and-white. Never with purple/teal color-grading.

### Animation

- **Easing:** `cubic-bezier(0.2, 0.7, 0.2, 1)` ease-out for appear/disappear; `cubic-bezier(0.5, 0, 0.3, 1)` for state transitions.
- **Duration:** 120ms fast (hover), 200ms default (modal open), 320ms slow (large reveals).
- **No bounces.** No spring physics. No confetti except on completion screens.
- **Fades and short translates only.** Tabs fade content, drawers slide from bottom, modals crossfade.
- **Progress elements use smooth `transition: width 1s linear`** for linear progress bars (seen in `DashboardTrainingModuleCard`).

### Hover & press

- **Buttons (contained):** background darkens \~10% on hover. No scale, no glow.
- **Buttons (text):** opacity 0.8 on hover. Anchors match.
- **Cards (clickable):** border steps one shade stronger on hover; no shadow, no scale change.
- **Press:** a 40ms flash darkens the surface by \~5%. No scale-down on mobile (avoid the "iOS bump" — reads too playful).
- **Focus:** 2px outline — cinnabar on student, white on government — never removed for keyboard users. (Input *focus border* uses `inputChrome`, not cinnabar — see Inputs.)

### Transparency & blur

- **Blur is forbidden** on student-facing UI. It reads consumer-app and is expensive on low-end Android devices (core audience).
- **Transparency** only inside hero overlays (e.g. `color="inherit"` links on the cinnabar sidebar using `common.white` with opacity).
- **Capsules over protection-gradients.** When text sits on imagery, we use a solid pill/chip behind the text rather than a gradient scrim.

### Iconography

See the **[Iconography](#iconography)** section below.

### Cards — anatomy

- **Surface:** white (`--ec-surface`), 8px radius, 1px border, **no shadow**. Elevated variant uses the `brown` surface with white text.
- **Padding:** `lg` (24px).
- **Title:** `PP Neue Montreal 500 / 20px` (`.ec-card-title`).
- **Body:** PP Neue Montreal 16px, line-height 1.5, color `--ec-text`.
- **Metadata row:** `.ec-overline` or `.ec-body-sm`, color `--ec-text-2`.
- **Primary action:** one contained cinnabar button, bottom-left.
- **Secondary action:** one text button, to the right of primary.
- **Status indicator:** chip in top-right, outlined variant on semantic color.

### Full-bleed cinnabar covers — anatomy

The canonical instance of the **deck / slide hero register** — the brand dialed up for a cover. Used for booklet covers, marketing one-pagers, print title slides, and any "first impression" surface where the brand wants to lead.

- **Background:** `var(--ec-bg-cinnabar-gradient)` (cinnabar → lighter cinnabar, 135°). Optional faint wave-mark watermark in the lower-right at \~8–12% white opacity, rotated \~−8° — purely decorative, never load-bearing.
- **Page margin:** \~0.6in vertical, 0.7in horizontal on US Letter. Generous; the cover should feel open.
- **Top row:** the wordmark lockup (`emerge-wordmark-dark.svg`, height ∼28px) on the left, optional date/eyebrow on the right — `Noto Sans 600 / 11px / 0.14em letter-spacing / uppercase / white @ 75% opacity`. No tagline next to the logo.
- **Title block** sits in the upper-middle, \~1.2in below the top row:
  - **Eyebrow** above the title: `Resume Booklet`, `April 2026`, etc. Same eyebrow treatment as the top row.
  - **Display title:** PP Fragment Glare Light 300, \~78px, `line-height: 0.96`, `letter-spacing: -0.02em`, white. **Sentence case with a terminal period** — "2026 Emerge Career graduates." — declarative, not headline-y. Max \~6.5in wide so it wraps to 2–3 lines.
  - **Subtitle:** PP Neue Montreal 400, \~22px, white @ \~92% opacity, line-height 1.3, max \~5.6in wide. One sentence. Plain prose.
- **Bottom block** is anchored to the page bottom via `margin-top: auto` on a single wrapper. Always keep stats + contact strip together so a renderer can't split them:
  - **Stats strip:** 3 columns separated by 1px hairlines @ 22% white opacity. Each cell holds a `PP Fragment Glare Light 300 / 56px / -0.02em` value in pure white and a 13px label in white @ \~82% opacity, max \~2in wide. Hairline above the whole strip.
  - **Contact strip:** below stats, separated by another hairline. Two cells (left = primary contact email, right = website). Both rendered as eyebrow type — `11px / 0.12em / uppercase / white @ ~70% opacity`. Email is set in ALL CAPS to match the eyebrow treatment; the URL stays lowercase.

**Do not** put a CTA button on a cover — the email + URL strip is the CTA. **Do not** mix cinnabar covers with white interior pages without a hairline footer rule on the interior; the gradient → white transition is the visual signature.

**Layout pitfall — competing `margin-top: auto`.** When the cover is a vertical flexbox, only one descendant can claim the auto spacer. Wrap the bottom block (stats + contact) in a single `.cover-foot` element with `margin-top: auto`; give the title block a fixed `margin-top` instead. Two `margin-top: auto` siblings will cause the contact strip to slide off the page on print.

---

## Slides — the presentation register

Decks are the brand dialed up for a room. This is the one register that leaves the app typefaces behind. Codified in **`slides.css`** (imported by `colors_and_type.css`); the ready-to-copy deck is **`templates/partner-briefing/`**.

- **Dark by default.** Warm near-black paper `--ec-slide-bg` `#110A09`, warm-white ink `--ec-slide-ink` `#F6F1EA`. A light register is opt-in — `data-ec-theme="light"` on the `<deck-stage>` (deck-wide) or on a single `.ec-slide`. A `data-ec-theme="cinnabar"` slide gives the full-bleed hero cover; `data-ec-arc="off"` on the deck hides the arc.
- **Type.** Display is **PP Fragment Glare** (Light) — the formal display cut carrying titles, section indices, stats, pull quotes, card headlines, and the expressive signer's name on a testimonial. Body is **PP Neue Montreal** (Book / Medium) — leads, body, captions, table data. All are bundled in `fonts/` as woff2/woff/ttf/otf. Type runs large — never below 19px on a slide.
- **Black, white, cinnabar.** Spend cinnabar once per slide — the eyebrow, one key number, or one status flag. Semantic color is rationed: KPI status pills (`.ec-status--positive` green, `--progress` amber, `--neutral`, `--alert` red) are the sanctioned use — one signal per row.
- **One focus per slide.** A single headline, stat cluster, quote, table, or three-card row. No motion, no cartoon icons. The only decoration is the hairline cinnabar `.ec-slide-arc` — the wave mark abstracted into one sweep, one per slide.
- **Anatomy.** `<section class="ec-slide">` inside `<deck-stage>`; `.ec-slide__chrome-top` (brand) · `.ec-slide__body` · `.ec-slide__footer` (wave mark + `Prepared for …` meta). Layout classes: `.ec-slide-eyebrow`, `.ec-slide-title` (`--cover`/`--sm`), `.ec-slide-lead`, `.ec-slide-body`, `.ec-slide-section-index`, `.ec-stat-row`/`.ec-stat`, `.ec-num-badge`, `.ec-slide-cards`/`.ec-slide-card`, `.ec-slide-table`, `.ec-slide-quote`/`.ec-slide-name`, `.ec-slide-photo`.
- **Logos.** `assets/emerge-wordmark-dark.svg` (white wordmark) on dark, `assets/emerge-wordmark-light.svg` on light; footer wave mark `assets/logo.svg`.

---

## Iconography

### System

The codebase uses **`@mui/icons-material`** throughout — that's the icon set this brand speaks in. We ship nothing custom. Stylistically: **outlined weight is default**, filled variants only for selected/active states, two-tone variants for illustrative moments inside dialogs (seen in `ButtonWithDialogExplanation` steps).

**For web artifacts built from this design system** we substitute with **[Lucide](https://lucide.dev/)** via CDN. Lucide's stroke-2 outlined set is nearly indistinguishable from Material's outlined weight at UI sizes, is CDN-available, and keeps visual rhythm.

**⚠ Icon substitution flagged:** artifacts in this system use Lucide (CDN) as a stand-in for `@mui/icons-material`. Swap to `@mui/icons-material` when porting to production React.

### SVG assets shipped

| Purpose | File |
| --- | --- |
| **Primary logo — the cinnabar wave mark** | **`assets/logo.svg`** |
| Full wordmark lockup, on dark | `assets/emerge-wordmark-dark.svg` |
| Full wordmark lockup, on light | `assets/emerge-wordmark-light.svg` |
| Success illustration | `assets/SuccessIllustration.svg` |
| Onboarding puzzle | `assets/Puzzle.svg` |
| Empty-state box | `assets/EmptyBox.svg` |
| Video thumbnail fallback | `assets/FilmGray.svg` |
| Progress indicator | `assets/ProgressIndicator.svg` |

**Default lockup.** `assets/logo.svg` — the cinnabar wave mark — is the single brand logo, used everywhere: app bar, admin chrome, deck footers, favicons. It is one color (`#D03A14`); place it on white, cream, slate, or the near-black slide surface. For wide "first impression" placements (cover tops, marketing headers) the full wordmark lockups `emerge-wordmark-dark.svg` (on dark) and `emerge-wordmark-light.svg` (on light) pair the mark with the lowercase "emerge career" wordmark — do **not** redraw that wordmark in any other casing, and do **not** substitute an inline `<span>Emerge Career</span>` next to the mark. Headings and body copy may still title-case "Emerge Career" — that's prose, not the logo.

### Emoji & unicode

- **Emoji** appear in the student signup carousel only (five slides, one emoji each). Not allowed elsewhere.
- **Unicode arrows** (`←` `→`) are used for the carousel navigation in `RegisterLayout.tsx`. Keep that pattern — we don't need chevron SVGs for navigation primitives.
- No emoji as data, status, or decoration in admin UI.

---

## Index — what's in this folder

```
Emerge Career Design System/
├── README.md                   ← you are here
├── SKILL.md                    ← agent skill definition (for Claude Code export)
├── colors_and_type.css         ← CSS variables: colors, type, spacing, radii, shadows, motion
├── slides.css                  ← Slides register: PP Fragment + PP Neue Montreal @font-face, dark slide tokens + layout classes (imported by colors_and_type.css)
├── fonts/                      ← PP Fragment + PP Neue Montreal (the only two families; legacy Space Grotesk/Noto Sans files remain but are no longer registered)
├── assets/                     ← Logos, illustrations, brand SVGs
├── templates/                  ← Copy-to-start artifacts
│   └── partner-briefing/       · Dark partner/government briefing deck (PartnerBriefing.dc.html)
├── preview/                    ← HTML specimen cards (registered in the Design System tab)
│   ├── type-display.html       · Type — display scale
│   ├── type-body.html          · Type — body & UI
│   ├── colors-brand.html       · Shared palette (cinnabar, brown, near-black, white, momentum, inputChrome)
│   ├── colors-neutrals.html    · Student theme (light) roles
│   ├── colors-slate.html       · Government & Admin theme (dark) roles
│   ├── colors-semantic.html    · Success / warning / danger / info
│   ├── spacing-scale.html      · 4-based spacing tokens
│   ├── radii-shadows.html      · Radius system + no-shadow rules
│   ├── buttons.html            · Contained / outlined / text, sizes, states
│   ├── inputs.html             · Text fields, selects, checkboxes
│   ├── chips-badges.html       · Chips, status badges
│   ├── cards.html              · Canonical card anatomy
│   ├── stepper.html            · Progress + stepper patterns
│   ├── tabs.html               · Tabs / segmented
│   ├── alerts.html             · Alert patterns (info, on-hold, success)
│   ├── brand-logo.html         · Lockup + clear space
│   ├── brand-gradients.html    · Signature gradients + backgrounds
│   ├── slides-register.html    · Slides — dark register + palette + rules
│   └── slides-type.html        · Slides — PP Fragment + PP Neue Montreal scale
└── ui_kits/
    ├── student-app/            ← Mobile-first web app recreation
    │   ├── README.md
    │   ├── index.html          · Click-through prototype
    │   └── *.jsx               · Components (Dashboard, Login, Signup, Coach, …)
    └── admin-console/          ← Desktop-first ops console recreation
        ├── README.md
        ├── index.html          · Click-through prototype
        └── *.jsx               · Components (Caseload, Client, Analytics, …)
```
