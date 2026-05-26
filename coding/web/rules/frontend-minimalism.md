# Frontend Minimalism

The 2026 default web stack is a six-layer cake of frameworks, meta-frameworks,
CSS-in-JS, component libraries, and build tooling. For most projects -- and
especially for small tradesman tools, internal utilities, and local-first
PWAs -- this is wrong by an order of magnitude. This rule sets the defaults
the other direction.

## Default to less

Start every web project with this stack:
- HTML, plain CSS, plain JavaScript (ES2022+)
- No bundler unless build-time concerns (TypeScript, minification, asset
  hashing) genuinely apply. Then: Vite. Not webpack. Not Next.js.
- No framework. The Web platform in 2026 has `<template>`, custom elements,
  shadow DOM, `addEventListener`, `fetch`, `URLPattern`, View Transitions,
  Popover API, `<dialog>`. Most app UIs do not need React.

A framework is justified ONLY when the project demonstrates ONE of:
- Genuine UI complexity (50+ stateful components, complex data flow).
- Team conventions that require it (existing React shop, hiring pipeline).
- Specific feature need (SSR for SEO, RSC for data colocation -- and even
  then, question whether the project actually needs that).

"Easier to find React developers" is not a justification for a 2000-line
internal tool. Plain JS is easier still and produces a smaller, faster,
longer-lived artifact.

## CSS

- Plain CSS with custom properties (variables), `@layer`, `:has()`,
  container queries, `oklch()` colors. The platform is the design system.
- One stylesheet, or split by feature with `@import`. No CSS-in-JS. No
  styled-components.
- TailwindCSS only when the team is already on it. Do not introduce
  Tailwind into a new project just because "everyone uses it". A
  semantic-class CSS file is shorter, more readable, and ages better than
  `class="flex items-center gap-2 px-4 py-2 rounded-md bg-blue-500 ..."`.
- No `shadcn/ui`, no `daisyui`, no Material UI, no Chakra. Build the
  three components you actually need from `<button>`, `<dialog>`, and
  `<details>`.

## JavaScript

- ES modules in the browser. No bundler needed for development.
- TypeScript only when the project is big enough to benefit (>1000 LOC
  application code OR a public API surface). For a single-page tool with
  three forms: JSDoc types in plain JS is enough.
- No state-management libraries. Plain objects + event targets + the URL.
  `URLSearchParams` is a router. `history.pushState` is navigation.
- No lodash, no date-fns unless the project genuinely needs them. The
  platform has `Intl.DateTimeFormat`, `Array.prototype.groupBy`,
  `Object.groupBy`, `structuredClone`. Use them.

## Build tooling

- Vite is the default when a build is needed (TypeScript, JSX,
  asset-hashing for cache-busting, code-splitting). Configure minimally.
- Parcel is acceptable for zero-config single-page setups.
- No webpack, no Next.js, no Remix, no Astro unless the project genuinely
  needs SSR or static-site generation. A local-first PWA does not.

## Hosting

- Static hosting. nginx, Caddy, GitHub Pages, S3+CloudFront, or in this
  ecosystem: k3s with an nginx ingress. The app is a folder of static
  files. There is no backend to deploy.
- No Vercel/Netlify lock-in unless the team has chosen that. Static
  files run anywhere.

## When you DO reach for a framework

If the project requires it, the order of preference is:
1. Plain Web Components -- when interop matters (multiple consumers).
2. Lit -- when you need reactive Web Components with less ceremony.
3. Svelte / SolidJS -- when you need a real framework but want small
   output and explicit reactivity.
4. Vue -- when the team knows Vue and the project is medium-sized.
5. React -- when the team is already on React and switching costs are
   real. Otherwise the bundle is bigger than the app.

Never default to React. Justify it.

## Verification

For every new dependency:
- Why this dependency, not the platform?
- What is the bundle-size cost?
- What is the maintenance horizon (last release, GitHub activity,
  alternatives)?
- If you cannot answer all three in two sentences, do not add it.
