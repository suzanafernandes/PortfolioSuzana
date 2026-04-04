# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Context

Personal portfolio website for Suzana Ferreira, Group Product Manager specializing in Data & AI. The site showcases her 10+ year career across companies like Renault (via HVAR), Grupo Boticario, TV Globo (Meta), OLX Brasil, and others. Currently in layout selection phase — 7 options for approval.

## Structure

- `index.html` — Landing page with 7 layout options split into "Classicos" and "Criativos"
- `layout1/` — **Executive Dark**: Dark theme, sticky sidebar. Inter font, slate/blue (#0f172a/#3b82f6)
- `layout2/` — **Clean & Bold**: Light theme, large typography, coral (#f97316). Outfit font
- `layout3/` — **Creative Gradient**: Glassmorphism, animated gradients, purple/pink (#7c3aed/#ec4899). Space Grotesk
- `layout4/` — **SuzanaStore**: E-commerce/marketplace concept. Suzana as a "product" with ratings, specs, reviews, cart. Vue.js + GSAP. Rose/gold palette
- `layout5/` — **RPG Character Sheet**: Video game character sheet with stats, skill tree, quest log, inventory. Cinzel + Rajdhani fonts, dark fantasy (#1a1a2e)
- `layout6/` — **SuzanaFlix**: Netflix UI clone. Career as "seasons", skills as "genres". Bebas Neue font, Netflix-dark (#141414/#e50914)
- `layout7/` — **SuzanaOS**: Desktop OS simulation with draggable windows, dock, boot animation. System fonts, macOS aesthetic
- `imagem-suzana.jpg` — Profile photo (copied into each layout folder)
- `Profile-suzana.pdf` — LinkedIn profile export (source data, not deployed)
- `suzana/` — Original inspiration layout (source for layout4)

## Architecture

Each layout is a **single standalone HTML file** with all CSS and JS inline — no build tools, no package managers. External resources limited to Google Fonts CDN (and Vue.js + GSAP CDN for layout4 only).

All layouts share:
- Responsive design (mobile breakpoints at ~768px)
- Scroll animations (Intersection Observer or GSAP ScrollTrigger)
- Photo at `imagem-suzana.jpg` in the same directory as each layout's index.html
- Content in Brazilian Portuguese

## Deployment

Hosted via GitHub Pages from the `main` branch root. The landing page at `/` links to each `/layoutN/` subfolder.

**GitHub:** https://github.com/rbferreira/PortifolioSuzana
**Live:** https://rbferreira.github.io/PortifolioSuzana/

## Content source

All professional information comes from `Profile-suzana.pdf` (LinkedIn export). Descriptions are improved/polished but never fabricated — no experiences, skills, or achievements were invented. Creative layouts add humor and metaphors but all facts are real.

## Key contact info used in the site

- Email: suzanafernandes@suzanafernandes.com
- LinkedIn: linkedin.com/in/suzanapfernandes
- Location: Rio de Janeiro, Brasil
- Phone: (21) 99918-5691
