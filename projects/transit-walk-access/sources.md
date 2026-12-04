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
| Transit stops | `_data/raw/` (TBD) | TDM | TBD | 🔴 | Awaiting TDM export |
| Stop-level ridership | `_data/raw/` (TBD) | TDM | TBD | 🔴 | Awaiting TDM export |
