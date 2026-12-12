# Manifest: where every table and figure comes from

| Paper item | Produced by (section of `project.ipynb`) | Result file and keys |
|---|---|---|
| Table 1 (published, exact replication, one-change ladder with paired step tests, benchmarks, course baseline) | §2 (`exp_kmz2`), §8 (`exp_extra`) | `results/kmz2.json` (`exact`, `exact_linear_z1e3`, `ladder`, `step_diff`); `results/extra.json` (`bench`, `ridge_baseline`) |
| Table 2 (placebo grid with paired gaps and paired difference from buy-and-hold; course-baseline row) | §3 (`exp_main`), §8 (`exp_extra`), §9 (`exp_review`) | `results/main.json` (`grid`); `results/extra.json` (`ridge`); `results/review.json` (`vs_buy_hold`) |
| Table 3 (detection rates, incl. course baseline) | §5 (`exp_sim`, three runs) | `results/sim.json`, `results/sim_dp_strong.json`, `results/sim_ltr.json` |
| Text of §3–4: validation-chosen gamma, buy-and-hold differences, intervals for position correlations, similarities and ridge weights | §9 (`exp_review`) | `results/review.json` (`validation_choice`, `vs_buy_hold`, `position_corr`, `lag1_similarity_g2`, `weights_g2`) |
| Figure 1 (complexity, E1 and E2) | §3 (`exp_main`), §10 (`make_figs`) | `results/main.json` (`curve`) -> `figures/fig_complexity.pdf` |
| Figure 2 (mechanism) | §3, §4, §10 | `main.json` (`grid`), `mech.json` (`similarity`, `weights`) -> `figures/fig_mechanism.pdf` |
| Appendix A (review response), B (implementation details), C (derivations) | text | - |
| Appendix D: placebo definitions, Table 4 (Monte Carlo precision), Table 5 (every cell of Table 2 with its interval), Table 6 (E2 detection rates), Table 7 (joint bands for all four families), Table 8 (paired B and J gaps at every gamma), Table 9 (paired gap of random-feature ridge over the course baseline, `review.json` `vs_ridge`); each with a course-baseline row | §3, §5, §8 | `main.json` (`grid.*.mc_se`, `joint`); `extra.json` (`ridge`, `ridge_baseline`); `sim*.json` |
| Appendix E: Table 10 (attribution), Table 11 (intercept variants), Table 12 (input ablation) | §4 (`exp_mech`), §6 (`exp_attr`), §8 | `attr.json` (`attribution`); `mech.json` (`intercept`, `ablation`); `extra.json` (`ridge`, `ridge_baseline`) |
| Appendix F: Table 13 (post-2020 subsample), Table 14 (complexity curve with intervals, every P in Figure 1) | §3, §8 | `extra.json` (`post`, `ridge`); `main.json` (`curve`, `curve_increase_12_to_12000`) |
| Appendix G: Table 15 (matched networks), Table 16 (ex-ante implementation and costs), Figure 3 | §7 (`exp_mlp2`), §8, §10 | `mlp2.json`; `extra.json` (`implementation`); `figures/fig_cumpnl.pdf` |
| Appendix H: Table 17 (pre-specified retrospective check, 1931-1949) | §4 (`exp_mech`), §8 | `mech.json` (`fresh`), plan in `prereg_fresh.json`; `extra.json` (`ridge.fresh`) |
| LaTeX table bodies | §10 (`make_tables`) | `paper_tables/*.tex` (generated from the JSON files; no hand-copied numbers) |
| Monthly forecasts | §10 (`export_forecasts`), §8 | `results/forecasts_monthly.csv` (averaged positions), `results/main_forecasts.npz` (every draw), `results/ridge_forecast.npy` (course baseline) |

All code is in `project.ipynb`; its sections run in this order. Each experiment is one function (`exp_kmz2`, `exp_main`, `exp_mech`, `exp_sim`, `exp_attr`, `exp_mlp2`, `exp_extra`, `exp_review`) followed by a cell that displays its results.
