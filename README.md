[README.md](https://github.com/user-attachments/files/36070273/README.md)
# murb-overheating-explorer
CIVE 503 Host for GS 500
# Overheating and TEDI explorer (round 2)

`dist/explorer_r2.html` is the whole page: one file, no internet or server needed (double-click it, email it, or put it
on a course page). Nothing has been published.

## Rebuild (PowerShell, from the project folder)
```
$env:WOODMURB_ROUND="r2"; $env:PYTHONPATH="src"
python scripts\export_web_model.py --force     # models + tables + 1,328 parity cases -> web/model_r2.json (checks the export)
python scripts\build_web.py --force            # inlines web/src/* and the model -> web/dist/explorer_r2.html
python -m pytest -p no:cacheprovider tests/test_web_export.py
```
Browser self-test: open `explorer_r2.html#selftest` (served: `python -m http.server 8503 --directory web/dist`). It
runs every parity case in JavaScript against the Python predictions. Pass = every suite within 0.5 h, TEDI within 0.05
kWh/m². 3 Dec 2026: PASS, largest differences 0.0006 h and 0.002 kWh/m².

## Files
- `src/features.js`: line-by-line port of `zone_table()` (suite_model.py) and `features()` / `physics_features()`.
- `src/models.js`: the 3 neural networks (overheating hours, worst of 18 suites) and the 2,000 XGBoost trees (TEDI).
- `src/ui.js`, `src/page.html`, `src/style.css`: the page. Typical building = the deck's (scripts/pilot.py BASE).
- If the models are retrained, re-run the two scripts above; nothing in the page holds model numbers.

## Limits shown on the page
Screening tool, not a code-compliance calculation; no cooling, openable windows only, corridor air fixed at 20 %;
"near the limit" = within 20 h of 200 h (every wrong pass/fail call on the 3,517 test buildings was within 17.6 h).
Corner-suite cross-ventilation may be 5 to 10 h optimistic near 200 h (corner test, 3 Dec).

## Trade-offs section (NSGA-II fronts, added 4 Dec 2026)
"Find trade-offs for this building" runs NSGA-II in 4 background workers (one per climate) over the 18 envelope and
passive inputs, holding the page's building fixed (storeys, plan, rotation, WWR, gains, corridor supply). Search with
network 0 only, final front re-scored with all 3 networks (population 100 x 200 generations = 20,000 designs per climate).
If a browser refuses Blob workers, the search runs on the page in 30 ms slices (slower). Same building -> same front.
Spec: docs/superpowers/specs/2026-12-04-nsga2-fronts-web-design.md. Code: src/nsga2.js, src/worker.js, ui.js (Trade-offs).

Python reference (pymoo, 200 x 300 generations, plus 200,000 random designs):
```
python scripts\nsga2_front.py [--storeys 6 --width 18 --length 60 --rotation 45 --wwr-long 0.5 --wwr-end 0.3 --gains 5 --corridor 0.35]
python scripts\nsga2_front.py --check-set    # 3 check buildings -> web/nsga2_reference.json (used by #frontcheck)
python scripts\nsga2_front.py --fixture      # decode fixture -> web/nsga2_fixture.json (used by #nsgatest)
```
Outputs go to results_r2/analysis/nsga2/<building tag>/: front_<climate>.csv (tedi, hours, the 18 inputs; the building
and the other inputs are in summary.json["building"] and scripts/pilot.py BASE), summary.json, pareto_nsga2.png.

Checks (4 Dec): `#nsgatest` 14/14 PASS; `#frontcheck` PASS on 3 buildings x 4 climates (hypervolume 0.972-1.001 of
Python's, lowest passing TEDI within 0.56 kWh/m2; 79-104 s per building on an idle 8-core laptop); `#selftest` PASS;
Python typical building: 0 of 200,000 random designs beat the front in any climate. Not tested: opening the page as a
file (file://) in Chrome/Edge, where the worker-or-fallback path is decided by the browser.
