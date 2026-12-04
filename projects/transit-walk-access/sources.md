# Data Sources Registry

Tracks every input dataset used by this analysis. Companion to `sources.yml`
(machine-readable) -- this file is the human-readable record of vintage,
status, and who to contact when a source goes stale.

**Status legend**

| Symbol | Meaning |
|---|---|
| ✅ | Current -- no action needed |
| ⚠️ | Placeholder or potentially stale -- verify/replace before final run |
| 🔴 | Missing / blocked -- data not yet received |
| 📦 | Archived -- kept for reference, superseded by a REST-downloaded layer |

---

| Dataset | Cache path | Source | Vintage | Status | Contact / Action |
|---|---|---|---|---|---|
| Wasatch Front MAZs | `_data/remote/maz.gpkg` | WFRC `WasatchFrontMAZ` REST service (layer 0) | Live REST (14,332 features as of 2026-12-04) | ✅ | Representative points derived from polygons |
| Wasatch Front TAZs | `_data/remote/taz.gpkg` | WFRC `WasatchFrontTAZ` REST service (layer 0) | Live REST (3,562 features as of 2026-12-04) | ✅ | Used only for county (`CO_NAME`) and the Salt Lake County outline |
| TDM stop boardings | `_data/raw/v1000-C33_transit_brding_summary_node.csv` | `WF-TDM-Documentation/_large_files/v1000/v1000-C33/3-modechoice/_transit_brding_summary_node.csv` | v1000 calibration run C33 (file dated 2026-03-31) | ⚠️ | Temporary working copy -- replace with the final TDM file |
| TDM node locations (stops) | `_data/raw/WFv1000_MasterNet_20260430_Node.*` | `WF-TDM-Development/1_Inputs/3_Highway/GIS/` | v1000 master network 2026-04-30 | ⚠️ | Temporary working copy -- matches all 3,694 boarding nodes |
