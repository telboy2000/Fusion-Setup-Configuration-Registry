---
skill_id: "erp.financials.configuration-extract"
name: "Financials Configuration Extract"
description: "Orchestrates a full-Financials configuration snapshot by sweeping all functional-area exports (templates and configured data) and consolidating them into a manifest and as-built summary."
layer: "pillar"
pillar: "ERP"
offering: "Financials"
type: "export"
execution_mode: "hybrid"
owner_team: "ERP Financials pillar team"
version: "0.1.0"
inputs:
  - "fusion_environment_context"
  - "project_context"
  - "extract_scope"
  - "execution_options"
outputs:
  - "configuration_export_set"
  - "extraction_manifest"
  - "as_built_summary"
  - "process_log"
  - "diagnostics"
  - "skill_run_record"
  - "token_usage_record"
depends_on:
  - "shared.setup-export.functional-area-export"
  - "core.auth.fusion-oauth-authentication"
uses_core:
  - "core.auth.fusion-oauth-authentication"
  - "core.diagnostics.role-access-check"
  - "core.project-mgmt.artifact-registry-manager"
  - "core.project-mgmt.artifact-version-manager"
  - "core.project-mgmt.project-state-manager"
persists_project_state: true
token_usage_tracking:
  enabled: true
  granularity: "per_skill_run"
  artifact_type: "token_usage_record"
  default_location: "project/{project_id}/artifacts/shared/token-usage/current/token-usage-log.md"
  estimation_method: "chars/4 estimate unless exact tokenizer or API accounting is available"
  required_fields:
    - "activity_start_time"
    - "skill_id"
    - "task"
    - "trigger"
    - "artifacts_written"
    - "files_read"
    - "estimated_input_tokens"
    - "estimated_output_tokens"
    - "estimated_total_tokens"
    - "estimation_method"
    - "notes"
state_updates:
  - "exports"
  - "reports"
  - "token_usage_records"
workspace_outputs:
  - artifact_type: "configuration_export"
    default_location: "project/{project_id}/artifacts/pillars/erp/financials/configuration-extract/current/areas/"
    versioning_policy: "major-new-version-minor-confirm-update"
  - artifact_type: "report"
    default_location: "project/{project_id}/artifacts/pillars/erp/financials/configuration-extract/current/"
    versioning_policy: "major-new-version-minor-confirm-update"
  - artifact_type: "skill_run"
    default_location: "project/{project_id}/state/runs/"
    versioning_policy: "append-only"
  - artifact_type: "token_usage_record"
    default_location: "project/{project_id}/artifacts/shared/token-usage/current/token-usage-log.md"
    versioning_policy: "append-only"
oracle_supplied_guidance_files:
  - purpose: "Enforced orchestration sequence and gates"
    location: "ora-resource/ora_orchestration_sequence.md"
  - purpose: "Authoritative functional-area scope resolution map"
    location: "ora-resource/ora_scope_resolution.md"
  - purpose: "Preflight and per-area error handling"
    location: "ora-resource/ora_error_handling.md"
applicability:
  industries:
    - "All"
  countries:
    - "All"
  fusion_releases:
    - "Current Oracle Fusion Cloud release"
side_effects: []
required_privileges: []
---

# Financials Configuration Extract

## Purpose

Produce one consolidated "as-built" configuration snapshot of the Financials
offering by sweeping every Financials functional area and packaging each area's
template and configured-data exports, plus a manifest and a readable summary.

This skill is an orchestrator. It owns no export logic; it drives
`shared.setup-export.functional-area-export` once per functional area and
aggregates the results. Its `type` is `export` because its dominant deliverable
is a configuration export snapshot within the extraction/export capability family.

## When to Use

Use this skill when a project needs a full, point-in-time picture of how
Financials is configured in an environment — for review, documentation,
handover, or as the input to later planning — rather than exporting a single
functional area with `functional-area-export`.

## Orchestration Summary

1. Authenticate and confirm the target environment and release.
2. Verify FSM setup-export access.
3. Resolve the functional-area scope (default: all 18 areas).
4. Present the run plan; obtain explicit approval before exporting configured data.
5. For each area, run `functional-area-export` (template always; data only if approved).
6. Register each export and write it under `areas/<area>/{template,data}/`.
7. Emit the extraction manifest and the as-built summary.
8. Persist project state and record token usage.

See `ora-resource/ora_orchestration_sequence.md` for the enforced sequence and
gates, `ora-resource/ora_scope_resolution.md` for the area scope map, and
`ora-resource/ora_error_handling.md` for failure handling.

## Inputs

- `fusion_environment_context`
- `project_context`
- `extract_scope` (optional list of functional areas; default = all 18)
- `execution_options` (`include_templates` default true; `include_data` default false until approved)

## Outputs

- `configuration_export_set`
- `extraction_manifest`
- `as_built_summary`
- `process_log`
- `diagnostics`
- `skill_run_record`
- `token_usage_record`

## Implementation Notes

Extraction is read-only: no setup-data import or configuration mutation
(`side_effects: []`). Server-side FSM export (ESS) processes are the only
external effect. Track token usage for any generated project artifact or
skill-run record using the manifest policy.
