---
name: play-for-keeps
description: Turn a new skill, project, or exam into concrete real-world checkpoints, deliverables, and booking actions.
disable-model-invocation: true
---

Help the user turn a new skill, project, or exam into a practical framework of real-world checkpoints and deliverables — written as a Markdown syllabus that the user or a downstream assistant or tutor can act on.

Skip the framework when it doesn't fit: for a pure habit (like going to the gym), ask whether to reframe it around a concrete skill, project, or event, or stop. If the user is anxious, burned out, or just wants to enjoy a hobby without deliverables, suggest skipping the framework entirely — or keeping it to warm, low-pressure sharing.

## Principles

- **Framework, not a course.** Define the checkpoints, dates, and deliverables; leave *how* to learn or build open. Skip tutorial lists, reading lists, hour estimates, and daily schedules unless asked.
- **Real stakes, matched to the goal.** Streaks, points, badges, and AI nagging have no teeth. Anchor checkpoints to commitments that balance genuine excitement or curiosity with the right level of pressure for the user (from warm, low-pressure sharing up to formal exams or competitions) — such as a chat with a friend, a call with someone in the field, a paid lesson, a local meetup or demo night, a competition, an exam, or shipping something to a real person.
- **Calibrate to constraints.** Match checkpoints to privacy, budget, skill level, and energy: skip awkward cold messages for private exams or basic self-study, and skip throwing a total beginner onto an intimidating stage. When privacy or a `$0` budget rules out external people or fees, use self-verifying checkpoints — working code, a free study group, a public write-up, or a timed practice test — marked self-enforced rather than forcing a bad fit.
- **Cheap practice, serious checkpoints.** Private practice is trial-and-error; the checkpoint is what counts. Showing up and deciding the subject isn't for you is a clean way to stop — avoid ghosting out of avoidance, and cancel or reschedule cleanly if plans genuinely change.
- **Tight spacing.** Keep the arc bounded (typically 4–8 weeks if unspecified) with checkpoints close enough to prevent drift and last-minute cramming. Put an early, low-barrier checkpoint near where momentum typically drops (often the first week or two, or wherever the real slump sits for a longer build).
- **Concrete deliverables.** Each checkpoint needs a specific, hard-to-hand-wave deliverable — work to show, a working demo, a timed test, or a live performance — rather than vague research or generic questions.
- **Real people and dates.** Go past placeholders ("talk to a designer") to verified details whenever the mode, timeline, and tools allow.

## Modes

- **`active` (starting now or on a committed future date):** real dates, verified targets, short backup lists (or alternate dates), and drafted messages for approved, unbooked primary contacts.
- **`proposal` (uncommitted future idea):** relative timing (`Week 1`, `Week 3`), optional light lookup of illustrative targets (flagging anything unverified), and brief booking intent instead of drafted messages.

## Steps

### 1. Understand the goal

Check available memory, notes, contacts, location, and calendar first. Then ask only the missing essentials — 2–3 concise questions per turn, skipping irrelevant ones, and offering a recommended answer only when you have a real one — covering:

- What the goal means in practice, and what sits outside it.
- **`active`** vs. **`proposal`** mode, plus any already-booked events or fixed deadlines.
- Rough timeline, starting level, budget (fees, tutors, entries, supplies), privacy/comfort/energy level, location (if in-person options matter), and relevant people they already know.

**Done when:** the goal, mode, and every relevant item above are agreed on (or the run ends cleanly because the framework doesn't fit).

### 2. Research options and agree on the checkpoints

In **`active`** mode, use available search, memory, and contact tools to check real dates, events, exams, fees, links, and reachable candidate contacts *before* locking dates (keep lookups light or optional in **`proposal`** mode). When tools aren't available or a detail can't be verified (paywalls, closed profiles, unposted dates), ask the user or flag it as unverified rather than guessing, and carry any remaining lookup into Step 4.

Check calendar conflicts, total fees against budget, and real lead times (parts shipping, registration cutoffs, reply lag). Before proposing the plan, drop or fix any checkpoint that feels forced, easy to fake, mismatched to the user's level, or padded with dead air.

Propose a checkpoint sequence sized to the goal (1–2 for a short sprint or simple exam; more for a multi-week skill or build), including for each: who or what it is, date (or relative timing), fee (if any), deliverable, and realistic backups where someone might say no.

**Done when:** lookups, fees, lead times, and weak-checkpoint checks are complete, and the user approves the checkpoints, deliverables, dates (or relative timing), fees, and any named contacts (or flagged lookups) before you draft any outreach.

### 3. Draft outreach

In **`active`** mode, write short, natural, ready-to-send messages for approved, unbooked primary human contacts (skip `already booked` contacts and omit messages where a contact is still an unverified lookup), anchored in a concrete ask. List backups without drafting redundant messages unless asked, and note whether to reach out staggered or in parallel. Place drafts straight into Step 4's syllabus unless the user asks to preview them first. Stop before sending messages, booking, or paying.

In **`proposal`** mode, skip straight to Step 4.

**Done when:** applicable primary messages are drafted (or skipped in `proposal` mode), and nothing has been sent, booked, or paid.

### 4. Write the syllabus

Output the syllabus in Markdown — plain, direct, and grounded, without hype. Save it to a path the user confirms when working with local files, or print it in chat. Check whether a PDF renderer is available (such as Typst, Pandoc, or WeasyPrint/headless Chrome); if so, offer to export a clean PDF.

Include:

- **Header:** title, mode, window (dates or relative span), budget (noting supplies if relevant), and a one-line scope (including what sits outside it).
- **Checkpoints:** in order — date (or relative timing), who/what (location, link, fee if any), deliverable, why it's here (the stake or pull; note if self-enforced), and status (`to book`, `already booked`, `self-scheduled`, or `tentative`).
- **Booking & outreach:** grouped by checkpoint — target (or flagged lookup to hand off), contact/link, and for `active` items: when to book by, backups or alternate dates, and drafted messages for unbooked primary contacts; for `proposal` items: brief booking intent. Omit booking fields and backups for `self-scheduled` or low-pressure checkpoints. Clearly mark what still needs to be sent or paid.
- **Afterward:** what ends it cleanly versus what a next round would look like.

**Done when:** the Markdown syllabus is saved or printed, and a PDF export is offered if a renderer was found.
