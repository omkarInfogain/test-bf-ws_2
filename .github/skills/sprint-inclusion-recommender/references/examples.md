# Sprint Inclusion Recommender — Examples (rulesVersion 1.0)

Labelled scenarios with agreed expected outputs. Every example is also a unit-test fixture: `src/tests/unit/sprint-inclusion-recommender/output-schema.test.ts` parses this file and asserts that the reference ranker (`src/lib/sprint/inclusion-ranking.ts`) turns each **Input** into exactly the **Expected output**. When invoked at temperature 0, the skill must produce the same output.

Format rules for this file (the test parser depends on them): each scenario is a `### Example <id> — <title>` heading followed by exactly two `json` code blocks — first the input message, then the expected output.

## Coverage

| # | Scenario | Rules exercised | Mandatory case |
|---|---|---|---|
| 1 | Multiple candidates across priorities | R1 | 1 |
| 2 | Unresolved dependency ranked last within its priority | R2, R4 | 2 |
| 3 | Unestimated story | R3 | 3 |
| 4 | Unsynced story kept and flagged | R1, sync template | 4 |
| 5 | Story already in sprint excluded | Exclusion | 5 |
| 6 | Empty backlog | Empty result | 6 |
| 7 | Same priority, one estimated one not | R3 over R4 | — |
| 8 | Same priority + estimated, different epic sequence (incl. null) | R4 | — |
| 9 | Empty dependency array, `resolved: true` object not in sprint, mixed unresolved | R2 | — |
| 10 | Unknown priority strings treated as Medium | R1, stable tie | — |
| 11 | Done / closed stories excluded | Exclusion | — |
| 12 | Full tie keeps input order | Stable sort | — |
| 13 | Labels do not affect ranking and are not output | R4, labels ignored | — |
| 14 | Every candidate excluded → empty result | Exclusion, empty result | — |
| 15 | Duplicate storyKey → first occurrence only | Exclusion (duplicates) | — |
| E1 | Missing `sprintId` | Validation | — |
| E2 | `candidates` not an array | Validation | — |
| E3 | Candidate missing `inWorkspace` | Validation | — |

---

### Example 1 — Multiple candidates across priorities

```json
{
  "sprintId": "1042",
  "sprintStories": [{ "storyKey": "IGNIS-90" }],
  "candidates": [
    { "storyKey": "IGNIS-101", "title": "Export burndown as CSV", "priority": "Low", "estimatedPoints": 3, "dependencies": [], "epicKey": "IGNIS-10", "epicSequence": 1, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-102", "title": "Fix sprint sync crash", "priority": "Highest", "estimatedPoints": 5, "dependencies": [], "epicKey": "IGNIS-10", "epicSequence": 4, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-103", "title": "Show story owner avatar", "priority": "Medium", "estimatedPoints": 2, "dependencies": [], "epicKey": "IGNIS-11", "epicSequence": 2, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-104", "title": "Paginate backlog API", "priority": "High", "estimatedPoints": 8, "dependencies": [], "epicKey": "IGNIS-11", "epicSequence": 3, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-105", "title": "Rename gate tab", "priority": "Lowest", "estimatedPoints": 1, "dependencies": [], "epicKey": "IGNIS-12", "epicSequence": 1, "inWorkspace": true, "labels": [] }
  ]
}
```

```json
{
  "sprintId": "1042",
  "candidates": [
    { "storyKey": "IGNIS-102", "estimatedPoints": 5, "priority": "Highest", "inWorkspace": true, "rationale": "Highest priority; no dependencies; 5 SP.", "rank": 1 },
    { "storyKey": "IGNIS-104", "estimatedPoints": 8, "priority": "High", "inWorkspace": true, "rationale": "High priority; no dependencies; 8 SP.", "rank": 2 },
    { "storyKey": "IGNIS-103", "estimatedPoints": 2, "priority": "Medium", "inWorkspace": true, "rationale": "Medium priority; no dependencies; 2 SP.", "rank": 3 },
    { "storyKey": "IGNIS-101", "estimatedPoints": 3, "priority": "Low", "inWorkspace": true, "rationale": "Low priority; no dependencies; 3 SP.", "rank": 4 },
    { "storyKey": "IGNIS-105", "estimatedPoints": 1, "priority": "Lowest", "inWorkspace": true, "rationale": "Lowest priority; no dependencies; 1 SP.", "rank": 5 }
  ]
}
```

