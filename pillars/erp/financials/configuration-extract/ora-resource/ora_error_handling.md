# Financials Configuration Extract — Error Handling

| Condition | Handling | Resulting area status |
|---|---|---|
| Authentication failure | Stop the run; surface the failure and a safe retry path. No exports attempted. | run aborted |
| Missing export privilege for an area | Mark the area and continue with the remaining areas (fail-soft). | skipped-unauthorized |
| Export process timeout | Record the last known status and a safe next-check path; do not auto-replay. | incomplete |
| Export process failure | Capture and persist the available process log and status; continue with remaining areas. | failed |
| Unreadable or ambiguous data during the as-built summary | Note the gap explicitly in the summary; never fabricate configuration facts. | (summary note only) |

## Principles

- Preflight failures (auth, environment, privilege) are fail-closed: the run
  stops before any export.
- Per-area failures are fail-soft: they are recorded in the manifest and the
  sweep proceeds.
- Partial exports are reported as `incomplete`, never silently truncated.
