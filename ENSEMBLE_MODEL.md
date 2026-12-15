# Azoth — Routed Ensemble

## How a file is scored

1. `cleave` identifies the file's format — `elf`, `pe`, `pdf`, `javascript`, and so on.
2. `route_policies.json` identifies the base decisions for that format and the routes they use.
3. Each allowed route scores the file with its own model and feature spec.
4. Scan evaluates the base decisions (or general fallback) and maps the resulting coordinate to the first firing FPR using `config.json`.

A route is one of: the general model, a filegroup specialist (`filegroups/<name>`), or a filetype specialist (`filetypes/<name>`). Specialists are trained only on files of their domain; the general model is trained on everything.

## Selection and reporting

Policy search selects route combinations and thresholds on dev raw scores from the exact exported ensembles. The locked test partition is used only to report saved decisions, without fitting a new calibrator, threshold, or combiner. Models, feature specs and policies stay fixed during publication.

## Routing policies

Per filetype per level, `azoth_route_policy_search.py` picks one of these policy forms by recall at the shared FP allowance, with F1 and fp-count tiebreaks. The chosen policy and its calibrated thresholds are written to `route_policies.json` and read by Scan at scan time:

- `joint_or_at_fp_N` — OR-rule across the allowed routes, with per-route thresholds sharing a total allowance of N observed false positives in the decision pool. The common case.
- `learned_blend_at_fp_N` — a logit blend `σ(b + Σ wᵢ · logit(pᵢ))` over raw route probabilities, thresholded to hit the shared FP allowance. Wins when route scores are complementary in a way a simple OR misses.
- `filetype_only` / `filetype_only_at_fp_N` — the specialist fires alone.
- `general_only`, `group_only`, `or_general_primary`, `group_primary_with_escape` — the single-route or single-primary variants.
- `calibrate_inherited` — the level inherits its threshold from a stricter level (no fresh calibration was warranted).
- `no_policy` — no configuration meets the shared FP allowance at this level; the route does not fire at this severity.

## False-positive rates

Scan compares the false-positive-rate level at which a file first fires on the served curve with the requested false-positive-rate level, which targets that many false positives per 100 million benign files. FPR0 targets 0.5 per 100 million.

Default: FPR500 (targeting 500 false positives per 100,000,000 benign files). See [LEVELS.md](LEVELS.md) for sensitivity levels, the false-positive-rate reference, and calibration diagnostics.
