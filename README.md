# Game Development Portfolio

A single-page portfolio site for a gameplay programmer. It presents three public projects, each with source, tests, and CI.

## Projects shown

- [Sandbox Entity Mechanics](https://github.com/MiniPandiez/Sandbox-Entity-Mechanics-Prototype): C++17 simulation with grid-based collision detection
- [TTC Delay Patterns Analysis](https://github.com/MiniPandiez/ttc-delay-patterns-analysis): Python data pipeline with row validation
- [Price Scraper](https://github.com/MiniPandiez/data-pipeline-web-scraper): Amazon and Best Buy price tracking with SQLite

## Features

- Responsive layout that works down to phone width
- Skip link, labeled navigation, and visible keyboard focus styles
- Page description and Open Graph tags
- No third-party requests: system fonts and an inline favicon
- No build step or dependencies

## Files

- `index.html`: page content
- `styles.css`: styling and layout
- `script.js`: sets the footer year

## Local preview

Open `index.html` in a browser, or run a local static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Customizing

Edit `index.html` to change the site name (`MiniPandiez`), the project cards, the skills lists, and the GitHub links. Keep the skills lists limited to what you can discuss in an interview.

## License

MIT. See [LICENSE](LICENSE).