# Product Management Study Planner

A 30-day, 5-hours-a-day product management study planner — about 150 hours in total — as a single offline web page: 12 modules, free certified sources first, Feynman teach-back, flashcards, portfolio projects, and a certification checklist. For anyone learning product management who wants a day-by-day plan instead of a pile of bookmarks.

**Status:** active · v0.1.0 · runs in any modern browser, fully offline, no account.

[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/ArchibongHQ/product-management-study-planner)](https://github.com/ArchibongHQ/product-management-study-planner/releases)

**Try it:** download the zip from the [v0.1.0 release](https://github.com/ArchibongHQ/product-management-study-planner/releases/tag/v0.1.0), unzip it, and open `index.html` in a browser. That is the whole install — no GitHub login needed to download a release, no server, no sign-up, no key. All releases are on the [Releases page](https://github.com/ArchibongHQ/product-management-study-planner/releases).

A study day looks like this:

| Block | What happens |
| --- | --- |
| Learn | The day's module lesson and its Core sources, free certified or badged sources first |
| Feynman teach-back | Explain the idea in plain language; the Feynman Lab scores it and flags jargon |
| Practice | Spaced-repetition flashcards and a retrieval quiz tied to the current module |
| Portfolio | Build that module's portfolio project, graded Beginner, Intermediate, or Advanced |
| Review | Focus-timer wrap-up, progress check against the 150 hours, plan tomorrow |

**Safety line:** the planner never sends, submits, posts, or spends anything. It is one file on your device; progress is saved in your browser's local storage and nothing leaves the machine.

## Contents

- [What It Does](#what-it-does) · [Why I Built It](#why-i-built-it) · [Workflow](#workflow) · [Architecture](#architecture) · [Quick Start](#quick-start) · [Standard Procedure](#standard-procedure) · [Configuration, Privacy and Safety](#configuration-privacy-and-safety) · [Core Concepts](#core-concepts) · [Repository Map](#repository-map) · [Development](#development) · [Status and Roadmap](#status-and-roadmap) · [Contributing](#contributing) · [Legal](#legal) · [Licence](#licence)

## What It Does

- **Today dashboard** with the five daily blocks — Learn, Feynman teach-back, Practice, Portfolio, Review — and a progress ring.
- **30-day plan and month calendar** with a continuous bar for each module across the days it spans, plus a visual map view with a "You are here" marker.
- **12 modules**, each with a short lesson, a worked example, a Feynman teach-back prompt, and a portfolio project to build and publish as proof of understanding.
- **Free sources first:** courses and certificates are ordered with free certified or badged sources first and labelled Core or Optional; paid sources are marked as optional choices, never disguised as free.
- **Study techniques built into the screens:** retrieval practice, spaced repetition, the Feynman Technique, interleaving, elaboration, dual coding, focused work with breaks, and sleep/review.
- **Focus timer** starting at 25 minutes of work and 5 minutes of break, with a longer break after four blocks, adjustable.
- **Feynman Lab** that scores plain language and flags jargon.
- **Spaced-repetition flashcards** (Again / Good / Easy) and a retrieval quiz, linked to your current module and skippable.
- **Portfolio tracker** for one build per module, with real portfolio examples labelled as inspirations.
- **Certification checklist** and a final courses-and-certificates checklist in one place.
- **Interview bank** of 136 questions, with a night-before checklist.
- **Reading shelf** of 15 books, honestly labelled where no free full legal copy exists.
- **Progress view** with a time check against the 150 hours.

**What it deliberately does not do:** no account, no sync, no server, no notifications, no social feed, and no certificate of its own — it points you at the original publishers for courses and certificates. If you want a cohort, a mentor, or a credential with a name behind it, use a course provider; this planner is the structure that tells you what to do each day.

**Who it is for:** career switchers and early product managers who can protect five hours a day for a month and want breadth with proof of work. Who should use something else: anyone who needs guided feedback on their answers, or who cannot study daily — the plan assumes daily momentum, though you can speed-run or slow down (see [Standard Procedure](#standard-procedure)).

## Why I Built It

**Problem.** Product management has no single syllabus. A motivated learner faces hundreds of courses, books, and roadmaps with no order, no daily shape, and no way to prove afterwards that the learning happened. Most study plans are lists; lists do not survive contact with a calendar.

**Decisions.**

1. **Thirty days at five hours, not "learn PM" open-ended.** A fixed 150-hour budget forces ordering decisions. The rejected alternative — an unbounded resource library — is exactly what already exists and does not get finished.
2. **Product strategy third, before prioritisation.** Strategy decides where you are going before prioritisation decides which roads to take first. The common order (prioritisation frameworks first) was rejected because it teaches ranking before direction.
3. **Free certified sources first, paid labelled optional.** Cost should not decide who can start. Paid sources stay visible as choices, never as the default path.
4. **One offline file, progress on device.** No account and no server means nothing to sign up for, nothing to leak, and the planner works anywhere. The cost, accepted openly: no sync between devices.
5. **A portfolio build per module.** Reading is not proof. Each module ends in something publishable, graded Beginner, Intermediate, and Advanced, so the month leaves evidence behind.

**Outcome.** v0.1.0 shipped as a downloadable single file under the MIT Licence, with the full 30-day plan, 12 modules, flashcards, quiz, Feynman Lab, portfolio tracker, certification checklist, interview bank, and reading shelf in place. Honest state: it is a working planner with no claimed user base — use it, fork it, and judge it by whether your 30 days get done.

**What it taught / what is next.** Sequencing is the product: the same material in the wrong order reads as noise. Next intentions are listed under [Status and Roadmap](#status-and-roadmap).

## Workflow

```mermaid
flowchart LR
    A[Open index.html] --> B[Today view: five blocks]
    B --> C[Learn: lesson + Core sources]
    C --> D[Feynman teach-back]
    D --> E[Practice: flashcards + quiz]
    E --> F[Portfolio build]
    F --> G[Review + progress check]
    G --> H[Tick off, plan tomorrow]
    H --> B
```

Text equivalent: open the file, work the Today view's five blocks in order — Learn, Feynman teach-back, Practice, Portfolio, Review — tick items off, and return tomorrow. Learning and Skip are separate states from Done, and each can be reset per item, per module, or in Settings. There are no human-approval gates because the planner takes no external action; the only decisions are yours, about your own study.

The 12 modules run in this order, with product strategy early:

1. What a PM actually is
2. Product discovery
3. Product strategy
4. Prioritisation
5. Product roadmaps — includes a short North Star metric lesson, so outcome roadmaps make sense before the full metrics module
6. Agile and sprint execution — includes release strategies, feature toggles, and phased rollouts
7. Metrics and analytics
8. Stakeholder management and PRD writing — an early PRD draft starts after Module 3 and is finalised here
9. AI product management
10. Product-led growth (PLG)
11. Risk management
12. Scaling products and advanced topics

## Architecture

One file is the whole application. There is no build step, no backend, and no dependency to install.

| Part | What it owns |
| --- | --- |
| `index.html` | The planner itself: plan data, lessons, screens, timer, flashcards, quiz, trackers, and link registry |
| Browser local storage | Your progress, item states, settings, and any link edits — on your device only |
| External links | Courses, certificates, books, and portfolio examples at their original publishers |

**Stack, and why:** plain HTML, CSS, and JavaScript in a single file, because the planner must open anywhere, work offline, and still be readable and forkable years from now. A framework and a build pipeline were rejected: they would add failure modes without adding study value.

**Data flow:** nothing enters from a server and nothing leaves the machine. The only outbound movement is you clicking a course or book link, which opens the publisher's site in your browser.

**Principles, and where they are enforced:**

- **Offline first, one file** — enforced by the repository rule that no build step or server dependency may be added without a recorded decision in `FEATURES.md`.
- **Free sources first, paid labelled** — enforced in the Learn, Plan, and Checklist ordering and Core/Optional labels.
- **Honest labelling** — a source reported closed or discontinued is labelled that way; a paid book is labelled paid; a free sample is labelled a sample. Enforced in the link registry and the rules in `AGENTS.md`.
- **Code only on GitHub** — this repository holds the code and the downloadable releases. There is no GitHub Pages site and no deploy workflow here; any live deployment runs elsewhere.

## Quick Start

**Prerequisites:** a modern web browser. Nothing else — no account, no key, no install, no cost.

1. Download the zip from the [latest release](https://github.com/ArchibongHQ/product-management-study-planner/releases).
2. Unzip it.
3. Open `index.html` in your browser.
4. Start on the Today view and work the five blocks.

Expected result: the planner opens on today's blocks with a progress ring at zero, ready to tick off.

Prefer the source? Clone the repository and open `index.html` the same way:

```bash
git clone https://github.com/ArchibongHQ/product-management-study-planner.git
cd product-management-study-planner
# then open index.html in your browser
```

**First failure you might hit:** progress "disappears" when you switch browser or device. That is by design — progress lives in that browser's local storage on that device. Pick one browser for the 30 days, and do not clear site data for the file mid-plan. If a course or book link has moved, use the small "update links" control in the planner to fix it on your device.

## Standard Procedure

A normal study day, about five hours:

1. Open the planner; the Today view shows the day's five blocks.
2. **Learn** — read the lesson, then work the Core sources in order. Optional sources only if time remains.
3. **Feynman teach-back** — write the explanation in plain language; fix what the jargon flags catch.
4. **Practice** — clear the flashcards due today and take the retrieval quiz for the current module.
5. **Portfolio** — advance this module's build; publish it when it is done, not when it is perfect.
6. **Review** — check progress against the 150 hours, tick off the day, and look at tomorrow.

You can speed-run: take more than one course in a day, skip or fast-forward flashcards and quizzes, and close any course with the ✕ button to mark it complete everywhere it appears. You can also slow down — the plan is a shape, not a deadline enforced by software.

## Configuration, Privacy and Safety

**Configuration** lives in the planner's Settings: focus-timer lengths, per-item and per-module resets, and the "update links" editor for moved course or book links. There are no config files and no environment variables.

**Privacy:** the planner collects nothing. There is no account, no analytics, no server, and no sync. Progress, settings, and link edits are stored in your browser's local storage on your device. Clearing that storage deletes your progress; nothing is retained anywhere else because nothing was sent anywhere.

**Safety:** the planner takes no external action. It never sends, submits, posts, purchases, or deletes anything outside its own local storage. The only risk it carries is the ordinary one of following external links — course and book links open third-party sites, whose own terms and privacy policies then apply.

## Core Concepts

- **Core vs Optional:** Core sources are the free certified or badged path that carries the module; Optional sources are extras, including paid ones, for depth.
- **Feynman teach-back:** explain the idea in plain language, as if teaching a beginner. If the explanation needs jargon, the understanding is not there yet.
- **Retrieval practice:** recalling an answer from memory, in flashcards and quizzes, instead of re-reading. It feels harder and retains better.
- **Learning / Skip / Done:** three separate item states. Learning means in progress, Skip means deliberately passed, Done means finished. Each resets independently.
- **Portfolio proof:** one published build per module, so the month produces evidence, not just hours.

**Honest comparison.** Against a course platform: this planner wins on order, daily shape, cost (free), and proof of work; the platform wins on feedback, community, and a credential. Against a reading list: the planner wins on sequencing and retention mechanics; the list wins on depth in any single topic. Use the planner as the spine and the others as organs.

## Repository Map

| Path | What it is |
| --- | --- |
| `index.html` | The whole planner — the only file you need to run it |
| `README.md` | This document |
| `FEATURES.md` | Feature checklist: one row per required feature, with status and evidence |
| `AGENTS.md` | Project rules for Claude, Codex or any coding agent, and any human contributor |
| `CONTRIBUTING.md` | How to report a problem and propose a change |
| `SECURITY.md` | How to report a security concern |
| `LICENSE` | MIT Licence text |

## Development

There is no build step and no test suite to install: the application is the single `index.html` file. To work on it:

1. Clone the repository (see [Quick Start](#quick-start)).
2. Edit `index.html` directly.
3. Open it in a browser and confirm the planner loads with no console errors.
4. Confirm the calendar, module list, Today view, and final checklist agree on module order and completion.
5. Open and verify any link you changed — links must be real, never guessed.
6. Keep `FEATURES.md` current: every feature row carries a status and evidence.

These checks are the project's merge gate, recorded in `AGENTS.md`. The planner must keep working offline as one file; do not add a build step or a server dependency without a recorded decision in `FEATURES.md`.

## Status and Roadmap

| Item | State |
| --- | --- |
| Current version | v0.1.0 |
| State | Active |
| Latest release | [v0.1.0](https://github.com/ArchibongHQ/product-management-study-planner/releases/tag/v0.1.0) — zip containing `index.html`, downloadable without a GitHub login |
| Platforms | Any modern browser; fully offline after download |
| Licence | MIT |

**Roadmap — intentions, not promises, and no dates:** keep course and certificate links verified as publishers move them; deepen module lessons where the teach-back prompts expose thin spots; consider an export/import of progress so switching devices stops costing the record. Shipped features are only those listed in [What It Does](#what-it-does) and evidenced in `FEATURES.md`.

## Contributing

Claude, Codex or any coding agent — and any human — can work on this repo. Keep changes small and atomic, use a feature branch and a pull request, and never commit directly to `main`. See `CONTRIBUTING.md` for the full path, `AGENTS.md` for the project rules, and `FEATURES.md` for the feature checklist. Lesson text is written for this planner: link to outside roadmaps and courses, do not copy their text in. Books are labelled paid where no free full legal copy exists; never link pirated copies.

## Legal

Lessons are written for this planner. Course, certificate, book, and portfolio links point to their original publishers and authors; a link here is a pointer, not a copy, and following it puts you under that publisher's terms. Where a programme was reported closed or discontinued at the time of checking, the planner says so instead of presenting it as available. Books are labelled paid where no free full legal copy was found; free samples are labelled as samples. This project is not affiliated with any course provider, publisher, or platform it links to.

## Licence

MIT — you may use, copy, modify, and distribute this planner, including commercially, provided the copyright and permission notices stay in place. See [LICENSE](LICENSE) for the full text.

Maintained by Peter Archibong (ArchibongHQ).

If this saved you time, a star helps others find it.
