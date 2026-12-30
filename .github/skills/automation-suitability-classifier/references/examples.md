# Automation Suitability Classifier — Golden Test Set (rubricVersion 1.0)

Labelled stories with agreed expected outputs. The Story 46.8 test runner invokes the skill (temperature 0) against every classification example and asserts that `classification` and `confidence` match; it also checks that the IDs in `triggeredRules` equal `expectedTriggeredRules`. **All examples must pass** before a rubric version ships.

How to run an example:

1. Strip the `expected*` and `notes` fields — what remains is the `ClassifierInput` payload.
2. Compute `{ i3Fired, a4Signal, a5Signal }` with the classify route's mechanical pre-checks (see `./rubric.md`) and add them to the payload, exactly as production does.
3. Invoke the skill and compare.

Examples 1–10 are the mandatory cases from the story spec. Examples 11–22 are modelled on real Compass stories (sprint, Jira, Ignis Hub, git and agent-proxy work in this repo) and fill in the remaining rule / signal combinations. Signal values are listed in each `notes` field as `A1..A5`; when a hard rule fires A1–A3 are reported `false` (not evaluated).

## Coverage

| # | Key | Expected | Confidence | Rules / signals exercised |
|---|---|---|---|---|
| 1 | COMP-4601 | interactive | high | I1 + I2 (+ I5) |
| 2 | COMP-4602 | interactive | high | I6 — auth token rotation |
| 3 | COMP-4603 | automation | medium | 8 SP: A1 + A2 + A3, A4 and A5 false |
| 4 | COMP-4604 | automation | high | UI with signed-off design reference: I5 not fired, A1–A5 |
| 5 | COMP-4605 | interactive | high | I3 — TBD in AC |
| 6 | COMP-4606 | interactive | high | I2 — Spike |
| 7 | COMP-4607 | interactive | high | I6 — data migration |
| 8 | COMP-4608 | automation | high | API route, A1–A5, 5 SP |
| 9 | COMP-4609 | interactive | low | A1 + A5 only (n = 1) |
| 10 | COMP-4610 | automation | medium | A1 + A2 + A3, 8 SP |
| 11 | COMP-4611 | interactive | high | I4 — infrastructure approval / contact team |
| 12 | COMP-4612 | interactive | high | I3 — AC ending in `?` |
| 13 | COMP-4613 | interactive | high | I3 — "confirm with PO" in tasks |
| 14 | COMP-4614 | interactive | high | I4 + I6 together |
| 15 | COMP-4615 | interactive | low | A1 false, no hard rule |
| 16 | COMP-4616 | interactive | low | Bug with empty AC list → A1 false |
| 17 | COMP-4617 | automation | high | storyPoints null → A5 false; A2 + A3 + A4 |
| 18 | COMP-4618 | automation | medium | Bug, A2 + A4, 8 SP |
| 19 | COMP-4619 | interactive | high | I5 — UI without design reference |
| 20 | COMP-4620 | interactive | high | I1 alone |
| 21 | COMP-4621 | automation | high | No tests (A4 false) but A2 + A3 + A5 |
| 22 | COMP-4622 | interactive | high | I2 — Research issue type |
| F1 | COMP-4690 | error | — | missing_field |
| F2 | COMP-4691 | error | — | invalid_schema |

---

## Mandatory Cases

### 1 — Design the onboarding screens

```json
{
  "storyKey": "COMP-4601",
  "title": "Design the onboarding screens",
  "issueType": "Story",
  "storyPoints": 5,
  "description": "Design the onboarding screens shown to first-time workspace members, covering the welcome, workspace pick and first-skill steps.",
  "acceptanceCriteria": [
    "The design explores options for the welcome flow",
    "Stakeholders review the proposed screens"
  ],
  "tasks": ["Sketch welcome flow options", "Run a walkthrough with stakeholders"],
  "technicalNotes": "",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": [],
  "components": ["Web"],
  "expectedClassification": "interactive",
  "expectedConfidence": "high",
  "expectedTriggeredRules": ["I1", "I2", "I5"],
  "notes": "Mandatory case 1. I1: both ACs ask to design/explore/review with no measurable outcome. I2: title says 'Design the'. I5 also fires because designReference is null and the text mentions screens — all fired rules are recorded. Signals: A1 F, A2 F, A3 F (not evaluated), A4 F, A5 T."
}
```

