---
title: Webovio Frontend Implementation Plan
description: Step-by-step plan to build a Next.js + TypeScript + Tailwind frontend for the Webovio creative-agency website from the Figma design.
author: GitHub Copilot
ms.date: 2026-05-23
ms.topic: overview
keywords:
  - nextjs
  - typescript
  - tailwindcss
  - figma
  - accessibility
estimated_reading_time: 12
---

## Overview

This plan turns the `Webovio (Copy).fig` design into a static, fully-rendered TypeScript website. Every screen will be implemented, content will be mocked, and the codebase will be ready to swap mocks for a real backend later.

> [!IMPORTANT]
> I cannot read the `.fig` binary directly. Phase 1 depends on you exporting frames from Figma into the repo. The rest of the phases assume those exports exist.

### Decisions locked in from our Q&A

| Area              | Choice                                                                |
|-------------------|-----------------------------------------------------------------------|
| Framework         | Next.js (App Router) + TypeScript                                     |
| Styling           | Tailwind CSS (with shadcn/ui primitives, see Phase 4 for rationale)   |
| Scope             | Static UI, every screen rendered, mocked data only                    |
| Client state      | Zustand                                                               |
| Server-ish state  | TanStack Query against mocked async fetchers                          |
| Forms             | React Hook Form + Zod                                                 |
| Auth              | Mocked end-to-end flow (login, register, forgot password, logout)     |
| Theming           | Light + dark via `next-themes` and CSS variables                      |
| Unit/component    | Vitest + React Testing Library + MSW                                  |
| E2E               | Playwright, Edge channel only                                         |
| CI                | GitHub Actions (lint, typecheck, test, build, e2e smoke)              |
| Deployment        | Multi-stage Dockerfile against Next.js standalone output              |
| Accessibility     | WCAG 2.1 AA, verified with axe + Lighthouse in CI                     |
| Target browser    | Microsoft Edge (Chromium) only                                        |

### My reasoning on a few non-obvious choices

1. shadcn/ui on top of Tailwind. The accessibility bar is WCAG 2.1 AA. Hand-rolling accessible menus, dialogs, tabs, and comboboxes is the highest-risk part of that bar. shadcn/ui ships unstyled, copy-into-your-repo components backed by Radix primitives with keyboard and ARIA already correct. You still own the code and the styling stays pure Tailwind.
2. Zustand plus TanStack Query, not one or the other. Zustand handles ephemeral UI state (theme, nav open, mocked session). TanStack Query handles data that *will eventually* come from an API; pointing it at mocked async fetchers today means flipping a base URL flips you to a real backend tomorrow with zero refactors in components.
3. MSW for tests, plain mock modules for app runtime. App code reads from a thin `src/lib/api` layer that resolves promises from `src/mocks`. In tests, MSW intercepts the same calls so the test surface matches what the real network swap will look like.
4. Edge-only target unlocks modern CSS. Container queries, `:has()`, view transitions, `subgrid`, and similar are all safe. I will use them where the design benefits.

## Phases

### Phase 1: Design extraction and inventory

Goal: convert the binary Figma file into something I can implement against.

Inputs you provide (drop into `design/` at the repo root):

1. One PNG per frame at 2x scale, named `01-home.png`, `02-about.png`, etc.
2. One SVG export per icon and per illustrative vector.
3. The Figma color, type, and effect styles, either as a screenshot of the Styles panel or copy-pasted into `design/tokens.md`.
4. A short note per screen describing intent (one sentence is fine).

What I will produce in Phase 1:

1. `design/INVENTORY.md` listing every screen, its route, its purpose, and the components it contains.
2. `design/components.md` cataloguing shared components (header, footer, hero variants, card variants, CTA, forms, testimonial, stat block, gallery, etc.).
3. `design/tokens.json` capturing colors, typography ramp, spacing scale, radii, shadows, motion durations.
4. `design/a11y-notes.md` flagging per-screen accessibility risks (contrast, focus order, motion).

Exit criteria: every Figma frame has a row in `INVENTORY.md` and a planned route.

### Phase 2: Project scaffolding

Goal: a runnable Next.js workspace with the toolchain wired up and nothing else.

Steps:

1. Initialize with `pnpm create next-app@latest` choosing TypeScript, App Router, Tailwind, ESLint, `src/` directory, import alias `@/*`, Turbopack dev.
2. Add Prettier + `eslint-config-prettier` + `prettier-plugin-tailwindcss`.
3. Add Husky + lint-staged for pre-commit lint and format.
4. Create the folder layout below.
5. Commit a green baseline (`pnpm lint && pnpm typecheck && pnpm build` passing).

Folder layout:

