# Homes &amp; Beyond — Property Mini-Listings

A lightweight Vue 3 single-page app for **Homes & Beyond**, a fictional Cape Town short-term rental startup. It displays a curated set of property listings in a card grid and lets visitors **search, sort by price, filter by budget, and bookmark favourites** — all from local data, no backend.

Built for *Module 1 – Frontend Web Development, Exercise 03*.

![Homes & Beyond interface](screenshot.png)

> The card images load from Unsplash. If a photo fails to load, the card falls back to a type-themed gradient so the layout never breaks.

## Features

- **Dynamic listings** rendered from a local data array with `v-for`.
- **Live search** that filters by property title *or* suburb as you type.
- **Sort toggle** cycling: none → price low-to-high → price high-to-low.
- **"Not available" ribbon** on booked listings (conditional rendering).
- **Header tally** showing total stays and how many are available right now.
- **Favourites** — tap the heart to save a stay.
- **Responsive grid** that reflows from four columns down to one on mobile.

### Stretch goals (all implemented)

- ✅ Favourites persist across sessions via `localStorage`.
- ✅ Price-range slider to cap the nightly budget.
- ✅ Animated card transitions on search/sort using `<TransitionGroup>`.
- ✅ Active-listings count shown dynamically in the header.

## Tech & approach

- **Vue 3 + Vite**, Options API (`data()`, `computed`, `methods`, `watch`).
- No router, no UI libraries, no API calls.
- Filtering and sorting are handled in a single `computed` property — the source array is never mutated.
- Components communicate via **props down / events up**, with `v-model` used for the search, sort, and price controls.

### Component structure

```
src/
├── App.vue                  # State + computed filter/sort + localStorage
├── main.js
├── assets/
│   └── styles.css           # Design tokens & global styles
├── data/
│   └── properties.js        # Local listings array
└── components/
    ├── SiteHeader.vue       # Brand, tagline, live counts, skyline motif
    ├── ListingControls.vue  # Search + sort toggle + price slider
    ├── PropertyGrid.vue     # Animated grid + empty state
    └── PropertyCard.vue     # Single listing card (props in, fav event out)
```

## Getting started

You need [Node.js](https://nodejs.org/) 18+ installed.

```bash
# 1. Clone the repo
git clone https://github.com/<your-username>/property-mini-listings.git
cd property-mini-listings

# 2. Install dependencies
npm install

# 3. Start the dev server
npm run dev
```

Then open the local URL Vite prints (usually `http://localhost:5173`).

### Other scripts

```bash
npm run build     # Production build to /dist
npm run preview   # Preview the production build locally
```

## Notes

Prices are shown in ZAR per night. All data is illustrative and lives in `src/data/properties.js` — edit that file to change the listings.
