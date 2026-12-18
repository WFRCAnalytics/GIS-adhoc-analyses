# transit-walk-access

Four methods (nearest stop, average, boarding-weighted average, logsum) for
walk distance and time from each MAZ to nearby transit stops. One CSV per method.

## What / why

For each MAZ representative point, find the transit stops reachable within a
cutoff walk distance and compute the average walk distance and walk time to
those stops, weighted by each stop's ridership.

Method decisions (2026-12-04):

- MAZs: the `WasatchFrontMAZ` REST service (14,332 MAZs), not the revised
  `maz-numbering` file.
- Origins: `representative_point()` of each MAZ polygon.
- Distance: straight-line, computed in EPSG:26912 metres and converted to
  miles (1 mi = 1,609.344 m); no reprojection.
- Cutoff: 0.88 miles (2026-12-18; was 2 miles), the 95th percentile of walk
  access/egress distance from `3-walk-access-cutoffs.qmd` in
  `WFRCAnalytics/DATA-OBS-Prep-For-TDM`. Reported distances in miles.
- Methods (2026-12-15 update: split into four CSVs, fields `maz_id`,
  `time_wtransit_acc`, `dist_wtransit_acc`): nearest, unweighted mean,
  boarding-weighted mean, and logsum (see the page and the example workbook
  `Example Logsum Walk Access to Transit Calculation.xlsx`). All parameters are
  set in the Parameters cell of `index.qmd`.
- MAZ ID field is `maz_id` (renamed from `MAZID` in the REST service).
- Weighting: boarding-weighted mean, sum(d_i * b_i) / sum(b_i), over stops
  within the cutoff; b_i = daily walk-access boardings per stop.
- Walk time: weighted distance / 2.5 mph * 60 (TDM `walkspeed`,
  `WF-TDM-Development/1_Inputs/0_GlobalData/GeneralParameters.block`).
- Boardings: walk-access only, summed over periods and routes, from the TDM
  v10.0-beta.2 base year 2023 run; stop locations from the v1000 master
  network nodes (2026-11-25), joined on `N`.

## Data sources

See `sources.yml` (machine-readable registry) and `sources.md` (human
registry with vintage/status/contact).

- MAZs and TAZs: `WasatchFrontMAZ` / `WasatchFrontTAZ` REST services, via
  `ensure_layers(["maz", "taz"])`
- Stop boardings and stop locations: TDM files in `_data/raw/`

## Layout

```
_data/
  raw/         offline/manual source data (TDM stops/ridership) -- git-tracked
  remote/      REST-downloaded via ensure_layers() -- gitignored, reproducible.
               Delete a .gpkg to force a fresh download.
  processed/   intermediate outputs -- gitignored
output/        final deliverables (CSV/GeoJSON/figures) -- git-tracked by default
index.qmd      renders as a page on the site
```

## Running

```bash
uv run quarto preview projects/transit-walk-access/index.qmd
```
