---
name: publish-evidence
description: Publish test evidence for a Kusen work item or milestone, as a readable report with a screenshot in kusen-docs. Use after QA has passed or failed an item and its commit is merged, or when a milestone ends.
---

# Publish test evidence

The reader has not seen the code. They should learn what was tested, what happened and what is still wrong.

## Steps

1. Take the run of the exact commit that was accepted. Download its `comparison` file from GitHub: `gh run download RUN -n comparison -D FOLDER`. It contains `report/README.md` and `report/screen.png`.
2. Open the screenshot and look at it. It must show this run, be readable, and contain nothing personal.
3. Create `kusen-docs/evidence/YYYY-MM-DD-short-name/`. Copy the screenshot into it, and write `README.md` with these parts:
   - **What this is:** two or three plain sentences, the result, and what the result does *not* show.
   - **QA:** how many rounds, what it found and what changed. Link runs that failed.
   - **Known problems:** everything that is still wrong, each with its work item.
   - **The comparison:** the generated report without its title and its summary line.
4. Add a line at the top of the table in `evidence/README.md`.
5. Update `STATUS.md`, and tick a box in `docs/03-roadmap.md` only if it is completely true.
6. Close the work item, or say in it what is missing.

## Rules

- Report failures as plainly as passes. Never leave a failing case out.
- Publish what Windows did as text, never as screenshots of Windows.
- Never publish a screenshot of someone's own desktop.
- Keep pictures under 2 MB. Attach recordings and full logs to a GitHub release.
