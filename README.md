<p align="center">
  <img src="assets/readme/waleedaiguy-comet-lockup.gif" alt="waleedaiguy, the Comet Glow lockup, on a dark banner" width="100%">
</p>

<h1 align="center">I build AI that grows your business.</h1>

<p align="center">Waleed Ahmed · AI Generalist · Karachi</p>

<p align="center">
  <a href="https://waleedaigeneralist.github.io/Portfolio/"><img alt="Live site status" src="https://img.shields.io/website?url=https%3A%2F%2Fwaleedaigeneralist.github.io%2FPortfolio%2F&label=live%20site&style=flat-square&labelColor=0B0D12&up_color=C8FF2E&down_color=3B5BFF"></a>
  &nbsp;
  <a href="https://github.com/waleedAiGeneralist/Portfolio/deployments/github-pages"><img alt="GitHub Pages deployment status" src="https://img.shields.io/github/deployments/waleedAiGeneralist/Portfolio/github-pages?style=flat-square&label=GitHub%20Pages&labelColor=0B0D12&color=C8FF2E"></a>
  &nbsp;
  <img alt="Three.js 0.160" src="https://img.shields.io/badge/Three.js-0.160-C8FF2E?style=flat-square&labelColor=0B0D12&logo=threedotjs&logoColor=C8FF2E">
  &nbsp;
  <img alt="GSAP 3.12" src="https://img.shields.io/badge/GSAP-3.12-C8FF2E?style=flat-square&labelColor=0B0D12&logo=greensock&logoColor=C8FF2E">
  &nbsp;
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-vanilla-C8FF2E?style=flat-square&labelColor=0B0D12&logo=javascript&logoColor=C8FF2E">
</p>

<p align="center">
  <img src="assets/readme/desktop-hero.jpg" alt="Desktop hero. Dark field, lime headline, and Waleed’s portrait inside a lime ring." width="100%">
</p>

<p align="center">
  <img src="assets/readme/mobile-hero.jpg" alt="The same hero on a phone: headline, booking button, and portrait." width="280">
</p>

## About

Waleed Ahmed is an AI Generalist in Karachi, founder of [Fabriqa](https://fabriqa.site/), and an AI trainer with Apna Kamao. He created and taught AI Launchpad, an 11+ hour, five-day AI and vibe-coding bootcamp.

The page is one static file. Pictures are from his portrait and his Fabriqa profile. Nothing here is stock presented as his work.

## Highlights

**Three.js hero.** A lime particle field with linking lines, and a slight mouse parallax. It loads only on a wide screen, skips Save-Data and reduced motion, caps the pixel ratio at 2, and pauses when the hero leaves the screen or the tab is hidden. A low-power machine gets one still, lighter frame. The field is dark-theme only.

**GSAP scroll.** Section reveals, counters for the figures already printed on the page, and a slow scale on the work images. On a large screen with a fine pointer, the stills pin and travel sideways. Everywhere else they scroll in a row. Reduced motion turns the motion off.

**Comet Glow loader.** The intro is the comet mark on `#0B0D12`. It leaves when the page has loaded, or after 1.2 seconds. Skip and Escape dismiss it. Reduced motion skips it. In the navbar the same comet orbits on hover and focus, and a small one sits beside the Karachi label.

**Theme.** Light and dark. The first visit follows the system theme, and the toggle is remembered after that. Dark is `#0B0D12` and `#C8FF2E`. Light is `#F3F4EF` and `#3B5BFF`. The hero photo swaps with the theme. Light shows the supplied portrait as a square, with the blue ring already in the file and no extra frame.

**Access.** Skip link, labelled controls, alt text, and a menu that closes from the keyboard. `prefers-reduced-motion` removes the loader, the comet orbit, GSAP, and the 3D field.

**Performance.** Self-hosted woff2 fonts, with Unbounded and Space Grotesk preloaded. The active hero photo is preloaded as WebP. Work stills ship as AVIF and WebP with `srcset`, and lazy-load. Three.js and GSAP load from jsDelivr only when they will run. There is no build step.

## Stack

| | |
| --- | --- |
| Page | HTML, CSS, and JavaScript in `index.html` |
| 3D | [Three.js](https://github.com/mrdoob/three.js) 0.160, from jsDelivr |
| Motion | [GSAP](https://gsap.com/) 3.12.5 and ScrollTrigger, from jsDelivr |
| Type | Unbounded, Space Grotesk, JetBrains Mono, self-hosted |
| Host | GitHub Pages |

## Project structure

```text
.
├── index.html                 the page
├── og.png                     social card
├── og-card.html               source layout for that card
├── site.webmanifest
├── .nojekyll                  keep Jekyll off the publish
├── favicon.ico
├── favicon.svg
├── apple-touch-icon.png
├── icon-192.png
├── icon-512.png
├── icon-512-maskable.png
├── fonts/                     Unbounded, Space Grotesk, JetBrains Mono
├── img/                       Fabriqa stills, AVIF and WebP
├── svg/                       Comet Glow lockups and wordmarks
├── assets/hero/               dark and light hero photos
└── assets/readme/             lockup and screenshots on this page
```

The page sections are hero, about, services, work, AI Launchpad, experience, skills, education, and contact.

## How to change your hero photos

Replace both the JPEG and the WebP. Each file is a square, at least 1024×1024, with the subject centred.

- Dark: `assets/hero/hero-dark.jpg` and `assets/hero/hero-dark.webp`. This is the lime-ring plate. The page shows that file as it is.
- Light: `assets/hero/hero-light.jpg` and `assets/hero/hero-light.webp`. Put the ring and the shadow in the file. The page does not add a ring, a clip, or a shadow. Use `#F3F4EF` as the field so the square sits on the light page.

The first visit follows `prefers-color-scheme`. After a toggle, the choice is remembered.

## Local development

From the repository root:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000.

Paths in the page are relative, so the same files work locally and under `/Portfolio/` on GitHub Pages. Three.js and GSAP need a network connection to jsDelivr. Without it, the page still loads and the motion stays off.

## Deployment

GitHub Pages serves the `main` branch from the repository root. There is no build. `.nojekyll` stops Jekyll from processing the files. A push to `main` publishes the site.

Live: https://waleedaigeneralist.github.io/Portfolio/

The booking, audit, and plan buttons are the three constants at the top of the page script: `BOOKING_URL`, `AUDIT_URL`, and `PLAN_URL`. They open LinkedIn until a calendar link exists.

<h2 align="center">Book a free 15-min growth call</h2>

<p align="center">Let's talk about how AI can grow your business, 15 minutes, no fluff.</p>

<p align="center">
  <a href="https://waleedaigeneralist.github.io/Portfolio/#contact"><b>Book a free 15-min growth call</b></a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/waleed-ai/">On LinkedIn</a>
</p>

<h2 align="center">Connect</h2>

<p align="center">
  <a href="https://www.linkedin.com/in/waleed-ai">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="https://x.com/WaleedAhme15388">X · @WaleedAhme15388</a>
  &nbsp;·&nbsp;
  <a href="https://www.youtube.com/@ApnaKamaoPakistan">YouTube · Apna Kamao</a>
</p>

---

<p align="center">© 2026 Waleed Ahmed · Karachi</p>
