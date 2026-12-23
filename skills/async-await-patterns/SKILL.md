---
name: async-await-patterns
description: "Write asynchronous code that fails visibly, not silently."
---

# Async and Await Patterns

Write asynchronous code that fails visibly, not silently.

## Workflow

1. Await promises or handle them explicitly; a floating promise hides errors.
2. Wrap awaited calls in try and catch where you can actually recover or report.
3. Run independent async work in parallel with Promise.all instead of serial awaits.
4. Use Promise.allSettled when partial failure is acceptable and must be reported per item.
5. Add timeouts to network calls with AbortController so a hung request cannot hang the page.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in JavaScript code or commit them to a repository; browser code is public by definition, so secrets belong on a server.
- Document what was actually done, with dates and versions, so results stay reproducible.
