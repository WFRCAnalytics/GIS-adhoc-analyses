# transit-walk-access

Ridership-weighted average walk distance and time from each MAZ to the
transit stops within a walk cutoff.

## What / why

For each MAZ representative point, find the transit stops reachable within a
cutoff walk distance and compute the average walk distance and walk time to
those stops, weighted by each stop's ridership. Detailed method TBD.

## Data sources

See `sources.yml` (machine-readable registry) and `sources.md` (human
registry with vintage/status/contact).

- MAZs: `WasatchFrontMAZ` REST service, via `ensure_layers(["maz"])`
- Transit stops and ridership: TDM (manual files in `_data/raw/`)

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
