# SapApp Studio website

Static site served by GitHub Pages at https://sapapp-studio.site (see `CNAME`). No build step: edit the HTML and push to `main`.

## Structure

| Path | Page |
|---|---|
| `index.html` | Studio home: game cards, privacy & data summary per game, support |
| `assets/site.css` | Shared styles (studio home, game pages, legal pages) |
| `punch-reflex/` | Punch Reflex: `index.html` (game page), `privacy.html` (privacy policy), images |
| `blast-ship/index.html` | Blast Ship game page |
| `privacy.html`, `terms.html` | Blast Ship privacy policy and terms. **Keep these paths**: Blast Ship's Google Play listing links to them |
| `app-ads.txt` | AdMob authorized sellers for all games in the AdMob account. Must stay at the site root |
| `googlef626ad0bd79c3a15.html` | Google Search Console ownership check for the site (Google Cloud branding verification of the Play Games sign-in). Must stay at the site root: Google re-checks it |

## Adding a game

1. Copy `punch-reflex/` to a new folder (e.g. `my-game/`), then rewrite `index.html` and `privacy.html` for the new game. Replace the images.
2. In `index.html` (studio home), copy one `<article class="game-card">` block in the **GAMES** section and change its text, links and accent colours (`--accent`, `--accent-2`).
3. Add an `info-card` for the game in the **PRIVACY & DATA** section, and a footer link.
4. The game's Google Play privacy policy URL is `https://sapapp-studio.site/<folder>/privacy.html`.