```text
design/                  exports and notes from Figma
public/                  static assets served as-is
src/
  app/                   App Router routes, layouts, route groups
    (marketing)/         public marketing pages
    (auth)/              login, register, forgot-password
    (dashboard)/         post-login area if the design has one
    api/                 route handlers (only if needed for mocks)
  components/
    ui/                  primitives (Button, Input, Dialog, etc.)
    layout/              Header, Footer, Container, Section
    sections/            page-specific composite blocks
  features/              feature-scoped logic (auth, contact, etc.)
  hooks/
  lib/                   api client, fetchers, utils
  mocks/                 mocked data and async resolvers
  stores/                Zustand stores
  styles/                globals.css, tokens
  types/
tests/                   Vitest unit and component tests
e2e/                     Playwright specs
.github/workflows/       CI
```

Exit criteria: `pnpm dev` serves an empty styled page; lint, typecheck, and build all pass.

### Phase 3: Design tokens and theming

Goal: every visual decision in the design is reachable through a token, not a magic value.

Steps:

1. Translate `design/tokens.json` into:
   * CSS variables in `src/styles/globals.css` for both `:root` and `[data-theme="dark"]`.
   * A `tailwind.config.ts` that maps `colors`, `fontFamily`, `fontSize`, `spacing`, `borderRadius`, `boxShadow`, and `transitionTimingFunction` to those variables.
2. Add `next/font` for the Figma typefaces, self-hosted, with `display: swap` and preloads.
3. Add `next-themes` with a `ThemeProvider` in the root layout, default to system, expose a toggle later in the header.
4. Add base styles for focus-visible rings, `:focus-within` patterns, and `prefers-reduced-motion`.
5. Verify contrast ratios for every token pair used as foreground on background, recording results in `design/a11y-notes.md`.

Exit criteria: a `/_dev/tokens` route renders every token with its name and value, in both light and dark.

### Phase 4: Core layout and UI primitives

Goal: a small, accessible kit that every page composes from.

Steps:

1. Install shadcn/ui CLI and add only the primitives the design actually uses (likely Button, Input, Textarea, Label, Select, Checkbox, Radio, Dialog, Sheet, DropdownMenu, NavigationMenu, Tabs, Accordion, Tooltip, Toast). Restyle each to Webovio tokens.
2. Build `layout/Header` with desktop nav, mobile sheet menu, theme toggle, and skip link.
3. Build `layout/Footer` and shared `Container` / `Section` wrappers.
4. Add `app/loading.tsx`, `app/error.tsx`, `app/not-found.tsx` at appropriate levels.
5. Add a small Storybook-free "kit" page at `/_dev/kit` rendering every primitive in default, hover, focus, disabled, and error states for visual regression.

Exit criteria: every primitive passes keyboard-only navigation and an axe scan with zero serious violations.

### Phase 5: Data, state, forms, and mocked auth

Goal: the plumbing every page needs, before any page is built.

Steps:

1. `src/lib/api/client.ts` exposes typed functions (`getProjects`, `getServices`, `submitContact`, etc.) that internally call resolvers in `src/mocks/`.
2. Wrap the app in `QueryClientProvider`. Standardize on suspense queries where it fits the design.
3. Create Zod schemas in `src/lib/schemas/` for every form in the design (contact, newsletter, login, register, forgot-password).
4. Create RHF resolvers and a shared `<Form>` wrapper that surfaces errors accessibly (`aria-invalid`, `aria-describedby`, focus on first error).
5. Auth flow:
   * `useAuthStore` (Zustand) holds the mocked session.
   * `(auth)/login`, `(auth)/register`, `(auth)/forgot-password` pages.
   * `requireAuth` server-side helper that redirects unauthenticated visitors away from protected routes.
   * `signIn`, `signOut`, `signUp` actions backed by `src/mocks/auth.ts` with simulated latency and a couple of seeded accounts.

Exit criteria: you can sign in with a seeded account, see protected routes, sign out, and have the session persist across reloads via `localStorage` (zustand persist middleware).

### Phase 6: Page implementation

Goal: every Figma frame rendered, content mocked, sections composed from primitives.

Working unit: one page per branch and PR. For each page I will:

1. Build composite section components under `components/sections/<page>/`.
2. Wire mocked data through TanStack Query.
3. Add semantic landmarks (`header`, `nav`, `main`, `footer`, `section` with `aria-labelledby`).
4. Use `next/image` for all raster assets, with explicit width and height plus meaningful `alt` text.
5. Write a Vitest + RTL test for component-level behaviour (one form, one interactive block per page).
6. Write a Playwright spec that visits the page, runs an axe scan, and asserts the primary call to action exists and is reachable by keyboard.

Anticipated pages (final list comes from Phase 1):

* Home
* About
* Services (index plus per-service detail)
* Work or Portfolio (index plus per-case-study detail)
* Blog (index plus per-post)
* Pricing
* Careers (index plus per-role)
* Contact
* Auth pages (login, register, forgot password)
* Legal pages (privacy, terms, cookies)
* 404 and 500
* Dashboard pages (only if present in the Figma)

Exit criteria: every row of `design/INVENTORY.md` is checked off; visiting each route renders without console errors; each page passes its axe scan.

