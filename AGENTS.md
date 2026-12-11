# Product Management Study Planner — project rules

For Claude, Codex or any coding agent, and any human contributor.

## What this is

A single-file, offline web app: `index.html` is the whole planner. No build step, no backend, no account. Open the file in a browser and it runs. Progress is saved on the user's device in browser local storage.

## Rules

- This repository is code only. Never add GitHub Pages, a deploy workflow, or any deployment automation. Deployment runs elsewhere; releases here are for download.
- Never commit directly to `main`. Use a descriptive feature branch (`feat/`, `fix/`, `docs/`, `refactor/`), small atomic commits in Conventional Commits form, and a pull request that links its issue with `Closes #<number>`.
- Keep `FEATURES.md` current: every feature row carries a status and evidence.
- Links must be real and opened before they are added. Never guess a URL. If a source is reported closed or discontinued, label it that way instead of presenting it as available.
- Books: label paid books as paid where no free full legal copy exists. Never link pirated copies. A free sample is labelled a sample.
- Lesson text is written for this planner. Link to outside roadmaps and courses; do not copy their text in.
- No secrets, no `.env` files, no personal files in the repo.
- The planner must keep working offline as one file. Do not add a build step or a server dependency without a recorded decision in `FEATURES.md`.

## Checks before merging

1. Open `index.html` locally; the planner loads with no console errors.
2. Calendar, module list, Today view, and final checklist agree on module order and completion.
3. Any link you changed was opened and verified.
4. `FEATURES.md` rows for anything you touched still carry evidence.

Owner: Peter Archibong (ArchibongHQ)
