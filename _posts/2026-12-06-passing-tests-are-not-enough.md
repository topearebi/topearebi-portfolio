---
layout: post
type: essay
title: "Passing Tests Are Necessary, Not Sufficient"
description: "What a bug that passed every automated test in my own language app taught me about acceptance, AI agents and what 'done' should mean."
date: 2026-12-06 09:00:00 -0000
categories: [ai-product, quality]
---

On 19 October I reviewed Reflex, my language-drill app, on a real phone. One of its modes, a hands-free kids' mode, did not respond to taps. Its automated tests were passing.

The tests were not wrong. They tested a simulated page, where "tap" is a function call. The failure lived in the real environment, where a finger lands on a screen with its own quirks. The tests answered the question I had asked them. I had asked the wrong question.

## Why this matters more with AI agents

I directed AI coding tools to build most of Reflex. An agent writes tests for the behaviour it can see, and it reports success when they pass. That report is accurate and still not enough. An agent has no phone in its hand. If the only definition of done is a green test run, an agent can finish, honestly, something that does not work.

That makes the product owner's job concrete: define acceptance in the environment where the product is used, and check it there.

## What I changed

My next step, recorded in my review, is a real-browser smoke test for every mode, so that the question becomes "can a person complete a session on a phone?" and not only "does the logic return the right value?". I have not built it yet, and I would rather say so than describe it as done.

I now hold three rules:

 * **Done means someone used it.** Before a mode counts as finished, I open it on a device and complete a session.
 * **Tests protect what I already know. Use finds what I don't.** The two catch different failures, and I need both.
 * **Check the evidence you quote.** My design log says 119 tests pass. A static count of the test files finds 114. I treat the log's figure as approximate and the running suite as the source. Numbers copied from notes drift, just as specs do.

## The same lesson from delivery work

This is not new to AI-assisted building. When I rebuilt a marketplace platform in 90 days at Cutstruct, I kept research and internal testing running alongside the build so that speed would not cost quality. A schedule can be on track while the product is not usable. What changed with agents is how fast the gap can open, because the agent reports progress faster than a person can look.

## What I would tell another product owner directing agents

 * Write the acceptance check as an action a person performs, on the device the product is for.
 * Ask what the tests cannot see. Touch, fonts, permissions and slow networks are the usual blind spots.
 * Keep the test counts honest. A number you cannot reproduce is a claim, not evidence.

Reflex has no outside users yet, and I am the only learner who has run it. The next check is to ask two other learners to run a ten-minute session and watch where they hesitate.

*See the full case study: [Reflex](/projects/reflex/).*