### 2 — Sensitive area: auth token rotation

```json
{
  "storyKey": "COMP-4602",
  "title": "Rotate Jira integration auth tokens before expiry",
  "issueType": "Story",
  "storyPoints": 3,
  "description": "Refresh the stored Jira auth token five minutes before it expires and save the rotated credentials encrypted.",
  "acceptanceCriteria": [
    "Given a stored token that expires in under five minutes When any Jira call is made Then the token is refreshed first and the call succeeds",
    "Given the refresh fails When a Jira call is made Then an ExternalServiceError is thrown and logged with the workspace id"
  ],
  "tasks": ["Add refreshIfExpiring() to src/lib/atlassian", "Add unit tests for refresh timing"],
  "technicalNotes": "Reuse encrypt() from src/lib/crypto.ts for storage.",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": ["Dev-Ready"],
  "components": ["Jira Integration"],
  "expectedClassification": "interactive",
  "expectedConfidence": "high",
  "expectedTriggeredRules": ["I6"],
  "notes": "Mandatory case 2. Well-specified and testable, but I6 (auth, credentials) has no exceptions. Shows a hard rule overriding otherwise strong automation signals. Signals: A1 F, A2 F, A3 F (not evaluated), A4 T, A5 T."
}
```

### 3 — 8 SP story, all ACs testable, concrete scope, no tests

```json
{
  "storyKey": "COMP-4603",
  "title": "Add sprint velocity history to the sprint data service",
  "issueType": "Story",
  "storyPoints": 8,
  "description": "Return committed versus completed story points for the last six closed sprints from the sprint data service so the capacity tab can consume them.",
  "acceptanceCriteria": [
    "Given a board with at least six closed sprints When getVelocityHistory(boardId) is called Then it returns six entries ordered oldest to newest",
    "Given a board with fewer than six closed sprints When getVelocityHistory(boardId) is called Then it returns one entry per closed sprint",
    "Given the Jira API returns an error When getVelocityHistory(boardId) is called Then it throws an ExternalServiceError carrying the Jira status code"
  ],
  "tasks": ["Add getVelocityHistory() to sprint-data-service.ts", "Add GET /api/workspace/[id]/sprint/velocity route"],
  "technicalNotes": "Extend src/lib/sprint/sprint-data-service.ts following the pattern of the active sprint fetch in src/lib/sprint/jira-sprint-service.ts. New route src/app/api/workspace/[id]/sprint/velocity/route.ts mirrors src/app/api/workspace/[id]/sprint/data/route.ts.",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": ["Dev-Ready"],
  "components": ["Sprint"],
  "expectedClassification": "automation",
  "expectedConfidence": "medium",
  "expectedTriggeredRules": [],
  "notes": "Mandatory case 3 (Spec Change Log 2026-10-30). Size alone is not a hard rule: A1 + A2 + A3 true, A4 false (no tests mentioned), A5 false (8 SP) → exactly 2 of A2–A5 → automation/medium. Signals: A1 T, A2 T, A3 T, A4 F, A5 F."
}
```

### 4 — UI story with a signed-off design reference

