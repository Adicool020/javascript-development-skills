---
name: array-and-object-methods
description: "Transform data with map, filter, and reduce without mutating surprises."
---

# Array and Object Methods

Transform data with map, filter, and reduce without mutating surprises.

## Workflow

1. Prefer map, filter, and find over manual loops when transforming collections.
2. Remember sort mutates in place; copy first when the original order matters.
3. Use Object.entries, keys, and values instead of for in loops that walk prototypes.
4. Destructure with defaults for optional fields instead of long property chains.
5. Avoid mutating function arguments; return new objects so callers stay predictable.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in JavaScript code or commit them to a repository; browser code is public by definition, so secrets belong on a server.
- Document what was actually done, with dates and versions, so results stay reproducible.
