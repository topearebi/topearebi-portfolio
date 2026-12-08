---
layout: post
type: project
title: "Reflex: Rapid Recall Drills, Rebuilt After Over-Engineering"
description: "Case study: a language recall app that went through three architectures in ten months, what I learned about directing AI agents on heavy stacks, and why passing tests did not mean working software."
order: 3
live_url: "https://reflex.topearebi.com"
badge: "3 Architectures · 11 Test Suites"
date: 2026-12-06 09:00:00 -0000
categories: [ai-product, product-management, pwa]
---

 * **Project Type:** Self-initiated consumer product (installable web app)
 * **My Role:** Product owner. I defined the drill model, killed two over-built versions, set the rules for answer checking and accepted or rejected each build.
 * **Timeline:** December 2025 to October 2026 (three architectures; the current one built September to October 2026)
 * **Status:** Live at [reflex.topearebi.com](https://reflex.topearebi.com); known issues logged
 * **Stack:** Plain ES modules, `node --test`, localStorage, GitHub sync, service worker

## At a glance

 * **Problem:** Flashcard apps make you flip and self-grade. For language learning, I wanted to type the answer and get the next card the instant I am right, the way a kana drill works.
 * **What I did:** Started with a React monorepo built under agent rule files, judged it too heavy, and rebuilt Reflex as a small plain-JavaScript app with five practice modes and an answer checker that understands tones and accents.
 * **Result:** Built-in decks for Mandarin (HSK 1 and Kangxi radicals), French (top 500 words and verbs, plus bilingual cloze) and Yoruba (50 core cards), in 58 commits and 11 automated test suites.
 * **Lesson:** A mode that passed its tests still failed on a real device. I now treat passing tests as necessary, not sufficient.

| Architectures tried | Commits | Practice modes | Test suites |
| --- | --- | --- | --- |
| 3 | 58 | 5 | 11 |

<div class="figure-row">
<figure><img src="/assets/images/reflex/sprint.png" alt="Speed Sprint on the French top-500 deck: one prompt, type the answer, the next card appears when you are right." loading="lazy"><figcaption>Speed Sprint on the French top-500 deck: one prompt, type the answer, the next card appears when you are right.</figcaption></figure>
<figure><img src="/assets/images/reflex/cloze.png" alt="Sentence Cloze: type the missing word, with a hint below the sentence." loading="lazy"><figcaption>Sentence Cloze: type the missing word, with a hint below the sentence.</figcaption></figure>
</div>

## The problem

Most flashcard tools score you on how you feel about a card: flip, think, rate. That is slow, and for languages with tones, accents or non-Latin scripts it hides the real error, which is in the typing. I wanted one prompt, one definite answer, and instant feedback. I also wanted it to work for any language, including mine: Mandarin, French and Yoruba.

## Three attempts, three architectures

 * **Clozedflash (December 2025).** A first flashcard and cloze app, with 45 commits in two days. It went from v3 to v9 in 48 hours, with no tests and no live URL. It proved the idea but not the engineering.
 * **A second, heavier version (December 2025).** React 19, a spaced-repetition library, a router, a state library, Playwright tests and a full set of agent rule files with a five-phase protocol for the agent. It stopped at a v0.9 "golden master" after a single commit.
 * **Reflex (September to October 2026).** I deleted the monorepo and its agent files on 19 September and rebuilt in plain JavaScript. The v3 update alone removed about 10,000 lines and added 2,900. I judged that a drill app needs speed and predictability, not a framework.

The decision I would repeat: stop and rebuild when the architecture was fighting the product, instead of patching it.

## Decisions and trade-offs

 * **One canonical answer per card.** Checking "never accepts a different word; it only forgives how you type the right one". It tolerates accents, tone numbers in pinyin, and optional vowel marks, and nothing else. This keeps the drill honest.
 * **No word-splitting library.** Chinese has no spaces, and a segmentation library would add more than a megabyte. Deck authors put spaces between words instead. The trade is a small authoring burden for a fast, offline app.
 * **Speed budget.** The engine's caches are bounded so that checking stays under about 10 milliseconds per 1,000 evaluations.
 * **Audio that degrades.** Audio plays through the browser's audio engine, falls back to speech synthesis, and falls back to silence, so a missing voice never blocks a drill.
 * **Safe migration at the rebrand.** When I renamed SpeedRecall to Reflex on 18 October, the data migration was designed to lose nothing.

## How I built it with AI

 * **Rule files for agents.** The earlier versions carried a "critical for agents" file that told the agent to read the architecture first, verify that files exist before using them, and, after three failed attempts at the same error, stop and tell me.
 * **Planning in an AI app builder.** For the cloze and deck-editor work, I used Google AI Studio's plan stage. The plan proposed a modular deck folder and content-hash progress tracking. What shipped is simpler: data lives in one folder and progress is keyed by card id, so part of the plan was dropped.
 * **What I owned.** The drill model, the answer rules, the decision to rebuild, and the acceptance of each build. The agents wrote most of the code.

## What shipped

Five practice modes. I replaced internal codenames with plain names, and decks only offer the modes they can support:

 * **Speed Sprint:** type the answer, next card appears the moment you are right.
 * **Sentence Cloze:** type the missing word; Anki cloze exports can be imported.
 * **Grammar Gym:** cloze with a variable blank, for grammar patterns.
 * **Audio Flashcards:** a hands-free kids' mode with a wake lock and a two-second hold to unlock.
 * **Native Typing:** for non-Latin scripts and pinyin, with input-method editor support. Latin-script decks, such as French and Yoruba, fall back to Speed Sprint.

There is also a spreadsheet-style deck editor, GitHub sync with merging, and a service worker for offline use.

## Quality and evidence

 * 11 automated suites cover the answer checker, datasets and Unicode, cloze logic, routes, audio, the lockdown mode and visual contracts. My design log records 119 passing; a static count of the files finds 114, so I treat the log's figure as approximate.
 * The design log records trade-offs one per section, with known debt (for example, switching to the browser's word-segmenter when support allows).

## Limits and next steps

 * **Tests that passed while the product failed.** In my 19 October review, kid mode did not respond to taps on a real phone, although its lockdown tests passed. They test a simulated page, not a device. My next step is a real-browser smoke test for every mode.
 * **Unclear modes.** My own note says it plainly: "Even I don't remember what all 5 modes do." Each mode needs a three-to-five-word description, and decks should show which modes they support.
 * **Other open items.** Voice playback has no off switch and plays on the home screen. The deck management screen is hard to use. Demo decks stopped loading.
 * **No outside users.** I am the only learner so far. Next: ask two other learners to run a ten-minute session and watch where they hesitate.

## Links

 * Live app: [reflex.topearebi.com](https://reflex.topearebi.com)
 * Related: [Readover](/projects/readover/), [Rally](/projects/rally/), [Hub](/projects/hub/)
