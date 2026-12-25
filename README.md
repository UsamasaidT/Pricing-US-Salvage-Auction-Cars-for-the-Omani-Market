# Pricing US Salvage-Auction Cars for the Omani Market

A leakage-checked benchmark of gradient-boosted trees and tabular deep learning.

COMP6601 (Programming for Data Scientists) final project, Sultan Qaboos University.
Usama Said Al Makhzomi and Ali Talib Alharrasi. Supervisor: Dr. Hamza Zidoum.

## Research questions

**RQ1 (prediction).** Can supervised tabular models predict Omani advertised asking price more accurately than fixed-markup and same-model median baselines, and does damage information reduce held-out MAE?
- H0: no model reduces expected MAE versus the strongest prespecified baseline; H1: at least one model reduces it.
- Practical success: ≥10% lower held-out MAE, with uncertainty reported.

**RQ2 (damage pricing).** How do observed damage type and severity proxies associate with positive US final bids and Omani asking prices after adjustment for vehicle characteristics, and do associations differ across markets?
- H0: $\beta_{\text{interaction}}=0$; H1: $\beta_{\text{interaction}}\neq0$ (two-sided).

## The dataset is private

**The Excel dataset is not in this repository and cannot be published on GitHub.** It contains vehicle identification numbers and records that we have no confirmed right to redistribute. It is submitted directly to the course instructor. Git ignores the `data/` folder.

The notebook reads one file, `data/CarsDataset.xlsx`, compiled from bid.cars and sooq-cars.com. One sheet (`Cars`), 5,684 rows and 29 columns:

| Group | Columns |
|---|---|
| Vehicle | `make`, `model`, `year`, `trim`, `exterior_color`, `fuel_type`, `transmission`, `drive_type`, `engine_displacement_l`, `cylinders`, `horsepower_hp`, `odometer_miles`, `vin` |
| Damage | `primary_damage`, `secondary_damage`, `loss_type`, `start_code`, `keys_present` |
| Auction | `auction_date_iso`, `auction_provider`, `sale_document`, `location` |
| US price and valuation | `final_bid_usd`, `final_bid_omr`, `actual_cash_value_usd`, `estimated_repair_cost_usd` |
| Derived from the bid (not used as inputs) | `customs_omr`, `vat_omr` |
| Target | `sooq_price_omr`, the Omani asking price |

## Main results

- **RQ1.** CatBoost reached a test mean absolute error of 641 Omani rials (95% CI 576–714), 34.3% below the best baseline (CI 29.3–39.1%).
- **Damage information.** Recorded damage labels gave no significant gain on the test set once the US bid and the insurer's cash value were known.
- **RQ2.** The planned analysis found no significant difference in how the two markets price damage (p = 0.138), but the result reversed once implausible bids were removed (p < 0.001). The second question remains open.

**Known data issue.** 610 of the 5,114 cars with a known cash value have a bid above that value, which is implausible for a damaged car. We could not verify the individual bids against the source. The RQ1 comparison is robust to removing the implausible ones, but the RQ2 result is not. See Steps 5.1 and 14 of the notebook.

## Repository layout

| Path | Contents |
|---|---|
| `COMP6601_Salvage_Import_Pricing.ipynb` | The whole study, Steps 0–15, committed without outputs; includes the tuned settings (Step 9) |
| `requirements.txt` | Exact library versions |
| `data/` | Not in the repository; create it and save the Excel file here |
| `outputs/` | Not in the repository; the notebook writes its result files, tables and figures here |

## How to reproduce

1. Create a `data/` folder and save the private dataset as `data/CarsDataset.xlsx`.
2. With Python 3.13, run `pip install -r requirements.txt`.
3. Open `COMP6601_Salvage_Import_Pricing.ipynb` and choose *Run All*. It uses the tuned settings stored in Step 9 and takes under an hour on a laptop CPU. A second run takes a few minutes, because predictions are cached locally.

Every results table, figure and number in the report is shown in the notebook and saved in `outputs/`.

Options: set `RUN_TUNING = True` in Step 0 to repeat the Optuna search (a few more hours), or the environment variable `FAST=1` for a smoke test (its numbers are not meaningful, and it overwrites the saved result files).

All random seeds are fixed (42–46).