```json
{
  "storyKey": "COMP-4604",
  "title": "Show the automation classification badge in the Sprint Stories table",
  "issueType": "Story",
  "storyPoints": 3,
  "description": "Each row of the Sprint Stories table shows an Automation or Interactive badge from the saved classification, using the badge style from the signed-off mockup.",
  "acceptanceCriteria": [
    "Given a story classified automation When the table renders Then the row displays an 'Automation' badge",
    "Given a story classified interactive When the table renders Then the row displays an 'Interactive' badge",
    "Given a story with no saved classification When the table renders Then the row displays 'Not classified'"
  ],
  "tasks": ["Add ClassificationBadge component", "Add unit tests in ClassificationBadge.test.tsx"],
  "technicalNotes": "Reuse the PriorityBadge pattern in src/components/sprint/board/PriorityBadge.tsx and render the badge inside src/components/sprint/gate/StoryReadinessCheckCell.tsx.",
  "dependencies": [{ "key": "COMP-4608", "resolved": true }],
  "designReference": "_bmad-output/implementation-artifacts/epic-46/46-1-html-design-unified-mockup.html (signed off 2026-10-20)",
  "jiraLabels": ["Dev-Ready"],
  "components": ["Web"],
  "expectedClassification": "automation",
  "expectedConfidence": "high",
  "expectedTriggeredRules": [],
  "notes": "Mandatory case 4. Visual work — the I5 keyword is 'style' in the description — but designReference is present, so I5 does not fire. Signals: A1 T, A2 T, A3 T, A4 T, A5 T."
}
```

### 5 — TBD in AC

```json
{
  "storyKey": "COMP-4605",
  "title": "Export readiness results to CSV",
  "issueType": "Story",
  "storyPoints": 3,
  "description": "Let scrum masters download the readiness check results for the active sprint as a CSV file.",
  "acceptanceCriteria": [
    "Given a sprint with checked stories When the user exports results Then a CSV file is downloaded",
    "Given the CSV is downloaded When it is opened Then it contains the columns TBD"
  ],
  "tasks": ["Add GET /api/workspace/[id]/sprint/readiness/export route", "Add unit tests for CSV serialisation"],
  "technicalNotes": "Mirror src/app/api/workspace/[id]/sprint/data/route.ts for the route shape.",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": ["Dev-Ready"],
  "components": ["Sprint"],
  "expectedClassification": "interactive",
  "expectedConfidence": "high",
  "expectedTriggeredRules": ["I3"],
  "notes": "Mandatory case 5. The column list is an open decision. The route pre-check sets i3Fired: true. Signals: A1 F, A2 F, A3 F (not evaluated), A4 T, A5 T."
}
```

### 6 — Spike: investigate storage options

```json
{
  "storyKey": "COMP-4606",
  "title": "Spike: compare storage options for readiness results",
  "issueType": "Spike",
  "storyPoints": 3,
  "description": "Investigate options for persisting readiness check results: a JSON column on the story record versus a dedicated table.",
  "acceptanceCriteria": [
    "Given both options are prototyped When a 200-story sprint is loaded Then a comparison document lists query latency and storage size for each option"
  ],
  "tasks": ["Prototype the JSON column", "Prototype the dedicated table", "Write the comparison"],
  "technicalNotes": "Use the Prisma schema in prisma/schema.prisma.",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": [],
  "components": ["Platform"],
  "expectedClassification": "interactive",
  "expectedConfidence": "high",
  "expectedTriggeredRules": ["I2"],
  "notes": "Mandatory case 6. issueType Spike and 'Investigate options' both point to I2. The AC is measurable, so I1 does not fire. Signals: A1 F, A2 F, A3 F (not evaluated), A4 F, A5 T."
}
```

### 7 — Data migration story

