---
layout: post
type: project
title: "Readover: A Notes App Built for Re-Reading, Not Writing"
description: "Case study: how I took a note-resurfacing PWA through four versions, a post-mortem and a rewrite, directing AI tools with specs and audits, and decided not to add AI summaries."
order: 2
live_url: "https://readover.topearebi.com"
badge: "4 Versions · 14 Decisions"
date: 2026-12-06 09:00:00 -0000
categories: [ai-product, product-management, pwa]
---

 * **Project Type:** Self-initiated consumer product (installable web app)
 * **My Role:** Product owner and sole decision-maker. I wrote the requirements, directed AI coding tools, reviewed their output and chose what shipped.
 * **Timeline:** September to October 2026 (four versions in about five weeks), in daily use since 11 October 2026
 * **Status:** Live at [readover.topearebi.com](https://readover.topearebi.com); architecture spec in draft
 * **Stack:** Plain ES modules (no build step), IndexedDB, GitHub API, service worker

## At a glance

 * **Problem:** Note apps are built for writing. Once a library grows, old notes and highlights are never seen again.
 * **What I did:** Turned my own notes, highlights and books into a full-screen feed that shows one thing at a time, in a new order every time. After v2 failed an audit, I rewrote it and then specified it before extending it.
 * **Result:** About 778 commits to my own notes repository were made through Readover on 32 separate days between 11 October and 5 December 2026.
 * **AI:** AI tools wrote much of the code under my specs. The product has no AI feature at runtime, and that was a decision, not an omission.

| Versions shipped | Commits | Days of real use | Decisions logged |
| --- | --- | --- | --- |
| 4 (v1 to v4) | 93 | 32 | 14 (D1 to D14) |

<div class="figure-row">
<figure><img src="/assets/images/readover/feed.png" alt="The feed shows one thing at a time: here, a highlight from a note, with its garden stage (Sprout) and quick actions. Sample content." loading="lazy"><figcaption>The feed shows one thing at a time: here, a highlight from a note, with its garden stage (Sprout) and quick actions. Sample content.</figcaption></figure>
<figure><img src="/assets/images/readover/notes.png" alt="The notes list, with each note's garden stage. Sample content." loading="lazy"><figcaption>The notes list, with each note's garden stage. Sample content.</figcaption></figure>
</div>

## The problem

I write notes in plain Markdown files kept in my own repository. Writing them is easy. Seeing them again is not: a note I wrote last spring only returns if I remember to search for it. As a library grows, notes die. Existing tools solve capture and search, and many require a subscription or a server I would have to keep running.

My owner's brief, from the spec: a personal note system usable from any device, that costs nothing to run and has no sync subscription, where old notes and highlights resurface like a feed.

## Principles I set

Before extending the app, I wrote ten principles. Four did most of the work:

 * **Files are the truth.** Notes stay as Markdown I can read without the app.
 * **Nothing the owner must run, pay for, or keep alive.** No backend, no account.
 * **Non-technical first, advanced second.** The first user I design for is someone who has never heard of Git.
 * **Never lose, never block, never ask.** Saves are queued and conflicts become copies, not overwrites.

## Decisions and trade-offs

 * **Rewrite after a post-mortem (v2 to v4).** My review of v2 found that the default "All Sources" view did not load, the feed "wasn't random", notes were rendered as unsanitised HTML while a broad-scope access token sat in browser storage, and the app loaded files from five outside hosts at runtime. I rewrote it with vendored libraries and one database. Later, I decided against another wholesale rewrite (D9) and chose incremental change.
 * **Cut a feature after using it.** I added saving web articles, then removed it. In real use, it captured only fragments of pages, and saving whole articles works against the point of the app.
 * **Decide from evidence, then defer.** I wanted GitHub sign-in without a server. A test page for GitHub's device flow was blocked by browser CORS rules in 4 of 4 attempts, so I recorded that a browser-only app cannot start it and deferred the feature (D10).
 * **Rules for paid services (D12).** Services are allowed only if none sits on the read, write or sync path, they cost the owner nothing, and each has a fallback.
 * **Bound the randomness.** The feed learns what I engage with, but never shows anything more than twice as often or less than half as often as baseline, so it cannot trap me in a loop.

## Why there is no AI in the product

I have not added AI summaries. In my own backlog I wrote that I could not see how to summarise without AI, and then wondered whether notes should be summarised at all: "this is more a philosophy problem than a technical one". The feature that would be easiest to add is the one most likely to weaken the product's point, which is re-reading what I actually wrote.

## How I built it with AI

 * **Specs for agents.** The architecture spec carries evidence tags (verified, planned, unknown) and "draft for owner review" headers. A companion spec for the editor records that it replaced an earlier version drafted with one AI tool and reviewed with another.
 * **Planning in an AI app builder.** Part of the October work ran in Google AI Studio. Its saved implementation plan, for example, traced a service-worker cache failure to its root cause before any code changed.
 * **Checking the agents' own documents.** My as-built spec tags every feature as active, partial, orphaned or removed, because its first draft contained about 15 errors, including features described that do not exist. The architecture spec now lists "agent-written specs drift" as a named risk with a proposed drift check.
 * **What I owned.** The problem, the principles, each decision above and every accept or reject. The agents produced code and draft text; I decided what stayed.

## What shipped

 * A weighted, shuffled feed with "On this day" memories, long notes shown as swipeable sections, and highlight cards.
 * A garden model for notes (seed, sprout, sapling, tree) with Water, Graft and Prune actions that write links between notes.
 * A reader for EPUB, PDF, MOBI and other books, with highlights imported from e-reader exports.
 * Clipping from Android share, a bookmarklet or an iOS Shortcut.
 * Renaming a note rewrites links to it in a single commit.
 * Offline use, and local-first by default. You can start with nothing and move to GitHub later.

## Quality and evidence

 * A chain of automated checks runs before each commit: an undefined-variable lint over 57 modules, a CSS lint, tests for installability and for cold boot, and 11 whole-suite tests that check 454 static and 40 dynamic imports. The suite runs in about three seconds.
 * An accessibility pass (axe and keyboard) at four screen widths for one release.
 * A fix in one day: on 18 October I logged that connecting Dropbox always created a duplicate connection; it was traced to a "ghost source" in the data and fixed the next day.

## Limits and next steps

 * **No outside users yet.** The only evidence of use is mine. I have no evidence that the first target audience, non-technical people, has tried it.
 * **No real-browser tests.** My spec says so plainly: end-to-end tests do not exist and the DOM-simulation library is installed but unused. That is the next quality gap.
 * **Known bugs.** On 18 October I logged that dark mode was broken across screens and that highlights lacked a stage indicator in the feed.
 * **Next:** a drift check for the specs, then the editor workspace specified in the companion spec. I would run five interviews with non-technical note-takers before building more.

## Links

 * Live app: [readover.topearebi.com](https://readover.topearebi.com)
 * Related: [Reflex](/projects/reflex/), [Rally](/projects/rally/), [Hub](/projects/hub/)
