---
name: get-publish-queue
description: >-
  Use when the Compass application requests the backlog (epics and stories) or
  the publish queue (PRD, architecture, product brief) for a workspace.
  Scans the planning artifacts and returns their metadata as a single JSON
  completion payload. Headless only.
module: ignis
phase: 4-implementation
agent: ignis-sm
allowed-tools: listDirectory readFile fileSearch editFiles
max-steps: 40
metadata:
  risk-level: low
  headless-only: true
---

# get-publish-queue

Scan a workspace's planning artifacts through the MCP filesystem tools and
return their metadata directly in the completion payload. No cache file is
produced; the caller persists the result. This is a headless-only skill with no
interactive dialogue.

- **Modes:** `backlog` (epics and user stories, batched) and `publish-queue`
  (PRD, architecture, product brief; single pass, never batched).
- **Scale control:** in `backlog` mode the caller may pass `batchOffset` and
  `batchSize`. Only that slice of epics, and its own stories, is scanned per
  invocation. The completion carries a `pagination` object so the caller knows
  whether to invoke again. This keeps the tool-call count bounded on large
  workspaces.

## Critical rules (apply throughout)

- **Output is one raw JSON object.** First character `{`, last character `}`.
  No prose, no markdown, no code fences, nothing before or after. This holds on
  failure too: return `status: "failed"` with the reason in `failed[]`.
- **Targeted discovery only.** Use only the path patterns in
  `steps/step-02-discover-files.md`. Never scan unrelated markdown.
- **Bounded reads.** Read lines 1-40 of a file. Widen to lines 1-200 only under
  the fallback rule in step 3. Never read a whole file.
- **Slice discipline.** In `backlog` mode, read no file that belongs to an epic
  outside the requested slice.
- **Write scope.** The only permitted write is the legacy frontmatter backfill
  in step 4, and the original body bytes must be preserved. Write nothing else.
- **Silent execution.** Do not narrate steps. Emit only the final JSON.

## Inputs

- Invocation message containing JSON: `mode` (`backlog` | `publish-queue`,
  default `backlog`), `batchOffset` (default 0), `batchSize` (default 15), and
  `workspaceId`.
- `config_source`: `{project-root}/_bmad/ignis/config.yaml`, falling back to
  `{project-root}/_bmad/bmm/config.yaml`, for `planning_artifacts`.
- `references/output-schema.md`: the completion payload contract.
- `checklist.md`: the pre-return validation gate.

## Execution

Run the steps in order, loading each shard just-in-time. Every `Action` is
mandatory. Stop immediately on any `HALT` until its condition is resolved; in
this headless skill a HALT means return the `failed` payload.

1. `steps/step-01-resolve-planning-path.md`: parse the request, resolve `planning_artifacts`.
2. `steps/step-02-discover-files.md`: mode-gated, batched file discovery.
3. `steps/step-03-read-frontmatter.md`: bounded frontmatter reads.
4. `steps/step-04-legacy-backfill.md`: infer and write missing frontmatter.
5. `steps/step-05-build-artifacts.md`: build the `artifacts` array.
6. `steps/step-06-return-payload.md`: run `checklist.md`, return the JSON.

## Output

A single JSON completion object matching `references/output-schema.md`,
including the full `artifacts` array for the requested slice.