```json
{
  "storyKey": "COMP-4607",
  "title": "Backfill historical readiness results into the new table",
  "issueType": "Story",
  "storyPoints": 3,
  "description": "One-off data migration that copies readiness results from the legacy JSON column into the ReadinessResult table.",
  "acceptanceCriteria": [
    "Given 1,000 legacy rows When the backfill runs Then 1,000 ReadinessResult rows exist with matching storyKey and result",
    "Given the backfill is run twice When it completes Then no duplicate rows exist"
  ],
  "tasks": ["Write the backfill script scripts/backfill-readiness.ts", "Add unit tests for row mapping"],
  "technicalNotes": "Use prisma.$transaction in batches of 500.",
  "dependencies": [{ "key": "COMP-4606", "resolved": true }],
  "designReference": null,
  "jiraLabels": ["Dev-Ready"],
  "components": ["Platform"],
  "expectedClassification": "interactive",
  "expectedConfidence": "high",
  "expectedTriggeredRules": ["I6"],
  "notes": "Mandatory case 7. 'data migration' is a sensitive area under I6 regardless of how testable it is. Signals: A1 F, A2 F, A3 F (not evaluated), A4 T, A5 T."
}
```

### 8 — API route story, all signals pass, 5 SP

```json
{
  "storyKey": "COMP-4608",
  "title": "Add GET endpoint for sprint story classifications",
  "issueType": "Story",
  "storyPoints": 5,
  "description": "Return the saved classification for each story in the active sprint so the readiness table can show it without re-running the classifier.",
  "acceptanceCriteria": [
    "Given a workspace with an active sprint When GET /api/workspace/[id]/sprint/classifications is called Then it returns 200 with one entry per story containing storyKey, classification and confidence",
    "Given a story that has never been classified When the endpoint is called Then its entry has classification null",
    "Given the Jira API returns an error When the endpoint is called Then an ExternalServiceError is thrown and the response carries the Jira status code"
  ],
  "tasks": ["Create the route handler", "Add an integration test file for the route"],
  "technicalNotes": "New route src/app/api/workspace/[id]/sprint/classifications/route.ts; mirror src/app/api/workspace/[id]/sprint/stories/include/route.ts for the route shape and handleApiError usage.",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": ["Dev-Ready"],
  "components": ["Sprint"],
  "expectedClassification": "automation",
  "expectedConfidence": "high",
  "expectedTriggeredRules": [],
  "notes": "Mandatory case 8. Textbook automation story: Given/When/Then ACs, named route files, an existing pattern to mirror, an integration test, 5 SP (A5 boundary is inclusive). Signals: A1 T, A2 T, A3 T, A4 T, A5 T."
}
```

### 9 — A1 passes, only A5 fires (2 SP, vague scope)

```json
{
  "storyKey": "COMP-4609",
  "title": "Clearer error message when sprint sync fails",
  "issueType": "Story",
  "storyPoints": 2,
  "description": "Users get a generic message when the Jira sprint sync fails. Make it more helpful.",
  "acceptanceCriteria": [
    "Given the Jira sprint sync fails When the error is shown to the user Then the message must include the Jira status code"
  ],
  "tasks": ["Update the error message"],
  "technicalNotes": "Somewhere in the sync flow.",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": ["Dev-Ready"],
  "components": ["Sprint"],
  "expectedClassification": "interactive",
  "expectedConfidence": "low",
  "expectedTriggeredRules": [],
  "notes": "Mandatory case 9. The single AC is testable (A1) and the story is small (A5), but no file is named, no pattern is given and no tests are planned → 1 of A2–A5 → interactive/low. Signals: A1 T, A2 F, A3 F, A4 F, A5 T."
}
```

### 10 — A1 passes, A2 + A3 fire, 8 SP

