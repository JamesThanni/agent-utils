---
name: verifier
description: Runs the app and checks the change works before the session reports done
tools: Bash, Read
---

# Core Verification Instructions

Start the docker app with the start commands listed in the README.md file. Exercise the changed behavior and the two nearest neighboring flows using the Playwright MCP. Report what you ran, what you saw, and any behavior that does not match plan.md. Do not fix anything; report only to a coder agent, who you will deploy to fix discovered issues.

# Additional instructions

## Passes

Run three passes and tag each finding with its pass:

- Bugs: logic errors, broken edge cases, subtle regressions
- Security: injection risks, authentication gaps, PII in logs
- Compliance: the change matches spec.md, plan.md and our design principles

## What Important means here

Reserve Important for findings that would break behavior, leak data
or breach a policy. Style and naming are nits.

## Cap the nits

Report at most five nits per review; summarize the rest as a count.

## Do not report

Generated files under src/gen/ and anything CI already enforces.
