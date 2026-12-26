# Roland AIRA Compact T-8 Beat Machine Emulator

A single-page, 100% client-side Web Audio emulator of the Roland AIRA Compact T-8 (FW v1.02): TR-909 / 808 / 606 drums + TB-303 bass, 16-step sequencer, menu inspector, WAV recording, bank import/export and Web MIDI.

## Why the first Vercel deployment showed 404

The repo originally contained only `roland_aira_compact_t_8_beat_machine_emulator.html`, so Vercel had no `index.html` to serve at the project root (`https://roland-t-8-emu.vercel.app/` returned `404: NOT_FOUND`). The app itself worked when opening the long filename directly.

**No backend server is needed.** All sound synthesis runs in the browser with the Web Audio API. This project is a static site deployment.

## What was fixed

- `index.html` is now the entry point served at `/`.
- `vercel.json` rewrites the old filename `/roland_aira_compact_t_8_beat_machine_emulator.html` to `/`, so previously shared links keep working.
- Tailwind CSS is compiled into `styles.css` at build time (via `npm run build`) instead of loading `https://cdn.tailwindcss.com` at runtime — no CDN warning, faster loads, works offline.
- Added `favicon.svg` (removes the `favicon.ico` 404) and page metadata.

## Deploy to Vercel

This repo is connected to Vercel (`VisualLaser10New/roland-t-8-emu`). Pushing to `master` triggers a new production deployment automatically:

```bash
git add .
git commit -m "Fix Vercel root 404 and production build"
git push origin master
```

Alternatively, drag-and-drop this folder into [Vercel](https://vercel.com/new) with framework preset **Other** (build command `npm run build`, output directory `.`).

## Local development

```bash
npm install
npm run build       # regenerate styles.css after changing HTML classes
npx serve .         # or: python -m http.server 8000
```

Then open `http://localhost:3000` (or the port shown). Press **Space** to play.
