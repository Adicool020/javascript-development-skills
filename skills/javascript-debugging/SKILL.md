---
name: javascript-debugging
description: "Find the real cause with the debugger, not guesswork."
---

# JavaScript Debugging

Find the real cause with the debugger, not guesswork.

## Workflow

1. Reproduce the bug reliably before changing code; note the exact inputs.
2. Use breakpoints and step through state instead of scattering console.log everywhere.
3. Read the first error in the console; later errors are often cascades.
4. Check types at runtime with typeof and Array.isArray when data crosses boundaries.
5. Bisect recent changes with git when a working feature suddenly breaks.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in JavaScript code or commit them to a repository; browser code is public by definition, so secrets belong on a server.
- Document what was actually done, with dates and versions, so results stay reproducible.
