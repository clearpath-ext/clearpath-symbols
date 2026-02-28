<div align="center">
  <img src="https://raw.githubusercontent.com/clearpath-ext/.github/main/profile/logo.svg" width="64" height="64" alt="ClearPath logo" />

  <h1>clearpath-symbols</h1>

  <p><strong>Open AAC symbol library and word-to-symbol index for ClearPath.</strong></p>

  <p>
    <a href="https://github.com/clearpath-ext/clearpath-symbols/blob/main/LICENSE">
      <img src="https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey?style=flat-square" alt="Creative Commons License"/>
    </a>
    <a href="https://github.com/clearpath-ext/clearpath-symbols/blob/main/CONTRIBUTING.md">
      <img src="https://img.shields.io/badge/Contributions-Welcome-7BC8A4?style=flat-square" alt="Contributions Welcome"/>
    </a>
  </p>
</div>

---

## What Is This?

This repo contains the symbol library that powers ClearPath's **Symbol Overlay** feature — which displays pictogram symbols above words on any webpage to support AAC users.

It contains:
- A curated subset of [ARASAAC](https://arasaac.org) symbols (used with permission under CC BY-NC-SA 4.0)
- A word-to-symbol index (`symbol-index.json`) mapping English words and lemmas to symbol filenames
- Tools for building and validating the index
- Guidelines for contributing new symbols or improving mappings

---

## Repository Structure

```
clearpath-symbols/
├── symbols/
│   ├── png/          # Symbol images at 64x64, 128x128, 256x256
│   └── svg/          # Vector versions where available
├── symbol-index.json # Master lookup: { "eat": "eating.png", "dog": "dog.png", ... }
├── word-list.csv     # Source word list with POS tags and priority scores
├── scripts/
│   ├── build-index.ts   # Generates symbol-index.json from word-list.csv
│   └── validate.ts      # Checks all index entries have matching files
├── docs/
│   ├── CONTRIBUTING.md
│   └── SYMBOL_GUIDELINES.md
└── LICENSE
```

---

## Symbol Index Format

`symbol-index.json` maps lowercase English lemmas to symbol filenames:

```json
{
  "eat": "eat.png",
  "eating": "eat.png",
  "ate": "eat.png",
  "dog": "dog.png",
  "dogs": "dog.png",
  "happy": "happy.png",
  "want": "want.png",
  "more": "more.png",
  "stop": "stop.png"
}
```

Multiple word forms (verb conjugations, plurals) can map to the same symbol. The extension uses `compromise.js` to lemmatize words before lookup, so `"eating"` → `"eat"` → `eat.png`.

---

## Coverage

Current symbol coverage:

| Category | Symbols | Words Mapped |
|---|---|---|
| Core vocabulary (AAC high-frequency) | 400 | ~1,200 |
| Common nouns | 800 | ~2,400 |
| Common verbs | 500 | ~3,000 |
| Adjectives & descriptors | 300 | ~600 |
| Social phrases | 100 | ~300 |
| **Total** | **~2,100** | **~7,500** |

Coverage is intentionally weighted toward **core AAC vocabulary** — the words that appear most frequently in AAC systems and human communication.

---

## Contributing

Contributions to the symbol library are extremely valuable and require no programming experience. You can help by:

- **Improving mappings** — some words map to symbols that aren't the best match
- **Adding missing words** — words that should have symbols but don't yet
- **Improving symbol quality** — higher resolution or clearer versions of existing symbols
- **Adding symbols for underrepresented concepts** — we prioritize diversity and cultural inclusivity

See [CONTRIBUTING.md](docs/CONTRIBUTING.md) for the full process.

---

## License

Symbols from ARASAAC are used under [Creative Commons BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Attribution: Aragonese Portal of Augmentative and Alternative Communication (ARASAAC), Government of Aragon, Spain.

The word index and tooling in this repo are MIT licensed.

---

## Used By

- [ClearPath Extension](https://github.com/clearpath-ext/clearpath-extension) — Browser extension for web accessibility
