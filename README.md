# AnimeList — Debounced Anime Search

An earlier **React frontend learning project** that searches anime through the Jikan API. It demonstrates controlled input, API requests, loading feedback, and rendering result cards.

## Features

- Search input debounced by **1 second** using `use-debounce`.
- Requests triggered when the debounced query changes.
- Loading feedback while fetching data.
- Result cards showing an image, title, and synopsis.

## Stack

React 17 · JavaScript · Create React App · CSS · use-debounce · Jikan API

## Run locally

Use Node.js compatible with the pinned React Scripts 4 dependency and Yarn Classic, matching the repository's existing `yarn.lock`.

```bash
yarn install --frozen-lockfile
yarn start
```

Open `http://localhost:3000`.

Other existing commands:

```bash
yarn test
yarn build
```

## Implementation

Search and rendering are implemented in [`src/App.js`](src/App.js), with styling in `src/App.css`.

The source uses the historical **Jikan v3** endpoint (`/v3/search/anime`) and its `results` response shape. Treat this as a source-code showcase: current API compatibility must be addressed before presenting it as a working live demo. The application and its tests were not rerun during this documentation update.
