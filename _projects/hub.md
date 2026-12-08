---
layout: post
type: project
title: "Hub: Specifying a Local-First Launchpad for AI Coding Agents"
description: "Case study: how I wrote a PRD, design system and rulebook for AI coding agents, ran a 60-gap production-readiness programme, and measured the result with tests, Lighthouse and accessibility audits."
order: 1
live_url: "https://topearebi.github.io/hub/"
badge: "PRD · 60-Gap Audit · 333 Tests"
date: 2026-12-06 09:00:00 -0000
categories: [ai-product, product-management, pwa]
---

 * **Project Type:** Self-initiated product, specified for AI coding agents to build
 * **My Role:** Product owner. I wrote the PRD, approved the design system and data schemas, set the rules agents worked under, ran an audit of the first build and decided which gaps to fix and in what order.
 * **Timeline:** 31 October to 9 November 2026 (43 commits)
 * **Status:** Live at [topearebi.github.io/hub](https://topearebi.github.io/hub/); in daily use
 * **Stack:** Vite, strict TypeScript, no UI framework, IndexedDB, Vitest, GitHub Actions and Pages

## At a glance

 * **Problem:** My links, daily tasks and scratch notes were fragmented across browsers and devices, and browser sync ties you to one vendor and an opaque cloud.
 * **What I did:** Specified, for AI coding agents to build, a zero-telemetry, local-first launchpad that syncs through a GitHub repository the user owns. The first five build phases were committed in a day. I then audited the result, listed 60 gaps against the spec and ran an 11-phase programme to close them.
 * **Result:** Tests grew from 173 to 333, accessibility and performance passed Lighthouse (97 and 99), the PWA score was 100, and the zero-telemetry promise became testable.
 * **Lesson:** Agents are fast at the first build. Most of the product work is the spec before it and the audit after it.

| Tests, before to after | Gap list | Lighthouse (PWA / accessibility / performance) | Serious accessibility violations |
| --- | --- | --- | --- |
| 173 to 333 | 60 gaps, 11 phases | 100 / 97 / 99 | 0 across 11 surfaces |

<figure><img src="/assets/images/hub/desktop.png" alt="Hub on desktop with the tasks drawer pinned beside the bookmark cards. Sample content." loading="lazy"><figcaption>Hub on desktop with the tasks drawer pinned beside the bookmark cards. Sample content.</figcaption></figure>

<figure class="figure-narrow"><img src="/assets/images/hub/home.png" alt="Hub on a phone: search, bookmark cards and the bottom navigation for Tasks, Bookmarks and Notes. Sample content." loading="lazy"><figcaption>Hub on a phone: search, bookmark cards and the bottom navigation for Tasks, Bookmarks and Notes. Sample content.</figcaption></figure>

## The problem

The product's problem statement is about fragmentation: multi-device, multi-browser work splits daily context across places, and the browser's own sync locks it into Google, Apple or Mozilla. I wanted one home screen holding quick-launch links, transient daily tasks and a plain scratchpad, available offline on a phone and portable to any browser, with storage I own.

## The spec came first

I wrote the product documents for a reader that is an AI agent, not a person:

 * **PRD (v1.1.0, 539 lines):** problem, vision, scope, a verification matrix and release criteria, written for "autonomous AI coding agents".
 * **Design system (v2.0):** tokens, responsive tiers, touch rules and components.
 * **Data schemas:** entities, the IndexedDB layout, the sync payload and settings.
 * **Rulebook for agents:** a persona, "prime directives", a list of forbidden patterns, a map of the code and a Definition of Done.
 * **Spec checklist:** a template to fill in before any feature is built, so a requirement cannot be silently dropped or wrongly assumed.

A revision note in the PRD records two changes: Hub became mobile-first, and a location and weather lookup was removed.

## Decisions and trade-offs

 * **Make "zero telemetry" a testable promise.** The PRD says Hub makes no network requests except same-origin assets and, when sync is on, GitHub's API. I removed the IP, location and weather lookup in Phase 9 because it broke that promise.
 * **No UI framework.** A rule in the rulebook, to keep the bundle small. It stayed under a 60 kB gzip budget, at 51.58 kB after all 11 phases (from 32.13 kB).
 * **Build a small plugin instead of adding a dependency.** For offline caching I chose a short custom build plugin over a popular library: no added dependencies and full control of the cache version.
 * **Protect the sync token, and say what is not protected.** The GitHub token is stored under a non-extractable browser key. The documented limit: it does not stop code running inside the page, or someone who copies the whole browser profile.
 * **Soft deletes with a way back.** Deleting a profile is a soft delete with Undo and a 30-day recovery window; individually deleted items are recoverable too.
 * **Nothing seeded silently.** Sample data is an optional, clearly labelled "Sample links" category, and removing the category removes the samples.

## How I worked with AI agents

 * **Phase plans.** There are 15 plans, one per piece of work. The first five phases (foundation, launchpad, tasks and notes, sync, installable PWA) were committed in a day, on 31 October.
 * **Audit, then gap analysis.** After the first build, I audited it against my own spec. The analysis (current state, ideal state, gap) produced gaps G-01 to G-60 across visual design, responsiveness, touch, accessibility, UX, PWA capability and bugs. Each gap maps to a phase and a verification step.
 * **Evidence, not claims.** Each phase records its test count, bundle size and checks. The audit folders keep raw output: Lighthouse runs, a sync audit with fault-injection tests, and before-and-after bookmark work.
 * **What I owned.** The problem, the priorities, the spec, the rules and every accept or reject. The code arrived in large, phase-sized commits with evidence folders, a pattern consistent with agent-built work; the repository does not record which tool wrote each commit.

## What shipped

 * Search with fuzzy matching, a choice of engines and a logo picker.
 * Bookmark cards that can be customised, resized and dragged, with mirror URLs and automatic fallback.
 * A tasks drawer modelled on Google Tasks (subtasks, dates, recurrence) and a notes drawer modelled on Google Keep.
 * Several profiles, with a migration from the first data format.
 * Bring-your-own-storage sync through GitHub, merged deterministically, with conflict handling hardened in the final phase.
 * Installable PWA features: share target, app shortcuts, badges and an optional app lock.
 * Accessibility to WCAG 2.2 AA as the target, with right-to-left and translation support.

## Quality and evidence

| Measure | Before (4 Nov) | After (Phase 11) |
| --- | --- | --- |
| Tests / test files | 173 / 20 | 333 / 39 |
| Gzip bundle | 32.13 kB | 51.58 kB (budget 60 kB) |
| Lighthouse PWA | not yet measured | 100 |
| Lighthouse accessibility | not yet measured | 97 |
| Lighthouse performance (mobile) | not yet measured | 99 |
| Serious or critical axe violations | not yet measured | 0 across 11 component surfaces |
| Colour-contrast pairs passing | not yet measured | 104 of 104 |

The Lighthouse and axe numbers come from automated runs in a local headless browser with mobile emulation. The programme's own record notes that a full device and assistive-technology matrix is separate from those automated gates. The repository now holds 45 test files, and CI runs type-checking, linting, tests and a build on every change.

## Limits and next steps

 * **Automated, not human, accessibility testing.** The scores do not replace testing with real screen-reader users.
 * **No users beyond me.** I use Hub every day, and my sync commits to a private data repository continue. I have not tested it with anyone else.
 * **My own backlog:** searching from Hub opens a new tab and leaves a tab behind; there is no search history; and mobile needs quick actions and widgets. I would fix the search tab first, since search is the main action.

## Links

 * Live app: [topearebi.github.io/hub](https://topearebi.github.io/hub/)
 * Related: [Readover](/projects/readover/), [Reflex](/projects/reflex/), [Rally](/projects/rally/)
