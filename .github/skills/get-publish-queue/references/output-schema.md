# get-publish-queue: Output Schema

The ENTIRE response is a single raw JSON object. No prose, no markdown, no code
fences. The first character is `{` and the last is `}`.

```json
{
  "status": "success" | "partial" | "failed",
  "workspaceId": "<workspace-id>",
  "generatedAt": "<ISO-8601>",
  "summary": {
    "totalEpics": 0,
    "totalStories": 0,
    "backfilledFiles": 0,
    "failedFiles": 0,
    "totalLinesRead": 0,
    "fallbackReads": 0
  },
  "backfilled": [],
  "failed": [],
  "artifacts": [],
  "pagination": {
    "batchOffset": 0,
    "batchSize": 0,
    "totalEpics": 0,
    "hasMore": false
  }
}
```

## Fields

- `status`: `success` when `failedFiles` is 0; `partial` when `failedFiles` > 0;
  `failed` when discovery itself could not complete.
- `summary.totalEpics` / `totalStories`: counts for the scanned slice. In
  `publish-queue` mode both are 0.
- `summary.totalLinesRead`: sum of lines read across all files.
- `summary.fallbackReads`: count of files that needed the wider 200-line re-read.
- `backfilled[]`: paths of files whose frontmatter was written.
- `failed[]`: `{ "path": "...", "reason": "..." }` per failed file; for a
  `failed` status, one entry describing why discovery could not complete.
- `pagination`: present only when `mode == "backlog"`; omit it entirely in
  `publish-queue` mode. `batchOffset` / `batchSize` echo the values used
  (defaults if omitted), `totalEpics` is the full epic index count, and
  `hasMore = (batchOffset + batchSize) < totalEpics`.

## Artifact entry

Each `artifacts[]` entry has these keys:

| Key | Notes |
|---|---|
| `artifactType` | `epic`, `story`, `userStory` (backlog); `prd`, `architecture`, `product-brief`, `document` (publish-queue) |
| `artifactPath` | path of the scanned file |
| `parentArtifactPath` | parent epic path for stories, else `null` |
| `documentName` | frontmatter value, else first H1, else filename without extension |
| `issueTypeName` | `Epic`, `Story` or `Document` |
| `destination` | frontmatter value or `null` |
| `publishId` | frontmatter value or `null` |
| `repoSyncStatus` | frontmatter value, or `not_synced` when backfilled |
| `activityId` | `epics-and-stories`, `prd`, `architecture` or `product-brief` |
| `lastModified` | frontmatter value |
| `syncedAt` | frontmatter value or `null` |
