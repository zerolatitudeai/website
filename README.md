# zerolatitude.ai website

The public website for Zero Latitude. This repo is **only the website**. The Walk-in Count app lives in a separate repo (`zerolatitudeai/walkin-count`) at https://app.zerolatitude.ai.

## How it's built

Plain HTML and CSS, no build step:

- `index.html`: all page text, in Spanish and English side by side (`data-l="es"` / `data-l="en"`)
- `styles.css`: colours, fonts and layout
- `favicon.svg`: the logo used as the browser tab icon
- `vercel.json`: small Vercel settings

## How updates go live

Vercel watches this repo. Every push to `main` goes live on zerolatitude.ai within about a minute.

## Making changes with Claude

Open this repo in Claude and describe the change, for example:

- "Change the headline to …"
- "Add our team photos" (attach them)
- "Add a section about the industries we work with"

See `CLAUDE.md` for the rules Claude follows here.
