# Step 02 — Discover files (targeted, mode-gated, batched)

**Goal:** build the candidate file list for this invocation, and nothing more.

## Actions: `mode == "backlog"`

1. **Epic index (cheap first pass).** Before any `fileSearch`, call `listDirectory` once on `{planning_artifacts}/epics/`. This confirms the nested layout (`epics/<epic-folder>/...`) and lists epic names without reading content.
   - If the directory exists and is non-empty, use its entries, sorted alphabetically/numerically by name (stable order across invocations), as the epic index.
   - If it does not exist, or the layout is flat (epic files directly under `{planning_artifacts}/`, no `epics/` wrapper), fall back to a `fileSearch` sweep of the patterns below to build the index. Do not guess epic names.
   - Record `totalEpics` as the number of distinct epics found.
2. **Apply the batch slice.** Keep only the epics at positions `[batchOffset, batchOffset + batchSize)` of the index. All later steps apply ONLY to these epics and their own stories. Do not discover or read any file belonging to an epic outside the slice.
3. **Discover the slice's files.** Use `fileSearch` scoped to the sliced epics. Where the layout allows, target each sliced epic's own folder (e.g. `{planning_artifacts}/epics/<epic-folder>/*.md`) instead of a workspace-wide glob. Use these patterns as the reference set when a layout cannot be scoped per epic:
   - `{planning_artifacts}/epics/*/epic-*.md`
   - `{planning_artifacts}/epics/*.md`
   - `{planning_artifacts}/epics/*/stories/*.md`
   - `{planning_artifacts}/epics/*/user-stories/*.md`
   - `{planning_artifacts}/epics/stories/*.md` (shared layout: one stories folder directly under `epics`)
   - `{planning_artifacts}/epics/user-stories/*.md` (shared layout variant)
   - optional: `{planning_artifacts}/stories/*.md`
   - `{planning_artifacts}/*/epic-*.md` (flat layout: epic folder directly under `planning_artifacts`)
   - `{planning_artifacts}/*/story-*.md` (flat layout: story co-located with its epic file)
   - `{planning_artifacts}/Epic*/*.md`

## Actions: `mode == "publish-queue"`

Ignore `batchOffset` / `batchSize` entirely. Single pass, no batching. Use only:

- `{planning_artifacts}/prd.md` (single-file PRD)
- `{planning_artifacts}/prd/*.md` (sharded PRD)
- `{planning_artifacts}/architecture.md` (single-file architecture doc)
- `{planning_artifacts}/architecture/*.md` (sharded architecture doc)
- `{planning_artifacts}/product-brief*.md` (agents may append app-name/date suffixes, e.g. `product-brief-care-giver-app-2026-04-24.md`)

## Common

Dedupe all discovered file paths before reading.

## HALT

**HALT if** `listDirectory` and the fallback `fileSearch` both error (as
opposed to returning empty): return the `failed` payload. An empty result is
not a failure; it yields `status: "success"` with empty `artifacts`.

## Next

Proceed to `step-03-read-frontmatter.md`.