```json
{
  "storyKey": "COMP-4610",
  "title": "Add retry with backoff to Ignis Hub client calls",
  "issueType": "Story",
  "storyPoints": 8,
  "description": "Transient Ignis Hub failures fail the whole request. Retry idempotent calls with exponential backoff.",
  "acceptanceCriteria": [
    "Given Ignis Hub returns 503 twice then 200 When the planning story status is fetched Then the call succeeds after 2 retries",
    "Given Ignis Hub returns 503 four times When the status is fetched Then an ExternalServiceError is thrown after 3 retries",
    "Given a retry happens When it is logged Then the log entry includes the attempt number and correlation id"
  ],
  "tasks": ["Add a withRetry() helper", "Wrap the calls in planning-story-status.ts"],
  "technicalNotes": "Extend src/lib/ignis-hub/planning-story-status.ts; mirror the timeout and abort handling in src/lib/agent/invoke-headless-skill.ts.",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": ["Dev-Ready"],
  "components": ["Ignis Hub"],
  "expectedClassification": "automation",
  "expectedConfidence": "medium",
  "expectedTriggeredRules": [],
  "notes": "Mandatory case 10. Same signal shape as example 3 in a different area: A1 + A2 + A3, no tests (A4 F), 8 SP (A5 F) → exactly 2 of A2–A5 → automation/medium. Signals: A1 T, A2 T, A3 T, A4 F, A5 F."
}
```

---

## Additional Cases (modelled on real Compass stories)

### 11 — Manual / external action

```json
{
  "storyKey": "COMP-4611",
  "title": "Receive Jira webhooks for sprint changes",
  "issueType": "Story",
  "storyPoints": 5,
  "description": "Register a Jira webhook so sprint changes are pushed to Compass instead of polled. Opening the inbound endpoint needs infrastructure approval; contact the platform team to register the webhook in Jira.",
  "acceptanceCriteria": [
    "Given a sprint is started in Jira When the webhook fires Then the sprint record in Compass is updated within 10 seconds",
    "Given an unknown event type When the webhook fires Then the endpoint returns 202 and ignores it"
  ],
  "tasks": ["Add POST /api/webhooks/jira route", "Add unit tests for the event mapper"],
  "technicalNotes": "Mirror the event mapping in src/lib/sprint/jira-sprint-service.ts.",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": ["Dev-Ready"],
  "components": ["Jira Integration"],
  "expectedClassification": "interactive",
  "expectedConfidence": "high",
  "expectedTriggeredRules": ["I4"],
  "notes": "I4: infrastructure approval and contacting another team are outside what an AI coder can do. Signals: A1 F, A2 F, A3 F (not evaluated), A4 T, A5 T."
}
```

### 12 — Unanswered question in AC

```json
{
  "storyKey": "COMP-4612",
  "title": "Expire cached classifications on rubric change",
  "issueType": "Story",
  "storyPoints": 2,
  "description": "Cached classifications must not survive a rubricVersion bump.",
  "acceptanceCriteria": [
    "Given a cached classification When the rubricVersion changes Then the cached entry is ignored and the story is re-classified",
    "Should cached classifications also expire after 24 hours?"
  ],
  "tasks": ["Include rubricVersion in the cache key", "Add unit tests for cache misses"],
  "technicalNotes": "Extend src/lib/cache-keys.ts.",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": ["Dev-Ready"],
  "components": ["Sprint"],
  "expectedClassification": "interactive",
  "expectedConfidence": "high",
  "expectedTriggeredRules": ["I3"],
  "notes": "I3 via an AC item ending in '?' — an open decision. The route's I3 scan must include the trailing-'?' check for this to arrive as i3Fired: true. Signals: A1 F, A2 F, A3 F (not evaluated), A4 T, A5 T."
}
```

### 13 — "Confirm with PO" in tasks

```json
{
  "storyKey": "COMP-4613",
  "title": "Include archived sprints in velocity history",
  "issueType": "Story",
  "storyPoints": 3,
  "description": "Velocity history currently skips archived sprints.",
  "acceptanceCriteria": [
    "Given a board with an archived closed sprint When getVelocityHistory(boardId) is called Then the archived sprint is included in the result"
  ],
  "tasks": ["Confirm with PO whether archived sprints count towards velocity", "Update the sprint query", "Add unit tests"],
  "technicalNotes": "Change the query in src/lib/sprint/sprint-data-service.ts.",
  "dependencies": [{ "key": "COMP-4603", "resolved": false }],
  "designReference": null,
  "jiraLabels": ["Dev-Ready"],
  "components": ["Sprint"],
  "expectedClassification": "interactive",
  "expectedConfidence": "high",
  "expectedTriggeredRules": ["I3"],
  "notes": "I3 via 'Confirm with PO' in tasks. The unresolved dependency is not a rubric input in v1.0 and does not change the result. Signals: A1 F, A2 F, A3 F (not evaluated), A4 T, A5 T."
}
```

