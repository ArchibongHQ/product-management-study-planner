# Contributing

Claude, Codex or any coding agent — and any human — can work on this repo.

## Report a problem

Open an issue describing what you expected, what happened, and the browser you used. For a moved or dead course, book, or certificate link, include the module and the link as shown in the planner.

## Propose a change

1. Fork the repository and create a descriptive feature branch (`feat/`, `fix/`, `docs/`, `refactor/`). Never commit directly to `main`.
2. Keep changes small and atomic, in Conventional Commits form.
3. Open `index.html` in a browser and confirm the planner loads with no console errors; check the calendar, module list, Today view, and final checklist still agree.
4. Open and verify any link you add or change. Links must be real, never guessed. Label a closed or discontinued source as such; label paid books as paid; never link pirated copies.
5. Keep `FEATURES.md` current: every feature row carries a status and evidence.
6. Open a pull request that says what changed and why, and links its issue with `Closes #<number>` where one exists.

## Ground rules

- The planner must keep working offline as one file. Do not add a build step, a server dependency, GitHub Pages, or a deploy workflow without a recorded decision in `FEATURES.md`.
- Lesson text is written for this planner. Link to outside roadmaps and courses; do not copy their text in.
- No secrets, no `.env` files, no personal files in the repo.

Maintained by Peter Archibong (ArchibongHQ).
