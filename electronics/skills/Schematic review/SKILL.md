---
name: schematic-review
description: Independently review KiCad schematics for electrical correctness and readability.
---

# Workflow

1. Read approved requirements, architecture and the complete schematic hierarchy.
2. Inspect the latest schematic PDF in the output folder.
3. Check hierarchy, interfaces, requirements coverage and schematic readability.
4. Verify against manufacturer datasheets:
   - Component suitability, pin assignments and connectivity.
   - Supply voltages, current budgets, decoupling and ratings.
   - Interface compatibility, required support circuits and configuration pins.
   - Symbol pin mapping and footprint/package compatibility.
6. Generate markdown file and report findings. Include schematic version number. Stop for user review.


# Output

Only report a compact table:
Severity | Sheet/reference | Finding | Evidence | Recommended correction

Use Critical, Major or Minor. Mark unverified concerns separately. Include  any review limitations. If no issues are found, state this without implying guaranteed correctness.

# Rules

Do not run ERC.
Use a fresh context and keep design files read-only.
Reuse verified information; consult datasheets only where necessary.
Do not repeat findings, speculate, delegate or modify the design.
Do not start PCB layout.
Require qualified human verification before fabrication or physical testing.
