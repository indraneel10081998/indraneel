# Indraneel Biswas - Single-Page Frontend Portfolio

A responsive, accessible single-page developer portfolio built in vanilla HTML5, modern CSS, and JavaScript.

## Structure
- `index.html`: Semantic single-page layout featuring:
  - **Hero Section**: Burnt-orange architectural grid, portrait cutout, and quick-contact widget.
  - **Core Tech Bar**: Right-to-left scrolling full brand logo marquee with pause/play control and reduced-motion support.
  - **About & Impact**: Experience metrics (5+ years, 55+ shipped products, 6+ engineers mentored).
  - **Capabilities / Services**: Interactive numbered rows with technology chips.
  - **My Product**: Full-width spotlight showcasing **Tuitions Near Me** (`tuitionsnearme.in`, Next.js App Router) with a live UI preview and interactive modal details via native `<dialog>`.
  - **Engineering Process & Career Progression**: 4-step workflow cards and grouped editorial career ledger across CodeBerry Technologies (3 nested promotions) and Phonex Global Soft.
  - **Frequent Questions**: Native `<details>` / `<summary>` animated accordion.
  - **Contact & Footer**: Full-width CTA banner with direct Email, LinkedIn, phone links, downloadable resume PDF, and signature footer.
- `styles.css`: Swiss-editorial grid lines, responsive breakpoints, smooth marquee keyframe motion, and reduced-motion support.
- `script.js`: GSAP & `ScrollTrigger` responsive choreography (`gsap.matchMedia()`), `#codeberry-track` promotion rail scrub, navigation drawer (`<dialog>`), project modal population, and marquee toggle control.
- `vendor/`: Bundled `gsap.min.js` and `ScrollTrigger.min.js` (zero external runtime dependency).
- `assets/`: Cutout portrait, editorial project visuals, studio imagery (AVIF primary via `<picture>` / CSS `image-set()` with optimized JPEG/PNG fallbacks), and resume PDF (`Indraneel_Biswas_Resume.pdf`).

## Preview Locally
Open `index.html` directly in your browser, or run any static server from this folder:
```sh
python3 -m http.server 8000
```
Then open `http://localhost:8000`.
