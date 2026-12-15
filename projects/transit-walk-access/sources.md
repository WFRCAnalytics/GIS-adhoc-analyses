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
| TDM stop boardings | `_data/raw/___v10.0-beta.2__Base Year__2023___transit_brding_summary_node.csv` | TDM v10.0-beta.2 model run, base year 2023 | 2023 base year (file dated 2026-12-03) | ✅ | Node-level boardings by route, period and access mode |
| TDM node locations (stops) | `_data/raw/WFv1000_MasterNet_20261125_Node.*` | TDM v1000 master network | 2026-11-25 | ✅ | Matches every node with walk boardings |
| Logsum example workbook | `Example Logsum Walk Access to Transit Calculation.xlsx` (not kept in the repo) | As received from David Ory by email, Dec 9, 2026 | 2026-12-09 | ✅ | Defines the logsum formula and parameters (in-vehicle coefficient, walk multiplier, threshold, penalty); the page's quality checks reproduce its worked example, but its own parameter values (3.5 mph, 15-min threshold) are not used |
| TDM mode choice coefficients | `1_Inputs/0_GlobalData/4_ModeChoice/coeffs/MC_Coefficients_*.txt` for HBW, HBO, HBC, NHB (WF-TDM-Development, not copied here) | TDM repo, branch `feature/python-conversion`, commit 64a963c5 (2026-12-14) | 2026-12-14 | ✅ | Logsum coefficients: simple average of the four purposes. In-vehicle -0.045 / -0.035 / -0.025 / -0.040 give -0.03625; walk is 2x that (-0.0725) in the first mile and 1.5x again (-0.10875) beyond. Revisit if a purpose-specific or trip-weighted average is preferred |
