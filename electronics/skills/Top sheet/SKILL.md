---
name: schematic-top-sheet
description: Create a hierarchical KiCad top sheet from the approved system architecture.
---

# Workflow

1. Read the approved architecture and existing KiCad project.
2. Create the top sheet and empty hierarchical subsheets for the functional blocks.
3. Define main signal and power interfaces using matching sheet pins and hierarchical labels. Connect them on the top sheet.
4. Arrange blocks logically with consistent alignment, clear signal flow, sufficient whitespace and minimal wire crossings.
5. Add input connectors on the left, output connectors on the right. Do not choose connector type
7.  Export the top sheet to PDF using kicad-schematic-pdf skill. Present it and stop for user approval.

# Rules

- Preserve the approved architecture. Ask before changing blocks or interfaces.
- Keep subsheets empty except for interface labels.
- Do not select components, create library items or implement circuits.
- Reuse existing project files and preserve completed work.
- Keep output limited to the schematic files, review PDF and essential blockers.

# Reference
KiCad CLI documentation: https://docs.kicad.org/en/10.0/manual/cli/cli.html