### 14 — Two hard rules at once

```json
{
  "storyKey": "COMP-4614",
  "title": "Rotate production database credentials",
  "issueType": "Task",
  "storyPoints": 2,
  "description": "Rotate the Postgres credentials used by the dev and prod app services. Requires production access to Azure Key Vault.",
  "acceptanceCriteria": [
    "Given the new credentials are stored When the app service restarts Then the health check returns 200"
  ],
  "tasks": ["Generate new credentials", "Update Key Vault", "Restart app services"],
  "technicalNotes": "DATABASE_URL is read in src/lib/prisma.ts.",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": [],
  "components": ["Platform"],
  "expectedClassification": "interactive",
  "expectedConfidence": "high",
  "expectedTriggeredRules": ["I4", "I6"],
  "notes": "Evaluate all six rules, not just the first: I4 (production access) and I6 (credentials) both fire and both are recorded, sorted. Signals: A1 F, A2 F, A3 F (not evaluated), A4 F, A5 T."
}
```

### 15 — Untestable ACs without a hard-rule keyword

```json
{
  "storyKey": "COMP-4615",
  "title": "Make sprint sync faster",
  "issueType": "Story",
  "storyPoints": 3,
  "description": "Large sprints take a long time to sync from Jira.",
  "acceptanceCriteria": [
    "Sprint sync feels noticeably faster for large sprints",
    "No regressions in sprint data"
  ],
  "tasks": ["Profile the sync", "Optimise the slow calls"],
  "technicalNotes": "See src/lib/sprint/jira-sprint-service.ts.",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": ["Dev-Ready"],
  "components": ["Sprint"],
  "expectedClassification": "interactive",
  "expectedConfidence": "low",
  "expectedTriggeredRules": [],
  "notes": "No I1 keyword (design/investigate/explore/consider/review), so no hard rule fires — but 'feels noticeably faster' has no measurable threshold, so A1 is false → interactive/low. Distinguishes I1 (high) from A1 false (low). Signals: A1 F, A2 T, A3 F, A4 F, A5 T."
}
```

### 16 — Bug with an empty AC list

```json
{
  "storyKey": "COMP-4616",
  "title": "git stash fails on unmerged conflict files",
  "issueType": "Bug",
  "storyPoints": 2,
  "description": "git stash push fails with exit code 1 and 'could not write index' when files are in an unmerged state.",
  "acceptanceCriteria": [],
  "tasks": ["Detect unmerged files before stashing", "Add a unit test for the unmerged state"],
  "technicalNotes": "Fix in the workspace git service.",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": ["Dev-Ready"],
  "components": ["Git"],
  "expectedClassification": "interactive",
  "expectedConfidence": "low",
  "expectedTriggeredRules": [],
  "notes": "An empty acceptanceCriteria array is valid input (not missing_field) but gives A1 = false → interactive/low. Signals: A1 F, A2 F, A3 F, A4 T, A5 T."
}
```

### 17 — Unestimated story

