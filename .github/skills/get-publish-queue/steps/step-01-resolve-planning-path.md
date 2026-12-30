# Step 01 — Resolve the request and planning path

**Goal:** parse the invocation and resolve where the planning artifacts live.

## Actions

1. Parse the JSON in the invocation message. Hold `workspaceId`.
2. Extract `mode` (`backlog` | `publish-queue`). Default to `backlog` if absent.
3. Extract `batchOffset` (integer, default 0) and `batchSize` (integer, default 15). They apply only when `mode == "backlog"`; ignore them in `publish-queue` mode.
4. Load `config.yaml` from `config_source` (`{project-root}/_bmad/ignis/config.yaml`); if absent, load `{project-root}/_bmad/bmm/config.yaml`.
5. Resolve `planning_artifacts` from it. If the key is missing, default to `_bmad-output/planning-artifacts`.

## HALT

**HALT if** the invocation JSON cannot be parsed, or `mode` is present but not
one of the two allowed values: return the `failed` payload with the reason in
`failed[]`.

**HALT if** neither config file can be read AND the default planning path does
not exist: return the `failed` payload.

## Next

Proceed to `step-02-discover-files.md`.
