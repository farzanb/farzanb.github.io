# farzanberoz.com

Farzan Beroz's personal website: one static page, served by GitHub Pages. There is no build step, no JavaScript and no tracking.

## Files
- `index.html`: the whole site, in order: opening screen, Work, Research, About, Contact.
- `style.css`: all styling. Colors are named at the top. Red is reserved for strain in the figures, and for links.
- `figures/`: the drawings (SVG) and `social.png`, the link-preview image.
- `research/` and `home/`: forward old addresses to the main page.
- `404.html`: shown for addresses that don't exist.
- `fonts/`: B612, under the SIL Open Font License.

## Preview
From this folder run `python3 -m http.server 8000`, then open http://localhost:8000. Opening `index.html` directly won't work, because paths start at `/`.

## Change it
- Edit the HTML or CSS, preview at 360, 768 and 1440px wide, then commit. A push to `main` publishes it.
- Keep it plain: two columns, one typeface, still figures, no scripts.
- Write in first person, in short, specific sentences. Add only claims that Farzan has confirmed.
- Every figure needs alt text and a caption that says what was simulated. Say so if the model is simplified.
- This repository is public. Never add resumes, phone numbers, notes or drafts.

## Figures
- `network-*.svg`: a simplified two-dimensional fiber network, pulled inward at two points.
- `colony-*.svg`: one moment in a run of the [biofilm simulation](https://github.com/farzanb/Agent-based-biofilm-model), from above and from the side.
