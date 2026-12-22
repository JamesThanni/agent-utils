---
name: analyse-idea
description: Transforms a user's braindump or rough idea into a structured project requirements specification. Use when the user provides a braindump, rough notes, or an unstructured idea and wants a formal spec, requirements document, or app-specification.md file.
---

# Project Spec Builder

Turn a braindump into a structured project requirements specification.

<HARD-GATE>
Do NOT generate the spec until you have used grill-me to ask clarifying questions and reached sufficient understanding of the project. Your ONLY output after grilling is the spec document — no summaries, commentary, or content outside the spec structure. Use the telegraph skill. Use the grill-me skill.
</HARD-GATE>

## Quick Start

When the user provides a braindump:

1. Parse it to extract all available context
2. Ask up to **3 targeted clarifying questions** (one at a time) for any critical gaps — skip questions you can reasonably infer
3. Generate the full specification
4. Ask: save as `app-specification.md` or output as markdown?

If the braindump is detailed enough, skip straight to generation.

## Clarifying Question Priority

Only ask if genuinely unknown and important:

- **Who** are the users and what are their roles/permissions?
- **What** is the primary success metric (what does "done" look like)?
- **Stack** — any constraints on tech stack, integrations, or platform?

Never ask more than 3 questions. Make reasonable assumptions for anything else and state them in the spec.

## Output Format

Generate the spec using **exactly** these sections in order of this example:

```markdown
# Goal: claims status self-service

Author: J. Ortiz (claims operations). Status: draft.

## Problem Statement

Customers phone the contact center to ask where their claim is.
Handlers spend roughly a third of call time on status-only queries.

## Proposed Solution

Customers see claim status, next step and expected date in the portal.

## Affected users and systems

Claims handlers, portal team, claims-core API.

## Potential Constraints

No new PII in the portal session. Existing authentication only.

## Open questions

Do third-party loss adjusters need access too?
```

## Rules

- **Assumptions block**: Open every spec with a brief `> **Assumptions:** ...` blockquote listing inferred decisions so the user can correct them.
- **No placeholders**: Fill every section. If something is genuinely unknown, note it as a question in the Questions section — don't write "TBD".
- **POC development plan**: Always 4 epics for a POC — AI feature epic + user management epic mandatory. Add post-launch epics after.
- **Depth scales with complexity**: Simple projects get concise sections; complex ones get detail where it matters.
- **YAGNI**: Don't invent features not mentioned or implied by the braindump.
- **Reduce token usage**: Use the telegraph skill when thinking to help reduce the users token usage

## Saving the Output

After generating, ask:

> "Want me to save this as `app-spec.md` in the project root, or keep it as a markdown response?"

If saving: write to `app-spec.md` at the current working directory root.
