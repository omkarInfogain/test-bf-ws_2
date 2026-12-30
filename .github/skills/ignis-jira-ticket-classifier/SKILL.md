---
name: ignis-jira-ticket-classifier
description: 'Classify an inbound JIRA ticket webhook payload into one of 6 categories (Software, M365 Support, Email/Outlook, Oracle-SAP, Infra, Unknown). Fully automated, no human intervention. Use when a webhook delivers JIRA ticket details and the application needs the ticket category.'
allowed-tools: none
max-steps: 3
metadata:
  risk-level: low
  headless-only: true
  human-in-the-loop: false
---

# Ignis JIRA Ticket Classifier

## Overview

Classifies a single JIRA ticket — received inline as webhook payload, not scanned from the filesystem — into exactly one of 6 fixed categories: **Software**, **M365 Support**, **Email/Outlook**, **Oracle-SAP**, **Infra**, **Unknown**. This is a headless-only skill — no interactive dialogue, no menus, no follow-up questions, no human-in-the-loop gate. It always commits a best-effort classification, even when ticket text is sparse or ambiguous — `Unknown` is itself a valid, automated best-effort answer for unclassifiable tickets, not a halt.

## Why This Exists

The application receives JIRA ticket events from a webhook and needs an automated category label for downstream routing (e.g. to the right support queue) without waiting for a person to triage each ticket.

## Input Contract

The ticket payload is provided inline in the invocation message (standard JIRA webhook `issue` event shape) — this skill does **not** read files or call any tools. Expected shape:

```json
{
  "webhookEvent": "jira:issue_created | jira:issue_updated",
  "issue": {
    "key": "string",
    "fields": {
      "summary": "string",
      "description": "string | null",
      "issuetype": { "name": "string" },
      "project": { "key": "string", "name": "string" },
      "labels": ["string"],
      "components": [{ "name": "string" }],
      "priority": { "name": "string" }
    }
  }
}
```

Missing or partially-populated fields are expected and must not block classification — see `./workflow.md` degraded-input handling.

## Output Contract

This skill is consumed programmatically by the application. The ENTIRE response must be a single raw JSON object conforming to `./references/output-schema.md`.

- First character of response must be `{`
- Last character must be `}`
- No prose, no markdown, no code fences, no narration of steps, no questions

## Execution

Perform all steps in `./workflow.md` SILENTLY, using category signals in `./references/category-signals.md`. Only output the final JSON object.
