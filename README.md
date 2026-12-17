# Khalid Farooq — Portfolio Website

A premium, dark-themed, fully responsive one-page portfolio for Khalid Farooq (Warehouse Manager,
SAP MM Professional, Excel Automation Specialist, Power BI Dashboard Developer). Built with plain
HTML5, CSS3, and vanilla JavaScript — no build step, no framework required.

## Structure

```
khalid portfolio/
├── index.html            Main site (all sections)
├── 404.html               Custom not-found page
├── css/
│   └── style.css          Theme, layout, animations, responsive rules
├── js/
│   └── script.js           Loader, theme toggle, nav, counters, particles
└── assets/
    ├── cv/
    │   └── Khalid_Farooq_CV_2026.pdf   Downloadable CV (linked from the Hero and Resume sections)
    ├── images/            Add real photos / dashboard / SAP screenshots here
    └── icons/
        └── favicon.svg
```

External libraries are loaded via CDN (no install step): Google Fonts (Poppins/Inter), Font
Awesome (icons), and AOS (scroll animations).

## Running locally

There's no build step. Either open `index.html` directly in a browser, or serve the folder so
relative paths behave exactly like production:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Content

Experience, education, certifications and languages come from Khalid's CV. The inventory accuracy
figure is the November 2026 stock count result (99.4%). The CV button links to
`assets/cv/Khalid_Farooq_CV_2026.pdf`.

## Contact

The contact section uses direct email and WhatsApp buttons.

## Notes on design choices

- Tailwind CSS was intentionally swapped for hand-written CSS (with CSS custom properties driving
  the dark/light theme) instead of the Tailwind CDN build, for cleaner theming control and no
  runtime-CDN console warnings in production.
- "Projects" and "Power BI Dashboards" (separate nav items in the original brief) were merged into
  one `#projects` section, since the only project content defined was the Power BI dashboard
  portfolio — avoids two nav items pointing at the same place.
