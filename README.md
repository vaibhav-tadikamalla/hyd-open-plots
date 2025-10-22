# Open Plots Ventures - Single Page Application

A modern, responsive, single-page website for Open Plots Ventures (broker: **Chandra Sekhar T**) built with semantic HTML, CSS, and vanilla JavaScript. Smooth client-side navigation, animated UI, and mobile-first design.

## Features
- Fixed, translucent header with smooth-scrolling anchors and active link highlight
- Hero with CTA and ripple effect buttons
- Services section with interactive 3D-hover cards
- Contact section including click-to-call, embedded map, and basic form validation (no backend)
- Intersection Observer powered reveal-on-scroll animations
- SEO meta tags, favicon, accessible markup and labels

## Structure
- `index.html` – Markup and sections (Home, Services, Contact)
- `css/styles.css` – Theme, layout, responsive rules, animations
- `js/app.js` – SPA interactions and form validation
- `assets/favicon.svg` – Logo/favicon (replace as needed)
- `assets/hero-placeholder.svg` – Placeholder hero image (replace with a real photo if preferred)

## Customize
- Replace `assets/hero-placeholder.jpg` with a royalty-free photo (e.g., Unsplash). Update `og:image` in `index.html` if desired.
- Update colors in `:root` of `css/styles.css`.
- To wire the contact form, replace the fake submit in `js/app.js` with your API call or use `mailto:`.

## Run locally
Open `index.html` directly in your browser, or serve with any static server.

Optional quick server on Windows PowerShell (Python required):

```
python -m http.server 8080
```

Then open http://localhost:8080/

## Credits / Notes
- Imagery should be replaced with your own or royalty-free assets and credited appropriately if required.
- Built to be dependency-light for performance and easy maintenance.
