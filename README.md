# Shilpi Proposal Game

A self-contained romantic WebGL experience for the browser.

## Local preview

```powershell
cd "D:\Programmer\Project\Parposal"
python -m http.server 8080
```

Open `http://localhost:8080`.

## Deploy

Deploy this folder to any static host. The included `index.html` is the entry point. No build step or server-side configuration is required.

For Netlify, the included `netlify.toml` sets the publish directory and basic response headers. The font files are loaded from Google Fonts; the experience has local font fallbacks if the network is unavailable.
