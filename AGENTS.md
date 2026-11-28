# AGENTS.md

Base instructions for explain-me repos. See `README.md` and `src/README.md` for workflow.

Template itself has no run command (exempt from the lesson title rule below). Each lesson must define one serving story for its `src/` demo — a dev command, or build → serve the output dir — and document it in `README.md` under `How demo works` and in `src/README.md` under `## Run`.

Env vars: if a lesson introduces any, commit `.env.example` with a working placeholder and never commit `.env`; record the unset fallback and where production values live.

Decide small things in conversation; switch to formal planning only when the build shape changes (e.g. static → bundled → deploy).

Append `SESSION.md` per prompt/response round. Keep the one-row `LOG-ENTRY.md` summary separate — transcript and pointer stay separate.

Verify by execution before calling it done: build, serve + curl, typecheck — on a clean checkout, not just the dev server.

## README conformance (every lesson)

- Title: `# explain-me-<topic>` + 1-line topic description (this template repo itself is exempt). Web lessons add `**Live demo:** <url>` under the title. With nothing deployed, write `**Live demo:** none — build `<cmd>`, serve `<dir>`; a lesson is not blocked on a host. CLI lessons omit it.
- Elaboration formats (pick fit, don't force all): see `prompt.md`. The README uses exactly these headings — What / Why / How demo works / Verified / Gotchas / Sources / Template friction / Backport — don't invent parallel names. Lesson READMEs omit `## Files`; that section documents the template, not the lesson.
- `How demo works`: `sh` fence with the run command, env line (runtime version, deps, `.env` or none), build-output (servable) or no-build (CLI) statement. Verification evidence lives in `Verified`, not here.
- `Verified`: the commands run on a clean checkout, one line of result each — build, serve + `curl`, typecheck/lint, plus any assertions the build makes. Evidence, not narrative.
- `Gotchas`: dash bullets with `file:line` refs answering the `TOPIC.md` confusions explicitly, pinned to the origin commit recorded in `TOPIC.md`.
- `Sources` order: (1) `src/<demo>` (this repo), (2) origin link, (3) docs consulted.
- `BACKPORT.md`: required at the end of every lesson. Template changes you would make, each with a target file and replacement text, plus what the lesson shipped and what you chose not to propose. Missing file = lesson not done.
- Audience: technical outsider. Never explain general programming; always explain stack-local context.

## Per-topic overrides

<!-- Fill per-lesson with stack-specific commands and explanation method. Example:
- Serving story: `npm run build` → serve `dist/` (or `npm run dev` for dev-server lessons), plus `npm run typecheck`
- Deps: `vite@7` (dev server + build), `tailwindcss@4` (demo styling) — why each is needed
- Env: `.env` location + required vars (e.g. `VITE_SITE_URL`), unset fallback, where production values live
- Delivery: static site (default) / interactive / cli — why this vehicle fits the concept
- Method for this tech: overall / usage examples / code walkthrough / interactive + graphs / gotchas
- Gitignore: append the lines your stack needs (e.g. Node: `node_modules/ dist/` / Python: `__pycache__/ .venv/`)
-->
