# CLAUDE.md: locked decisions for this site

Personal portfolio for Adnan Abbas. Read this before any change. These decisions are locked unless Adnan explicitly changes them. Inspect the existing implementation before modifying it, protect working functionality, and do not refactor unrelated code.

## Facts (use only these, never invent)
- Adnan Abbas, Malappuram, Kerala, India.
- AI educator and product builder. Runs AI literacy and prompt engineering workshops. 3000+ students mentored.
- Do not state any current job title or employer until Adnan confirms the wording. Past project facts (the Edapt entries in Work) stay as they are.
- Never mention educational qualifications anywhere.
- No invented metrics, clients, logos or testimonials. No fake screenshots built from divs.
- Unknown values are HTML comments (`<!-- TODO: ... -->`), never visible text.

## Design read
"Personal portfolio for people booking AI sessions (students, professionals, institutions, business teams) and for recruiters, with an Apple-style premium monochrome language, built with native HTML/CSS scroll-driven animation + GSAP ScrollTrigger."
- Dials: DESIGN_VARIANCE 6 (asymmetric but calm), MOTION_INTENSITY 6 (smooth scroll, six motion moments, one pinned section), VISUAL_DENSITY 2 (gallery whitespace, few words).
- References: apple.com MacBook Air buy page (primary: whitespace, two-tone headings, sticky split, grey rounded panels, black pills). wisprflow.ai for the font pairing. ailutions.ai only for restraint. Never copy content, assets, logos or exact layouts.

## Theme and color
- One light theme on every section. No dark sections. No dark mode in v1 (tokens are ready for it).
- Tokens (the only colors allowed):
  - `--bg #FBFBFD` page
  - `--surface #F5F5F7` stat cards, Work background, form panel
  - `--text #1D1D1F` text, buttons, error text
  - `--text-muted #6E6E73` second tone of headings, secondary text, small print, placeholders (4.66:1 on surface)
  - `--text-meta #86868B` INPUT BORDERS ONLY. It fails AA as text (3.5:1 on bg). One exception: the unlit part of the About statement, because that text is large (32px and up, 3:1 is enough).
  - `--hairline #D2D2D7` dividers and panel borders (decorative only, not input borders)
  - `--accent #0066CC` inline text links and focus rings only
- No gradients. One exception: the two flat, single-color gradients that drive the About statement sweep. No pure #000/#FFF surfaces. Shadow tint `rgba(29,29,31,0.06)` only.
- Errors: no red. `--text`, weight 500, Phosphor `warning-circle`, input border becomes 2px `--text`.
- Button hover: a `::after` layer of `--text` with `filter: brightness(0.6)`, faded with opacity (no new color literal).

## Typography
- Two families, self-hosted variable woff2 in `/assets/fonts/` (SIL OFL, licenses `OFL-EBGaramond.txt` and `OFL-Figtree.txt`), `font-display: swap`. No third family, no Google Fonts `<link>`.
- `--font-display` EB Garamond: wordmark, h1, h2, project names, stage name, stat numbers, About statement. Always weight 400, never bold.
- `--font-sans` Figtree: everything else. Body 500, buttons, nav and labels 600.
- Preload EB Garamond normal and Figtree normal only (index.html and thank-you.html).
- `font-synthesis: none`. Italic is always the real EB Garamond italic file.

| Element | Size | Line height | Letter spacing |
|---|---|---|---|
| h1 | clamp(44px, min(8vw, 13dvh), 112px) | 0.95 | -0.03em |
| h2 | clamp(44px, 6.2vw, 80px) | 1.0 | -0.03em |
| About statement | clamp(32px, 4.4vw, 60px) | 1.1 | -0.02em |
| Stat numbers | clamp(44px, 4.2vw, 64px) | 1.0 | -0.03em |
| Stage name | 48px | 1.0 | -0.02em |
| Project name in cards | 32px, 36px from 1024 | 1.05 | -0.02em |
| Wordmark | 24px, no wrap | 1 | -0.02em |
| Body | 17px, 19px from 768 | 1.5 | 0 |

- Small print 13-15px. Body text max 60ch. Eyebrows: sentence case, no wide letter spacing.
- Two-tone headings: first phrase `--text`, second phrase `<span class="muted">`. Same size and weight, and the second phrase is italic.

## Shape
- Buttons: pill (999px). Panels and image frames: 24px. Inputs: 12px, min-height 48px.

## Icons
- Phosphor Icons regular only, `@phosphor-icons/web@2.1.2` from jsDelivr, loaded by `main.js` after first paint. Icons are decorative (`aria-hidden`), text labels carry meaning. No hand-drawn SVG icons, no emoji.

## Sections (5 + header, each a different layout family)
1. Header: 64px, wordmark left, Work + Contact, black pill "Book a session". Blur + hairline after scroll. Mobile uses a native `<details>` menu (works without JS). Under 420px the menu icon is hidden, under 350px the header button is hidden (the hero button is right below).
2. Hero: centered. Eyebrow, h1 on two lines ("I teach people to use AI." / italic muted "Practically."), then a `1fr auto 1fr` grid from 1024px: text (right-aligned), portrait, CTAs (stacked). DOM order is eyebrow, h1, text, CTAs, portrait; CSS `order` centers the portrait. Under 1024px it is one centered stack. No bottom padding.
   Stat cards: three `--surface` cards directly under the hero, overlapping the portrait by 72px and above it. One column under 1024px. No icons.
