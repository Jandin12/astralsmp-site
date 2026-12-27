# Astral SMP

The official landing page for **Astral SMP**, a Minecraft survival server. Single-page, static site — no build step, no dependencies beyond Google Fonts.

**Live site:** https://astralsmp.org
**Server IP:** `play.astralsmp.org` (Java & Bedrock via GeyserMC, Bedrock port `19132`)

## Structure

```
.
├── index.html                       # entire site (HTML/CSS/JS in one file)
├── favicon.svg                      # primary favicon (vector, modern browsers)
├── favicon.ico                      # fallback favicon (legacy browsers)
├── apple-touch-icon.png             # iOS home screen icon
├── CNAME                            # custom domain config for GitHub Pages
└── assets/
    ├── favicon-16x16.png
    ├── favicon-32x32.png
    ├── android-chrome-192x192.png
    └── android-chrome-512x512.png
```

## Tech

- Plain HTML/CSS/JS, no framework or build tooling
- Fonts: Montserrat (headings), Inter (text and addresses), Pixelify Sans (step numbers), all from Google Fonts
- 2D canvas drawings, with no image files or libraries: the spinning block planet, the three floating islands, the nebula and stars, and the footer landscape
- Inline SVG ringed-planet emblem and social icons
- Embedded Discord server widget
- Hosted on GitHub Pages with a custom domain

## Local preview

Just open `index.html` in a browser — no server required.

## Deployment

This site deploys automatically via **GitHub Pages** whenever `main` is updated. See the setup guide provided alongside this README for connecting the `astralsmp.org` domain (registered on name.com) to this repo.

## Editing content

Everything lives in `index.html`:

- Announcement bar: the first block inside `<div id="top">`
- Hero title, tagline, address box and season line: `<section aria-label="Astral SMP">`
- About text and islands: `<section id="about">`
- Discord panel, widget and social links: `<section id="community">`
- How to Join steps: `<section id="join">`
- Server addresses: `<section id="server">`
- Addresses used by the copy buttons and edition switch: `JAVA` and `BEDROCK` at the top of the `<script>`
- Colors and fonts: inline styles on each element, plus the `<style>` block for hover, focus and responsive rules
- Block planet, islands, sky and footer scene: `planetModel`, `isle`, `drawSky` and `drawLand` in the `<script>`

## License

Not affiliated with Mojang or Microsoft.
