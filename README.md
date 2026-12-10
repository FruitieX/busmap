# <img src="public/icon.png" alt="icon" width="48" height="48" style="display: inline;vertical-align: middle; margin-right: 4px; margin-bottom: 6px;"> busmap

Real-time public transport vehicle tracker. Track buses, trams, metros, trains, and ferries live on the map.

**Live:** https://busmap.fruitiex.org

![Screenshot](screenshot.png)

Vehicle positions come straight from HSL's public MQTT feed; routes, stops and
departures from the Digitransit GraphQL API. Saved routes load when the app
opens, nearby mode shows every vehicle around you, and the app installs as a
PWA.

## Setup

### Prerequisites

1. Register for a Digitransit API key at https://portal-api.digitransit.fi/
2. Node.js 26

### Development

```bash
# Install dependencies
npm install

# Create .env file with your API key
cp .env.example .env
# Edit .env and add your VITE_DIGITRANSIT_API_KEY

# Start development server
npm run dev
```

### Production Build

```bash
npm run build
npm run preview
```

### Tests and deployment

`npm run ci:build` lints, typechecks and builds; `npm test` runs the unit and
Playwright browser tests (see [tests/README.md](tests/README.md)). The
`Dockerfile` builds an nginx image serving the production bundle; CI publishes
it on pushes to `master`.

## Technology Stack

- **Frontend:** React 19, TypeScript
- **Build:** Vite
- **Maps:** MapLibre GL JS + react-map-gl
- **Styling:** Tailwind CSS
- **State:** Zustand
- **Data fetching:** TanStack React Query
- **Animations:** Motion
- **Real-time:** MQTT.js (HSL HFP feed)
- **API:** Digitransit GraphQL API
- **PWA:** Workbox via vite-plugin-pwa

## API Notes

- **MQTT feed (mqtt.hsl.fi):** Free, no authentication required. Provides real-time vehicle positions.
- **Digitransit Routing API:** Requires registration and API key. Used for route list and polylines.

## License

MIT
