# Notes for Claude

This repo is the public website for zerolatitude.ai. The people editing it (Marco and Jose) are not web developers, so keep changes simple and explain them in plain words.

## What the site says

Zero Latitude is presented first as an AI lab for companies in Ecuador (principles: people make the final decisions, security first, built in Ecuador, we win when the client wins), and second through its first product, Walk-in Count. Keep that order.

## Rules

- Keep it plain HTML + CSS with no build step and no frameworks unless explicitly asked.
- Content lives in `index.html`; styling in `styles.css`. Reuse the colour variables in `:root` instead of adding new hex colours.
- The site is bilingual. Every piece of text is written twice: `<span data-l="es">…</span><span data-l="en">…</span>`. Spanish is the default. When you add or change text, update both languages.
- The app is a separate project (`zerolatitudeai/walkin-count`, https://app.zerolatitude.ai). Never change app code from here; link to the app with absolute URLs.
- Contact email is marco@zerolatitude.ai.
- Only state facts Marco or Jose have confirmed. No invented testimonials, statistics, savings percentages or certifications. Don't name clients (e.g. the hotel or the restaurant group) until Marco confirms they agreed in writing; until then describe them ("an international hotel in Quito").
- Only describe Walk-in Count features that exist in the app today.
- Marco's Stanford credential is Stanford Online's CS329A Self-Improving AI Agents. Describe it exactly that way; don't mention Stanford GSB or use Stanford logos.
- Team photos: replace the `.avatar` initials with `<img src="/marco.jpg" alt="Marco Fiallo">` (see the comments in `index.html`).
- Commits must be authored as `zerolatitudeai <zerolatitudeai@gmail.com>`. The Vercel team is on the free Hobby plan, which won't deploy commits from any other author.
- Pushing to `main` publishes the site immediately.
- Check the page still works on a phone (around 375px wide) after layout changes.