### Phase 7: Accessibility hardening (WCAG 2.1 AA)

Steps:

1. Add `@axe-core/playwright` and run it on every page in the E2E suite. Fail the build on serious or critical violations.
2. Manual keyboard-only sweep: tab order, focus traps in dialogs, escape closes overlays, focus restoration on close.
3. Screen-reader smoke test with Narrator on Edge: landmarks announced, headings hierarchical, form errors associated, link purpose clear.
4. Color contrast: re-verify every token pair after final palette tweaks.
5. Motion: respect `prefers-reduced-motion` for every animation; ensure no parallax or auto-playing media without controls.
6. Lighthouse accessibility score gate at 95 minimum in CI.

Exit criteria: zero serious/critical axe violations across all routes; Lighthouse a11y at or above 95 for every page.

### Phase 8: Testing

Steps:

1. Vitest with the `jsdom` environment, `@testing-library/react`, `@testing-library/user-event`, and `@testing-library/jest-dom`.
2. MSW configured for tests so component tests exercise the same `src/lib/api` surface.
3. Coverage thresholds: 80 percent for `lib/`, `stores/`, `features/`. UI components are covered via component tests where behaviour exists, not for snapshot's sake.
4. Playwright config locked to `channel: 'msedge'`. Three projects: `desktop-edge`, `tablet-edge`, `mobile-edge`. One smoke spec per route plus deeper specs for auth and contact.
5. `pnpm test`, `pnpm test:e2e`, `pnpm test:a11y` scripts.

Exit criteria: all three test suites green locally and in CI.

### Phase 9: CI

Single workflow `.github/workflows/ci.yml` triggered on push and PR. Jobs:

1. `setup`: checkout, setup-node with pnpm cache, install.
2. `quality`: lint, typecheck, format check.
3. `unit`: Vitest with coverage upload.
4. `build`: `next build` with standalone output, upload build artifact.
5. `e2e`: download artifact, `pnpm exec playwright install msedge`, run smoke + a11y suite, upload HTML report on failure.
6. Optional: Lighthouse CI job that runs against the built app and asserts thresholds.

Concurrency group cancels in-progress runs on the same ref to save minutes.

Exit criteria: green main on first push; PRs gated by all jobs.

### Phase 10: Docker and deployment config

Steps:

1. Enable `output: 'standalone'` in `next.config.mjs`.
2. Multi-stage `Dockerfile`: `deps` (install only), `builder` (build), `runner` (non-root, copies `.next/standalone`, `.next/static`, `public`). Base image `node:22-alpine`.
3. `.dockerignore` to exclude `node_modules`, `.next`, `design/`, tests, and `.git`.
4. `docker-compose.yml` for local parity: app service on port 3000 with bind-mounted source for dev, plus a separate production-build target.
5. Document the deploy contract in `README.md`: required env vars (none today; placeholder for the future API base URL), expected port, health path.

Exit criteria: `docker build` produces an image under 200 MB that serves the site on port 3000.

### Phase 11: Documentation handover

Steps:

1. `README.md`: setup, scripts, structure, accessibility statement, how to swap mocks for a real API.
2. `CONTRIBUTING.md`: branch naming, commit style, PR checklist (lint, typecheck, tests, a11y).
3. `docs/architecture.md`: data flow diagram, state ownership, theming model.
4. `docs/accessibility.md`: conformance statement and known limitations.

Exit criteria: a new contributor can clone, install, run, and ship a page change without asking questions.

## Risks and open questions

1. The Figma may contain screens that imply a backend (search, filtering, authenticated dashboards, file upload). Static mocks can fake them, but UX decisions like pagination versus infinite scroll need confirmation from the design once I see the frames.
2. "Mocked authentication" means the session lives in `localStorage` and anyone with devtools can flip it. That is fine for a UI-only delivery but must not be confused with real security.
3. Edge-only browser support is unusual for a public marketing site. If the agency's clients use Chrome, Safari, or Firefox, the design will still mostly work because Edge is Chromium, but I will not test on those browsers under this scope. Confirm whether you want me to add them to the Playwright matrix later.
4. The Figma file name suggests this is a copy of a template. If any frames are unmodified template stock, flag them in `design/INVENTORY.md` so we do not ship template placeholder content.
5. Final type and color tokens depend on Phase 1 exports; the plan assumes the Figma has documented styles. If it does not, Phase 3 grows by the time it takes to back-derive tokens from screenshots.

## What I need from you to start Phase 1

1. Open the Figma file and export every frame as PNG at 2x into `design/`.
2. Export icons and vector illustrations as SVG into `design/icons/` and `design/illustrations/`.
3. Paste the contents of the Figma Styles panel (colors, text styles, effects) into `design/tokens.md`, or screenshot it.
4. Confirm or correct the page list in Phase 6.
5. Confirm the Edge-only test matrix from Phase 8.

Once those land, I will produce `design/INVENTORY.md`, `design/components.md`, and `design/tokens.json`, and then move on to Phase 2.
