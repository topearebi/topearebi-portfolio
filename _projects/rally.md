---
layout: post
type: project
title: "Rally: A Focus Timer for Working Alongside Friends, Without a Server"
description: "Case study: a body-doubling focus timer designed with ADHD in mind, and how a product that started with a server ended up needing none."
order: 4
live_url: "https://rally.topearebi.com"
badge: "Serverless P2P · 4 Versions"
date: 2026-12-06 09:00:00 -0000
categories: [ai-product, product-management, pwa]
---

 * **Role:** Product Owner & Designer — set the ADHD-friendly interaction rules, chose the serverless P2P architecture, and maintained the backlog.
 * **Timeline:** May 2025 (v1 prototype), September – October 2026 (v2 – current)
 * **Status:** Live at [rally.topearebi.com](https://rally.topearebi.com)
 * **Stack:** Plain HTML, CSS & ES modules, Web Worker timer, PeerJS (vendored)

## At a glance

 * **Problem:** Many people focus better with another person working nearby, called body doubling. Existing timers are solo, and shared rooms usually need accounts or a service.
 * **What I did:** Designed a Pomodoro-style timer with ADHD-friendly interaction rules, then removed its server so that friends can share a session directly between their browsers.
 * **Result:** Four versions and 69 commits. Used alone, the app makes no network requests at all; a room only contacts a broker to connect people, and nothing is stored anywhere.

| Versions | Commits | Server code today | Network calls when used solo |
| --- | --- | --- | --- |
| 4 | 69 | None | 0 |

<figure class="figure-narrow"><img src="/assets/images/rally/timer.png" alt="The timer running: the countdown, an "ends at" clock time, and the current step in the spotlight with the next steps below. Sample content." loading="lazy"><figcaption>The timer running: the countdown, an "ends at" clock time, and the current step in the spotlight with the next steps below. Sample content.</figcaption></figure>

## The problem

Starting is the hard part of focused work, and a silent timer does little for it. Working alongside someone does, which is why body doubling exists. Tools that offer it usually want an account, a hosted room, or both. I wanted something I could open, share with a friend, and start, with a timer designed for an attention that drifts.

## Design rules

The README states the principles the timer is built on:

 * **One current step in the spotlight.** Not a list of everything left.
 * **Concrete "ends at" clock times** alongside the countdown, because "25 minutes" is abstract and "ends at 14:40" is not.
 * **Undo for impulsive taps,** so a stray press does not wreck a session.
 * **Gentle, synthesised sounds,** with selectable profiles.

## How the architecture changed

 * **v1 (May 2025).** A Node and Express server with a WebSocket layer, and a single 821-line page. Sharing meant running a server.
 * **v2 (September 2026).** I deleted the server. The timer became a static app with a state store, a Web Worker for accurate timing, a progress ring drawn in the browser tab's icon and an installable service worker.
 * **v3 (September 2026).** Renamed Rally, with rooms built on a peer-to-peer engine: rounds and rests, nicknames, sound profiles and a quest with stepping stones.
 * **Current (October 2026).** A rewrite with the peer-to-peer library bundled into the app, so no outside host is needed to load it. The saved state migrates from older versions, and the app lives at its own domain.

The decision with the clearest trade-off was the move away from a server. A server brings hosting, uptime and data-handling obligations. Peer-to-peer rooms give up central features such as shared rankings in exchange for a product with nothing to run and nothing stored.

## Key product decisions & trade-offs

 * **Time comes from the clock, not from counting ticks.** A phase stores its length, its elapsed time and the moment it started; elapsed time is always recomputed. A throttled background tab cannot make the timer drift.
 * **Star topology.** The host's browser is the hub for a room and every timer is linked to it. It is simple and predictable.
 * **Privacy by construction.** Only the handshake goes through the connection broker. Room data goes directly between browsers.
 * **Load the network code only when needed.** The peer library loads only when you open a room, which is how solo use stays at zero network requests.

## How AI was involved

Unlike Readover, Reflex and Hub, this repository has no specs, agent rule files or design log, and most of its history is small edits made through GitHub's web editor. I cannot point to evidence of how AI was used here, so I do not claim a process. I include Rally for its product decisions: remove the server, keep the design rules, and keep a written backlog.

## What shipped

 * A focus timer with rounds, rests, an "ends at" time and undo.
 * Shared rooms for working side by side, with linked timers.
 * A timer that keeps accurate time in the background (Web Worker) and keeps the screen awake while it runs.
 * A progress ring in the browser tab's icon.
 * Installable and offline-capable.

## Limits & next steps

 * **No automated tests yet:** Timing accuracy and P2P room sync are the highest-risk paths—adding automated tests for both is the top quality priority.
 * **Session recovery:** Verify whether an active session survives closing and reopening the app cleanly.
 * **Backlog & live room testing:** Run live two-person room sessions to stress-test sync, then prioritise saved usernames/favourite timers, stronger end-of-session alerts, and cross-device session stats.

## Links

 * Live app: [rally.topearebi.com](https://rally.topearebi.com)
 * Related: [Readover](/projects/readover/), [Reflex](/projects/reflex/), [Hub](/projects/hub/)