**Why:** R1 alone orders the list Highest → Lowest; R2–R4 never come into play because every story is in a different priority tier.

### Example 2 — Unresolved dependency ranked last within its priority

```json
{
  "sprintId": "1042",
  "sprintStories": [{ "storyKey": "IGNIS-46" }, { "storyKey": "IGNIS-47" }],
  "candidates": [
    { "storyKey": "IGNIS-201", "title": "Push readiness labels", "priority": "High", "estimatedPoints": 3, "dependencies": ["IGNIS-45"], "epicKey": "IGNIS-20", "epicSequence": 1, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-202", "title": "Add gate empty state", "priority": "High", "estimatedPoints": 5, "dependencies": [], "epicKey": "IGNIS-20", "epicSequence": 4, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-203", "title": "Wire sprint header", "priority": "High", "estimatedPoints": 2, "dependencies": ["IGNIS-46"], "epicKey": "IGNIS-20", "epicSequence": 2, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-204", "title": "Tooltip copy", "priority": "Medium", "estimatedPoints": 3, "dependencies": [], "epicKey": "IGNIS-21", "epicSequence": 1, "inWorkspace": true, "labels": [] }
  ]
}
```

```json
{
  "sprintId": "1042",
  "candidates": [
    { "storyKey": "IGNIS-203", "estimatedPoints": 2, "priority": "High", "inWorkspace": true, "rationale": "High priority; dependencies resolved; 2 SP.", "rank": 1 },
    { "storyKey": "IGNIS-202", "estimatedPoints": 5, "priority": "High", "inWorkspace": true, "rationale": "High priority; no dependencies; 5 SP.", "rank": 2 },
    { "storyKey": "IGNIS-201", "estimatedPoints": 3, "priority": "High", "inWorkspace": true, "rationale": "High priority; unresolved dependency IGNIS-45, ranked after resolved stories; 3 SP.", "rank": 3 },
    { "storyKey": "IGNIS-204", "estimatedPoints": 3, "priority": "Medium", "inWorkspace": true, "rationale": "Medium priority; no dependencies; 3 SP.", "rank": 4 }
  ]
}
```

**Why:** All three High stories share R1 = 2. IGNIS-203's dependency IGNIS-46 is in the sprint (R2 = 0); IGNIS-202 has none (R2 = 0); IGNIS-201 depends on IGNIS-45, which is a bare string not in the sprint (R2 = 1), so it is last among the High stories even though its epicSequence is lowest. R4 then puts IGNIS-203 (sequence 2) before IGNIS-202 (sequence 4). The unresolved dependency does not drop IGNIS-201 below the Medium story — R1 comes first.

### Example 3 — Unestimated story

```json
{
  "sprintId": "1043",
  "sprintStories": [],
  "candidates": [
    { "storyKey": "IGNIS-301", "title": "Audit log for includes", "priority": "Medium", "estimatedPoints": null, "dependencies": [], "epicKey": "IGNIS-30", "epicSequence": 1, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-302", "title": "Retry include on 429", "priority": "Medium", "estimatedPoints": 3, "dependencies": [], "epicKey": "IGNIS-30", "epicSequence": 5, "inWorkspace": true, "labels": [] }
  ]
}
```

```json
{
  "sprintId": "1043",
  "candidates": [
    { "storyKey": "IGNIS-302", "estimatedPoints": 3, "priority": "Medium", "inWorkspace": true, "rationale": "Medium priority; no dependencies; 3 SP.", "rank": 1 },
    { "storyKey": "IGNIS-301", "estimatedPoints": null, "priority": "Medium", "inWorkspace": true, "rationale": "Medium priority; no dependencies; unestimated.", "rank": 2 }
  ]
}
```

**Why:** Same R1 and R2. R3 ranks the estimated IGNIS-302 first; R4 (IGNIS-301 has the lower sequence) is never reached. `estimatedPoints` stays `null` in the output.

### Example 4 — Unsynced story kept and flagged

