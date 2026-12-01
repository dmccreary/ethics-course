# TODO / Known Gaps

Notes left by the Zensical migration (2026-12-01) for genuine pre-existing
content gaps that were found but not fabricated. This file is excluded from
the build by the fleet-standard `**/TODO.md` convention.

## Missing image: `docs/img/cover-preview.png`

`docs/sims/harm-bubble-chart/index.md` and `docs/sims/template/index.md` both
set `image: img/cover-preview.png`, but no such file exists anywhere in the
repo (only `cover.jpg`/`cover.png` and `data-driven-ethics-full.png` do).
Social preview cards for these two pages will have a broken `og:image` until
a real screenshot is generated and saved as `docs/img/cover-preview.png`.

## "Industry Ranking" MicroSim was never built

`CLAUDE.md` and the sims listing (`docs/sims/index.md`) described an
"Industry Ranking Simulation" at `sims/ranking/index.md`, and `mkdocs.yml`'s
nav linked to it too, but `docs/sims/ranking/` never existed on disk. This
broke `mkdocs build --strict` (dead nav target + dead card link). Rather than
fabricate the MicroSim, the migration removed the dead nav entry and the dead
card from `docs/sims/index.md`. The text-based ranking content that does
exist lives at `docs/chapters/02-measuring-harm/ranking.md` (already in nav)
— if an interactive ranking MicroSim is still wanted, it needs to be built
from scratch at `docs/sims/ranking/`.

## `docs/prompts/fairness.md` has an intentionally-unresolved template image link

The `![](./image-01.png)` in this file is part of the prompt's own
instructional template (showing the story generator what panel-image markup
to produce), not a real page asset. It trips `mkdocs build --strict` as a
dead link but is not a Zensical regression — pre-existing before this
migration, left as-is.

## Stale "Chapter 8" label in the capstone quiz

`docs/chapters/09-capstone-project/quiz.md`'s own heading reads "Chapter 8:
Corporate Responsibility and Capstone Project Quiz" even though this content
now lives under chapter 9 (`09-capstone-project/`) — leftover from an earlier
renumbering when 08-fairness was inserted as its own chapter. The quiz page
itself was also missing from `nav:` entirely; it has now been added back
(`Quiz: chapters/09-capstone-project/quiz.md`), but the stale "Chapter 8"
text in its own H1 was left untouched since fixing it is an editorial call,
not a mechanical path fix.
