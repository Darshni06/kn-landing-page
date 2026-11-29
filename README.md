# School Management Hub: Landing Page

One animated landing page that brings the school's separately deployed apps under a single branded entry point.

**Live:** https://school-management-hub.vercel.app · **Case study:** https://darshni-portfolio.pages.dev/ · Part of a connected set of four school tools

## The problem
Three school apps lived at different URLs with no central place to find them. This gives the school one link to share.

## What it has
- Twinkling starfield with 300+ stars, 6 shooting stars and 4 drifting nebula clouds
- Glitch-text hero title and a custom cursor with a lagging ring
- Three project cards with previews and live badges
- Fully responsive, a single `index.html` with no build step

## Notes
- **Local screenshots instead of iframes**, because the external apps block iframe previews.
- **Randomized shooting-star timing** with a fade-in and fade-out life cycle, so it doesn't look mechanical.
- **Linear interpolation (lerp)** on every animation frame for the cursor ring.

## Tech
HTML5, CSS3, vanilla JavaScript, Canvas API, Vercel

## Run locally
Open `index.html` in a browser. No install needed.

## Related tools
[Progress Tracker](https://github.com/Darshni06/kamala-niketan) · [Materials Stock Tracker](https://github.com/Darshni06/knms-stock) · [Class Observation Portal](https://github.com/Darshni06/Class-observation)
