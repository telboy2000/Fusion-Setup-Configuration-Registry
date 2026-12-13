# Financials Configuration Extract — Orchestration Sequence

The skill runs as a gated, read-only state machine. Each step carries a rule ID
(indexed in `ora_rule_registry.json`).

| # | Rule ID | Step | Required behavior | On failure |
|---|---|---|---|---|
| 1 | FCE.PREFLIGHT_AUTH | Preflight auth | Authenticate via `core.auth`; confirm exact target environment and release. | stop (fail-closed) |
| 2 | FCE.PRIVILEGE_GATE | Privilege gate | `core.diagnostics.role-access-check` for FSM setup-export access. Missing access stops the run before any export. | stop (fail-closed) |
| 3 | FCE.SCOPE_RESOLVE | Resolve scope | Load the 18-area map; apply the `extract_scope` override; default is all 18. Unknown areas are rejected with the valid list. | stop |
| 4 | FCE.DATA_APPROVAL | Run-plan + data approval gate | Disclose the number of export processes, environment, and release; templates run automatically; configured-data export runs only with **explicit approval** (data may contain sensitive values). | stop until approved |
| 5 | FCE.AREA_SWEEP | Per-area sweep | For each in-scope area, invoke `functional-area-export` -> template package, plus data package when approved. Capture process_id, terminal status, row counts, and artifact paths per area. | fail-soft (record and continue) |
| 6 | FCE.NO_AUTO_REPLAY | No auto-replay | Never automatically replay a failed, timed-out, or uncertain export. Reconcile an in-flight or already-accepted process before any resubmission. | stop for that area |
| 7 | FCE.AGGREGATE | Aggregate + register | Write each package under `areas/<area>/{template,data}/`; register each as a `configuration_export` via the artifact registry and version managers. | fail-soft |
| 8 | FCE.MANIFEST | Manifest report | Emit `extraction-manifest.md`: one row per area with code, template status, data status, process IDs, row counts, paths, timestamps, warnings. | stop |
| 9 | FCE.SUMMARY | As-built summary | Read-only interpretation of exported data for headline facts; flag anything unreadable or ambiguous rather than guessing. | continue (note gaps) |
| 10 | FCE.PERSIST | Persist + account | Update project state (`exports`, `reports`); write skill-run and token-usage records; report the manifest path. | stop |

## Safety gates

- **Fail-closed on preflight** — auth, environment, and privilege checks (rules 1-2) must pass before anything runs.
- **Fail-soft per area** — a single area's export failure (rule 5/7) is recorded as `failed` or `incomplete` in the manifest and the sweep continues; it never aborts the snapshot.
- **Explicit approval for data** — templates are automatic; configured-data export requires explicit approval with a sensitive-data disclosure (rule 4).
- **Never auto-replay** — reconcile accepted, in-flight, or timed-out export processes before any resubmission (rule 6).
- **Completeness honesty** — poll to terminal status with full pagination; partial results are marked `incomplete`, never silently truncated.
- **No secrets in artifacts** — no credentials or tokens are written into the snapshot or logs.
