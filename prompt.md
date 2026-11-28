# Universal first prompt

Agent instructions for explain-me lessons. The user starts the lesson with the first message documented in `README.md`. All variable context lives in `TOPIC.md`. Tech-specific agent instructions live in `AGENTS.md`.

---

Step 0 — resolve placeholders before explaining. If `TOPIC.md` is still blank template, take the topic from the user's message as the seed, ask targeted questions to fill Tech / Delivery / Origin / mental model / confusions, write `TOPIC.md`, then proceed. If the user names an origin file, resolve it to a commit SHA (`.../blob/<sha>/path`), record the SHA under **Origin link**, and cite every `file:line` against that SHA. If you fetch the file to read it, confirm you got the pinned commit — CDN copies of `main` can serve stale. If any template comments (`<!-- ... -->`) are still present after that, stop and ask rather than guessing the tech.

Then read `TOPIC.md` and `AGENTS.md` in this repo.

Explain the topic in `TOPIC.md` for a competent engineer who is new to this language/stack. Assume general fluency (no hand-holding on basics); explain every stack-specific idiom, jargon term, and piece of implicit context on first use, with a familiar analogue where one exists.

Pick the elaboration formats that fit this tech best (don't force all of them):
- overall explanation
- usage examples
- code walkthrough
- interactive examples and graphs

Plus always: gotchas / edge cases — answer the confusions in `TOPIC.md` explicitly.

Then:
1. Build a minimal demo in `src/` following `src/README.md` (one concept, one serving story — a dev command, or build → serve the output dir — minimal deps with versions + why each is needed, env requirements recorded), plus the `Delivery` vehicle from `TOPIC.md` (default: static site).
2. Fill `README.md` sections following the conformance rules in `AGENTS.md`: What / Why / How demo works / Verified / Gotchas / Sources (+ Template friction + Backport).
3. Fill tech-specific notes in `AGENTS.md` under `## Per-topic overrides`.
4. Append the session to `SESSION.md` (one entry per prompt/response round).
5. Propose a 2-3 line human summary for `LOG-ENTRY.md`.
6. End by asking how the template can improve, and write it in `README.md` under `### Template friction` (short reader-facing note — one line per pain).
7. Write `BACKPORT.md` before you call the lesson done. No exceptions, including a lesson with nothing to propose (write the file saying so and why). One section per improvement, each with the template file it targets and the replacement text, then what you deliberately did not propose. `Template friction` is the note; `BACKPORT.md` is the reviewable proposal. A lesson without `BACKPORT.md` is not finished.

Keep explanations concrete and tied to the demo. Generated artifacts must be reproducible (generating script committed + documented, true source marked). Verify by execution before calling it done: build, serve + curl, typecheck — on a clean checkout, not just the dev server. Look at the built page in a browser — both themes, a narrow width — and run an accessibility pass; contrast failures hide in small mono text. Anything the page states that can be computed from the artifact — counts, classes, totals, fallbacks — should be asserted in the build, so a wrong claim fails the build. If the subject changes after round 1 — the origin gains a method, a confusion turns out wrong — amend `TOPIC.md` and continue as round N. Don't fork a second lesson for the delta. Write `BACKPORT.md` last; the lesson is not done without it.
