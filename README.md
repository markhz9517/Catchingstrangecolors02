# Catching Strange Colors

A browser capture game where players drag and throw a capture ball, collect normal and shiny creature portraits, and unlock new creatures with gems.

## Run Locally

For GitHub Pages or a direct upload, open the repository root. `index.html` redirects to the playable standalone build.

For the no-server version, open:

```text
standalone.html
```

`standalone.html` uses the local Phaser package when `node_modules` exists, and falls back to the Phaser CDN when the dependency folder is not uploaded.

For the Vite project:

```powershell
npm install
npm run dev
```

## Useful Files

- `standalone.html` - direct browser version
- `mobile-preview.html` - device layout preview
- `src/` - TypeScript source and creature assets
- `tools/make-creature-assets.ps1` - local asset generation helper
