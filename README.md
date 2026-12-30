# Adnan Abbas · personal site

A single-page portfolio for Adnan Abbas, AI educator and product builder. It shows work programs, takes session bookings through a Netlify form, and links to Instagram.

Plain HTML, CSS and vanilla JS (ES modules). No build step and no npm install.

## Run it locally

From the repo root, use any static server:

```bash
npx serve .
```

or

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` straight from disk will not work, because the paths are root-relative (`/styles.css`).

The booking form only submits on Netlify. Locally, the submit button shows its "Sending..." state and the POST then fails, which is expected.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole page: header, hero, About, Work, Booking, footer |
| `styles.css` | Tokens (colors, shape, motion), all styles, the opening and the scroll-driven motion |
| `js/main.js` | Header, mobile menu, booking form validation |
| `js/motion.js` | Lenis smooth scroll, reveals, sticky Work stage, tilt, pinned library URLs |
| `thank-you.html` | Page shown after a booking request |
| `assets/` | Portrait, favicon, Open Graph image, fonts (EB Garamond and Figtree, both SIL OFL) |
| `netlify.toml` | Publish settings and security headers (CSP) |
| `CLAUDE.md` | Locked design decisions. Read before changing anything. |

## Edit the Work projects

Open `index.html` and find the block marked `PROJECT DATA`. Each project is one `<li><article>`:

- `.work-org`: organization, then an optional short context after ` · `
- `.work-name`, `.work-role`, `.work-desc` (max 45 words), `.work-outcome` (one line)
- Leave a field out until it is confirmed. Never put "TODO" in visible text; use an HTML comment.

The sticky image panel on desktop is built from these entries automatically.

To add a project photo, save it as `/assets/work-N.webp` (16:10, 1600x1000) and replace the entry's `<div class="placeholder">` with the `<img>` tag shown in the comment above it. Write a real `alt` that describes the photo.

Until an entry has a photo, the desktop panel shows the project name in large italic and phones show no image area. Both switch to the photo on their own once the `<img>` is there.

## Change the portrait

The hero photo is two files. Replace both and keep the names:

- `/assets/adnan-hero.webp`: 1200x1500
- `/assets/adnan-hero-600.webp`: 600x750, under 80 KB

Crop to 4:5 with the face in the upper half. CSS turns the photo black and white, so save it in color. A transparent background also works.

Files in `/assets/` are cached for 7 days, so returning visitors may see the old photo for up to a week.

## Fonts

- EB Garamond (weight 400, plus its real italic): headings, wordmark, project names, stat numbers, About statement
- Figtree: everything else

Both are self-hosted in `assets/fonts/`, from `@fontsource-variable/eb-garamond@6.0.1` and `@fontsource-variable/figtree@6.0.0`.

## Updating a library version

Versions are pinned in `js/motion.js` (`LIBS`): GSAP, ScrollTrigger, Lenis, Phosphor Icons.

## Restore v1

The site before this redesign is commit `a97a2f6` (tag `v1-pebble`).

## Deploy

Netlify deploys automatically from GitHub. Every push to `main` goes live. Pushes to other branches can get their own preview URL (branch deploys). Settings live in `netlify.toml`: publish directory `.`, no build command.

Booking requests appear in Netlify under **Forms > booking**.
