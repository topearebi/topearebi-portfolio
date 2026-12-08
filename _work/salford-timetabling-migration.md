---
layout: post
type: case-study
title: "Migrating Timetabling Data Without Disrupting Term Start: A Manual Bridge and a Permanent Fix"
description: "Case study: how I helped a university replace its timetabling system on a fixed date when TimeEdit, the new system, could not read the old data, by agreeing a phased minimum valuable product, negotiating the migration window with the supplier, and splitting the data problem into an interim fix and a permanent one."
order: 1
role: "IT Delivery Manager · University of Salford · Jan 2025 – Jul 2026"
badge: "Higher Education · Term-Start Migration"
flagship: true
date: 2026-12-06 09:00:00 -0000
categories: [delivery, data-migration, higher-education]
redirect_from:
  - /writing/ttr-system/
---

 * **Project Type:** System replacement and data migration within a digital transformation portfolio
 * **Organization:** University of Salford, Digital IT & Change Delivery
 * **My Role:** IT Delivery Manager, owning delivery of the Timetabling Replacement workstream within a £4M+ digital portfolio. I reported to the Programme Manager and had no line authority over the architects, schools or supplier, so I worked through plans, options and evidence.
 * **Timeline:** During my role at Salford, January 2025 to July 2026
 * **Programme:** Timetabling Replacement (TimeEdit), a programme of over £2M, serving four academic schools and 25,000+ staff and students
 * **Tools:** MS Project, RAID logs, programme board packs, purchase orders and monthly spend reporting

## At a glance

 * **Problem:** TimeEdit, the new timetabling system, could not read course and module data from the university's old systems, and the term start date could not move.
 * **What I did:** Reframed the goal from a fast MVP to a "minimum valuable product" that executives, schools and the supplier could all agree. Negotiated the migration window with the supplier, planned the data integrations with the architects up front, found the course-data problem early, and split it into an interim fix and a permanent one (which I planned).
 * **Result:** The migration went live on time with no disruption at term start, and the budget finished on target. Three of four schools moved fully onto the new system, and the fourth ran a hybrid model.
 * **Lesson:** Separate what keeps the service running from what fixes the cause.

| Go-live | Schools fully migrated | Programme budget | People served |
| --- | --- | --- | --- |
| On time, no disruption at term start | 3 of 4 (the fourth on a hybrid model) | Over £2M, finished on target | 25,000+ staff and students |

## The situation

Timetabling touches every academic school. If it fails at the start of term, students and staff cannot see where to be, and the failure is visible to everyone at once. That made term start the one date that could not slip.

Three groups wanted different things. Executives wanted a fast MVP. The schools feared a failure at term start. The supplier wanted to deliver its standard scope. Four independent schools each had their own processes and calendars, and I kept a register of more than 500 staff stakeholders so that I knew who had to be involved in which decision.

## Step one: agree what "minimum" means

"MVP" meant different things to each group. To executives it meant speed. To the schools it sounded like risk. I reframed the goal as a minimum *valuable* product: the smallest release that the schools could safely depend on at term start.

To make that concrete I did four things:

 * Mapped the high-risk timetabling windows in each school's calendar.
 * Set out phased-release options with the trade-offs of each, so the choice was visible, not assumed.
 * Listed dependencies with owners and dates.
 * Flagged that the planned migration sat too close to term start, then negotiated the migration window with the supplier.

The result was a phased plan that executives, the timetabling lead and the supplier all agreed, with a migration window I had negotiated with the supplier. It replaced three competing expectations with one shared plan.

## Step two: find the data problem early

No standard data format existed between the old systems and the new one. I planned the data integrations up front with the architects. The architects designed the data transformations. My part was making sure the risk was planned, owned and tracked before it could hit the critical path.

That planning exposed a specific problem: TimeEdit could not read course and module data from the old systems. Term start was fixed. The data had to be right.

## Step three: split the problem in two

A full data clean-up could not be finished before the fixed date, so it could not be the only plan. I split the problem:

 * **Interim fix:** a manual mapping table, built with subject experts from the schools, to translate course and module data into a form the new system could use. This kept the service running at term start.
 * **Permanent fix:** a second phase with a full data clean-up, with checks by the schools and metadata verified by hand, so that the manual mapping would not need to continue. I planned this phase. It was due to complete after I left Salford, so I do not describe how it was carried out.

The interim fix was a workaround, with a defined end: the second phase was planned to remove it.

## Governing the money and the risk

Finance held the budget. My part was day-to-day spend control: I challenged supplier quotes, raised purchase orders, checked supplier invoices against them and reported spend to finance. I also reported spend monthly against budget, with a forecast to completion, to the programme board. The budget finished on target. I kept the RAID log current, with dependencies, owners and dates, and reported risks and decisions through the programme's regular board packs.

## Results

 * **Live on time, with no disruption at term start.**
 * **Budget finished on target**, with spend reported monthly against budget and a forecast to completion.
 * **Three of four schools moved fully onto the new system.** The fourth ran a hybrid model, because a standard operating procedure and new ways of working could not be agreed across all of its units before launch.
 * **A phased plan agreed by executives, the timetabling lead and the supplier**, with the migration window negotiated with the supplier.
 * **A defined route off the workaround:** a planned second-phase clean-up, so the manual mapping was a bridge, not a permanent cost.

## What I owned, and what I did not

I owned delivery of the workstream: the plan, the options and trade-offs, the negotiation of the migration window, the dependency and risk tracking, the plan for the second phase, and day-to-day spend control and reporting (finance held the budget itself). The architects designed the data transformation, subject experts in the schools built and checked the mapping, and the supplier configured TimeEdit. I did not build any of it. I made sure the right people had a clear plan, the risks were visible, and decisions were made with the trade-offs in front of them.

## Scope notes

 * The second phase was due to complete after I left Salford, so this study covers its planning, not its execution.
 * The fourth school stayed on a hybrid model because a standard operating procedure and new ways of working could not be agreed across all of its units before launch.

## What I would do differently

The data incompatibility was found during integration planning. I would aim to find it earlier still, by testing a sample of real course data against the supplier's format before the plan was agreed, so the interim and permanent fixes could be scoped from the start.

## What I learned

When a fixed date meets a problem that cannot be fully solved in time, the useful move is to separate what keeps the service running from what fixes the cause. The workaround protects the date. The permanent fix removes the problem. Naming each one, and giving the workaround an end date, makes it easier for people to accept.

## Related

 * Previous: [Government Estates Workplace Transformation](/work/dwp-workplace-transformation/)
 * Next: [From Status Summaries to Decisions: A Reporting Framework for a £4M+ Digital Portfolio](/work/salford-pmo-reporting-framework/)
 * More work: [All case studies](/work/)
