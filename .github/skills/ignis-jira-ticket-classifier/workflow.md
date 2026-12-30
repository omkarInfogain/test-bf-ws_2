# Ignis JIRA Ticket Classifier — Workflow

**Goal:** Classify one JIRA ticket (given inline in the invocation message) into exactly one of 6 categories and return a single JSON object.

**Mode:** Headless only. No interactive prompts, no menus, no markdown fences, no explanation text. Never halt waiting for a human — always produce a best-effort result.

---

## CRITICAL: OUTPUT FORMAT

Your ENTIRE response to the user must be ONLY the raw JSON object. Nothing else.

- Do NOT narrate what you are doing
- Do NOT wrap output in markdown code fences (no ```json)
- Do NOT include any text before or after the JSON
- Do NOT ask follow-up questions or show option menus — there is no human to answer them
- The first character of your response must be `{` and the last must be `}`

## FIXED CATEGORY SET

Exactly 6 values are valid for `category` — never invent or substitute others:

`Software` | `M365 Support` | `Email/Outlook` | `Oracle-SAP` | `Infra` | `Unknown`

---

## EXECUTION

<workflow>

<step n="1" goal="Parse the ticket payload">
  <action>Read the `issue` object from the invocation message (or the bare ticket fields if the payload is already flattened)</action>
  <action>Extract: `key`, `fields.summary`, `fields.description`, `fields.issuetype.name`, `fields.project.key`/`name`, `fields.labels`, `fields.components[].name`, `fields.priority.name`</action>
  <action>If `issue` (or an equivalent ticket object) is entirely missing from the message → skip to Step 5 (degraded path), do not halt</action>
</step>

<step n="2" goal="Derive category signals">
  <action>Weigh the indicative signal table in `./references/category-signals.md` against summary + description (primary) and labels/components (supporting only) — no single keyword is decisive, use judgment on the overall narrative</action>
  <action>Record every matched keyword/phrase that informed your read into `signalsUsed`</action>
</step>

<step n="3" goal="Apply guardrails and pick category">
  <action>Apply the guardrails in `./references/category-signals.md` (specificity of a named system over generic infra/software language, tenant-wide outages lean M365 Support, labels never override narrative, generic words alone never justify a specific category, delivery/process language stays Software, no identifiable IT-system signal at all stays Unknown) before committing</action>
  <action>If signals for two categories remain comparably strong after guardrails, resolve via the automated Conflict handling tie-break in `./references/category-signals.md` — never halt or ask a question</action>
  <action>Set `category` to the single best-judged category from the fixed set</action>
  <action>Set `confidence` per the Confidence rules in `./references/category-signals.md` (`low` whenever a guardrail or the conflict tie-break had to resolve a competing signal)</action>
  <action>Build `rationale` as 1-4 short bullet strings explaining the judgment — name any guardrail applied or competing signals resolved</action>
</step>

<step n="4" goal="Handle degraded / empty tickets">
  <action>If summary and description are both empty/missing and labels/components give no signal → `category: "Unknown"`, `confidence: "low"`, and add a rationale bullet stating insufficient ticket text was available to classify</action>
  <action>Never leave `category` null and never halt — a best-effort guess is always required; `Unknown` is that best-effort guess for this case, not a refusal</action>
</step>

<step n="5" goal="Handle missing/malformed payload entirely">
  <action>If no ticket object could be found at all in the invocation message → still return a valid JSON object per `./references/output-schema.md` with `ticketId: null`, `category: "Unknown"`, `confidence: "low"`, `error: "MISSING_TICKET_PAYLOAD"`, and a rationale bullet explaining no ticket data was received</action>
</step>

<step n="6" goal="Assemble and output JSON">
  <action>Construct the JSON object conforming exactly to `./references/output-schema.md`</action>
  <action>Set `classifiedAt` to the current UTC time in ISO-8601 format</action>
  <action>Output ONLY the JSON object — no surrounding text, no code fences, no narration. First char = '{', last char = '}'</action>
</step>

</workflow>

---

## EDGE CASES

- **Ticket carries comparably strong signals for two categories:** Do not halt or ask — apply the automated Conflict handling tie-break in `./references/category-signals.md` (specificity wins), set `confidence: "low"`, and document both competing signals in `rationale`.
- **Non-English or garbled text with a recognizable product keyword:** Classify on whatever recognizable keywords/product names remain; drop confidence to `low` if too little is usable. Only fall back to `Unknown` if no recognizable signal survives at all.
- **Ticket is clearly unrelated to any IT-system category (e.g. HR request) and is not a software issue either:** No signal table entry applies, no guardrail fires, and the content isn't a generic software bug/feature-request either → `category: "Unknown"`, `confidence` reflects how clearly the ticket is out of scope (`medium` if the ticket is coherent and clearly non-IT, `low` if it's also vague).