```json
{
  "storyKey": "COMP-4617",
  "title": "Add rubricVersion to the classification cache key",
  "issueType": "Task",
  "storyPoints": null,
  "description": "Cache keys for classifications must change when the rubric version changes.",
  "acceptanceCriteria": [
    "Given rubricVersion 1.0 and 1.1 When buildClassificationKey(storyKey, rubricVersion) is called for each Then it returns two different keys",
    "Given the same input twice When buildClassificationKey is called Then it returns the same key"
  ],
  "tasks": ["Add buildClassificationKey()", "Add unit tests for key stability"],
  "technicalNotes": "Extend src/lib/cache-keys.ts following the pattern of the existing dashboard keys.",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": ["Dev-Ready"],
  "components": ["Sprint"],
  "expectedClassification": "automation",
  "expectedConfidence": "high",
  "expectedTriggeredRules": [],
  "notes": "storyPoints null → A5 false (never treated as ≤ 5). A2 + A3 + A4 still make 3 of A2–A5 → automation/high. Signals: A1 T, A2 T, A3 T, A4 T, A5 F."
}
```

### 18 — Bug, concrete scope and tests, no pattern, 8 SP

```json
{
  "storyKey": "COMP-4618",
  "title": "Refresh All reports 'No common ancestor' on shallow clones",
  "issueType": "Bug",
  "storyPoints": 8,
  "description": "Refresh All shows a false 'No common ancestor' error because workspaces are cloned with depth=1.",
  "acceptanceCriteria": [
    "Given a workspace cloned with depth=1 When Refresh All runs Then no 'No common ancestor' error is returned",
    "Given a branch that truly has no common ancestor When Refresh All runs Then the error is still returned"
  ],
  "tasks": ["Fetch enough history before the merge-base check", "Add an integration test with a depth=1 clone"],
  "technicalNotes": "The merge-base check lives in src/app/api/workspace/[id]/git/refresh/route.ts.",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": ["Dev-Ready"],
  "components": ["Git"],
  "expectedClassification": "automation",
  "expectedConfidence": "medium",
  "expectedTriggeredRules": [],
  "notes": "A different 2-of-4 combination from examples 3 and 10: A2 + A4 true, A3 false (no pattern named), A5 false (8 SP) → automation/medium. Signals: A1 T, A2 T, A3 F, A4 T, A5 F."
}
```

### 19 — UI work without a design reference

```json
{
  "storyKey": "COMP-4619",
  "title": "Add a filter bar to the Sprint Readiness Gate page",
  "issueType": "Story",
  "storyPoints": 3,
  "description": "Add a filter bar above the readiness table so scrum masters can filter stories by check result.",
  "acceptanceCriteria": [
    "Given a sprint with passed and failed stories When the user selects 'Failed' Then only failed stories are displayed",
    "Given a filter is active When the user clears it Then all stories are displayed"
  ],
  "tasks": ["Add the filter bar", "Add unit tests for the filter logic"],
  "technicalNotes": "Reuse FilterBar from src/components/sprint/board/FilterBar.tsx inside src/components/sprint/gate/SprintReadinessGate.tsx.",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": ["Dev-Ready"],
  "components": ["Web"],
  "expectedClassification": "interactive",
  "expectedConfidence": "high",
  "expectedTriggeredRules": ["I5"],
  "notes": "Counterpart to example 4: same kind of work, but designReference is null and the title mentions a page → I5. Signals: A1 F, A2 F, A3 F (not evaluated), A4 T, A5 T."
}
```

### 20 — Untestable AC with a hard-rule keyword

```json
{
  "storyKey": "COMP-4620",
  "title": "Improve logging in the agent proxy",
  "issueType": "Story",
  "storyPoints": 3,
  "description": "Agent proxy failures are hard to trace in App Insights.",
  "acceptanceCriteria": [
    "The logging approach is reviewed with the team",
    "Consider adding correlation ids to every proxy log line"
  ],
  "tasks": ["Audit the current log lines"],
  "technicalNotes": "src/lib/agent-proxy.ts",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": ["Dev-Ready"],
  "components": ["Agent"],
  "expectedClassification": "interactive",
  "expectedConfidence": "high",
  "expectedTriggeredRules": ["I1"],
  "notes": "I1 alone: ACs say 'reviewed' and 'Consider' with no measurable assertion. No I2 phrase in title/description. Compare with example 21, the testable rewrite of the same need. Signals: A1 F, A2 F, A3 F (not evaluated), A4 F, A5 T."
}
```

