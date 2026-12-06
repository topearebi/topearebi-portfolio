---
layout: post
type: essay
title: "The Dependency I Found Before It Found Me"
description: "How planning integrations up front, with a RAID log that names an owner and a date for every dependency, exposed a data problem while there was still time to plan around it."
date: 2026-12-06 09:00:00 -0000
categories: [delivery, risk, data-migration]
redirect_from:
  - /writing/cdh-implementation/
  - /writing/central-data-hub-deployment/
---

On a university timetabling replacement, there was no standard data format between the old systems and the new one. We found that TimeEdit could not read the course and module data from the old systems while there was still time to plan around it. The term start date could not move, so finding out late would have been expensive.

We found it early because of how I ran the dependencies, not because of luck.

## Plan the integrations first

Integrations are where two teams' assumptions meet. Each side is confident about its own system, and nobody owns the join. I planned the data integrations up front with the architects, before the build was far enough along for a surprise to be costly. The architects designed the data transformations. My job was to make sure the risk was planned, owned and tracked before it reached the critical path.

## What a useful dependency entry contains

I own the RAID log for my workstreams. For each dependency I record:

 * **What is depended on,** in plain words.
 * **An owner,** a named person, not a team.
 * **A date,** the day it is needed and the day it was promised.
 * **What breaks if it is late,** so that anyone can judge urgency without asking.

An entry without an owner is a hope, and an entry without a date cannot be late.

## From risk to two plans

Finding the problem was half of it. A full data clean-up could not finish before the fixed date, so I split the response in two and treated each as its own action:

 * **An interim fix** to keep the service running: a manual mapping table built with subject experts from the schools.
 * **A permanent fix,** which I planned as a second phase: a full data clean-up, with checks by the schools.

A risk becomes manageable when it turns into actions with owners and dates. The workaround protects the date, and the permanent fix removes the cause.

## What I would tell a new delivery manager

 * **Ask who owns the join,** not only who owns each system.
 * **Write down what breaks, not just what is late.** It is what makes a dependency visible to the people who can help.
 * **Be honest that a workaround is a workaround.** Give it a name and an end.

The full story, including the budget and how the migration window was agreed with the supplier, is in the case study.

*See the full case study: [Migrating Timetabling Data Without Disrupting Term Start](/work/salford-timetabling-migration/).*