3. About: hidden h2 plus one large EB Garamond statement (max 22em).
4. Work: the ONE pinned section. CSS `position: sticky` stage + ScrollTrigger picks the active entry and crossfades. Stacked (image above text, or beside at 1024+) on mobile, reduced motion and without JS. No counters, no labels on images. Full-width `--surface` background on `::before`, with cards and stage frame in `--bg`. Never put overflow or transform on the section itself, it breaks the sticky stage. An entry without an `<img>` shows its name in the stage frame, and hides `.work-media` when stacked. Project data is the `PROJECT DATA` block in `index.html`.
5. Book a session: centered 640px column, form in a surface panel, Netlify Forms.
6. Footer: hairline top, name + location left, Instagram / LinkedIn / email right, copyright.

Eyebrows: max 2 on the page ("AI educator · Product builder" in the hero, "Booking"). No section numbers, scroll cues, decorative dots, locale/time strips or version labels.

## CTA label lock
- Booking: "Book a session" (header + hero), "Send request" (form submit). Portfolio: "See my work". Thank-you page: "Back to home". No other CTA wording. No CTA wraps on desktop.

## Site icons
- `favicon.png` (64px, rounded) and `apple-touch-icon.png` (180px, square, iOS rounds it): EB Garamond 400 "A" in `--bg` on a `--text` tile.

## Portrait rules
- `/assets/adnan-hero.webp` (1200x1500) and `/assets/adnan-hero-600.webp` (600x750, under 80 KB). 4:5, face in the upper half. Only crop and resize: never alter his face or body, never use a stock or generated face.
- Frame: radius 24px, width `min(72vw, 320px)`, from 1024px `min(350px, 44dvh, 27vw)`. It must stay narrower than the middle stat card.
- `filter: grayscale(1)` in CSS. The files stay in color.
- No 3D object. Three.js, the importmap and its CSP hash were removed in v2.

## Motion rules
Six moments. Do not add others.
- A. Opening (CSS, ends at 1.65s): h1 lines rise out of a clip window, portrait settles from scale 1.08, text and CTAs rise in. The `.line` padding and negative margin stop descenders from being cut.
- B. Hero exit (scroll): portrait zooms to 1.14 inside its frame, h1 drifts up 30% and fades. The scroll animation is on the parent, the entrance on the child, so they never cancel each other.
- C. Statement sweep (scroll): `--text-meta` to `--text`, inline span, never split into words. Both keyframes must state both background sizes.
- D. Work curtain (scroll): the section's `::before` goes from scaleX(0.92) to 1.
- E. Work stage: crossfade, active layer settles from scale(1.08) over 1.4s.
- F. Reveals (IntersectionObserver + CSS transition, rise 24px, once; stat cards stagger 100ms) and panel tilt (perspective 1000px, max 5 degrees, fine pointers only).

Implementation:
- B, C and D are native CSS scroll-driven animations with named view timelines, inside `@supports (animation-timeline: view())` and `prefers-reduced-motion: no-preference`. Do not rebuild them in GSAP. Without support, the finished state shows.
- Only transform and opacity animate, plus `background-size` in C. Never `window.addEventListener('scroll')`.
- Lenis + GSAP/ScrollTrigger load only on desktop fine pointers. Anchors scroll through Lenis, which honours `scroll-padding-top`.
- Buttons: hover shade, `:active` scale(0.98). Links: underline scales in over 200ms.
- Durations/easing: CSS variables in `:root`, JS constants in `MOTION` (`js/motion.js`).
- No infinite loops, scroll hijacking, extra pinned sections, marquees, bounce, particles, custom cursor, autoplay video, preloader or typewriter effect.
- `prefers-reduced-motion`: no movement at all, all content visible, statement in solid `--text`.

## Tech constraints
- Plain HTML + CSS + vanilla ES modules. No framework, no build step, no npm, no Tailwind.
- Allowed libraries only (pinned, jsDelivr): gsap@3.15.1 (+ ScrollTrigger), lenis@1.3.27, @phosphor-icons/web@2.1.2.
- No inline `style=""` attributes and no inline scripts (CSP blocks them).
- Layout: CSS Grid, content max 1200px, 24px gutter on mobile (32px from 768). Breakpoints 640 / 768 / 1024 / 1280. Every multi-column layout declares its under-768 single-column fallback. Use `100dvh`, never `100vh`.
- Accessibility: semantic HTML, labels above inputs, help text and errors below, no placeholder-as-label, `--accent` focus rings, WCAG AA everywhere, all content usable without JS.

## Copy rules
- Plain, specific, human, short sentences. Facts above only.
- No em or en dashes in visible text. Max one middle dot per line.
- Banned words: unlock, elevate, empower, seamless, revolutionize, cutting-edge, harness, journey, game-changer, next-gen, "in today's fast-paced world".

## Git rules
- Repo: github.com/Adnanabbas17/portfolio-personalwebsite (public). Default branch `main`.
- Small, logical commits with clear messages.
- Never commit secrets, API keys, .env files, proprietary fonts, or Adnan's phone number.
- Ask Adnan before every push to `main`.
