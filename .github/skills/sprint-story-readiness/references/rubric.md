# Sprint Story Readiness — Rubric (moved)

Since rubricVersion 1.5 the rubric is in `SKILL.md` (section "RUBRIC"). The agent service injects only `SKILL.md` into the prompt, so rules kept in other files were applied only in the runs where the model chose to read them.

Do not use this file. It is kept so that copying this folder over an older workspace copy replaces the old rubric instead of leaving it behind.

## Versioning

Any change to a state's criteria bumps `rubricVersion` in `SKILL.md` (metadata and the RUBRIC heading) and must be reflected in `./examples.md`.

- **1.8** — Reads: `readFile` is always whole-file (no `start_line` / `end_line`), because a range read of the PRD missed a cited NFR. Only one file is read per document type, chosen by a fixed name order; `.html` files and validation reports are ignored; UX is capped at 1. ARCH lines are numbered A1–A4. A value stated by the story or the PRD is recorded and never A2 / A4, so "record it in architecture.md too" is not a gap. The "config default" warn example is removed, because runs quoted it to warn on a value the story states. Every finding starts with its line id; the state follows the line id; a check is never `warn` just to carry a note.
- **1.7** — Anchor rule: every gap starts from a quote of this story file. Another story's epic entry or list, details the story never mentions, and general document weaknesses are out of scope. "Recorded" means stated anywhere read, including the story itself and the PRD; "not in architecture.md" alone is never a gap. Two statements that can both be true are not a conflict. A gap that matches a fail line is reported with the `fail` state, or dropped. The BMAD list pass covers only lists in this story file.
- **1.6** — Fixes the 1.5 runs that disagreed. A "Which check owns a conflict" table: AC judges the story file only; story vs architecture belongs to ARCH; story vs PRD / epic / UX, and two planning documents disagreeing with each other, belong to BMAD (B3). A quote rule: a warn or fail must quote the text it matched. W2 needs a trigger word literally in the user story or a Task, and an error path the story never names is not a gap. BMAD lines are numbered B1–B9 with a mandatory list pass, and a disagreement is never `warn`. The self-check drops unquotable gaps, AC findings that name other documents, and the same gap appearing under two checks.
- **1.5** — Workflow and rubric merged into `SKILL.md`, the only file the agent service always loads. `max-steps` moved under `metadata:` (the agent service reads it only there) and set to 20. A list rule was added: a story list of values (roles, statuses, enum values) that lacks or adds an item compared with the architecture fails ARCH unless the story explains it; the same applies to PRD / epic / UX lists under BMAD. Each And clause of a Given/When/Then block counts as one criterion. A "so that" benefit is not a Task. `[TOOL_ERROR]` counts as a failed read.
- **1.4** — `acceptance-criteria-complete` uses closed lists (F1–F6, W1–W2, a vague-term list, Task kinds, error / empty words). There is no warn / fail without a matched line, and an unsure match counts as no match. The `sub` names the first matched gap in a fixed order.
- **1.3** — `architecture-defined` gets a mandatory "Decision conflicts" pass. A conflict is `fail`, never `warn`. Architecture conflicts are judged only under ARCH. A single-file architecture is read whole.
- **1.2** — AC "Value conflicts" pass. A warn / fail `sub` names the deciding gap.
- **1.1** — Countable tests, boundary calls, fixed reading order, document precedence, optional `bmad` input and `evidence` output.
- **1.0** — first version.
