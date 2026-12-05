# SONORA — v0.2.0

A responsive music-discovery web app starter.

## Features
- Premium dark responsive interface for desktop and mobile
- Home page with mood collections and genre shortcuts
- Search songs using the public iTunes Search API
- Track, artist, album and artwork metadata
- Preview playback when a preview URL is supplied by the catalog
- Queue, previous/next, shuffle, repeat and volume controls
- Liked tracks saved in localStorage
- Basic artist and album detail views

## Run
Requires Node.js 20.19+ or 22.12+.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (normally http://localhost:5173).

## Build
```bash
npm run build
```

## Important audio limitation
The iTunes Search API is used here for catalog metadata and short preview clips where available. It does not provide complete Spotify-like full-track streaming. This project does not bypass provider restrictions or extract protected streams. Full-track playback requires a source that explicitly provides streaming access.

## Next technical milestones
- Provider adapter layer for multiple catalog sources
- Add Audius integration after checking current API documentation and terms
- Backend + account sync
- PWA installation support
- Tests, accessibility and robust playback state
