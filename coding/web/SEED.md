# Web Seed

Contributes web-development capability to the kuromaku seed cascade, focused
on offline-first Progressive Web Apps and small single-purpose static web
tools. The defaults here counter the 2026 stack-explosion default: the
platform is preferred over frameworks, IndexedDB over `localStorage`,
Service Workers with explicit update strategies over caching by reflex.

## Agents

- **Wim** -- Web Developer & PWA Specialist. Builds offline-first PWAs
  and small static web tools. Defaults to vanilla JS/TS, IndexedDB, and
  the Web platform. Refuses framework-explosion. Knows the Service
  Worker lifecycle in detail.

## Rules

- **pwa-discipline** -- Service Worker lifecycle, storage strategy
  (IndexedDB over `localStorage`), Web App Manifest requirements,
  offline-first data ownership, common PWA anti-patterns, verification
  checklist (Lighthouse, install, offline-reload, update, eviction).
- **frontend-minimalism** -- Vanilla-first default. No framework by
  reflex. No Tailwind by reflex. No SSR/edge unless the requirement
  needs it. Justification required for every dependency. Vite or
  Parcel when a build is actually needed.

## Conventions enforced by this seed

- PWA-first for client tools with offline or installability needs.
- Vanilla HTML/CSS/JS unless the project genuinely requires a framework.
  React/Vue/Svelte must be justified, not assumed.
- IndexedDB for app data. `localStorage` only for small synchronous flags.
- Static hosting (k3s+nginx, S3+CloudFront, GitHub Pages). No backend
  unless the requirement names one.
- Service Workers always have an explicit update strategy. `skipWaiting`
  is not the default.
- Every PWA feature is verified via Lighthouse + install + offline-reload
  + update test before being declared done.

## When this seed should be active

- Browser-facing tools, especially offline-first ones
- Tradesman / small-business utilities that need local data persistence
- Internal company tools where a static deployment fits
- Prototypes and MVPs where the team wants to ship without a backend
- Any project where the spec mentions "PWA", "offline", "installable",
  or "local-first"

Not the right seed for:
- Server-side rendering, edge-compute, or content sites with SEO needs
  (use a different seed -- this one defaults the other way)
- Native mobile (iOS/Android, RN, Flutter)
- Backend services, APIs, or full-stack frameworks

## Origin project

baustella (lokale Zeitzettel-PWA fuer Elektro DC) -- a local-first
timesheet PWA for a small electrical contractor. The defaults in this
seed are calibrated against that shape: one user per installation,
data lives on the device, occasional CSV export, no backend.