```json
{
  "sprintId": "1043",
  "sprintStories": [],
  "candidates": [
    { "storyKey": "IGNIS-401", "title": "Jira-only backlog story", "priority": "High", "estimatedPoints": 3, "dependencies": [], "epicKey": "IGNIS-40", "epicSequence": 2, "inWorkspace": false, "labels": [] },
    { "storyKey": "IGNIS-402", "title": "Synced backlog story", "priority": "Medium", "estimatedPoints": 2, "dependencies": [], "epicKey": "IGNIS-40", "epicSequence": 1, "inWorkspace": true, "labels": [] }
  ]
}
```

```json
{
  "sprintId": "1043",
  "candidates": [
    { "storyKey": "IGNIS-401", "estimatedPoints": 3, "priority": "High", "inWorkspace": false, "rationale": "High priority; no dependencies; 3 SP. Not yet synced to workspace.", "rank": 1 },
    { "storyKey": "IGNIS-402", "estimatedPoints": 2, "priority": "Medium", "inWorkspace": true, "rationale": "Medium priority; no dependencies; 2 SP.", "rank": 2 }
  ]
}
```

**Why:** `inWorkspace` does not affect ranking (R1 puts IGNIS-401 first). The story is returned with `inWorkspace: false` and the sync suffix so Tab 2 can show the Sync link and disable Include.

### Example 5 — Story already in sprint excluded

```json
{
  "sprintId": "1044",
  "sprintStories": [{ "storyKey": "IGNIS-501" }, { "storyKey": "IGNIS-502" }],
  "candidates": [
    { "storyKey": "IGNIS-501", "title": "Already committed", "priority": "Highest", "estimatedPoints": 5, "dependencies": [], "epicKey": "IGNIS-50", "epicSequence": 1, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-503", "title": "Backlog candidate", "priority": "Low", "estimatedPoints": 2, "dependencies": [], "epicKey": "IGNIS-50", "epicSequence": 2, "inWorkspace": true, "labels": [] }
  ]
}
```

```json
{
  "sprintId": "1044",
  "candidates": [
    { "storyKey": "IGNIS-503", "estimatedPoints": 2, "priority": "Low", "inWorkspace": true, "rationale": "Low priority; no dependencies; 2 SP.", "rank": 1 }
  ]
}
```

**Why:** IGNIS-501 is in `sprintStories`, so the exclusion filter removes it before ranking despite its Highest priority. Ranks are assigned after filtering, so IGNIS-503 is rank 1.

### Example 6 — Empty backlog

```json
{
  "sprintId": "1045",
  "sprintStories": [{ "storyKey": "IGNIS-601" }],
  "candidates": []
}
```

```json
{
  "sprintId": "1045",
  "candidates": []
}
```

**Why:** An empty backlog is a valid "no recommendations" state, not an error.

### Example 7 — Same priority, one estimated one not

```json
{
  "sprintId": "1046",
  "sprintStories": [],
  "candidates": [
    { "storyKey": "IGNIS-701", "title": "Early epic story, unestimated", "priority": "High", "estimatedPoints": null, "dependencies": [], "epicKey": "IGNIS-70", "epicSequence": 1, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-702", "title": "Late epic story, estimated", "priority": "High", "estimatedPoints": 5, "dependencies": [], "epicKey": "IGNIS-70", "epicSequence": 9, "inWorkspace": true, "labels": [] }
  ]
}
```

```json
{
  "sprintId": "1046",
  "candidates": [
    { "storyKey": "IGNIS-702", "estimatedPoints": 5, "priority": "High", "inWorkspace": true, "rationale": "High priority; no dependencies; 5 SP.", "rank": 1 },
    { "storyKey": "IGNIS-701", "estimatedPoints": null, "priority": "High", "inWorkspace": true, "rationale": "High priority; no dependencies; unestimated.", "rank": 2 }
  ]
}
```

**Why:** R3 is applied before R4, so the estimated story wins even though the unestimated one is earlier in the epic.

### Example 8 — Same priority + estimated, different epic sequence

```json
{
  "sprintId": "1046",
  "sprintStories": [],
  "candidates": [
    { "storyKey": "IGNIS-801", "title": "Third in epic", "priority": "Low", "estimatedPoints": 2, "dependencies": [], "epicKey": "IGNIS-80", "epicSequence": 3, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-802", "title": "First in epic", "priority": "Low", "estimatedPoints": 3, "dependencies": [], "epicKey": "IGNIS-80", "epicSequence": 1, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-803", "title": "No sequence", "priority": "Low", "estimatedPoints": 1, "dependencies": [], "epicKey": null, "epicSequence": null, "inWorkspace": true, "labels": [] }
  ]
}
```

