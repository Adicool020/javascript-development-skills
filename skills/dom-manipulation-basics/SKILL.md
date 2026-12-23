---
name: dom-manipulation-basics
description: "Update the page efficiently and safely."
---

# DOM Manipulation Basics

Update the page efficiently and safely.

## Workflow

1. Query elements once and reuse references instead of searching the DOM in loops.
2. Prefer textContent over innerHTML for user supplied text to avoid HTML injection.
3. Batch DOM writes and use DocumentFragment when inserting many nodes.
4. Use event delegation on a parent instead of attaching listeners to every child.
5. Remove listeners and timers when a component is torn down to avoid leaks.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never hardcode secrets, tokens, or passwords in JavaScript code or commit them to a repository; browser code is public by definition, so secrets belong on a server.
- Document what was actually done, with dates and versions, so results stay reproducible.
