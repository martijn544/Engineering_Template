---
name: kicad-pcb-layout
description: Use KiCad to perform layout
---

## Rules
- Default to a four-layer stackup: top routing, inner 1 solid GND, inner 2 power planes (there can be multiple power planes on the same layer), and bottom routing. Deviate only for documented technical reasons.
- No ground pours on signal layers.
- Configure KiCad design rules and stackup according to the current JLCPCB manufacturing capabilities.
- Minimum trace width is 0.15 mm or 1 mm/A, whichever is less.
- Use at least 2 vias/A.
- Follow datasheet layout recommendations. Place decoupling capacitors close to supply pins with short power and ground connections.
- Minimize high-di/dt loop areas and switch-node copper. Keep switching paths away from sensitive signals and antenna cables.
- Use polygons for power circuits where practical, sized for current and heat dissipation. Use solid SMD pad connections without thermal reliefs.
- Always use thermal reliefs for through-hole components.
- Use polygons to connect input and output components of DC/DC converters and switching amplifiers (mainly inductors and capacitors). Do not use thermal reliefs in these applications.
- Balance copper connections on small two-terminal SMD passives to prevent uneven heating during reflow.
- Do not route traces below inductors unless there is a GND plane between the inductor and the trace.
- It is allowed to tweak component placement to aid routing.
- Do not move locked components.
- Avoid via-in-pad unless unavoidable. Via-in-pad may be used for exposed pads of ICs dissipating power.
- Route fast signals over continuous reference planes, preferably on the top layer. Avoid plane gaps, verify bottom-layer return paths, and add nearby GND stitching vias when changing ground references.
- Place EMC filters, ESD diodes, and other protective circuits near the connector.
- Do not make angles <90 degrees in copper layers.
- Keep test points, current-measurement links, polarity markings, connector pin 1, and critical identifiers accessible or visible after assembly.
- Balance copper distribution across opposing layers. Maintain comparable copper densities on the outer layers and between the inner layers.

## Verify
- All nets are connected
- No DRC errors

## Output
- Any DRC warnings
