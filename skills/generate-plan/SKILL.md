---
name: generate-plan
description: Transforms a project idea into a project development plan. Use when the user provides an idea or intent context and wants it broken down into an actionable plan of epics/features.
---

# Generate Plan

Turn a project idea into a development plan at the level an engineering lead needs to start work: ordered epics, a technical specification, the risks, and a definition of done. The reader is a senior engineer who has not seen `intent.md`, so the plan has to stand on its own without reading like a restatement of the intent.

## Step 1. Read the intent

Read the attached `intent.md`. Note what the project must achieve, who it is for, and any constraints already stated, such as deadlines, existing systems, or required technology.

If the intent is ambiguous, state your interpretation in the plan and continue. The user can redirect. Ask a question only when the answer would change the epics themselves.

## Step 2. Specify the requirements

Work out what must be built, then document it fully enough to hand to an engineering team. For each requirement, ask whether an engineer could start on it without coming back to you. If not, add the missing detail or record it as a risk.

When the codebase already exists, read the relevant parts before deciding on a stack or structure. Reuse what is there. Do not guess from file names; read the code.

## Step 3. Flag concerns

Look for anything that could stop the plan working:

- Requirements that contradict each other, and which one you would give way on if forced to choose.
- External limits such as rate limits, quotas, or ownership by another team.
- Anything the intent assumes but does not say.

Say plainly where you cannot satisfy two requirements at once. Hiding a conflict inside a vague epic only moves the surprise to the engineering team.

## Step 4. Write plan.md

Output the plan as `plan.md` using the structure below. Keep each section short and specific.

- Epics/Features (in Order): Numbered, in build order, each one a deliverable slice rather than a task. Order them by dependency first, then by value.
- Technical Specifications: Bulleted lists of key terms, covering the parts listed in the example below. Include a subsection only if it applies to the project (a project with no API has no endpoints to list). Name concrete technologies and say how the parts connect.
- Risks: Each risk states the problem and what the plan does about it.
- Proof: How anyone can confirm the project is done: the scenarios covered, the visual or behavioural checks, and the automated tests that must pass.

Use concrete language. Write "the panel calls `GET /claims/{id}/status`", not "the frontend communicates with the backend". When something is complex, say why. When it is simple, do not pad it. If you could not determine something, write that down instead of inventing an answer.

### Example

```markdown
# Plan: claims status self-service app (from intent.md 2026-06-02)

## Epics/Features (in Order)

1. Add the status endpoint behind existing auth.
2. Panel against the endpoint.
3. Wire into the portal nav.

## Technical Specifications

- Architecture: the portal frontend hosts a new status panel, which calls a new status service. The service sits behind the existing auth gateway, reads from a Redis cache, and falls back to the claims-core API.
- Stack: TypeScript, React, Node.js with Fastify, PostgreSQL, Redis. Playwright and Vitest for tests.
- API: REST under `/v1` with bearer-token auth. `GET /v1/claims` and `GET /v1/claims/{id}/status`. Errors are `401`, `403`, `404` and `503`.
- Data flow: panel request, gateway auth, cache lookup, claims-core on a miss, 60-second cache write, response with the four claim states.
- Schema: `claim_status_cache` (`claim_id`, `user_id`, `status`, `updated_at`, `fetched_at`) and `status_audit_log` (`id`, `user_id`, `claim_id`, `requested_at`).

## Risks

- The claims-core API rate-limits at 50 rps; the panel must cache.

## Proof

- The project covers the four claim states; screenshot matches the approved mock, passes playwright tests and backend tech stack unit tests
```
