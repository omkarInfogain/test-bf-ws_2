# Headless Output Schema

The ENTIRE response in headless mode must be one raw JSON object — no narration, no markdown fences, no text before/after. First character `{`, last character `}`.

## Top-level shape

```json
{
  "status": "complete | partial | blocked",
  "stage_reached": "ingest | understand_defect | extract_signatures | locate_code | root_cause | resolution | report",
  "reason": "only present when status is blocked — one-line explanation",
  "missing_details": [
    { "field": "short name", "why_needed": "why this blocks progress", "example": "what a good answer looks like" }
  ],
  "clusters": [
    {
      "id": "short slug, e.g. bug-01",
      "symptom": "what happens, as described and/or observed",
      "evidence_source": "description | logs | both",
      "evidence": ["defect description excerpt and/or log excerpt + file:line citations"],
      "affected_files": ["path/to/file.ts:line"],
      "root_cause": "one or two sentence explanation, or null if blocked",
      "confidence": "high | medium | low | null",
      "resolution_steps": ["prose step 1", "prose step 2"],
      "suggested_verification": "which test(s) to re-run/add, or manual repro check",
      "open_questions": ["gaps noted during Step 2/5, if any"],
      "blocked": {
        "reason": "why this specific cluster could not be analyzed further",
        "missing_details": [
          { "field": "short name", "why_needed": "...", "example": "..." }
        ]
      }
    }
  ]
}
```

## Field rules

- `status: "blocked"` → top-level `reason` and `missing_details` are required; `clusters` is `[]`. Nothing else in the run was attempted beyond what's noted.
- `status: "partial"` → at least one cluster has `root_cause`/`confidence` populated and `blocked` is `null`/absent; at least one other cluster has a populated `blocked` object instead (its `root_cause`/`confidence`/`resolution_steps` are `null`/absent).
- `status: "complete"` → every cluster has `root_cause`/`confidence`/`resolution_steps` populated; no cluster has a `blocked` object.
- `stage_reached` on a `blocked` top-level result reflects the step where the whole-run Sufficiency Gate tripped (Step 1, 2, or 3 — see workflow.md).
- Never include a ready-to-apply code diff inside `resolution_steps` — prose only.
