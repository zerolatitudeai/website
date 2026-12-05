# Notes for Claude

This repo is the public marketing site for zerolatitude.ai. The people editing it (Marco and Jose) are not web developers, so keep changes simple and explain them in plain words.

- Keep it plain HTML + CSS with no build step and no frameworks unless explicitly asked.
- Content lives in `index.html`; styling in `styles.css`. Reuse the existing colour variables in `:root` instead of adding new hex colours.
- The app is a separate project (`zerolatitudeai/walkin-count`, https://app.zerolatitude.ai). Never change app code from here; link to the app with absolute URLs.
- Contact email is marco@zerolatitude.ai.
- Don't invent customer testimonials, logos, statistics or results. Only use claims Marco or Jose provide.
- Pushing to `main` publishes the site immediately. For bigger changes, push to a branch first and share the Vercel preview link.
- Check the page still works on a phone (around 375px wide) after layout changes.
