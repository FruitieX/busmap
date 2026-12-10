# CI and deployment checks

The `Checks` GitHub Actions job runs on every PR (including Renovate and forks)
and every branch push. It installs the lockfile with `npm ci`, lints and
typechecks the application and tests, builds the production bundle, validates
the MapLibre worker asset, then runs the suite below. No production secrets are
needed: CI builds with a dummy API key and tests intercept transit requests.

## Coverage

- Unit regressions: exact trip/date/direction matching, fresh stationary vehicles,
  canceled/stale vehicles, avoiding double delay, braking distance, and rejection
  of out-of-order vehicle messages.
- Desktop and mobile Chromium: production startup and worker loading; tap,
  keyboard and drag sheet controls; real MQTT decoding and numeric stop IDs;
  vehicle → stop → vehicle navigation; relative departure labels and unavailable
  vehicles; search and saved-route/theme persistence; retired saved routes not
  blocking other route lines; cached timetable failures;
  service-worker activation and offline app-shell reload.
- Location and compact details: nearest-stop departure previews and return navigation,
  permission-denied fallback, nearest upcoming trip stop, expandable trip/route
  information, and 320px layouts in light/dark mode. Screenshots are saved in
  the test output for visual inspection (not pixel-baseline comparisons).

Tests exercise the compiled app through its UI. HTTP and MQTT WebSocket fixtures
provide controlled data with departures relative to the test clock. The clock
starts at real time to stay aligned with MQTT's timer worker. Map styles
use a minimal local fixture, while the real MapLibre renderer and emitted worker
still run. This catches integration regressions without depending on HSL, CARTO,
credentials, or vehicles happening to be on the road. It does not validate live
provider availability, real map tiles, or upstream schema changes.

## Running locally

```sh
npm ci
npx playwright install --with-deps chromium
npm run ci:build
npm test
```

The build needs `VITE_DIGITRANSIT_API_KEY` in `.env`, or a dummy value for an
isolated test build. Never deploy a build made with a dummy key. Tests use the
same `dist` output that will be deployed, and Playwright starts/stops the preview
server itself on port 4173. `npm run test:unit` and `npm run test:e2e` select subsets.
On NixOS, set `SMOKE_CHROMIUM_PATH` to a working system Chromium executable.

Failures retain screenshots and traces in `test-results/` and an HTML report in
`playwright-report/`. GitHub uploads them for 14 days. Open a report with
`npx playwright show-report`. Retries are disabled, so flaky failures cannot turn
into a green build by retrying. Tests marked `.only` fail in CI.

## Deployment

On `master`, after the checks pass, the `Container image` job builds the nginx
image with the real Digitransit key, smoke-tests it, pushes it and asks the
homelab repository to roll it out. Pull requests build and smoke-test the image
without publishing it. `busmap.netlify.app` only redirects to
busmap.fruitiex.org (`netlify.toml`).

Renovate's platform automerge is disabled so Renovate itself waits for successful
checks before merging. `ignoreTests` is explicitly false. For protection against
manual merges as well, configure a GitHub branch rule/ruleset for `master` requiring
the **Checks** status and an up-to-date branch. Repository files cannot enable
GitHub branch protection; that setting requires repository-admin access.

Sources: [Playwright CI](https://playwright.dev/docs/ci),
[Renovate automerge](https://docs.renovatebot.com/key-concepts/automerge/).
