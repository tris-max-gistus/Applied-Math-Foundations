# data/

## Real data (USGS, station 13206000, Boise River at Glenwood Bridge)
- `primary-time-series.csv`: gage height (parameter code 00065), one reading every 15 minutes, 1 April to 15 May 2026 (4,320 readings; times are UTC and the notebooks show them as Boise local time). This is the default for the river notebooks. Approval status is **Provisional**: USGS may revise these values.
- `field-measurements.csv`: staff-gage readings taken by USGS field crews at the same station. Not used by the notebooks yet.

Source: U.S. Geological Survey, USGS Water Data. Provisional data are subject to revision.

## Synthetic fallback
- `SAMPLE_synthetic_river.csv` is **SYNTHETIC**. It is not real USGS data. It stands in so the
  notebooks always run if the real file is missing. It has 15-minute readings (Apr 1 - Jun 30, 2025), rounded to 0.01 ft,
  with a 7-hour gap on May 3.

## Using your own file
Put a downloaded USGS gage-height file here (or, in Colab, upload it in the Files panel) and set
`DATA_FILE` in the Settings cell of the river notebooks. Also set `SEASON_START` and `SEASON_END`.
- The loader recognizes the older USGS tab-separated format, CSV files with a time column and a
  gage-height column, and the newer one-row-per-measurement format (parameter code 00065).
  If it picks the wrong columns, set `TIME_COLUMN` / `LEVEL_COLUMN` in the loading cell.
- In Colab, if a file isn't found locally, the notebook looks for the same path in this GitHub repository.
