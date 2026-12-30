# Sprint Inclusion Recommender — Ranking Rules

rulesVersion: "1.0"

**Effective date:** 2026-11-02
**Reference implementation:** `src/lib/sprint/inclusion-ranking.ts` (must stay identical to these rules)
**Runtime caller:** `GET /api/workspace/[id]/sprint/recommendations` (Story 46.18) sends the input built from the active Jira sprint and the live Jira backlog to the skill through the agent service and validates the output (schema, keys from the input only, no in-sprint or done/closed story, echoed fields unchanged, every eligible story present), then checks it against the reference implementation: rows in R1–R4 order and an identical `rationale` per story, else the response fails (`rank_mismatch`). Stories tied on R1–R4 are accepted in any order; keep the input-order tie-break anyway. The reference implementation is a validation oracle only; its result is never returned (no fallback). The rules below are also inlined in `../SKILL.md`, the only file the agent service puts in the prompt.

## Accepted input

This is exactly what the validator accepts (see Validation messages for the order and wording of failures). A **Jira issue key** matches `^[A-Z][A-Z0-9_]*-\d+$` — upper case, no surrounding spaces (e.g. `IGNIS-123`). Numbers must be finite (no `NaN` / `Infinity`).

| Field | Required | Accepted |
|---|---|---|
| `sprintId` | yes | non-empty string (not only whitespace) |
| `sprintStories` | yes | array (may be empty) of objects whose `storyKey` is a Jira issue key |
| `candidates` | yes | array (may be empty) of candidate objects |
| `candidates[i].storyKey` | yes | Jira issue key |
| `candidates[i].priority` | yes | any string |
| `candidates[i].estimatedPoints` | yes — the key must be present | finite number ≥ 0, or `null` |
| `candidates[i].inWorkspace` | yes | boolean |
| `candidates[i].dependencies` | no | absent, `null`, or an array whose items are a Jira issue key or `{ key: <Jira issue key>, resolved: boolean }`; absent/`null` = empty |
| `candidates[i].epicSequence` | no | absent, `null`, or a finite number |
| `candidates[i].status` | no | absent, `null`, or a string |
| `candidates[i].title`, `epicKey`, `labels`, other keys; top-level `rulesVersion`, other keys | no | not validated, not used for ranking, not output |

## Exclusion rules (applied before ranking)

- Duplicate `storyKey` in `candidates` → only the first occurrence (input order) is considered; later duplicates are dropped, even if the first occurrence is then excluded below
- Stories whose `storyKey` is in `sprintStories` → excluded
- Stories with `status` `done` or `closed` (trimmed, case-insensitive) → excluded
- No other exclusion rules. Unsynced stories (`inWorkspace: false`) are kept and flagged.

## Rule IDs

| ID | Name | Sort key value | Notes |
|---|---|---|---|
| R1 | Jira priority | Highest=1, High=2, Medium=3, Low=4, Lowest=5 | Primary sort; exact, case-sensitive match. Unknown priority = 3 (Medium). The output `priority` still echoes the input string |
| R2 | Dependencies resolved | 0 = all resolved, or empty/absent array; 1 = any unresolved | Each dependency is a Jira key string or `{ key, resolved }`. Resolved if its key is in `sprintStories` OR it is an object with `resolved: true`. A bare string is resolved only if its key is in `sprintStories` — a bare string naming a story that is `done` elsewhere in the payload is still unresolved. Per the 2026-11-02 decision the caller MUST send a done/closed dependency as `{ key, resolved: true }` |
| R3 | Estimated | 0 = `estimatedPoints !== null`; 1 = `null` | Unestimated stories rank lower within their priority tier |
| R4 | Epic sequence | `epicSequence` ascending; absent/`null` ranks after any number | Earlier stories in an epic rank higher within their tier |

`labels`, `title` and `epicKey` do not affect ranking.

## Tie-breaking order

Sort key = [R1, R2, R3, R4] ascending. All four criteria are applied in order; the first differing criterion determines rank. On a full tie the original input order is kept (stable sort). `rank` is the 1-based position after sorting; lower = stronger recommendation.

## Rationale templates

`rationale` = `"<priority part>; <dependency part>; <estimate part>.<sync part>"` — one sentence, at most 20 words, built only from these templates:

| Part | Condition | Text |
|---|---|---|
| priority | priority is one of the five known values | `<priority> priority` (e.g. `High priority`) |
| priority | any other value | `Unknown priority (Medium)` |
| dependency | exactly 1 unresolved | `unresolved dependency <KEY>, ranked after resolved stories` |
| dependency | n ≥ 2 unresolved | `unresolved dependencies <first KEY> and <n-1> more, ranked after resolved stories` |
| dependency | ≥ 1 dependency, all resolved | `dependencies resolved` |
| dependency | empty or absent array | `no dependencies` |
| estimate | `estimatedPoints` is a number | `<points> SP`, where `<points>` is the shortest JavaScript number form (`String(n)`): `3.0` → `3`, `1.50` → `1.5` |
| estimate | `null` | `unestimated` |
| sync | `inWorkspace: true` | empty |
| sync | `inWorkspace: false` | ` Not yet synced to workspace.` (leading space) |

"First KEY" is the first unresolved dependency in input order. Worst case (unknown priority + 2 or more unresolved + estimated + unsynced) is exactly 20 whitespace-separated words, e.g. `Unknown priority (Medium); unresolved dependencies IGNIS-45 and 2 more, ranked after resolved stories; 5 SP. Not yet synced to workspace.` — any template change must keep every combination ≤ 20 words. The rationale never mentions capacity, labels, readiness or epic sequence.

## Validation messages

Checked in this order; the first failure returns `{"error":"invalid_input","message":"<message>"}`. `i` / `j` are 0-based indexes.

1. `input must be a JSON object`
2. `sprintId is required`
3. `sprintId must be a non-empty string`
4. `sprintStories is required`
5. `sprintStories must be an array`
6. `candidates is required`
7. `candidates must be an array`
8. `sprintStories[i].storyKey must be a Jira issue key`
9. Per candidate, in field order:
   - `candidates[i] must be an object`
   - `candidates[i].storyKey must be a Jira issue key`
   - `candidates[i].priority must be a string`
   - `candidates[i].estimatedPoints must be a non-negative number or null` (also when the key is absent)
   - `candidates[i].inWorkspace must be a boolean`
   - `candidates[i].dependencies must be an array`
   - `candidates[i].dependencies[j] must be a Jira issue key or { key: Jira issue key, resolved: boolean }`
   - `candidates[i].epicSequence must be a number or null`
   - `candidates[i].status must be a string or null`

An empty `candidates` array, or one where every story is excluded, is NOT an error: the output is `{"sprintId":"<id>","candidates":[]}`.

## Capacity rule

**None.** Team capacity was removed from the product on 2026-10-16. The skill neither receives nor outputs capacity data. Rationale text never mentions capacity.

## rulesVersion bump policy

Bump `rulesVersion` on any change to rule IDs, sort key values, exclusion rules or rationale templates — here, in `../SKILL.md` metadata and in `INCLUSION_RULES_VERSION` in the reference implementation. The recommendations route passes `rulesVersion` in the message and returns it to the client; the skill ignores it. Any rule change must also be applied to the rules inlined in `../SKILL.md`.
