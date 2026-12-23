---
name: javascript-testing-basics
description: "Write tests that catch regressions, not snapshots of everything."
---

# JavaScript Testing Basics

Write tests that catch regressions, not snapshots of everything.

## Workflow

1. Name tests after behavior: returns empty list when input is empty.
2. Test pure functions directly and mock network or clock at the boundary.
3. Cover error paths, not only the happy path.
4. Keep tests independent; shared mutable state makes failures order dependent.
5. Run tests in CI on every push so they stay trustworthy.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in JavaScript code or commit them to a repository; browser code is public by definition, so secrets belong on a server.
- Document what was actually done, with dates and versions, so results stay reproducible.
