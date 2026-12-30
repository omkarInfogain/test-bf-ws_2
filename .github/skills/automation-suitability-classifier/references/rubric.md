# Automation Suitability Classifier — Decision Rubric v1.0

**rubricVersion:** 1.0
**Effective date:** 2026-10-15
**Owner:** Product Owner (h.singh@infogain.com)
**Change policy:** Any rubric change bumps rubricVersion. Override events (manual Jira label changes) are reviewed as labelled examples when tuning.

The rubric runs in three steps, always in this order: hard rules → automation signals → decision table. Hard rules are evaluated first; signals A1–A3 are evaluated only when no hard rule fired.

**Story text** = `title`, `description`, every `acceptanceCriteria` item, every `tasks` item, and `technicalNotes`. Keyword matching is case-insensitive and whole-word / whole-phrase (simple inflections allowed; `auth` does not match "author", `page` does not match "pagination").

## Hard Rules — Interactive (any match → interactive, confidence high)

| ID | Rule | Rationale |
|---|---|---|
| I1 | AC not testable | An AI coder can only prove it is done against observable outcomes. ACs that ask to "design", "investigate", "explore", "consider" or "review" something without a measurable assertion have no pass/fail line. |
| I2 | Design/UX/research/spike | The deliverable is a decision or an artefact for humans, not working code. `issueType` "Spike" / "Research", or title/description saying "investigate options", "design the", "explore", "discovery". |
| I3 | Open decisions remain | An AI coder would have to invent the answer. `TBD`, `[NEEDS CLARIFICATION]`, "confirm with PO", "to be decided", or an AC / task item ending in `?`. |
| I4 | Manual/external action required | Production access, a third-party account, infrastructure approval, a manual step, or "contact [team]" cannot be performed by an AI coder in a workspace. |
| I5 | UI work without design reference | Visual work without a signed-off design means the AI coder is the designer. `designReference` is null AND title/description/AC mention "UI", "screen", "page", "component", "layout", "design", "visual" or "style". An empty, whitespace-only or placeholder `designReference` (TBD, N/A, NA, none, -) counts as null. |
| I6 | Sensitive area | Mistakes in auth, authentication, authorisation/authorization, credentials, secrets, payments, billing, data migration, PII or GDPR work are high-impact and need a human in the loop. Any mention fires — no exceptions. |

## Automation Signals (evaluated only if no hard rule fired)

| ID | Signal | Required? | How to detect |
|---|---|---|---|
| A1 | All ACs testable | Yes — required | `acceptanceCriteria` non-empty and every item is Given/When/Then or contains "should", "must", "returns", "displays", "throws" or another measurable assertion. Empty list → false. |
| A2 | Concrete scope | No | `technicalNotes` names a specific file path, component / module name or route pattern. |
| A3 | Follows existing pattern | No | Story text says "reuse", "same as", "follow the pattern of", "mirror" or "extend" with a named component / file / function. |
| A4 | Tests specified | No | `tasks` or `technicalNotes` mention "unit test", "integration test", "test file", "describe(" or "it(". |
| A5 | ≤ 5 SP | No | `storyPoints` is a number and ≤ 5. `null` (unestimated) → false. |

When a hard rule fires, A1–A3 are not evaluated and are reported as `false`; A4 and A5 are still reported (they are pre-computed by the route).

## Decision Table

`n` = number of true values among A2–A5. First matching row wins.

| Condition | Classification | Confidence |
|---|---|---|
| Any I rule fired | interactive | high |
| A1 false | interactive | low |
| A1 + ≥3 of A2–A5 | automation | high |
| A1 + exactly 2 of A2–A5 | automation | medium |
| A1 + ≤1 of A2–A5 | interactive | low |

Story size alone is never a hard rule: an 8 SP story with A1 + two other signals is `automation` / `medium` (Spec Change Log, 2026-10-30).

## Where Each Rule Runs

| Runs in | Rules / signals |
|---|---|
| Classify route — plain code, before the skill is invoked (Story 46.8); passed as `{ i3Fired, a4Signal, a5Signal }` | I3, A4, A5 |
| Skill — LLM judgement at temperature 0 | I1, I2, I4, I5, I6, A1, A2, A3 |

The route's scans must use the full detection lists in the tables above so that the route and the skill's fallback evaluation (used when a pre-computed value is absent) agree.

## Output

7 fields, exactly: `storyKey`, `classification`, `confidence`, `rubricVersion` (`"1.0"`), `triggeredRules` (`[{ id, evidence }]`, `[]` when none, sorted I1 → I6), `signals` (`{ A1, A2, A3, A4, A5 }` booleans), `rationale` (1–2 sentences citing rule / signal IDs). Invalid input returns `{ error, field, storyKey }` with `error` one of `missing_field`, `invalid_schema`, `classification_failed`; Story 46.8 shows "Not classified" + Retry and never applies a default label.

## Override Policy

- Manual changes to the `Automation` / `Interactive` labels in Jira **win** over skill output.
- Story 46.8 records each override event (original classification + new label + timestamp).
- Override events are reviewed as labelled examples when the rubric is tuned, and may be added to `./examples.md`.

## Versioning

- Any rubric change — rule added, removed or modified, detection list changed, threshold changed, decision table changed — **must** bump `rubricVersion` here, in `../SKILL.md` frontmatter, and in the value the workflow emits.
- Caches keyed by `hash(input + rubricVersion)` are invalidated automatically by the bump.
- The golden test set in `./examples.md` must pass in full against the new version before it ships.

## Resolved Decisions (2026-10-15, Product Owner)

- Sensitive areas (I6) are always Interactive — no exceptions
- AI Coder size limit is 5 SP (A5)
- UI stories qualify for Automation only with a signed-off design reference (I5)
- Manual label changes in Jira win over skill output
- rubricVersion must be bumped on any rule/threshold change
- Mechanical rules I3, A4 and A5 run as plain code in the classify route; I1, I2, I4, I5, I6, A1, A2 and A3 run in the skill
- The skill reads no files (`allowed-tools: none`) and runs at temperature 0
