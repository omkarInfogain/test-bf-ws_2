# Step 04 — Legacy backfill

**Goal:** give files that lack `artifactType` deterministic metadata. Only the
rules for the current `mode` apply; step 2 already restricted discovery, so the
other mode's files will not appear.

## Actions: infer `artifactType`

`mode == "backlog"`:

- path under `/stories/` or `/user-stories/` => `userStory`
- filename `epic-*.md` => `epic`
- filename `story-*.md` (co-located with its epic, no `stories/` subfolder) => `userStory`
- otherwise skip the file

`mode == "publish-queue"`:

- `prd.md`, or any file under a `prd/` folder => `document`, `activityId: prd`
- `architecture.md`, or any file under an `architecture/` folder => `document`, `activityId: architecture`
- filename starts with `product-brief` => `document`, `activityId: product-brief`
- otherwise skip the file

## Actions: backfilled metadata

- `artifactPath`: the file path being scanned
- `parentArtifactPath`: for stories, infer the parent epic file path:
  - Story directly inside an epic folder (no `stories/` or `user-stories/` subfolder): the parent is the `epic-*.md` in the same directory.
  - Story in a shared `epics/stories/` or `epics/user-stories/` folder (direct child of `epics`, sibling to all epic files): match the leading numeric id in the story filename (e.g. `story-05-*.md` => `05`) to `epics/epic-05*.md` or `epics/epic-05/epic-05*.md`, and use that epic's path.
  - If no numeric id matches any discovered epic, set `parentArtifactPath` to `null` but still include the story. Do not skip it.
- `documentName`: first H1, else filename without extension
- `issueTypeName`: `Epic` for epic, `Story` for userStory, `Document` for document
- `destination`: `null`
- `publishId`: `null`
- `repoSyncStatus`: `not_synced`
- `activityId`: `epics-and-stories` for epic/userStory; `prd` / `architecture` / `product-brief` for documents
- `syncedAt`: `null`

## Actions: writing the file

1. Prepend the frontmatter followed by exactly one blank line, then the original body.
2. Preserve the original body bytes.
3. Add the file path to `backfilled[]`.

## Failure handling

If a write fails, add `{ "path", "reason" }` to `failed[]`, still include the
artifact in the array using the in-memory metadata, and continue.

## Next

Proceed to `step-05-build-artifacts.md`.
