# Keerthana HM — Portfolio

A premium, futuristic, single-page portfolio. No build step, no `npm install` — it's plain HTML/CSS/JS with a Three.js neural-network background, so you can deploy it in minutes and share a public URL.

## Files
- `index.html` — the entire site
- `profile.jpg` — your photo (swap this file to change the picture; keep the name)
- `404.html` — custom not-found page
- `resume.pdf` — your actual resume (already included; replace the file anytime to update it)

## Customize (all in `index.html`)
1. **Photo** — replace `profile.jpg` with yours (a square-ish image works best).
2. **Links** — search for `keerthana-hm` and replace with your real GitHub / LeetCode / etc. handles.
3. **Email** — replace `keerthana@example.com`.
4. **Content** — projects, research, achievements, certifications and coding profiles live in the
   `const PROJECTS = [...]` style arrays near the bottom of the file. Edit those — no HTML needed.
5. **GitHub stats** — set your username in the three GitHub image URLs (already set to `keerthana-hm`).
   These render automatically once the username is correct.
6. **Contact form** — create a free form at https://formspree.io, then replace `YOUR_FORM_ID`
   in the `<form action="...">` tag. (Prefer EmailJS? Swap the form handler — Formspree is simplest.)
7. **Domain** — update the `og:url` / `canonical` `https://your-domain.com/` after deploying.

## Deploy

### Netlify (easiest — drag & drop)
1. Go to https://app.netlify.com/drop
2. Drag this whole folder onto the page. Done — you get a live URL instantly.

### Vercel
1. Push the folder to a GitHub repo.
2. Import it at https://vercel.com/new → deploy (framework preset: **Other**).

### GitHub Pages
1. Create a repo, push these files to the `main` branch.
2. Repo → Settings → Pages → Source: `main` / root → Save.
3. Site goes live at `https://<username>.github.io/<repo>/`.

## Notes
- Fully responsive (mobile → ultrawide), keyboard-accessible, and respects "reduce motion".
- The 3D background and animations degrade gracefully if a library fails to load.
