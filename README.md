# zerolatitude.ai website

The public homepage for Zero Latitude. This repo is **only the website** — the Walk-in Count app lives in a separate repo (`zerolatitudeai/walkin-count`) at https://app.zerolatitude.ai.

## How it's built

Plain HTML and CSS, no build step:

- `index.html` — all page content (text, sections, links)
- `styles.css` — colours, fonts and layout
- `favicon.svg` — the browser tab icon
- `vercel.json` — small Vercel settings

## How updates go live

Vercel watches this repo. Every push to `main` goes live on the website within about a minute. Pushes to any other branch get their own preview link first, so you can check a change before merging it.

## Making changes with Claude

Open this folder (or the GitHub repo) in Claude and describe the change, for example:

- "Change the headline to …"
- "Add a section about hotels with three bullet points"
- "Add our logo from logo.png to the top bar"

See `CLAUDE.md` for the rules Claude follows in this repo.
