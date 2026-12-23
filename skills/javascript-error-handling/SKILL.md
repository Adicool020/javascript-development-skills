---
name: javascript-error-handling
description: "Handle errors so users see a message and developers see the cause."
---

# JavaScript Error Handling

Handle errors so users see a message and developers see the cause.

## Workflow

1. Throw Error objects with clear messages, never bare strings.
2. Distinguish expected failures (validation, not found) from bugs, and handle them differently.
3. Log the original error with context once, at the layer that decides the response.
4. Never swallow errors in an empty catch block; at minimum record them.
5. Show users a plain message and a next step, not a stack trace.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in JavaScript code or commit them to a repository; browser code is public by definition, so secrets belong on a server.
- Document what was actually done, with dates and versions, so results stay reproducible.
