---
name: board-envelope
description: Create, revise or review electronics/board-envelope.md and the mechanical requirements for PCB placement, with explicit mounting geometry, enclosure interfaces and assembly clearances before layout handoff.
---

# PCB mechanical envelope

## Inputs

There must be a minimum board area spec for components given per side of the board. If not, ask user. Use available PCB exports, component drawings, enclosure geometry. Preserve agreed interfaces and record the basis of nominal dimensions.

## Define the envelope

- Establish a board coordinate origin, axes, mounting orientation, thickness, complete outline with radii and cutouts, and the enclosure datum. Calculate remaining laminate area after cutouts and mounting holes against the required board area.
- Specify mechanically constrained component coordinates, PCB face, and facing direction . Include connector counterparts, mating and removal travel, cable bends, button actuation, indicator optics and antenna keep-outs.
- Specify component height limits on both faces and the total assembly reservation.
- Define PCB retention. Document mounting holes, slots or edge-capture features, coordinates, dimensions, tolerances, enclosure interfaces, hardware and keep-outs in board-envelope.md. Ensure secure retention, mechanical support, connector clearance, structural integrity, vibration resistance and assembly access.


## Verify and hand off

- Check the dimensioned outline and mounting features together with the connector, control and RF constraints. Recalculate area and assembly clearance after each outline or retention change.
- Before releasing the envelope for PCB placement, provide the full retention-feature table and verify that the enclosure can support and retain the board. A generic instruction to reserve mounting points is insufficient. Report unresolved geometry as a blocker to the mechanical handoff, with the specific missing dimension or decision.
- Compare the placed or routed PCB and its STEP export against the envelope when available. Confirm that all mounting features exist in the actual PCB, keep-outs remain clear and hardware and tools can access them. Record verified, provisional and unavailable checks separately.
- Update the envelope with the applicable coordinates, clearances, supporting references and handoff status. Coordinate any changes to agreed interfaces through the project's approval process. PCB design edits require separate authorization under the project's `AGENTS.md`.