```json
{
  "sprintId": "1046",
  "candidates": [
    { "storyKey": "IGNIS-802", "estimatedPoints": 3, "priority": "Low", "inWorkspace": true, "rationale": "Low priority; no dependencies; 3 SP.", "rank": 1 },
    { "storyKey": "IGNIS-801", "estimatedPoints": 2, "priority": "Low", "inWorkspace": true, "rationale": "Low priority; no dependencies; 2 SP.", "rank": 2 },
    { "storyKey": "IGNIS-803", "estimatedPoints": 1, "priority": "Low", "inWorkspace": true, "rationale": "Low priority; no dependencies; 1 SP.", "rank": 3 }
  ]
}
```

**Why:** R1–R3 tie, so R4 decides: sequence 1, then 3, then `null` (ranks after any number). Story size does not affect ranking.

### Example 9 — Empty dependencies, resolved object, mixed unresolved

```json
{
  "sprintId": "1047",
  "sprintStories": [{ "storyKey": "IGNIS-91" }],
  "candidates": [
    { "storyKey": "IGNIS-901", "title": "No dependencies", "priority": "Medium", "estimatedPoints": 3, "dependencies": [], "epicKey": "IGNIS-90", "epicSequence": 2, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-902", "title": "Dependency done in Jira", "priority": "Medium", "estimatedPoints": 3, "dependencies": [{ "key": "IGNIS-88", "resolved": true }], "epicKey": "IGNIS-90", "epicSequence": 1, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-903", "title": "Two open dependencies", "priority": "Medium", "estimatedPoints": 3, "dependencies": [{ "key": "IGNIS-89", "resolved": false }, "IGNIS-91", "IGNIS-92"], "epicKey": "IGNIS-90", "epicSequence": 0, "inWorkspace": true, "labels": [] }
  ]
}
```

```json
{
  "sprintId": "1047",
  "candidates": [
    { "storyKey": "IGNIS-902", "estimatedPoints": 3, "priority": "Medium", "inWorkspace": true, "rationale": "Medium priority; dependencies resolved; 3 SP.", "rank": 1 },
    { "storyKey": "IGNIS-901", "estimatedPoints": 3, "priority": "Medium", "inWorkspace": true, "rationale": "Medium priority; no dependencies; 3 SP.", "rank": 2 },
    { "storyKey": "IGNIS-903", "estimatedPoints": 3, "priority": "Medium", "inWorkspace": true, "rationale": "Medium priority; unresolved dependencies IGNIS-89 and 1 more, ranked after resolved stories; 3 SP.", "rank": 3 }
  ]
}
```

**Why:** IGNIS-901 has an empty array (R2 = 0). IGNIS-902's only dependency is not in the sprint but is `resolved: true` (R2 = 0). IGNIS-903 has IGNIS-89 (`resolved: false`, not in sprint) and the bare string IGNIS-92 (not in sprint) unresolved — IGNIS-91 is in the sprint, so it is resolved — giving R2 = 1 and 2 unresolved keys. R4 orders IGNIS-902 (1) before IGNIS-901 (2).

### Example 10 — Unknown priority strings treated as Medium

```json
{
  "sprintId": "1048",
  "sprintStories": [],
  "candidates": [
    { "storyKey": "IGNIS-1001", "title": "Custom priority scheme", "priority": "Critical", "estimatedPoints": 3, "dependencies": [], "epicKey": "IGNIS-100", "epicSequence": 1, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-1002", "title": "Plain Medium", "priority": "Medium", "estimatedPoints": 3, "dependencies": [], "epicKey": "IGNIS-100", "epicSequence": 2, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-1003", "title": "Plain High", "priority": "High", "estimatedPoints": 5, "dependencies": [], "epicKey": "IGNIS-100", "epicSequence": 3, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-1004", "title": "Lower-case priority", "priority": "low", "estimatedPoints": 1, "dependencies": [], "epicKey": "IGNIS-101", "epicSequence": 1, "inWorkspace": true, "labels": [] }
  ]
}
```

