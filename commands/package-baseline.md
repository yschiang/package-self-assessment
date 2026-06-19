---
description: Run a Package Baseline 上線成熟度自評 (package release-maturity self-assessment).
---

Start a **Package Baseline self-assessment** for the user's package, driven by the
`package-baseline-assessment` skill bundled in this plugin.

Follow the skill's workflow exactly:

1. First read `references/scoring-rubric.md` — that is the single source of truth for
   all scoring (dimension bands, caps, threshold table, improvement mappings).
2. Guide the user **one question at a time** through the four scored dimensions
   — T (testing), D (deployment safety), M (monitoring), C (change automation) —
   plus the recorded-only I (impact), which sets the passing threshold.
3. For every cap that pulls a score down, surface a concrete "do this now" improvement.
4. Produce the three outputs: the self-contained HTML snapshot (from
   `assets/result-snapshot-template.html`), the machine-readable JSON block, and the
   tab-separated sheet row.

Remember: this is a self-improvement tool with **no external consequence** — not for
ranking or performance review. The goal is to drive improvement actions on weaknesses.

$ARGUMENTS
