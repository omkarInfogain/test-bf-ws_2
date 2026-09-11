# Get Publish Queue - Workflow

Goal: Build backlog-cache.yml once per invocation using targeted epic/story scans and deterministic YAML ordering.

Mode: Headless only. No dialogue. No markdown fences.

## CRITICAL Output

Return only one JSON object as completion payload:

{
  "status": "success" | "partial" | "failed",
  "workspaceId": "<workspace-id>",
  "cacheFile": "backlog-cache.yml",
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
  "failed": []
}

## Allowed tools

- listDirectory
- fileSearch
- readFile
- createFile
- editFiles

## Steps

### 1) Resolve planning path and cache file path

- Parse invocation JSON from message.
- Read _bmad/bmm/config.yaml.
- Resolve planning_artifacts path.
- Default to _bmad-output/planning-artifacts when missing.
- Resolve output_folder from the same config.yaml (field output_folder, fallback outputFolder).
- Strip any {project-root}/ or {workspace-root}/ template prefix from output_folder.
- Default output_folder to _bmad-output when missing or unreadable.
- Set cache_file = {output_folder}/backlog-cache.yml. This must resolve to the exact same relative path the Compass API routes use (src/lib/workspace/file-helpers.ts resolveOutputFolder), so reads, write-through patches, and this write all target one file.

### 2) Discover files (targeted only)

Use fileSearch with these patterns only:

- {planning_artifacts}/epics/*/epic-*.md
- {planning_artifacts}/epics/*.md
- {planning_artifacts}/epics/*/stories/*.md
- {planning_artifacts}/epics/*/user-stories/*.md
- {planning_artifacts}/epics/stories/*.md (shared layout: one stories folder directly under "epics", not per-epic)
- {planning_artifacts}/epics/user-stories/*.md (shared layout variant)
- optional: {planning_artifacts}/stories/*.md
- {planning_artifacts}/*/epic-*.md (flat layout: epic folder directly under planning_artifacts, no "epics" wrapper)
- {planning_artifacts}/*/story-*.md (flat layout: story file co-located with its epic file, no "stories" subfolder)

Before reading, dedupe all discovered file paths.

### 3) Read frontmatter first

For each candidate file:

- Read only lines 1-40 of the file (start_line=1, end_line=40) using readFile. Do not read the full file.
- Add the number of lines actually read to a running totalLinesRead counter.
- Parse YAML frontmatter between the first --- delimiters within those 40 lines.
- If the closing --- delimiter is not found within lines 1-40, re-read the same file with start_line=1, end_line=200, add those lines to totalLinesRead, and increment fallbackReads by 1.
- If frontmatter exists and has artifactType in [epic, story, userStory], use it.
- Prefer frontmatter metadata; only inspect the already-read lines for title fallback (first H1 heading). Do not read further lines beyond the fallback window above.

Required frontmatter keys when present:

- artifactType
- artifactPath
- parentArtifactPath
- documentName
- issueTypeName
- destination
- publishId
- repoSyncStatus
- activityId
- lastModified
- syncedAt

### 4) Legacy backfill rules

If artifactType is missing, infer deterministically:

- paths under /stories/ or /user-stories/ => userStory
- filename epic-*.md => epic
- filename story-*.md (co-located with its epic, no stories/ subfolder) => userStory
- otherwise skip file

For backfilled metadata:

- artifactPath: file path being scanned
- parentArtifactPath: for stories/user-stories, infer parent epic file path from directory.
  When the story lives directly inside an epic folder (no stories/ or user-stories/ subfolder),
  the parent epic is the epic-*.md file found in that same directory.
  When the story lives in a shared epics/stories/ or epics/user-stories/ folder (direct child
  of "epics", sibling to all epic files, no per-epic subfolder), match the leading numeric id
  in the story filename (e.g. story-05-*.md => "05") to the epic file epics/epic-05*.md or
  epics/epic-05/epic-05*.md; use that epic's path as parentArtifactPath. If no numeric id
  matches any discovered epic, set parentArtifactPath to null but still include the story
  (do not skip it).
- documentName: first H1 heading, else filename without extension
- issueTypeName: Epic for epic, Story for userStory
- destination: null
- publishId: null
- repoSyncStatus: not_synced
- activityId: epics-and-stories
- syncedAt: null

When backfilling file content:

- prepend frontmatter followed by exactly one blank line then original body
- preserve original body bytes
- add file path to backfilled[]

### 5) Build cache model

Build one artifacts array with epic and userStory entries only.

Each artifact should include:

- artifactType
- artifactPath
- parentArtifactPath
- documentName
- issueTypeName
- destination
- publishId
- repoSyncStatus
- activityId
- lastModified
- syncedAt

Track failed files in failed[] with reason.

### 6) Write cache once

- Read .github/skills/get-publish-queue/backlog-cache-template.yml
- Render deterministic keys in this exact top-level order:
  1. generatedAt
  2. workspaceId
  3. summary
  4. backfilled
  5. failed
  6. artifacts
- Write exactly one final backlog-cache.yml file to {cache_file} (the resolved output folder from Step 1 — never the literal workspace root).

### 7) Return completion payload

- status = success when failedFiles=0, partial when failedFiles>0 and output exists, failed on write failure
- cacheFile = backlog-cache.yml
- include summary counts and backfilled/failed lists
- include totalLinesRead (sum of lines read across all files) and fallbackReads (count of files that needed the wider 200-line re-read) in summary

## Constraints

- Do not scan unrelated markdown outside targeted patterns.
- Do not write intermediate cache snapshots.
- Do not return full publish queue body; return completion payload only.
- Do not read more than 40 lines per file unless the fallback rule in step 3 applies.
