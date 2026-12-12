# What Must a Placebo Preserve in Short-Window Market Timing?

ESE 4020 final project (Teddy). Random-feature ridge trained on 12 months appears to time the U.S. stock market (Kelly, Malamud and Zhou, 2024); Nagel (2025) argues it is mechanically volatility-timed momentum. This project reproduces the published result to its reported precision, changes one convention at a time, and asks which properties of the predictor panel a placebo must preserve for the model to make similar trades.

## Files
- `ESE_4020_Final_Project_Paper.pdf`: the paper
- `project.ipynb`: **all the code in one notebook**; reproduces every number, table and figure (reads saved results by default; set the `RUN` flags to `True` to rerun everything, about 2.5 hours on two cores)
- `results/`: result files (JSON), monthly forecasts (`forecasts_monthly.csv`, `main_forecasts.npz`), the pre-specified retrospective-check plan (`prereg_fresh.json`)
- `figures/`, `paper_tables/`: generated figures and LaTeX tables used in the paper
- `requirements.txt`: pinned package versions
- `MANIFEST.md`: which notebook section and result file produce each table and figure
- `PredictorData2025.xlsx`: Goyal-Welch monthly data
- `baseline.ipynb`, `baseline.png`: baseline checkpoint (first-draft design)

## Data sources
**Goyal-Welch data** (redistributed here with attribution). Direct link: https://docs.google.com/spreadsheets/d/1qwpl2R_DNujpU5YUkk8lacP1tTeMb9iJ. On Amit Goyal's website (https://sites.google.com/view/agoyal145) it is the "Updated data (up to 2025)" link under Goyal and Welch (2008), "A Comprehensive Look at the Empirical Performance of Equity Premium Prediction".

**KMZ replication code and data** (needed only for the exact replication in Table 1; not redistributed here). Download "Replication Code" from the supporting information of Kelly, Malamud and Zhou (2024), *Journal of Finance* 79(1), doi:10.1111/jofi.13298, and unzip it into a folder `kmz_replication/` in the repository, so that `kmz_replication/Code/EmpiricalAnalysis/Step1_Predictions/GYdata.mat` exists.

## How to run
Requires Python 3.13.

**Step 1.** Get the repository and install the pinned packages:

```
git clone https://github.com/TJHS/ESE-4020-Final-Project.git
cd ESE-4020-Final-Project
pip install -r requirements.txt
```

**Step 2.** Run the notebook (about one minute; it reads the saved results and rebuilds every table and figure):

```
jupyter nbconvert --to notebook --execute project.ipynb --output project_run.ipynb
```

To open it interactively instead, run `pip install notebook`, then `jupyter notebook project.ipynb`, and run all cells.

**Step 3 (optional).** To recompute everything from scratch, set the flags in `RUN` (first code cell) to `True` and run all cells again (about 2.5 hours on two cores). Section 2 needs the KMZ files described above in `kmz_replication/` and skips with a message if they are missing. Every experiment fixes its random seeds, so a rerun reproduces the saved numbers exactly.

Penalties are chosen on validation targets 1950-1979; the test period (targets 1980-2025) was not used to tune penalties or to fix the pre-specified test, but it was reused for the exploratory analyses. The pre-specified test, fixed in the 16 October proposal before any test-period result, is the real model against a noise placebo and against buy-and-hold at KMZ's published setting (gamma = 2, T = 12, P = 12,000); the final Gaussian (G) placebo implementation (AR(1) fitted through 1979, Kendall adjustment, identities) and the two aggregations were settled afterward. Everything else (the convention ladder, the B, J and W placebos, both aggregations, other gamma and P, intercept and input variants, the simulation study) was added after seeing results and is exploratory; the 1931-1949 retrospective check was specified before its data were evaluated, but its penalties and AR(1) fits use later data. The block placebo (B) draws residual blocks from the whole sample, so it is a retrospective diagnostic, not a real-time procedure. Placebo AR(1) models are fitted on data through 1979. `MANIFEST.md` lists which notebook section produces each table and figure.
