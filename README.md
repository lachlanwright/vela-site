# Vela — Marketing Site

A single-file, dependency-free marketing website for **Vela**, the voice-first patient-safety and incident-reporting platform for ANZ aged care and health.

Content is drawn from the project files in the parent folder (the *Vela* pitch deck, the *Closeloop* business plan, the product spec, and the DCIQ competitive report).

## What's here

```
marketing-site/
  index.html   # the entire site — HTML, CSS and JS inline, zero build step
  README.md
```

That's it. No framework, no `npm install`, no bundler. Just one static HTML file.

## Preview locally

Open `index.html` in any browser, or serve the folder:

```bash
# any one of these from inside marketing-site/
python3 -m http.server 8000        # then visit http://localhost:8000
npx serve .
```

## Deploy

Because it's a static file, deployment is a drag-and-drop or a single command on any static host:

| Host | How |
|------|-----|
| **Netlify** | Drag the `marketing-site` folder onto app.netlify.com/drop |
| **Vercel** | `vercel marketing-site` (or import the repo, root = `marketing-site`) |
| **GitHub Pages** | Push the folder and enable Pages on the branch/`/` |
| **Cloudflare Pages** | Connect repo, build command: *none*, output dir: `marketing-site` |
| **S3 / any web server** | Upload `index.html` |

No environment variables, no build command. Point the host at the folder and it's live.

## Customising

Everything is in `index.html`:

- **Brand colours / type** — CSS variables in the `:root { … }` block at the top (`--teal`, `--navy`, `--coral`, fonts).
- **Copy** — edit the section markup directly; sections are clearly commented (`<!-- ===== HERO ===== -->`, etc.).
- **Contact / CTA** — search for `hello@vela.health` and `vela.health` to update links.
- **Fonts** — loaded from Google Fonts (Inter + Fraunces) with a system-font fallback, so it still renders fine offline.

## Notes

- Mobile-responsive (hamburger nav, stacked grids, card-style comparison table on small screens).
- Accessible basics: semantic landmarks, focus-friendly links, `prefers-reduced-motion` respected.
- "Vela" is a working name. Regulatory references (SIRS, NSQHS, Aged Care Act 2024, LFPSE/PSIRF) describe intended product capability and should be verified against current ACQSC / ACSQHC guidance before any compliance claim — see the disclaimer in the site footer.