```json
{
  "sprintId": "1048",
  "candidates": [
    { "storyKey": "IGNIS-1003", "estimatedPoints": 5, "priority": "High", "inWorkspace": true, "rationale": "High priority; no dependencies; 5 SP.", "rank": 1 },
    { "storyKey": "IGNIS-1001", "estimatedPoints": 3, "priority": "Critical", "inWorkspace": true, "rationale": "Unknown priority (Medium); no dependencies; 3 SP.", "rank": 2 },
    { "storyKey": "IGNIS-1004", "estimatedPoints": 1, "priority": "low", "inWorkspace": true, "rationale": "Unknown priority (Medium); no dependencies; 1 SP.", "rank": 3 },
    { "storyKey": "IGNIS-1002", "estimatedPoints": 3, "priority": "Medium", "inWorkspace": true, "rationale": "Medium priority; no dependencies; 3 SP.", "rank": 4 }
  ]
}
```

**Why:** `Critical` and `low` (wrong case) are not known values, so R1 = 3 like Medium; the output still echoes them unchanged. IGNIS-1001 and IGNIS-1004 tie on all four keys (sequence 1), so input order decides; IGNIS-1002 has sequence 2.

### Example 11 — Done and closed stories excluded

```json
{
  "sprintId": "1049",
  "sprintStories": [],
  "candidates": [
    { "storyKey": "IGNIS-1101", "title": "Finished last sprint", "priority": "High", "estimatedPoints": 3, "dependencies": [], "epicKey": "IGNIS-110", "epicSequence": 1, "inWorkspace": true, "labels": [], "status": "Done" },
    { "storyKey": "IGNIS-1102", "title": "Won't do", "priority": "Highest", "estimatedPoints": 2, "dependencies": [], "epicKey": "IGNIS-110", "epicSequence": 2, "inWorkspace": true, "labels": [], "status": "closed" },
    { "storyKey": "IGNIS-1103", "title": "Still open", "priority": "Lowest", "estimatedPoints": null, "dependencies": [], "epicKey": "IGNIS-110", "epicSequence": 3, "inWorkspace": true, "labels": [], "status": "In Progress" }
  ]
}
```

```json
{
  "sprintId": "1049",
  "candidates": [
    { "storyKey": "IGNIS-1103", "estimatedPoints": null, "priority": "Lowest", "inWorkspace": true, "rationale": "Lowest priority; no dependencies; unestimated.", "rank": 1 }
  ]
}
```

**Why:** `status` is compared trimmed and case-insensitively, so `Done` and `closed` are both excluded. Any other status is kept.

### Example 12 — Full tie keeps input order

```json
{
  "sprintId": "1050",
  "sprintStories": [],
  "candidates": [
    { "storyKey": "IGNIS-1203", "title": "C", "priority": "High", "estimatedPoints": 3, "dependencies": [], "epicKey": "IGNIS-120", "epicSequence": 2, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-1201", "title": "A", "priority": "High", "estimatedPoints": 3, "dependencies": [], "epicKey": "IGNIS-121", "epicSequence": 2, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-1202", "title": "B", "priority": "High", "estimatedPoints": 3, "dependencies": [], "epicKey": "IGNIS-122", "epicSequence": 2, "inWorkspace": true, "labels": [] }
  ]
}
```

```json
{
  "sprintId": "1050",
  "candidates": [
    { "storyKey": "IGNIS-1203", "estimatedPoints": 3, "priority": "High", "inWorkspace": true, "rationale": "High priority; no dependencies; 3 SP.", "rank": 1 },
    { "storyKey": "IGNIS-1201", "estimatedPoints": 3, "priority": "High", "inWorkspace": true, "rationale": "High priority; no dependencies; 3 SP.", "rank": 2 },
    { "storyKey": "IGNIS-1202", "estimatedPoints": 3, "priority": "High", "inWorkspace": true, "rationale": "High priority; no dependencies; 3 SP.", "rank": 3 }
  ]
}
```

**Why:** R1–R4 are identical, so the stable sort keeps input order — not alphabetical key order.

### Example 13 — Labels do not affect ranking and are not output

```json
{
  "sprintId": "1051",
  "sprintStories": [],
  "candidates": [
    { "storyKey": "IGNIS-1301", "title": "Labelled story", "priority": "High", "estimatedPoints": 3, "dependencies": [], "epicKey": "IGNIS-130", "epicSequence": 2, "inWorkspace": true, "labels": ["Dev-Ready", "Automation"] },
    { "storyKey": "IGNIS-1302", "title": "Unlabelled story", "priority": "High", "estimatedPoints": 3, "dependencies": [], "epicKey": "IGNIS-130", "epicSequence": 1, "inWorkspace": true, "labels": [] }
  ]
}
```

