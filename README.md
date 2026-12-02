# Discharge

Calculate stream discharge from conservative salt-slug tracer injections and use calculated discharge alongside nearby USGS stream gages.

## Project Structure

- `discharge-calculations.qmd` — Quarto/R workflow that reads HOBO conductivity exports from `Data/Slugs/`, matches each injection window in `Data/discharge.csv`, computes discharge (`L/s`) and modal velocity (`m/s`), and updates `Data/discharge.csv` in place.
- `Modeling-Discharge.qmd` — Quarto/R workflow that pairs discrete slug discharge in `Data/discharge.csv` with 5–15 minute USGS instantaneous discharge (`00060`), fits linear and log-log (power-law) models, and writes continuous predictions to `Data/modeled_discharge.csv`.
- `Data/discharge.csv` — Master key and results table containing site metadata, slug injection windows, salt mass, reach length, and calculated `modal_v_ms` and `discharge`.
- `Data/modeled_discharge.csv` — Continuous 5–15 minute modeled discharge (`L/s`) for each site across May–October 2026 (`pred_noint_ls`, `pred_int_ls`, `pred_log_ls`).
- `Data/water_level.csv` — Barometrically compensated 15-minute water level (`depth_m`) derived from `Data/Pressure/`.
- `Data/Cache/usgs_uv_discharge.csv` & `Data/Cache/koma_baro.csv` — Cached USGS instantaneous discharge (`00060`) and KOMA barometric pressure data.
- `Data/Slugs/` — Exported HOBO conductivity `.csv` files (raw `.hobo` files are stored in `Data/Slugs/HOBO/`). A single CSV may contain multiple slug injections.
- `Data/Conductivity/` — Continuous summer conductivity logger `.csv` and `.hobo` records (`Data/Conductivity/hobo/`).
- `Data/Pressure/` — Water-level pressure logger exports.
- `Data/tracer_discharge.xlsx` — Reference Excel workbook (`INJ Q1`–`INJ Q4`, `FLOW`) defining the 0th-moment discharge and modal velocity formulas.
- `Docs/` — Background notes (`Measuring Discharge with Conservative Tracers.md`, `brainstorm.md`, `Discharge curves.pdf`).

## How to Run / Add New Slugs

1. Export your HOBO logger data as a `.csv` file into `Data/Slugs/` (any filename works; timestamps are expected in `GMT-05:00`).
2. Add a new row to `Data/discharge.csv` with the input columns:
   - `location` — Site name (e.g., `elm-bridge`, `elm-school`, `gcp`)
   - `date` — Sample date (e.g., `5/21/26`, `05212026`, or `2026-05-21`)
   - `sample_id` — Sample identifier (e.g., `elm-bridge_05212026`)
   - `slug_start`, `slug_end` — Start and end times of the breakthrough curve (`HH:MM` or `HH:MM:SS`)
   - `salt_mass_g` — Mass of injected NaCl in grams
   - `length (m)` — Reach length between injection and logger in meters
   *(Leave `modal_v_ms` and `discharge` blank; optional `background_cond` and `file` columns are also supported if needed.)*
3. Render or run `discharge-calculations.qmd` (requires `readr`, `dplyr`, `tidyr`, `lubridate`, `stringr`, `purrr`, `tibble`). Re-running updates `modal_v_ms` and `discharge` in `Data/discharge.csv` in place while keeping your input columns intact.

## Calculation Method

Following `tracer_discharge.xlsx` (`INJ Q1`–`INJ Q4`):
- **Background-corrected conductivity** ($\mu\text{S cm}^{-1}$): $\Delta\text{EC}(t) = \max(\text{EC}(t) - \text{EC}_{\text{bg}},\, 0)$, where $\text{EC}_{\text{bg}}$ defaults to the conductivity at `slug_start`.
- **Concentration** ($\text{mg L}^{-1}$): $C(t) = \Delta\text{EC}(t) / 2$
- **0th moment** ($\text{mg L}^{-1}\text{ s}$): $M_0 = \sum_{i=2}^{n} \frac{C_{i-1} + C_i}{2}\,(t_i - t_{i-1})$
- **Discharge** ($\text{L s}^{-1}$): $Q = \dfrac{\text{salt mass (g)}}{M_0 / 1000}$
- **Modal velocity** ($\text{m s}^{-1}$): $v_{\text{modal}} = \dfrac{\text{length (m)}}{t_{\text{peak}} - t_{\text{start}}}$

## Continuous Discharge Modeling

1. After updating `Data/discharge.csv` with `discharge-calculations.qmd`, render or run `Modeling-Discharge.qmd` (requires `dataRetrieval`, `readr`, `dplyr`, `tidyr`, `lubridate`, `stringr`, `purrr`, `tibble`, `ggplot2`).
2. `Modeling-Discharge.qmd` uses cached USGS data in `Data/Cache/usgs_uv_discharge.csv` when present; set `REFRESH_USGS <- TRUE` in the `setup` chunk to re-download from NWIS.
3. **USGS Gage Pairings**:
   - `elm-bridge`, `elm-school` $\rightarrow$ `06610765` (Little Papillion Creek at Ak-Sar-Ben at Omaha)
   - `gcp` $\rightarrow$ `06610732` (Big Papio at Fort Street, downstream; `06610720` Big Papio near Bennington is also fetched for upstream comparison)
4. **Models Compared**:
   - Ordinary linear: $Q_{\text{site}} = \beta_0 + \beta_1 Q_{\text{USGS}}$ (`pred_int_ls`)
   - Zero-intercept linear: $Q_{\text{site}} = \beta_1 Q_{\text{USGS}}$ (`pred_noint_ls`)
   - Log-log (power-law): $Q_{\text{site}} = a\,Q_{\text{USGS}}^{b}$ back-transformed with Duan's smearing estimator (`pred_log_ls`)
