# Category Signal Reference

Lightweight heuristics **plus judgment** — no single keyword is decisive. Weigh the indicative signals below holistically against summary + description (primary) and labels/components (supporting only), then apply the guardrails before committing a category. This skill stays fully automated: there is no human gate, so conflicts are resolved by judgment + guardrails + confidence degradation instead of a halt-and-ask menu.

---

## Indicative signals (not exhaustive, not individually decisive)

| Category | Indicative signals |
|---|---|
| **Oracle-SAP** | ERP product names (Oracle EBS, Oracle Fusion, Oracle Financials, SAP ECC, SAP S/4HANA, SAP FI/MM/SD/HCM, SAP BASIS); T-codes (`ME21N`, `VA01`, `FB60`) or RICEF/module references; ERP batch job/IDoc/RFC/interface failures; ERP business-process language ("purchase order stuck", "GL posting failed", "invoice interface error"); Oracle database errors explicitly tied to a named ERP instance/schema |
| **Email/Outlook** | Outlook (desktop/mobile) crashing/freezing/not responding; corrupted or oversized `.pst`/`.ost`, profile recreation, cached-mode issues; Outlook add-in failing to load; OWA-specific problem; calendar/meeting/search issues experienced inside the Outlook app |
| **M365 Support** | Exchange Online mail flow (delivery delay/bounce, spam/quarantine, transport rules); mailbox administration (quota, distribution lists, shared-mailbox provisioning); Teams call/meeting/chat/app issues; SharePoint site/library/permissions issues; OneDrive sync/sharing issues; M365 licensing/tenant admin/MFA-conditional-access tied to M365 sign-in |
| **Infra** | Server/compute down or unresponsive, high CPU/memory alert; storage/disk-space issues; network/VPN/firewall/DNS connectivity issues; VM/cloud-resource provisioning; OS patching/update issues; generic infra monitoring/alerting trigger with no named application |
| **Software** | Generic application bug/exception in a non-ERP, non-M365 app; feature request/enhancement with no failure described; license/activation issue for an app outside Oracle-SAP/M365 Support; install/update failure of an app not covered by the other categories; the default when the ticket clearly describes *some* software/application-level issue but no specific system is named |
| **Unknown** | No usable signal exists to classify the ticket at all: summary + description + labels + components are all empty/missing; no `issue`/ticket object was found in the payload at all; or the ticket is coherent but describes something entirely outside any IT-system/software category (e.g. an HR, facilities, or other non-IT request) with no software angle either |

---

## Guardrails (apply before committing a category — judgment required, not keyword matching)

1. **Product/system names are strong but not sole deciders.** A single keyword match must still be weighed against the overall narrative — e.g. a ticket that merely references "SAP" in passing while describing a generic desktop app bug is still `Software`, not `Oracle-SAP`.
2. **ERP issues phrased in infra terms stay Oracle-SAP.** "SAP server is down" names the ERP system as the subject — classify `Oracle-SAP`, not `Infra`, because the system under discussion is the ERP, not generic infrastructure.
3. **Tenant-wide, multi-app outages lean M365 Support, not Email/Outlook.** If Outlook is named only as one of several affected apps in a broad outage description (e.g. "all users can't connect in Outlook, Teams, or SharePoint"), treat it as a service-level M365 Support issue rather than a single-client Email/Outlook issue.
4. **ERP systems that merely send email notifications stay Oracle-SAP.** Do not reclassify to M365 Support just because an ERP alert arrives by email — the named subject remains the ERP system.
5. **Labels/components are supporting signals only.** They must never override a clear narrative match from summary/description for a different category.
6. **Generic words alone never justify a specific category.** Words like "error", "issue", "not working", "failure" do not by themselves indicate `Oracle-SAP`, `Email/Outlook`, `M365 Support`, or `Infra` — without a product/system name or process-specific language, default toward `Software`.
7. **Delivery/process language without failure evidence stays Software**, even if a specific system is named in passing (e.g. "please add a new field to the SAP report" is an enhancement request → `Software`, not `Oracle-SAP`, since there is no failure in the ERP system itself — judgment call, document it in the rationale).
8. **Software requires *some* identifiable software/application angle; Unknown does not.** If the ticket has readable text but describes a non-IT matter (HR, facilities, finance-process-outside-ERP, etc.) with nothing resembling an application bug, feature request, or system issue, classify `Unknown`, not `Software` — `Software` is the catch-all for "a real but unspecific software issue," `Unknown` is the catch-all for "no classifiable signal at all."

## Confidence (judgment-based: high / medium / low)

- `high` — an explicit, unambiguous product/system signal drives the category and no guardrail or competing signal required a judgment call to resolve.
- `medium` — indicative signals are present but generic, or a guardrail resolved a minor competing signal from another category; or, for `Unknown`, the ticket is coherent and clearly out of scope for every category (e.g. an HR request).
- `low` — ticket text is sparse/vague with no category signal clearly applying, the payload/ticket object itself is missing, or the ticket genuinely carries comparable-strength signals for two categories (see Conflict handling below).

## Conflict handling — automated, no halt

This skill must stay fully automated and never halts, even when evidence conflicts:

1. Apply the guardrails above first — most apparent conflicts are resolved by guardrail 1-4 (specificity of the named system wins over generic infra/software language).
2. If signals for two categories remain comparably strong after guardrails, prefer the category tied to the more specific, explicitly named product/system over the more generic category (e.g. a named Outlook artifact beats generic mail-flow language; a named ERP product beats generic infra language).
3. Set `confidence: "low"` whenever this judgment call was needed, and add a `rationale` bullet naming both competing signals and which one tipped the decision.
4. Never leave `category` null and never ask a follow-up question — the tie-break above always produces a single committed category.

