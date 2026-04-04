# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Context

Personal portfolio website for Suzana Ferreira, Group Product Manager specializing in Data & AI. The site showcases her 10+ year career across companies like Renault (via HVAR), Grupo Boticario, TV Globo (Meta), OLX Brasil, and others. Currently in layout selection phase — 7 options for approval.

## Structure

- `index.html` — Landing page with 7 layout options split into "Classicos" and "Criativos"
- `layoutN/presentation.html` — Concept explainer page for each layout (themed to match)
- `layoutN/index.html` — The actual portfolio layout
- `layoutN/imagem-suzana.jpg` — Profile photo (copy in each folder)
- `imagem-suzana.jpg` — Profile photo (root copy)
- `Profile-suzana.pdf` — LinkedIn profile export (source data, not deployed)
- `suzana/` — Original inspiration layout (source for layout4)

### Navigation flow

```
index.html (menu) → layoutN/presentation.html (concept) → layoutN/index.html (layout)
```

### Layout details

| # | Name | Concept | Tech | Key colors |
|---|------|---------|------|------------|
| 1 | Executive Dark | Sticky sidebar, dark minimal | Inter font | #0f172a / #3b82f6 |
| 2 | Clean & Bold | Light editorial, large typography | Outfit font | #fff / #f97316 |
| 3 | Creative Gradient | Glassmorphism, animated gradients | Space Grotesk | #7c3aed / #ec4899 |
| 4 | SuzanaStore | E-commerce parody, Suzana as "product" | Vue.js + GSAP, DM Sans + Playfair Display | #e8395a / #f5c842, has dark mode |
| 5 | RPG Character Sheet | Game stats, skill tree, quest log | Cinzel + Rajdhani | #1a1a2e / #ffd700 |
| 6 | SuzanaFlix | Netflix UI clone, career as seasons | Bebas Neue | #141414 / #e50914 |
| 7 | SuzanaOS | macOS desktop with draggable windows | system-ui | purple-blue gradient |

## Architecture

Each layout is a **single standalone HTML file** with all CSS and JS inline — no build tools, no package managers. External resources limited to Google Fonts CDN (and Vue.js + GSAP CDN for layout4 only).

All layouts share:
- Responsive design (mobile breakpoints at ~380px, ~640px, ~768px, ~960px)
- Scroll animations (Intersection Observer or GSAP ScrollTrigger)
- Photo at `imagem-suzana.jpg` in the same directory as each layout's index.html
- "Voltar ao Menu" link back to root
- Content in Brazilian Portuguese

### Layout 4 (SuzanaStore) specifics
- Dark mode toggle (persists via localStorage, key: `suzanastore-theme`)
- "Contratar Agora" links to WhatsApp Web (`wa.me/5521999185691`)
- Uses Vue 3 (CDN) for reactivity + GSAP for scroll animations

## Deployment

Hosted via GitHub Pages from the `main` branch root.

**GitHub:** https://github.com/rbferreira/PortfolioSuzana
**Live:** https://rbferreira.github.io/PortfolioSuzana/

## Content source

All professional information comes from `Profile-suzana.pdf` (LinkedIn export). Descriptions are improved/polished but never fabricated — no experiences, skills, or achievements were invented. Creative layouts add humor and metaphors but all facts are real.

### Content corrections applied
- **PUCRS MBA**: Removed from all layouts (added by mistake in the original CV)
- **Certifications**: Focused on Product/Agile-relevant ones (AI PM 10x, Change Management, Team Design, Scrum & Kanban, SAFe). Removed ITIL, LGPD, Doutor Honoris Causa from layout4 (may still appear in other layouts pending review)

## Key contact info used in the site

- Email: suzanafernandes@suzanafernandes.com
- LinkedIn: linkedin.com/in/suzanapfernandes
- Location: Rio de Janeiro, Brasil
- Phone: (21) 99918-5691
- WhatsApp: wa.me/5521999185691
