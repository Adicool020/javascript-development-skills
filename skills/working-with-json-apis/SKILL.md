---
name: working-with-json-apis
description: "Call JSON APIs and validate what comes back."
---

# Working with JSON APIs

Call JSON APIs and validate what comes back.

## Workflow

1. Check response.ok before parsing; HTTP errors still resolve the fetch promise.
2. Validate the shape of returned data before trusting fields in your UI.
3. Handle empty bodies and non JSON error pages without crashing the parser.
4. Send correct Content-Type headers and stringify request bodies explicitly.
5. Retry only idempotent requests, with backoff, and never retry blindly on 4xx.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in JavaScript code or commit them to a repository; browser code is public by definition, so secrets belong on a server.
- Document what was actually done, with dates and versions, so results stay reproducible.
