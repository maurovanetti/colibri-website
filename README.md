# Fly Away website

A static, single-page companion site for Fly Away. GitHub Pages serves the files from the repository root; no build step or JavaScript is needed.

## Editing

Edit `index.html` for all copy, links, FAQ answers and the privacy notice. Edit `style.css` for presentation; its variables at the top include the Flutter game's colours and fonts. The artwork and fonts are in `assets/`.

When the store listings are live, replace each coming-soon `<span class="store-button">` in `index.html` with an `<a class="store-button" href="...">` pointing to the actual listing, and update the availability text and FAQ.

The privacy notice is a **draft**, not a compliance determination. Before release, review the actual data flows, legal bases, analytics/diagnostics consent requirements, service providers and international transfer safeguards. Set and verify the stated retention periods, choose and justify appropriate limits for progress and purchase data, and confirm the deletion process covers applicable data. Update the notice and remove its draft warning only when it accurately reflects the released game.

To preview locally, open `index.html` in a browser or run `python3 -m http.server` in this directory. The font licence texts are in `assets/fonts/`; the game artwork is included from the Fly Away project under the repository's GPL-3.0 licence.
