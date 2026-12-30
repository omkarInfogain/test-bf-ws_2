# Step 03 — Read frontmatter first

**Goal:** collect each candidate's metadata with the smallest possible read.

## Actions

For each candidate file:

1. Read only lines 1-40 (`start_line=1`, `end_line=40`) with `readFile`. Do not read the full file.
2. Add the number of lines actually read to the running `totalLinesRead` counter.
3. Parse YAML frontmatter between the first `---` delimiters within those lines.
4. If the closing `---` is not found within lines 1-40, re-read the same file with `start_line=1`, `end_line=200`, add those lines to `totalLinesRead`, and increment `fallbackReads` by 1.
5. If frontmatter exists and its `artifactType` matches the current mode's expected types, use it:
   - `backlog`: `epic`, `story`, `userStory`
   - `publish-queue`: `prd`, `architecture`, `product-brief`, `document`
6. Prefer frontmatter metadata. Use the already-read lines only for the title fallback (first H1). Do not read beyond the fallback window.

Frontmatter keys to collect when present: `artifactType`, `artifactPath`,
`parentArtifactPath`, `documentName`, `issueTypeName`, `destination`,
`publishId`, `repoSyncStatus`, `activityId`, `lastModified`, `syncedAt`.

## Failure handling

If a file cannot be read or its frontmatter cannot be parsed, add
`{ "path", "reason" }` to `failed[]` and continue with the next file. Do not
abort the whole scan for a single file.

## Next

Proceed to `step-04-legacy-backfill.md`.