```json
{
  "sprintId": "1051",
  "candidates": [
    { "storyKey": "IGNIS-1302", "estimatedPoints": 3, "priority": "High", "inWorkspace": true, "rationale": "High priority; no dependencies; 3 SP.", "rank": 1 },
    { "storyKey": "IGNIS-1301", "estimatedPoints": 3, "priority": "High", "inWorkspace": true, "rationale": "High priority; no dependencies; 3 SP.", "rank": 2 }
  ]
}
```

**Why:** `Dev-Ready` / `Automation` labels are ignored; R4 alone puts IGNIS-1302 first. No label field appears in the output.

### Example 14 — Every candidate excluded

```json
{
  "sprintId": "1052",
  "sprintStories": [{ "storyKey": "IGNIS-1401" }],
  "candidates": [
    { "storyKey": "IGNIS-1401", "title": "In sprint", "priority": "High", "estimatedPoints": 3, "dependencies": [], "epicKey": "IGNIS-140", "epicSequence": 1, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-1402", "title": "Done", "priority": "Medium", "estimatedPoints": 2, "dependencies": [], "epicKey": "IGNIS-140", "epicSequence": 2, "inWorkspace": true, "labels": [], "status": "done" }
  ]
}
```

```json
{
  "sprintId": "1052",
  "candidates": []
}
```

**Why:** One story is in the sprint and the other is done; an empty result after filtering is still a success, not an error.

### Example 15 — Duplicate storyKey keeps the first occurrence

```json
{
  "sprintId": "1054",
  "sprintStories": [],
  "candidates": [
    { "storyKey": "IGNIS-1501", "title": "First copy", "priority": "Low", "estimatedPoints": 2, "dependencies": [], "epicKey": "IGNIS-150", "epicSequence": 2, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-1502", "title": "Other story", "priority": "Medium", "estimatedPoints": 3, "dependencies": [], "epicKey": "IGNIS-150", "epicSequence": 1, "inWorkspace": true, "labels": [] },
    { "storyKey": "IGNIS-1501", "title": "Second copy", "priority": "Highest", "estimatedPoints": 5, "dependencies": [], "epicKey": "IGNIS-150", "epicSequence": 3, "inWorkspace": false, "labels": [] }
  ]
}
```

```json
{
  "sprintId": "1054",
  "candidates": [
    { "storyKey": "IGNIS-1502", "estimatedPoints": 3, "priority": "Medium", "inWorkspace": true, "rationale": "Medium priority; no dependencies; 3 SP.", "rank": 1 },
    { "storyKey": "IGNIS-1501", "estimatedPoints": 2, "priority": "Low", "inWorkspace": true, "rationale": "Low priority; no dependencies; 2 SP.", "rank": 2 }
  ]
}
```

**Why:** IGNIS-1501 appears twice. Only the first occurrence (Low, 2 SP) is considered, so the later Highest copy is dropped. Each `storyKey` appears at most once in the output.

---

## Failure examples

### Example E1 — Missing sprintId

```json
{
  "sprintStories": [],
  "candidates": []
}
```

```json
{
  "error": "invalid_input",
  "message": "sprintId is required"
}
```

**Why:** Validation check 2.

### Example E2 — candidates is not an array

```json
{
  "sprintId": "1053",
  "sprintStories": [],
  "candidates": { "storyKey": "IGNIS-1501" }
}
```

```json
{
  "error": "invalid_input",
  "message": "candidates must be an array"
}
```

**Why:** Validation check 7.

### Example E3 — Candidate missing inWorkspace

```json
{
  "sprintId": "1053",
  "sprintStories": [],
  "candidates": [
    { "storyKey": "IGNIS-1601", "priority": "High", "estimatedPoints": 3, "dependencies": [] },
    { "storyKey": "IGNIS-1602", "priority": "High", "estimatedPoints": 3, "dependencies": [], "inWorkspace": true }
  ]
}
```

```json
{
  "error": "invalid_input",
  "message": "candidates[0].inWorkspace must be a boolean"
}
```

**Why:** Validation check 9 — `inWorkspace` is needed in the output, so a candidate without it is invalid input rather than silently defaulted.
