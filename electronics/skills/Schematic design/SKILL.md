---
name: schematic-design
description: Create hierarchical KiCad top sheets from approved system architecture and implement readable, verified subsheets after user approval.
---

# Workflow

Read the approved requirements, architecture, component selections and existing KiCad project. Reuse completed work. If an approved top sheet already exists, proceed directly to Phase 2 after checking its hierarchy and interfaces. If an existing top sheet is not approved, present it for approval before implementation.

When the circuit is small and fit on a single A4 sheet without compromising on readability, skip the top sheet.

## Phase 1 — Top sheet

1. Group closely related functional blocks into the minimum practical number of subsheets. Use one subsheet for a small, cohesive circuit, including support components. Separate blocks only when size, reuse, readability or an independent interface justifies it.
2. Create the top sheet and empty hierarchical subsheets. Define main signal and power interfaces using matching sheet pins and hierarchical labels, and connect them on the top sheet.
3. Arrange blocks logically with consistent alignment, clear signal flow, sufficient whitespace and minimal wire crossings.
4. Place input connectors on the left and output connectors on the right. Represent connector interfaces without selecting connector types.
5. Keep subsheets empty except for interface labels. Do not select components, create library items or implement circuits during this phase.
6. Export the top sheet to PDF using the `kicad-schematic-pdf` skill. Present the schematic and PDF, report essential blockers, and stop for user approval.

## Phase 2 — Schematic implementation

1. Verify that the approved top sheet hierarchy and interfaces support the intended circuits. If insufficient, inconsistent or unclear, explain the issue briefly, ask the user for input and stop.
2. Implement the subsheets using manufacturer datasheets and reference circuits. Use the `pcb-component-selection` skill for component selection and request missing or unverified symbols and footprints from the librarian.
3. Finalize connector selections according to the interface rules below. Preserve approved interfaces. Do not modify the approved top sheet except to finalize previously unspecified connector types or add EMC filters and ESD protection. Consult the user before other changes, including any required surge protection that would alter the approved top sheet.
4. Check connectivity, pin assignments, supply connections and component ratings. Run KiCad ERC and resolve genuine issues without suppressing warnings to hide errors.
5. Export the schematic hierarchy to PDF using the `kicad-schematic-pdf` skill.
6. Report unresolved issues and stop for user approval.

# General rules

- Sheet size is A4.
- Preserve approved architecture, interfaces and decisions. Ask before changing blocks or interfaces.
- Do not change existing component selections without consulting the user.
- Reuse existing project files and preserve completed work.
- Require qualified human verification before fabrication or physical testing.

# Connector interface rules

Apply during Phase 2. Current ranges refer to current per pin.

- Below 0.5 A: JST SH.
- From 0.5 A to below 1.3 A: Molex Clik-Mate 1.5.
- From 1.3 A through 4 A: Molex Micro-Fit 3.0.
- Above 4 A: consult the user.
- Verify connector ratings against manufacturer specifications and intended operating conditions; consult the user if the prescribed family is unsuitable.
- Add EMC filters to all wired interfaces.
- Add ESD protection to all external interfaces.
- Require surge protection for mains interfaces and cables longer than 3 meters; refer mains and other hazardous-energy design decisions to a qualified professional.

# Drawing style

- Use the schematics in the Drawing examples folder as example for the drawing style
- Use a consistent grid, alignment and spacing.
- Prefer left-to-right signal flow, power above and ground below.
- Use the triangular symbol for ground. Do not show the net name unless it is an isolated or otherwise secondary ground net.
- Use global symbols for power. Naming convention: P3V3, P5V, N5V, etc.
- Group related components; keep supporting components near their associated circuitry.
- Minimize the use of connect-by-name. Use clear net labels where helpful.
- Prevent overlapping symbols, wires and text. Keep references and values readable.

# Efficiency and outputs

Reuse verified project information and library items. Avoid unrelated research, additional reports and repeated correction loops. Do not start PCB layout. At each approval gate, output only schematic files, review PDF and essential findings or blockers.

# Reference

KiCad CLI documentation: https://docs.kicad.org/en/10.0/manual/cli/cli.html
