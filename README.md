# Onyinyechi Alikor — Product Designer Portfolio

Portfolio website for Onyinyechi Alikor, a Product Designer focused on simple, human-centered digital experiences.

The site is being rebuilt around a **design-tool look**: a dark dot-grid canvas, cobalt accents, Figma-style selection frames, layer panels, prototype wires and a collaborator cursor. The new version lives in the [`new/`](new/) folder as three pages. The previous single-page version is still at the root `index.html`.

---

## Repository layout

| Path | What it is |
|---|---|
| `new/index.html` | **New home page** — hero, Selected Work, Design Process, Experience, Let's talk footer |
| `new/about.html` | **New About page** — quiet editorial layout: pinned portrait, About, Experience, Skills, Get in Touch |
| `new/contact.html` | **New Contact page** — opened by every "Let's talk" / "Contact" link |
| `new/image.png` | Illustrated portrait used in the new hero |
| `new/index-old.html`, `new/image-old.png` | Earlier drafts of the new hero, kept for reference |
| `index.html` | Previous single-page portfolio (still the root page) |
| `reference.html` | Older copy of the portfolio page, kept for reference |
| `images/` | Shared project, process and portrait images (the new pages load them from `../images/`) |
| `components/` | React / Next.js + Framer Motion components (parallel implementation) |
| `info.txt` | Contact and project links used across the site |
| `prd.md` | Product requirements notes |

---

## Stack

| Technology | Purpose |
|---|---|
| **HTML5** | Semantic structure & SEO meta tags |
| **Tailwind CSS** (CDN, 3.4.17) | Utility styling, cobalt / tang colour tokens |
| **Google Fonts** | Inter Tight (display), Manrope (body), JetBrains Mono (labels), Fraunces |
| **Lucide Icons** (CDN, 0.460.0) | A few UI icons |
| **Vanilla JS** | All animations, theme toggle, mobile menu, modal, copy-email button |
| **React / Next.js + Framer Motion** | `components/` — reusable sections for a Next.js app |

No build step — open the HTML files in a browser or serve the folder locally.

---

## New version (`new/`)

### Shared across all three pages

- **Floating toolbar nav** — "OA" file-style brand, text-only Work / About / Process / Contact tabs with a sliding cobalt highlight, Résumé link, theme toggle and a **Let's talk** button. The current page's tab is highlighted. All "Let's talk" and "Contact" links open `contact.html`.
- **Design-tool language** — dot-grid canvas backgrounds, soft cobalt glow, film-grain overlay, Inter Tight headlines, mono labels, Figma-style selection frames with corner handles.
- **Dark / light mode** — saved in `localStorage` (`theme`). Light mode uses a cream canvas with white cards and deeper accent colours for readable contrast.
- **Let's talk + footer** (always dark, both themes) — huge white headline "Let's create meaningful experiences together." with the **Let's talk** button pinned on the right; name, role and an "Open to new projects" badge; `/navigate to` and `/find me` link columns; a giant slow-scrolling marquee line (pauses on hover); bottom bar with credit, © year and social icons. Divider lines run the full width of the screen.
- **Responsive** — tested at desktop, tablet and 375 px phone width with no horizontal scrolling. Motion is reduced for visitors who prefer reduced motion.

### Home page — `new/index.html`

1. **Hero** — the giant speckled name "ONYINYECHI / ALIKOR" inside a cobalt selection frame, the illustrated portrait, a drifting "Onyinyechi" collaborator cursor, a "You 👋" tag that follows the visitor's mouse, a colour-fill swatch, a typed rotating tagline, an auto-cycling **Layers** panel (what I do) and a "Now playing" toggle. Gentle parallax on mouse move.
2. **Selected Work — "Projects that tell a story."** — five stacked cards that stick below the nav. As each new card slides over, the older ones shrink slightly and lift so their top edges stay visible as a layered deck. Transform-only, eased per frame for smooth scrolling. Cards are the site's light black (`#16151e`) in dark mode and white in light mode, with two-tone titles (project name + grey category), description, role/duration tags and a button.
3. **Design Process — "From idea to execution."** — a **prototype flow** on the design canvas. The section pins and scrolling pans sideways across five frames (Discovery, Flows, Wireframes, Prototyping, Testing). Curved cobalt wires draw in between frames, the "Onyinyechi" cursor rides along the wire, and the centred frame gets a selection box with a "02 / 05" badge. A floating player bar shows the current step, with previous/next buttons and dots that jump to any step. Frames stack vertically with dashed connectors on phones.
4. **Experience — "Flow 2"** — continues the process canvas. A vertical cobalt rail draws down as you scroll with the cursor riding its tip; each role (Product Designer, Design Practice) is a frame card that gets a branch and selection box when reached; the rail ends at a "What's next? Let's talk →" link. Achievements & Certifications appear as a Figma-style **Assets** panel that stays in view beside the timeline on desktop.
5. **Let's talk + footer** (see above).

BeSafr's "View case study" still opens the internal case-study modal.

### About page — `new/about.html`

A calm, editorial page (inspired by stevenatallah.com/about) with no animation:

- **Pinned portrait** — on desktop the portrait sits on the left and stays in place while the text scrolls on the right; on phones the photo sits above the text.
- **Light-weight headings** — "About", "Experience", "Skills" and "Get in Touch" in Manrope 300.
- **About** — three long-form paragraphs from the existing About copy.
- **Experience** — rows separated by fine lines: company and role on the left, dates on the right (Freelance · Product Designer · 2022 – Present; Self-directed Learning · Design Practice · 2024 – 2025).
- **Skills** — one quiet dot-separated line.
- **Get in Touch** — availability line with underlined email and résumé links.
- Keeps the site nav (About highlighted), the Let's talk footer and light/dark mode; light mode gives the reference's cream look.

