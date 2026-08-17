# EPF | European Professional Football

Compact league dashboard site — blue/black theme, a new "kickoff" loading animation, two continuously scrolling photo strips (like tackyleague.com), and a **bento-style dashboard** where Fixtures, Results, Teams, Scorers, Assists, Clean Sheets and the League Table are **all visible at once** — no swiping, no carousel.

## 📁 Structure

```
.
├── index.html
├── logo.png              ← EPF crest (blue), used in header, hero, loading screen
├── favicon.png
├── assets/
│   ├── logo-black.webp   ← black/white EPF crest, used in the loading screen + footer watermark
│   └── gallery-1..7.webp ← photos used in the two scrolling strips under the hero
├── .nojekyll
├── .gitignore
└── README.md
```

## 🚀 Deploy on GitHub Pages

1. Create a repository → upload everything (including the `assets` folder) straight into the root
2. **Settings → Pages → Source:** branch `main`, folder `/ (root)` → Save
3. After about a minute your site is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`

## ✏️ Editing content

Everything lives in arrays near the bottom of `index.html`, inside `<script>`. Terminology is consistent everywhere: clubs are called **Team**, athletes are called **Player**.

**Fixtures** — array `FIXTURES`:
```js
{ home:"Team Alpha", away:"Team Nova", date:"Aug 22", time:"20:00" },
```

**Results** — array `RESULTS`:
```js
{ home:"Team Alpha", homeScore:2, away:"Team Nova", awayScore:1, date:"Aug 15" },
```

**List of Teams** — array `TEAMS`:
```js
{ name:"Team Alpha", founded:"2024", players:18 },
```

**Most Goal Scorers / Most Assists / Most Clean Sheets** — arrays `TOP_SCORERS`, `TOP_ASSISTS`, `CLEAN_SHEETS` (currently empty, they show a friendly placeholder until the season starts):
```js
{ rank:1, player:"Player Name", team:"Team Alpha", goals:9 },
```

**League Table** — array `LEAGUE_TABLE`:
```js
{ pos:1, team:"Team Alpha", played:5, won:4, drawn:1, lost:0, gf:14, ga:6, pts:13 },
```

## 🖼️ Photo strips (marquees)

The two scrolling rows right under the hero pull from the `GALLERY` array in `index.html`, which points at `assets/gallery-1.webp` … `gallery-7.webp`. To change the photos: drop new images into `assets/` (any image works, `.webp`/`.jpg`/`.png`) and update the `GALLERY` array with the new filenames and a short caption (`tag`). The strips loop seamlessly and pause on hover; the second row scrolls the opposite direction for the layered tackyleague-style look.

## 🧩 Dashboard layout

The old swipeable carousel is gone. `PANELS` in `index.html` now renders **every** section into one CSS grid (`#dash-grid`) at once:

- Fixtures + Results sit side by side
- Teams spans the full width
- Scorers / Assists / Clean Sheets sit in a three-column row
- League Table spans the full width at the bottom

Each card fades in as you scroll to it. To reorder sections, reorder the `PANELS` array; to change how wide a card is, edit its `cls` (`c-fixtures`, `c-results`, etc.) in the CSS `.dash-grid` block — each class sets how many of the 12 grid columns it spans.

## ✨ Loading screen

A circular progress ring sweeps around the EPF crest while a live percentage counts up (0→100%), the crest briefly flickers to its black/white variant, and on completion the ring "kicks off" outward with a white flash before the site reveals with a staggered fade-up.

## 🎮 Discord

The "Join Discord" button (header + hero) links to `https://discord.gg/Dn62CeCSx` — update it in `index.html` if it ever changes (search for `discord.gg`).
