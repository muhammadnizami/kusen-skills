---
name: write-fsd
description: Write or change a chapter of Kusen's functional specification (FSD). Use before building any feature, and whenever a feature's behaviour changes. Covers requirements, checks, how Windows behaves, and the approval step.
---

# Write an FSD chapter

A chapter says what a feature must do and how to check it. It is written just before the feature is built, and the code is written only from it.

## Steps

1. Copy `kusen-docs/fsd/000-template.md` to `fsd/NNN-short-name.md`, using the next free number.
2. Find out how Windows behaves, in this order:
   1. Microsoft's public documentation. Link the page.
   2. A new case in the probe (`kusen/tests/conformance`), run on real Windows. Record the result, not your expectation.
   Leaked, decompiled or disassembled Microsoft code is never a source. If you only remember a behaviour, test it before you write it down.
3. Write requirements `R1`, `R2` and so on. Each is one statement that a tester can call true or false. Replace words such as "fast" or "properly" with a number or an observable result.
4. Write checks `C1`, `C2` and so on. Every requirement needs at least one check. Include what happens when things go wrong: missing input, a crash, a hang.
5. List what is not included, and why.
6. Turn every open question into a choice for now, marked "owner to confirm".
7. Set the status to *draft* and ask the owner to approve it. If the owner is away and has said to go ahead, use *approved for building, owner to confirm*, and add it to the list of things to confirm.

## Before you finish

- Could a tester who has never seen the code run every check?
- Does any requirement describe how the code works rather than what the user gets? Move that to the architecture document.
