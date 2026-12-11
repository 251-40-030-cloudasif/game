# মায়ের জুতা! — বাংলার গলি দৌড়

A Bengali browser game, originally developed and published at https://mayer-juta-goli-dour.vercel.app/.

## Game files

- `index.html` — complete game page with inline HTML, CSS and JavaScript.
- `assets/characters-hires.b64` — high-resolution character artwork encoded as AVIF base64.
- `assets/v4-atlas.b64` — gameplay sprite atlas encoded as AVIF base64.
- `assets/v4-gameover.b64` — game-over artwork encoded as AVIF base64.

All three artwork files are loaded by `index.html` at runtime. Keep the `assets/` directory and its filenames unchanged.

## Publish with GitHub Pages

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch **main**, folder **/(root)**, then **Save**.
4. Once Pages finishes building, open https://251-40-030-cloudasif.github.io/game/.

No build tool or dependency installation is required. The site uses Google Fonts, which may need an internet connection.

## Test locally

Run `python -m http.server 8000` from the repository folder and visit http://localhost:8000/. Opening `index.html` directly with a `file://` URL may block artwork fetching.
