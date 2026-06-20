# School Management Hub

A unified landing page linking three live applications built for **Kamala Niketan Montessori School (KNMS)**. The hub presents each system as an interactive, sci‑fi themed card with live status indicators, preview images, and quick‑launch links.

Built by **Darshni S**.

---

## Live Systems

| # | Application | Description | Stack | URL |
|---|---|---|---|---|
| 01 | **KNMS Student Progress Tracker** | Centralized portal for tracking student academic progress, performance, and overall learning journey. | React.js, Supabase (PostgreSQL), Vercel | [knms-checklist.vercel.app](https://knms-checklist.vercel.app/) |
| 02 | **KNMS Stock Management System** | Internal inventory management with real-time updates and role-based access across departments. | React.js, Firebase (Realtime) | [knms-stock.vercel.app](https://knms-stock.vercel.app/) |
| 03 | **KNMS Class Observations** | Structured system for recording and reviewing classroom observations, with AI-generated reports. | React.js, Firebase | [class-observation.vercel.app](https://class-observation.vercel.app/admin/observations) |

---

## Features

- **Animated starfield background** — canvas-based stars with twinkle and shooting-star effects
- **Custom cursor** (desktop only) — dot + trailing ring that reacts on link hover
- **Nebula & grid overlays** — layered ambient background effects
- **Quick-jump nav links** — "School Website", "Stock Management", "Class Observations" links sit next to the system status indicator and scroll to the matching card
- **Live status badges** — pulsing "LIVE" indicator on each card
- **Image fallback** — if a preview screenshot is missing, a styled placeholder shows the app icon, URL, and a hint to add the missing file
- **Fully responsive** — grid collapses from 3 → 2 → 1 columns on smaller screens; custom cursor and some nav elements hide on touch/mobile
- **Accessible focus states** — cards are keyboard-focusable with visible outlines

---

## File Structure

```
/
├── index.html              # Single-file site (HTML + CSS + JS)
├── logo.png                # Site logo (used in nav favicon + header)
├── school-website.png      # Preview image for Card 1 (optional)
├── stock-management.png    # Preview image for Card 2 (optional)
└── class-observation.png   # Preview image for Card 3 (optional)
```

> The site is a **single self-contained HTML file** — no build step, no dependencies to install. Just open `index.html` in a browser or deploy it as a static site.

## Credits

Built by **Darshni S** for **Kamala Niketan Montessori School**.
