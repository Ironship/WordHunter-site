# Word Hunter website

Official website and privacy policy for
[Word Hunter](https://github.com/Ironship/WordHunter), published at
<https://ironship.github.io/WordHunter-site/>.

The site is plain HTML, CSS and JavaScript with no build step. It is deployed
to GitHub Pages from the `main` branch by the `Deploy GitHub Pages` workflow.

## Keeping it current

The download page follows new releases on its own: `site.js` asks the GitHub
API for the latest stable release and updates the version numbers and the
versioned file names (DMG, AppImage, DEB). The Windows and Android buttons use
`releases/latest/download/…` links. The static HTML carries the last stable
release as a fallback when the API is unavailable.

For each new release:

1. Update the fallback version number in `index.html` (`data-version`, release
   tag link and versioned macOS/Linux download URLs).
2. Refresh the top card in **What’s new** (`#whats-new`) to highlight the latest
   milestone changes.
3. If the UI changed significantly, refresh screenshots in `docs/screenshots/`
   from the native Word Hunter desktop/Android app.

## Local preview

Serve this directory with any static HTTP server, for example:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.