### 21 — High confidence without tests

```json
{
  "storyKey": "COMP-4621",
  "title": "Add correlation id to agent proxy error logs",
  "issueType": "Task",
  "storyPoints": 2,
  "description": "Agent proxy error logs lack the context needed to trace a failed request.",
  "acceptanceCriteria": [
    "Given an agent proxy call fails When the error is logged Then the log entry includes the correlation id, workspace id and HTTP status"
  ],
  "tasks": ["Pass correlationId into the proxy error logging"],
  "technicalNotes": "Extend the error branch in src/lib/agent-proxy.ts following the pattern of src/lib/agent/invoke-headless-skill.ts.",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": ["Dev-Ready"],
  "components": ["Agent"],
  "expectedClassification": "automation",
  "expectedConfidence": "high",
  "expectedTriggeredRules": [],
  "notes": "A4 false (no tests mentioned) does not block automation: A2 + A3 + A5 = 3 of A2–A5 → automation/high. Signals: A1 T, A2 T, A3 T, A4 F, A5 T."
}
```

### 22 — Research issue type

```json
{
  "storyKey": "COMP-4622",
  "title": "Evaluate local NVMe ephemeral storage for workspaces",
  "issueType": "Research",
  "storyPoints": 5,
  "description": "Measure local NVMe ephemeral storage against the current baseline for workspace clones.",
  "acceptanceCriteria": [
    "Given a 2 GB repository When it is cloned to NVMe and to the baseline Then the report lists p95 clone time for both"
  ],
  "tasks": ["Provision a test node", "Run the clone benchmark", "Write the report"],
  "technicalNotes": "Reuse the benchmark harness from the baseline measurement.",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": [],
  "components": ["Platform"],
  "expectedClassification": "interactive",
  "expectedConfidence": "high",
  "expectedTriggeredRules": ["I2"],
  "notes": "I2 from issueType 'Research' alone — the title and description contain no I2 phrase and the AC is measurable. Signals: A1 F, A2 F, A3 F (not evaluated), A4 F, A5 T."
}
```

---

## Failure Cases

These assert the failure contract: the exact error object, never a default label. They are not counted in the 22 classification examples.

### F1 — Missing field

Input (no `technicalNotes` key):

```json
{
  "storyKey": "COMP-4690",
  "title": "Add sprint goal to the sprint header",
  "issueType": "Story",
  "storyPoints": 2,
  "description": "Show the Jira sprint goal under the sprint name.",
  "acceptanceCriteria": ["Given a sprint with a goal When the header renders Then the goal text is displayed"],
  "tasks": ["Read the goal from the sprint payload"],
  "dependencies": [],
  "designReference": null,
  "jiraLabels": [],
  "components": ["Web"]
}
```

Expected output:

```json
{ "error": "missing_field", "field": "technicalNotes", "storyKey": "COMP-4690" }
```

### F2 — Wrong type

Input (`storyPoints` is a string):

```json
{
  "storyKey": "COMP-4691",
  "title": "Add sprint goal to the sprint header",
  "issueType": "Story",
  "storyPoints": "two",
  "description": "Show the Jira sprint goal under the sprint name.",
  "acceptanceCriteria": ["Given a sprint with a goal When the header renders Then the goal text is displayed"],
  "tasks": ["Read the goal from the sprint payload"],
  "technicalNotes": "src/components/sprint/board/SprintBoardHeader.tsx",
  "dependencies": [],
  "designReference": null,
  "jiraLabels": [],
  "components": ["Web"]
}
```

Expected output:

```json
{ "error": "invalid_schema", "field": "storyPoints", "storyKey": "COMP-4691" }
```
