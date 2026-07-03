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
│   └── script.js           Loader, theme toggle, nav, counters, particles, slider, form, etc.
└── assets/
    ├── cv/
    │   └── Khalid_Farooq_CV.pdf   Downloadable CV (linked from the Hero and Resume sections)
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

## Real data used

Experience timeline, hero/achievement stats, education, certifications, and languages are now
sourced from Khalid's actual CV (`KHALID_FAROOQ_CV_v2 13.05.2026.pdf`) — real employers (Initial
Saudi Group, Riyadh Airport Company, Tamam Facilities, INMA Utilities, Home Appliances Company),
real dates, and real figures (15+ years, 99%+ inventory accuracy, 15+ staff led, 8 locations
managed, 60%+ reporting time reduction). The downloadable CV button links to that actual PDF at
`assets/cv/Khalid_Farooq_CV.pdf`.

## What still needs your input

- **Skill percentages** (`data-level` attributes in `#skills`) are still self-assessed placeholders
  — the CV lists these skills but not numeric proficiency levels.
- **Testimonials** (`#testimonials`) are placeholder quotes — replace with real ones (with
  permission) before publishing.
- **Power BI "View Project" links** (`#projects`) currently point to `#` — link them to your
  published reports or case studies.
- **Gallery** (`#gallery`) is icon-based placeholder tiles, not real images. Drop real photos into
  `assets/images/` and swap the tile markup for `<img>` tags when ready.
- **Hero photo**: currently a "KF" monogram placeholder by design. To use a real photo, replace the
  contents of `.avatar-glass` in `index.html` with `<img src="assets/images/profile.jpg" alt="Khalid Farooq">`.
- The CV PDF is ~4 MB — consider compressing it if download speed matters.

## Contact form

The form in `#contact` is front-end only — it validates and shows a confirmation message but does
not send anywhere. To make it functional, wire it to a service like
[Formspree](https://formspree.io) or [EmailJS](https://www.emailjs.com), or point it at your own
backend endpoint, then update the `submit` handler in `js/script.js`.

## Notes on design choices

- Tailwind CSS was intentionally swapped for hand-written CSS (with CSS custom properties driving
  the dark/light theme) instead of the Tailwind CDN build, for cleaner theming control and no
  runtime-CDN console warnings in production.
- "Projects" and "Power BI Dashboards" (separate nav items in the original brief) were merged into
  one `#projects` section, since the only project content defined was the Power BI dashboard
  portfolio — avoids two nav items pointing at the same place.