### Contact page — `new/contact.html`

- Headline "Got a problem worth solving? Let's design it." in a single colour (black in light mode, white in dark mode), availability line and "Open to new projects" badge on the dot-grid canvas.
- **Contact card** — a "Start here" panel with **View résumé** and **Get to know me** buttons, and rows for **Send an email**, **LinkedIn**, **Behance** and **Copy my email** (copies the address and shows "Copied to clipboard ✓").
- Ends with the shared Let's talk + footer; on this page its button opens an email.

---

## Projects

| Project | Category | Role · Duration | Link |
|---|---|---|---|
| **BeSafr** | Safety App | Lead Product Designer · 6 weeks | Internal case-study modal |
| **SkillEX** | Ed-Tech | UI/UX Designer · 4-week sprint | [Behance →](https://www.behance.net/gallery/250802001/Skill-Exchange-App) |
| **Periax** | Health Tech | Product Designer · 5 weeks | [Behance →](https://www.behance.net/gallery/250802767/Clinical-Trial-Web-App) |
| **Retwix** | Fictional World | Lead UX Designer · 4 weeks | [Behance →](https://www.behance.net/gallery/250803019/Fictional-World-Web-App) |
| **PassForge** | Event Tech | Web app · Shipped & live | [Live app →](https://passforge-olive.vercel.app/) |

All five projects were completed during the **HNG 2026 Internship** (Product Design Track).

---

## Images

| File | Used in |
|---|---|
| `new/image.png` | New hero illustration |
| `images/myimage.jpeg` | About page portrait (and the previous About section) |
| `images/saftyapp.png` | BeSafr card |
| `images/Edtech.png` | SkillEX card |
| `images/fintech.png` | Periax card |
| `images/social.png` | Retwix card |
| `images/passforge.png` | PassForge card |
| `images/discovery.jpg` | Design Process — Discovery |
| `images/flows.png` | Design Process — Flows |
| `images/wireframe.png` | Design Process — Wireframes |
| `images/prototype.png` | Design Process — Prototyping |
| `images/testing.png` | Design Process — Testing |

---

## Links

| Label | Value |
|---|---|
| Email | alikoronyx@gmail.com |
| LinkedIn | https://www.linkedin.com/in/onyinyechi-alikor-334a831b5/ |
| Behance | https://www.behance.net/onyinyechialikor |
| CV / Resume | https://drive.google.com/file/d/1xRXorz7tOf1yr-cbv_f9tqcDHaSBpfkU/view?usp=sharing |

---

## Previous version (root `index.html`)

The original single-page portfolio is unchanged at the repository root: a DM Sans / indigo design with the "Hey, I'm Onyinyechi" hero, animated PR[toggle]DUCT headline and drop-in 3D skill pills, an image marquee, About, a bento project grid, a ZeeFrames-style design process with a sticky image panel, an Experience timeline, Contact cards and a footer.

---

## Components (Next.js / React)

The `components/` folder contains reusable React components built with Next.js and Framer Motion — a parallel implementation of some sections for a Next.js app.

### `components/DesignProcess/`

| File | Purpose |
|---|---|
| `index.tsx` | Section root — state, 2-col grid, section header with `whileInView` entrance |
| `ProcessStep.tsx` | Single step — scroll-driven line fill via `useScroll` + `useTransform`; active detection via `useInView` |
| `StickyImage.tsx` | Sticky image panel — `AnimatePresence mode="wait"` crossfade with label overlay |
| `Particles.tsx` | Pre-computed floating particles; hidden when `useReducedMotion()` is true |
| `data.ts` | Step data mapped to `/images/` paths |
| `types.ts` | `Step` interface |

### `components/`

| File | Purpose |
|---|---|
| `HeroBackground.tsx` | Animated hero background layer |
| `HeroSection.tsx` | Hero section with entrance animations |

---

## Local development

Serve the repository root so the new pages can load `../images/`:

```bash
# Python 3
python -m http.server 8080

# Node
npx serve .
```

Then open `http://localhost:8080/new/index.html` (new version) or `http://localhost:8080/` (previous version).

Opening the files directly also works in most browsers, but a local server avoids file-path quirks.

---

## Customisation quick guide (new version)

| What to change | Where |
|---|---|
| Name in the hero | `#heroName` in `new/index.html` |
| Hero illustration | Replace `new/image.png` |
| About portrait | Replace `images/myimage.jpeg` (cropping is set by `object-position` on `.ab-photo img` in `new/about.html`) |
| About text, experience, skills | `.ab-copy` in `new/about.html` |
| Project cards | `.stk-card` articles in `new/index.html` |
| Process steps | `.pf-frame` articles in `new/index.html` |
| Experience roles / achievements | `.xp-item` articles and `.xp-panel` in `new/index.html` |
| Contact links | `.ct-links` in `new/contact.html` and the `.lt` footer on each page |
| Accent colour | Search `#4a63f0` (cobalt) and the `cobalt` Tailwind colours |
| Fonts | Google Fonts link and Tailwind `fontFamily` config in each page's `<head>` |

---

© 2026 Onyinyechi Alikor. All rights reserved.
