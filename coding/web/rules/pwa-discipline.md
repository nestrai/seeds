# PWA Discipline

Rules for building Progressive Web Apps that actually work offline, install
correctly, and do not lie to the user about their state. Most "PWAs" in the
wild are SPAs with a manifest file. This rule prevents that.

## Service Worker lifecycle -- know it cold

Service Workers have four lifecycle events. Confusing them produces silent
breakage. The agent must reason about these explicitly:

- `install` -- cache the app shell. Runs ONCE per SW version. Use
  `skipWaiting()` only when the new version is backwards-compatible with the
  open clients, otherwise wait.
- `activate` -- claim clients, delete stale caches. Use `clients.claim()`
  deliberately, not as a default.
- `fetch` -- intercept network. Default to `network-first` for HTML,
  `cache-first` for hashed static assets, `stale-while-revalidate` for data
  that can be slightly stale. Never `cache-only` for content that updates.
- `message` -- communicate with the open clients. Use for "new version ready,
  reload?" prompts.

Do NOT register a Service Worker without thinking about the update path.
Stranded users on cached old versions is the most common PWA failure.

## Storage -- IndexedDB is the answer

For app data that must persist:
- `IndexedDB` -- structured data, transactional, async. Use `idb` (Jake
  Archibald's wrapper) if the raw API is too verbose, otherwise vanilla.
- `localStorage` -- only for tiny synchronous flags (theme, last-route).
  Synchronous, 5MB cap, string-only. Not for app state.
- `sessionStorage` -- almost never the right answer in a PWA.
- `Cache Storage` -- for HTTP responses (assets), not for app data.

Request `navigator.storage.persist()` early so the browser does not evict
data under disk pressure. Show the persistence status to the user if it
matters (it does for any data that costs work to recreate).

## Web App Manifest -- not optional, not decoration

Manifest must include: `name`, `short_name`, `start_url`, `display`,
`background_color`, `theme_color`, `icons` (192px and 512px minimum, plus
maskable variants), `id` (stable across renames), `scope`.

`display: standalone` for app-like, `minimal-ui` for browser chrome retained.
Never `browser` -- that defeats the point.

## Offline-first means data-first

If the app needs the network to display the user's own data, it is not
offline-first. Local data is the source of truth. Sync is an enhancement.

Order of operations when the user creates/edits data:
1. Write to IndexedDB synchronously (await the transaction).
2. Update the UI from the IndexedDB state.
3. Optionally, queue a sync to a remote backend.

Never block UI on network. Never lose user input on a closed tab.

## Export and import

User data must be portable. Provide:
- Export: download a JSON or CSV snapshot of the user's entire dataset.
  Filename includes ISO date. No surprise data omissions.
- Import: accept the export format back. Validate. Show a diff or summary
  before overwriting.

This is the user's escape hatch. It also doubles as the backup story for
apps without a backend.

## Anti-patterns

- Service Worker that caches everything and never updates. Users stranded
  on broken versions.
- IndexedDB writes that are not awaited. Race conditions on tab close.
- `localStorage` for anything bigger than a flag. Synchronous blocking.
- `Notification.requestPermission()` on page load before the user has done
  anything. Triggers prompt fatigue, browsers may auto-deny.
- Adding a `manifest.json` and calling the app a "PWA" without a Service
  Worker, without offline behaviour, without a tested install flow.
- Using `online`/`offline` events as the source of truth. They lie -- the
  browser may report online while the actual network is captive-portal'd.
  Test reachability against your own endpoint when it matters.

## Verification

Before declaring a PWA feature done:
1. Run Lighthouse PWA audit -- score must be green on installability and
   PWA optimization.
2. Test the install flow on a real device or in Chrome DevTools "Install"
   simulation.
3. Test offline: load the app, set DevTools to "Offline", reload. The app
   must come up with the user's last-known data.
4. Test update flow: deploy a new SW version, observe how an open client
   transitions. Stranded clients are a bug.
5. Test storage eviction: in DevTools, "Clear storage", reload. The app
   must not crash, must recover gracefully (re-onboarding flow).
