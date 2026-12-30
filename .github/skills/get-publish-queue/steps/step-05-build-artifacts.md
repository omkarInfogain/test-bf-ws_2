# Step 05 — Build the artifacts array

**Goal:** assemble one `artifacts` array for this invocation.

## Actions

1. Build epic and story entries only when `mode == "backlog"`, or document entries only when `mode == "publish-queue"`.
2. Give each entry the keys listed in `references/output-schema.md` (Artifact entry): `artifactType`, `artifactPath`, `parentArtifactPath`, `documentName`, `issueTypeName`, `destination`, `publishId`, `repoSyncStatus`, `activityId`, `lastModified`, `syncedAt`.
3. Take values from frontmatter where present, else from the step 4 backfill.
4. Count `totalEpics` and `totalStories` for the scanned slice (both 0 in `publish-queue` mode).
5. Keep the `failed[]` entries gathered so far; each has a path and a reason.

## Next

Proceed to `step-06-return-payload.md`.
