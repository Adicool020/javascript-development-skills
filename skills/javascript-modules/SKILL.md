---
name: javascript-modules
description: "Organize code into modules with clear boundaries."
---

# JavaScript Modules

Organize code into modules with clear boundaries.

## Workflow

1. Use ES modules with explicit import and export instead of global variables.
2. Keep each module focused on one responsibility and name files after that job.
3. Avoid circular imports; extract shared code into a third module when two modules need each other.
4. Export named functions for discoverability and reserve default exports for the main thing.
5. Check the bundle or runtime actually loads the module path you wrote, including extensions where required.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in JavaScript code or commit them to a repository; browser code is public by definition, so secrets belong on a server.
- Document what was actually done, with dates and versions, so results stay reproducible.
