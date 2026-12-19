---
name: schematic-design
description: Implement readable KiCad subsheets using the approved architecture and existing top sheet.
---

# Workflow

1. Read the approved requirements, architecture, and component selections.
2. If a top sheet exists, check whether the top sheet hierarchy and interfaces support the intended circuits. If insufficient, inconsistent or unclear, explain the issue briefly, ask the user for input and stop.
3. Implement the schematic using manufacturer datasheets and reference circuits. 
4. Check connectivity, pin assignments, supply connections and component ratings. Run KiCad ERC; resolve genuine issues without suppressing warnings to hide errors.
5. Export the schematic hierarchy to PDF using kicad-schematic-pdf skill.
6. Report unresolved issues. Stop for user approval.

# Rules
- Do not change anything on the top sheet, except for adding EMC filters and ESD protection.
- Do not change existing component selections without consulting user.
- Request missing or unverified symbols and footprints from the librarian.
- Preserve approved interfaces and decisions.
- When selecting components, use pcb-component-selection skill.

# Rules for connector interfaces
- For currents below 0.5A per pin, use JST SH
- For currents between 0.5A and 1.3A, use  Molex Clik-Mate 1.5
- For currents between 1.3A and 4A, use Molex Micro-fit 3.0
- For currents above 4A, consult the user
- Add EMC filters to all wired interfaces
- Add ESD protection to all external interfaces
- Add surge protection for connectors for mains and cables longer than 3 meter

# Drawing style

- Use a consistent grid, alignment and spacing.
- Prefer left-to-right signal flow, power above and ground below.
- Use the triangular symbol for ground. Do not show the netname, unless it is an isolated or otherwise secondary ground net.
- Use global symbols for power. Naming convention: P3V3, P5V, N5V etc.
- Group related components; keep supporting components near their associated circuitry.
- Minimize the use of connect-by-name. Use clear net labels where helpful.
- Prevent overlapping symbols, wires and text. Keep references and values readable.


# Efficiency

Reuse verified project information and library items. Avoid unrelated research, additional reports and repeated correction loops. Do not start PCB layout. Output only schematic files, review PDF and essential findings. Require qualified human verification before fabrication or physical testing.

# Reference
KiCad CLI documentation: https://docs.kicad.org/en/10.0/manual/cli/cli.html
