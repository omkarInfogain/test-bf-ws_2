---
name: get-publish-queue
description: 'Generate backlog-cache.yml from epic and story artifacts using a cache-first pattern. Headless only.'
allowed-tools: listDirectory readFile fileSearch createFile editFiles
max-steps: 40
metadata:
  risk-level: low
  headless-only: true
---

# Get Publish Queue

## Overview

Scans a workspace's epic and story planning artifacts via MCP filesystem tools and writes a deterministic backlog cache file to the resolved output folder (see workflow.md Step 1 — never the literal workspace root).

- Input focus: backlog activity (epics-and-stories)
- Output artifact: backlog-cache.yml
- Scope control: path-filtered discovery for epics and user stories only

This is a headless-only skill with no interactive dialogue.

## Why This Exists

Compass backlog loading must be fast and predictable on large workspaces. Instead of re-scanning files on every page load, this skill performs the heavy scan once and writes backlog-cache.yml. API routes then read the cache file in a single call.

## Output Contract

This skill is consumed programmatically by the application. The ENTIRE response must be a single raw JSON object.

No prose, no markdown, and no code fences.

- First character of response must be `{`
- Last character must be `}`
- No text before or after the JSON object
- Response is a completion payload, not the full publish queue body

Expected completion shape:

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

## Execution

Perform all steps in ./workflow.md silently.

CRITICAL:
- Write backlog-cache.yml to the resolved output folder (not the literal workspace root) using the dedicated backlog template approach defined in workflow.md
- Use targeted epic/story file discovery only
- Output only the final completion JSON object
