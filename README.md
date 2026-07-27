# Global Wildfire Monitoring & Risk Model for 2026

A complete pipeline: live satellite fire data -> analysis -> visualization -> a
grid-based wildfire **risk model** (predicts where fires are likely, not just
where they currently are).

## 1. Get live data flowing (2 minutes)

1. Go to https://firms.modaps.eosdis.nasa.gov/api/area/ and enter your email.
   You get a free `MAP_KEY` back instantly (no approval wait).
2. Set it as an environment variable:
   ```bash
   export FIRMS_MAP_KEY=your_key_here
   ```
3. Run the pipeline on the last 60 days of real global fire detections:
   ```bash
   pip install -r requirements.txt
   python main.py --live --days 60
   ```

Don't have a key yet / just want to see it work? Run on synthetic data instead:
```bash
python main.py --sample --days 120
```
(That's what generated the example outputs in `output/` right now.)

## 2. What you get

| File | What it is |
|---|---|
| `output/fire_map.html` | Interactive world map of detections, open in any browser |
| `output/daily_trend.png` | Global fire activity + intensity over time |
| `output/hotspot_density.png` | Where detections are concentrated (grid heatmap) |
| `output/risk_map_latest.csv` | Every grid cell scored 0-1 for fire risk "tomorrow" |

Console output also prints FRP (fire intensity) stats, top hotspot cells,
day/night detection split, and the risk model's held-out accuracy.

## 3. How the risk model works

It's a **grid-cell classifier**, not a black box:

1. The world is binned into cells (`--cell-deg`, default 2° ≈ 220km at the
   equator — coarser is faster to train, finer is more precise but needs
   more historical data to avoid noise).
2. For every (cell, day), features are built **only from information
   available before that day** (no leakage):
   - `recent_fire_rate` — how often this cell has burned in the last 14 days
   - `neighbor_fire_rate` — same, for the 8 surrounding cells (fire spreads)
   - `doy_sin` / `doy_cos` — seasonality (cyclically encoded day-of-year)
   - `abs_latitude` — rough climate-zone proxy
3. A Gradient Boosted Trees classifier predicts P(fire) per cell.
4. Evaluation is **time-based** (train on earlier dates, test on later ones)
   — never a random split, since randomly splitting a spatiotemporal problem
   leaks the future into training and makes accuracy look fake-good.

On the synthetic test data this scores ROC-AUC ~0.92. Real FIRMS data will
likely be noisier but the same approach holds.

### The single biggest upgrade you could make
This model only looks at fire *history*. The next step up is adding **weather
and drought data** — temperature, humidity, wind speed, and a dryness index —
which are the actual physical drivers of ignition and spread. Good free
sources:
- NOAA / NWS or Open-Meteo API for temperature, humidity, wind (easy REST APIs)
- Copernicus Climate Data Store — Fire Weather Index (built specifically for this)
- ERA5 reanalysis for historical weather backfill matching your fire history

You'd join weather-by-cell-by-day onto the same panel `risk_model.py` builds,
add the columns to `FEATURE_COLS`, and retrain — the rest of the pipeline
doesn't change.

## 4. Files

- `fetch_data.py` — pulls live/historical data from the FIRMS API
- `analyze.py` — daily counts, FRP stats, spatial hotspot binning
- `visualize.py` — interactive map, trend chart, density heatmap
- `risk_model.py` — grid panel construction, feature engineering, model training/scoring
- `make_sample_data.py` — synthetic FIRMS-shaped data for testing without a live key
- `main.py` — runs the whole thing end to end

## 5. Keeping it live / automated

For a genuinely "live" dashboard, schedule `python main.py --live --days 1`
to run every few hours (cron, GitHub Actions, etc.), appending to a running
CSV of historical detections so the risk model's `recent_fire_rate` feature
keeps accumulating real history over time.
