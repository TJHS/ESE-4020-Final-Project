# Manifest: where every table and figure comes from

| Paper item | Produced by (section of `project.ipynb`) | Result file and keys |
|---|---|---|
| Table 1 (published, replication, one-change ladder with paired step tests, E1 and E2 intervals, benchmarks, course baseline) | §2 (`exp_kmz2`), §8 (`exp_extra`) | `results/kmz2.json` (`exact`, `exact_linear_z1e3`, `ladder`, `step_diff`); `results/extra.json` (`bench`, `ridge_baseline`) |
| Table 2 (placebo grid with paired gaps and paired difference from buy-and-hold; course-baseline row) | §3 (`exp_main`), §8 (`exp_extra`), §9 (`exp_review`) | `results/main.json` (`grid`); `results/extra.json` (`ridge`); `results/review.json` (`vs_buy_hold`) |
| Table 3 (detection rates, incl. course baseline) | §5 (`exp_sim`, three runs), §10 | `results/sim.json`, `results/sim_dp_strong.json`, `results/sim_ltr.json` |
| Text of §3–4: validation-chosen gamma, buy-and-hold differences, intervals for position correlations, similarities and ridge weights | §9 (`exp_review`) | `results/review.json` (`validation_choice`, `vs_buy_hold`, `position_corr`, `lag1_similarity_g2`, `weights_g2`) |
| Figure 1 (complexity, E1 and E2) | §3 (`exp_main`), §10 (`make_figs`) | `results/main.json` (`curve`) -> `figures/fig_complexity.pdf` |
| Figure 2 (mechanism) | §3, §4, §10 | `main.json` (`grid`), `mech.json` (`similarity`, `weights`) -> `figures/fig_mechanism.pdf` |
| Appendix A (review response), B (implementation details), C (derivations) | text | - |
| Appendix D: placebo definitions, Table 4 (Monte Carlo precision), Table 5 (every cell of Table 2 with its interval), Table 6 (E2 detection rates), Tables 7–8 (Wilson intervals for every detection rate, E1 and E2), Table 9 (Newcombe intervals for differences between detection rates; computed in `make_tables` from the rates), Table 10 (joint bands for all four families), Table 11 (paired B and J gaps at every gamma), Table 12 (paired gap of random-feature ridge over the course baseline, `review.json` `vs_ridge`); each with a course-baseline row | §3, §5, §8 | `main.json` (`grid.*.mc_se`, `joint`); `extra.json` (`ridge`, `ridge_baseline`); `sim*.json` |
| Appendix E: Table 13 (attribution, R² with intervals), Table 14 (intercept variants, R² and placebo Sharpe ratios with intervals), Table 15 (input ablation) | §4 (`exp_mech`), §6 (`exp_attr`), §8, §9b (`exp_uncert`) | `attr.json` (`attribution`); `mech.json` (`intercept`, `ablation`); `extra.json` (`ridge`, `ridge_baseline`); `uncert.json` (`attribution`, `intercept`) |
| Appendix F: Table 16 (post-2020 subsample, buy-and-hold and paired differences), Table 17 (complexity curve with intervals, every P in Figure 1) | §3, §8, §9b | `extra.json` (`post`, `ridge`); `uncert.json` (`post`); `main.json` (`curve`, `curve_increase_12_to_12000`) |
| Appendix G: Table 18 (matched networks), Table 19 (ex-ante implementation and costs, turnover with intervals), Figure 3 | §7 (`exp_mlp2`), §8, §9b, §10 | `mlp2.json`; `extra.json` (`implementation`); `uncert.json` (`turnover`); `figures/fig_cumpnl.pdf` |
| Appendix H: Table 20 (pre-specified retrospective check, 1931-1949, with placebo and buy-and-hold intervals) | §4 (`exp_mech`), §8, §9b | `mech.json` (`fresh`), plan in `prereg_fresh.json`; `extra.json` (`ridge.fresh`); `uncert.json` (`fresh`) |
| LaTeX table bodies | §10 (`make_tables`) | `paper_tables/*.tex` (generated from the JSON files; no hand-copied numbers) |
| Monthly forecasts | §10 (`export_forecasts`), §8 | `results/forecasts_monthly.csv` (averaged positions), `results/main_forecasts.npz` (every draw), `results/ridge_forecast.npy` (course baseline) |

All code is in `project.ipynb`; its sections run in this order. Each experiment is one function (`exp_kmz2`, `exp_main`, `exp_mech`, `exp_sim`, `exp_attr`, `exp_mlp2`, `exp_extra`, `exp_review`, `exp_uncert`) followed by a cell that displays its results.
