# Output Schema Reference

The JSON output MUST conform exactly to this schema. No additional fields. No missing required fields.

## Schema

```json
{
  "ticketId": "string | null",
  "category": "Software | M365 Support | Email/Outlook | Oracle-SAP | Infra | Unknown",
  "confidence": "high | medium | low",
  "rationale": ["string"],
  "signalsUsed": ["string"],
  "error": "string | null",
  "classifiedAt": "ISO 8601 date-time string"
}
```

## Field Rules

- `ticketId`: the JIRA issue key (e.g. `"PROJ-123"`) taken from `issue.key`. `null` only when the payload had no identifiable ticket object (see workflow Step 5).
- `category`: exactly one of the 6 fixed values. Never `null`, never a value outside the set. `Unknown` is a valid committed value for unclassifiable/degraded/missing-payload tickets — it is not an error state and must still be paired with a non-null `confidence` and at least one `rationale` bullet.
- `confidence`: exactly one of `high` / `medium` / `low` — see workflow Step 3 for rules.
- `rationale`: 1-4 short plain-language bullet strings explaining the classification. Always at least 1 entry, even on the degraded/fallback path.
- `signalsUsed`: array of the matched keywords/phrases that drove the decision. May be an empty array `[]` only on the fully degraded path (Step 4/5 of workflow).
- `error`: `null` on a normal classification. Set to a short machine-readable code (e.g. `"MISSING_TICKET_PAYLOAD"`) only when no ticket object could be found at all. The skill still returns a best-effort `category`/`confidence` even when `error` is set — never omit `category`.
- `classifiedAt`: current UTC timestamp in ISO-8601 format (e.g. `"2026-10-06T12:00:00Z"`), set at the moment the result is assembled.

## Example — normal classification

```json
{
  "ticketId": "SUP-4821",
  "category": "Email/Outlook",
  "confidence": "high",
  "rationale": [
    "Summary explicitly names Outlook crashing on launch",
    "Description references a corrupted .ost profile, an Outlook-specific artifact"
  ],
  "signalsUsed": ["Outlook", "crash", ".ost"],
  "error": null,
  "classifiedAt": "2026-10-06T09:15:00Z"
}
```

## Example — degraded / empty ticket text

```json
{
  "ticketId": "SUP-4900",
  "category": "Unknown",
  "confidence": "low",
  "rationale": ["Summary and description were both empty; no category signals available"],
  "signalsUsed": [],
  "error": null,
  "classifiedAt": "2026-10-06T09:20:00Z"
}
```

## Example — missing payload entirely

```json
{
  "ticketId": null,
  "category": "Unknown",
  "confidence": "low",
  "rationale": ["No ticket object was found in the invocation message"],
  "signalsUsed": [],
  "error": "MISSING_TICKET_PAYLOAD",
  "classifiedAt": "2026-10-06T09:25:00Z"
}
```
