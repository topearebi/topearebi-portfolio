---
layout: post
type: project
title: "Hub: A Local-First Launchpad Built Under Spec & Audit"
description: "Case study: specifying a zero-telemetry, local-first launchpad for AI coding agents, auditing the first build into 60 gaps, and running an 11-phase production-readiness programme."
order: 1
live_url: "https://topearebi.github.io/hub/"
badge: "PRD · 60-Gap Audit · 333 Tests"
date: 2026-12-06 09:00:00 -0000
categories: [ai-product, product-management, pwa]
---

 * **Role:** Product Owner — authored the PRD, design system, data schemas, and agent rulebook; audited the initial build and ran the 11-phase gap-closure programme.
 * **Timeline:** 31 October – 9 November 2026 (43 commits)
 * **Status:** Live at [topearebi.github.io/hub](https://topearebi.github.io/hub/) · in daily use
 * **Stack:** Vite, strict TypeScript, no UI framework, IndexedDB, Vitest, GitHub Actions & Pages

## At a glance

 * **Problem:** Daily links, transient tasks, and scratch notes fragment across browsers and devices—and built-in browser sync locks your data into one vendor's cloud.
 * **Solution:** A zero-telemetry, offline-first launchpad that syncs through a GitHub repository you own.
 * **Execution:** Wrote the product spec and agent rulebook first, shipped the initial build in a day, then audited it against the spec—closing 60 production gaps across 11 phases.
 * **Core lesson:** AI agents make the first build fast. Most of the real product work is the specification before it and the audit after it.

| Tests (before → after) | Production audit | Lighthouse (PWA / A11y / Perf) | Accessibility violations |
| --- | --- | --- | --- |
| 173 → 333 | 60 gaps · 11 phases | 100 / 97 / 99 | 0 across 11 surfaces |

<figure><img src="/assets/images/hub/desktop.png" alt="Hub on desktop with the tasks drawer pinned beside the bookmark cards. Sample content." loading="lazy"><figcaption>Hub on desktop with the tasks drawer pinned beside the bookmark cards. Sample content.</figcaption></figure>

<figure class="figure-narrow"><img src="/assets/images/hub/home.png" alt="Hub on a phone: search, bookmark cards and the bottom navigation for Tasks, Bookmarks and Notes. Sample content." loading="lazy"><figcaption>Hub on a phone: search, bookmark cards and the bottom navigation for Tasks, Bookmarks and Notes. Sample content.</figcaption></figure>

## The problem

Multi-device, multi-browser work splits daily context across tabs, bookmarks, and note apps. Native browser sync solves portability only by locking you into Google, Apple, or Mozilla. I wanted one fast home screen holding quick-launch links, daily tasks, and a plain scratchpad—working offline on a phone, portable to any browser, and backed by storage I own.

## Key product decisions & trade-offs

 * **Made "zero telemetry" testable.** Hub makes no external network calls except same-origin assets and, when sync is enabled, GitHub's API. In Phase 9, I cut the IP/location weather lookup because it violated that promise.
 * **Enforced a 60 kB gzip budget (no UI framework).** A hard rule in the agent rulebook kept the bundle lean—finishing at 51.58 kB after all 11 phases (up from 32.13 kB).
 * **Custom caching over third-party bloat.** Replaced a popular PWA caching library with a small custom build plugin for zero added dependencies and full cache-version control.
 * **Explicit security boundaries.** The GitHub sync token is stored under a non-extractable browser key, with documented limits: it does not defend against code running inside the page or full browser-profile theft.
 * **Reversible actions by default.** Profile and item deletions use soft deletes with Undo and a 30-day recovery window.
 * **No silent seeding.** Sample links live in an optional, clearly labelled category; deleting the category removes them cleanly.

## Spec-first delivery with AI agents

I treated AI coding agents like an engineering squad that needed clear specifications and hard acceptance gates:

 * **Product & technical specs upfront:** A 539-line PRD (problem, scope, verification matrix, release criteria), a v2.0 design system (tokens, responsive tiers, touch targets), IndexedDB/sync schemas, and an agent rulebook (forbidden patterns, code map, Definition of Done).
 * **Audit-driven gap closure:** After the first five phases shipped on 31 October, I audited the live app against the spec. That produced 60 concrete gaps (G-01 to G-60) across UX, responsiveness, accessibility, PWA behaviour, and sync edge cases—each mapped to a phase and verification gate.
 * **Evidence over claims:** Every phase closed only with recorded test counts, bundle size, Lighthouse runs, and fault-injection sync checks.

## What shipped

 * Fuzzy search with switchable engines and a logo picker.
 * Customisable, draggable bookmark cards with mirror URLs and automatic fallback.
 * Tasks drawer (subtasks, dates, recurrence) and notes drawer modelled on Google Tasks and Keep.
 * Multi-profile support with automatic schema migration.
 * Deterministic GitHub-backed sync with hardened conflict handling.
 * Installable PWA with share target, app shortcuts, badges, optional app lock, and WCAG 2.2 AA / RTL support.

## Quality & evidence

| Measure | Initial build (4 Nov) | After Phase 11 |
| --- | --- | --- |
| Tests / test files | 173 / 20 | 333 / 39 |
| Gzip bundle | 32.13 kB | 51.58 kB (60 kB budget) |
| Lighthouse (PWA / A11y / Mobile Perf) | Not measured | 100 / 97 / 99 |
| Serious or critical axe violations | Not measured | 0 across 11 surfaces |
| Colour-contrast pairs passing | Not measured | 104 / 104 |

CI runs type-checking, linting, tests, and a production build on every change. Automated Lighthouse and axe runs use local headless mobile emulation; full assistive-technology testing on physical devices remains a separate gate.

## Limits & next steps

 * **Automated accessibility only:** Passing axe and contrast gates does not replace testing with real screen-reader users.
 * **Next in the backlog:** Fixing search so it reuses the current tab instead of spawning extra tabs, adding search history, and adding mobile quick-action widgets.

## Links

 * Live app: [topearebi.github.io/hub](https://topearebi.github.io/hub/)
 * Related: [Readover](/projects/readover/), [Reflex](/projects/reflex/), [Rally](/projects/rally/)
