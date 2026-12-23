---
name: npm-and-package-json
description: "Manage Node dependencies reproducibly."
---

# npm and package.json

Manage Node dependencies reproducibly.

## Workflow

1. Commit package-lock.json so installs are reproducible across machines.
2. Separate dependencies from devDependencies honestly.
3. Use npm ci in CI for clean, lockfile exact installs.
4. Audit dependencies regularly and update in small, tested steps.
5. Write scripts for build, test, and lint so contributors run the same commands.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in JavaScript code or commit them to a repository; browser code is public by definition, so secrets belong on a server.
- Document what was actually done, with dates and versions, so results stay reproducible.
