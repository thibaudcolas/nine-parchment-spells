# Nine Parchments — Spell Compendium

A complete, printable reference of every spell in [Nine Parchments](https://www.frozenbyte.com/game-nine-parchments/) by Frozenbyte.

**[View Online](https://thibaudcolas.github.io/nine-parchments-spells/)** · **[Spells (Print A4)](index.html)** · **[Enemies (Print A4)](enemies.html)**

## Contents

### Spells

56 unique spells across 8 elements:

| Element | Count | Weak To |
|---------|-------|---------|
| 🔥 Fire | 10 | Ice |
| ❄️ Ice | 8 | Fire |
| ⚡ Lightning | 11 | Steam |
| 💀 Death | 13 | Life |
| 💚 Life | 9 | Death |
| 💨 Steam | 2 | Lightning |
| 📦 Physical | 1 | — |
| 🌑 Shadow | 1 | — |

## Usage

Open `index.html` in any browser. Click **🖨️ Print** at the top to print on A4 paper or save as PDF.

### Print Settings

- **Paper:** A4
- **Background graphics:** Enabled (for color-coded element sections)
- **Margins:** Default (~10mm)
- **Expected length:** ~5 pages

## Data Sources

### Spell Data

Spell data compiled from:
- [Nine Parchments Wiki (Fandom)](https://nineparchments.fandom.com/wiki/List_of_Spells)
- [Nine Parchments Strategy Wiki (Japanese)](https://wikiwiki.jp/ninepart/magic)
- [Frozenbyte — Spells and Their Elements](https://www.frozenbyte.com/2018/06/nine-parchments-spells-and-their-elements/)
- [Frozenbyte — Amadeus the Wizard](https://www.frozenbyte.com/2018/06/nine-parchments-characters-amadeus-the-wizard/)

### Enemy Data

Enemy data (names, types, elements, descriptions) compiled from:
- [Nine Parchments Strategy Wiki — Enemies (Japanese)](https://wikiwiki.jp/ninepart/enemy)

Enemy icons are sourced from the same Japanese wiki's CDN.

## Spell Icons

Most icons are sourced from the [Japanese strategy wiki](https://wikiwiki.jp/ninepart/magic). Two icons use special handling:

- **Amadeus's Box** — `magic41.jpg` from the Japanese wiki (the only Physical spell icon)
- **Steam Spray** — Uses the Frost Spray icon (`magic19.jpg`) with a CSS `grayscale(1)` filter, since no dedicated Steam Spray icon exists in any public source

## Enemy Icons

Enemy icons load from the [Japanese strategy wiki's CDN](https://wikiwiki.jp/ninepart/enemy):
```
https://cdn.wikiwiki.jp/to/w/ninepart/enemy/::attach/{filename}
```

78+ enemy icons are loaded directly from the wiki. 14 cards (bosses, minibosses, Giant Rat, Cursed Remnant, Remnant Mage) use a placeholder SVG (`images/enemy-placeholder.svg`) since dedicated icons weren't available in public sources.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how this project is built and maintained.

## License

This project's code is licensed under the [MIT License](LICENSE).

Spell descriptions, enemy descriptions, and iconography are © Frozenbyte. This is a fan-made reference, not affiliated with or endorsed by Frozenbyte. Spell and enemy icons are sourced from public wiki sources.
