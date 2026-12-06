---
layout: post
type: essay
title: "Agent-Written Specs Drift: Verify the Documents, Not Just the Code"
description: "When an AI tool wrote the as-built spec for my notes app, about 15 of its statements were wrong. Here is how I now treat documents written by agents."
date: 2026-12-06 09:00:00 -0000
categories: [ai-product, specs]
---

When I asked an AI tool to write the as-built specification for Readover, my notes app, I read it against the code. The first draft contained about 15 errors. Some described features that do not exist.

That is a small problem in one document. It is a large one in a workflow where the next agent reads that document as the truth and builds on it.

## Why documents drift

A written description of a system is a copy of the system. Copies go stale when the code changes, and an agent summarising code will also fill gaps with what is plausible. Nobody lies. The document simply becomes a confident claim that nobody has checked.

In a team of people, the check is social: someone says "that is not how it works". With agents, I had to build the check in.

## What I did

I changed the status of everything the document says:

 * **Every feature carries a status:** active, partial, orphaned or removed. "Orphaned" matters most: code that exists, but that nothing reaches.
 * **Every statement carries an evidence tag:** verified, planned or unknown. A line the agent could not confirm is marked unknown, not smoothed over.
 * **Agent drafts carry a "draft for owner review" header,** so no one mistakes them for approved text.
 * **"Agent-written specs drift" is a named risk** in the architecture spec, with a proposed drift check: a script that compares what the spec claims with what the code contains.

I have not built the drift check yet. It is the next item, and I would not call the problem solved until it runs.

## The principle

An agent-written document is a set of claims to verify, with an owner who accepts or rejects each one. That is the same discipline as a good RAID log or status report in delivery work: every statement has an owner, and a source you can check.

## What it changed in how I work

 * **I read agent documents against the code,** not only for tone and structure.
 * **I record uncertainty in the document itself.** "Unknown" is a useful word.
 * **I keep a list of what is not tested.** For Readover, the spec says plainly that end-to-end tests do not exist, and the DOM-simulation library is installed but unused.

Readover has no outside users yet. The only evidence of use is mine. The next quality gap is real-browser tests, and then the drift check.

*See the full case study: [Readover](/projects/readover/).*
