# Battery RUL Console v2

Early-cycle lithium-ion life prediction: FastAPI backend + dependency-free web UI (Chart.js vendored), one process, one command.

## Run
**Windows:** double-click `run.bat` (creates a virtual environment, installs dependencies on first run, starts the server, opens the browser). **Mac/Linux:** `./run.sh`. Needs Python 3.10+.

Manual steps:
```bash
cd backend
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m uvicorn app.main:app --port 8000             # open http://localhost:8000
```
First start retrains the models (~2 min) if the shipped artifacts were built with different library versions; after that it starts instantly.
Docker: `docker build -t rul . && docker run -p 8000:8000 rul`. Tests: `cd backend && pytest`. Retrain manually: `python -m app.training`.

## Datasets
| id | contents |
|---|---|
| `mit_all` | 138 cells, MIT-Stanford LFP/graphite 18650 (from your zip), first 50 cycles |
| `mit_b1` / `mit_b2` / `mit_b3` | the three experimental batches (46 / 48 / 44 cells) evaluated separately |
| `up_*` | anything you upload (Upload tab or `POST /api/datasets/upload`): scored zero-shot, validated if `cycle_life` is present |

Upload columns: `battery_id, cycle, IR, QC, QD, Tavg, Tmin, Tmax, chargetime` (+ optional `C1, Q1, C2, cycle_life`). A template is at `/api/template.csv`.
NASA PCoE / CALCE / Severson raw `.mat` files are **not bundled** (not available when this was built); convert them to the CSV schema above and upload.

## Charging protocols
The Protocols tab compares random-split CV with **leave-protocol-out CV** (whole charging protocols held out together, so replicate cells cannot leak). For Gradient Boosting, R² falls from about 0.69 to 0.53, so expect lower accuracy on a charging protocol the model has not seen.

## When the raw MIT-Stanford files arrive
1. Get the batch `.pkl` files (use the dataset authors' LoadData script to convert `.mat` and to apply the paper's cell exclusions).
2. `python tools/convert_severson.py batch1.pkl batch2.pkl batch3.pkl --out merged.csv` (first 50 cycles, this project's schema).
3. Upload `merged.csv` in the Upload tab to score it, or replace `backend/data/raw/mit_stanford_early50.csv` and run `python -m app.training` to retrain on it.
The converter handles per-cycle summaries only. True ICA (dQ/dV from within-cycle curves) is not implemented yet; it needs those curves. `backend/tests/test_convert.py` checks the converter on a small synthetic fixture, not real data.

## NASA PCoE battery data (included, every file)
`backend/data/nasa/cleaned_dataset/` holds all 7,565 cycle CSVs plus `metadata.csv` and the per-group READMEs (`extra_infos/`); `backend/data/sp1/` holds the SP20-1 initial-capacity workbook. 34 cells, five ambient temperatures, varied discharge loads, one identical charge protocol.
- **Quality gate:** 21 of 34 cells have a usable capacity trajectory (rest are listed with reasons in the NASA tab). SOH is cell-relative (capacity / the cell's own early capacity) because discharge conditions differ.
- **Real ICA:** dQ/dV from the constant-current charge (Savitzky-Golay, order 3) over 4.00-4.19 V, plus constant-voltage-phase, coulomb-counting and temperature features, each also as a change from the cell's own first 5 cycles.
- **Result (leave-battery-out CV):** SOH estimation R2 ~0.81, error ~4 SOH points. Most signal comes from charge/CV-phase shifts; ICA adds little. Remaining-life prediction (cells reaching 80% SOH, n=10) does **not** beat a cycle-count baseline and is not recommended. The paper's first-50-cycles life prediction is not trainable here (3 of the 10 cells end before cycle 50).
- Retrain: `python -m app.nasa_train` (features are cached in `backend/artifacts/nasa_features.csv`; delete it to re-extract, about 15 s).
- API: `/api/nasa/summary`, `/api/nasa/oof`, `/api/nasa/cells/{id}`, `/api/nasa/cells/{id}/ica`, `POST /api/nasa/predict-soh` (send the current charge cycle plus the cell's first 1-10 charge cycles as reference).

## What changed vs the old stack
- Honest evaluation: repeated stratified 5-fold CV (x3), preprocessing fit inside folds, model picked on CV; charts and tiers use **out-of-fold** predictions, never training-set ones.
- Real generalization tests: per-batch CV, leave-one-batch-out, window sweep (10-50 cycles) with the *same* feature set, protocol-feature ablation.
- Added Elastic Net baseline, log-cycle-life target, 80% quantile intervals with measured coverage.
- API: input validation, plausible-range clamping, no debug mode, configurable CORS/tiers (`CORS_ORIGINS`, `TIER_GOOD`, `TIER_POOR`).
- Portable: no hard-coded paths; models auto-retrain on library-version mismatch.

## Limits you should know (all visible in the UI)
- Features come from per-cycle summaries, **not dQ/dV curves**, so this is not the paper's ICA pipeline. True ICA needs raw voltage-capacity sweeps.
- Leave-one-batch-out R2 is negative for every model: random-split accuracy (~0.69) does not transfer to a new batch.
- Nominal 80% intervals cover ~68% of cells.
- Tiers use RUL = predicted life - 50 with thresholds 600 / 250 cycles (arbitrary defaults).
- Final models are trained on all MIT-Stanford cells; the explorer's "final model" rows are therefore in-sample for built-in cells.
