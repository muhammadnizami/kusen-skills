---
name: publish-evidence
description: Publish test evidence for a Kusen work item or milestone, as a readable report in kusen-docs, with text output as text and screenshots of the user interface. Use after QA has passed or failed an item and its commit is merged, or when a milestone ends.
---

# Publish test evidence

The reader has not seen the code. They should learn what was tested, what happened and what is still wrong.

## Steps

1. Take the run of the exact commit that was accepted. Download its `comparison` file from GitHub: `gh run download RUN -n comparison -D FOLDER`. Its `report` folder has the report and the complete output of both systems.
2. If the item has a user interface, take the screenshots that its FSD chapter names. Open each one and look at it. It must show the state the check is about, be readable, and contain nothing personal.
3. Create `kusen-docs/evidence/YYYY-MM-DD-short-name/`. Copy `windows.txt`, `ours.txt` and the screenshots into it, and write `README.md` with these parts:
   - **What this is:** two or three plain sentences, the result, and what the result does *not* show.
   - **QA:** how many rounds, what it found and what changed. Link runs that failed.
   - **Known problems:** everything that is still wrong, each with its work item.
   - **The comparison:** the generated report without its title and its summary line.
4. Add a line at the top of the table in `evidence/README.md`.
5. Update `STATUS.md`, and tick a box in `docs/03-roadmap.md` only if it is completely true.
6. Close the work item, or say in it what is missing.

## Rules

- Report failures as plainly as passes. Never leave a failing case out.
- A screenshot must show the user interface: a window, the desktop or a message. Never publish a picture of text, such as a console or a log. Publish the text.
- Publish what Windows did as text, never as screenshots of Windows.
- Never publish a screenshot of someone's own desktop.
- Keep pictures under 2 MB. Attach recordings and full logs to a GitHub release.
