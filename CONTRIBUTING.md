# Contributing

## How This Repo Is Built

This is a static site — a single `index.html` file with embedded CSS. No build step, no dependencies, no JavaScript framework. Just open it in a browser.

### File Structure

```
├── index.html          # Single-page compendium (HTML + inline CSS)
├── images/             # Local fallback icons
│   └── amadeus-box.svg # SVG icon for Amadeus's Box (if needed)
├── README.md
├── CONTRIBUTING.md
├── LICENSE
└── .gitignore
```

### Spell Data

Spell data was compiled from:
- [Nine Parchments Wiki (Fandom)](https://nineparchments.fandom.com/wiki/List_of_Spells)
- [Nine Parchments Strategy Wiki (Japanese)](https://wikiwiki.jp/ninepart/magic)

Each spell card in `index.html` contains:
- **Icon** — sourced from the Japanese wiki's CDN (`cdn.wikiwiki.jp/to/w/ninepart/magic/::attach/...`)
- **Name, element, type** — from wiki tables
- **Stats** — Base Power, Max Charges, Recharge time
- **Description** — in-game flavor text

### Spell Icons

Most icons load directly from the Japanese wiki's CDN. Two special cases:

1. **Amadeus's Box** (`magic41.jpg`) — The only Physical spell icon, sourced from the Japanese wiki
2. **Steam Spray** — Uses the Frost Spray icon (`magic19.jpg`) with a CSS `grayscale(1)` filter, since no dedicated Steam Spray icon exists in any public source

### Print Layout

The page is designed for A4 printing:
- 3-column grid of spell cards
- Color-coded element sections with headers
- `@page` rules for A4 sizing
- `print-color-adjust: exact` for color preservation
- Print button in the header (hidden when printing)

## Making Changes

### Adding / Editing Spells

Edit `index.html` directly. Each spell is a `<div class="spell-card">` inside its element's `<div class="spells-grid">`.

### Updating Icons

Icon URLs follow the Japanese wiki pattern:
```
https://cdn.wikiwiki.jp/to/w/ninepart/magic/::attach/{filename}
```

For local fallbacks, place files in `images/` and reference with relative paths.

### Styling

All CSS is embedded in the `<style>` block in `index.html`. Element colors are defined as CSS custom properties at the top (`:root`).

### Testing

```bash
# Serve locally
python3 -m http.server 8900

# Open in browser
open http://localhost:8900
```

For print preview, use your browser's print dialog (Ctrl+P / Cmd+P).

## Automation

This repo was created and populated by an AI assistant using OpenClaw. Commits include an `Assisted-by: OpenClaw` footer to indicate AI involvement.
