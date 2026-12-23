# Batch phase test record - sample

| Step | Action | Expected | Result |
|---|---|---|---|
| 1 | Start phase with permissives healthy | Phase enters RUNNING | Pass |
| 2 | Remove a permissive | Phase holds / does not advance | Pass |
| 3 | Press Hold | State changes to HELD | Pass |
| 4 | Press Restart | Phase returns to RUNNING | Pass |
| 5 | Complete condition true | Phase completes | Pass |

Generic test record format. No client recipe or phase data.
