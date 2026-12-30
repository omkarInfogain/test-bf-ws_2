# Step 06 — Validate and return the completion payload

**Goal:** return the single JSON object the caller persists.

## Actions

1. Set `status`: `success` when `failedFiles` is 0, `partial` when `failedFiles` > 0, `failed` when discovery itself could not complete.
2. Fill `summary`: `totalEpics`, `totalStories`, `backfilledFiles`, `failedFiles`, `totalLinesRead` (sum across all files), `fallbackReads`.
3. Include `backfilled[]`, `failed[]` and the full `artifacts` array from step 5. It is the caller's sole source of scan results for this batch.
4. When `mode == "backlog"`, include `pagination: { batchOffset, batchSize, totalEpics, hasMore }`. `batchOffset` / `batchSize` echo the values used (defaults if omitted), `totalEpics` is the index count from step 2, and `hasMore = (batchOffset + batchSize) < totalEpics`. Omit `pagination` entirely when `mode == "publish-queue"`.
5. Set `workspaceId` and `generatedAt` (ISO-8601).
6. Run `checklist.md` against the assembled payload.

## HALT

**HALT if** any checklist box is false: fix the payload, then re-run the
checklist. If it cannot be fixed, return `status: "failed"` with the reason in
`failed[]`.

## Output

Emit the JSON object only: first character `{`, last character `}`, no prose,
no markdown, no code fences. This is the end of the skill.
