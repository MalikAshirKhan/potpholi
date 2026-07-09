# Muhammad Luqman — Portfolio

A single-page portfolio site, static HTML/CSS/JS (no build step needed).

## Deploy to Vercel

**Option A — Vercel website (easiest, no coding tools needed)**
1. Go to https://vercel.com and sign up / log in (free).
2. Click "Add New" → "Project" → "Upload" (or drag-and-drop this folder).
3. Upload this whole `portfolio` folder as-is.
4. Click Deploy. Vercel will give you a live link in about a minute.

**Option B — Vercel CLI**
```
npm i -g vercel
cd portfolio
vercel
```
Follow the prompts (accept the defaults — it's a static site, no framework).

## Editing content
Everything is in `index.html` — text, links, and section content are plain HTML, easy to find and edit.
Photos are in `assets/` (`luqman.png` is the portrait, `workplace.jpg` is the hospital building).
To swap in real project photos in the "Work" section, replace the six placeholder cards with `<img>` tags the same way the workplace photo is set up.
