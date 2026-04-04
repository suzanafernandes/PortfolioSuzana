# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Context

Personal portfolio website for Suzana Ferreira, Group Product Manager specializing in Data & AI. The site showcases her 10+ year career across companies like Renault (via HVAR), Grupo Boticario, TV Globo (Meta), OLX Brasil, and others.

## Structure

- `index.html` — Landing page for choosing between 3 layout options
- `layout1/` — **Executive Dark**: Dark theme, sticky sidebar, inspired by Brittany Chiang. Inter font, slate/blue palette (#0f172a bg, #3b82f6 accent)
- `layout2/` — **Clean & Bold**: Light theme, large typography, coral accent (#f97316). Outfit font, editorial feel
- `layout3/` — **Creative Gradient**: Dark with animated gradients, glassmorphism, purple/pink (#7c3aed/#ec4899). Space Grotesk font
- `imagem-suzana.jpg` — Profile photo (also copied into each layout folder)
- `Profile-suzana.pdf` — LinkedIn profile export (source data, not deployed)

## Architecture

Each layout is a **single standalone HTML file** with all CSS and JS inline — no build tools, no dependencies, no frameworks. Only external resource is Google Fonts CDN.

All layouts share:
- Responsive design (mobile breakpoints at ~768px)
- Intersection Observer for scroll animations and nav highlighting
- Smooth scroll behavior
- Photo at `imagem-suzana.jpg` in the same directory as each layout's index.html

## Deployment

Hosted via GitHub Pages from the `main` branch root. The landing page at `/` links to each `/layoutN/` subfolder.

**GitHub:** https://github.com/rbferreira/PortifolioSuzana
**Live:** https://rbferreira.github.io/PortifolioSuzana/

## Content source

All professional information comes from `Profile-suzana.pdf` (LinkedIn export). Content is in Brazilian Portuguese. Descriptions are improved/polished versions of the original but never fabricated — no experiences, skills, or achievements were invented.

## Key contact info used in the site

- Email: suzanafernandes@suzanafernandes.com
- LinkedIn: linkedin.com/in/suzanapfernandes
- Location: Rio de Janeiro, Brasil
