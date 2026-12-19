---
name: kicad-pcb-placement
description: Use KiCad CLI and a verified board editing backend to plan, place and validate PCB components and functional circuit blocks using schematic connectivity, electrical constraints, mechanical requirements, EMC, thermal and manufacturing rules. Use for PCB floorplanning, placement review and placement optimization before routing.
---

# PCB component and circuit placement

## Objective
Produce a physically feasible, electrically sound and manufacturable placement that supports routing.

## Inputs
Collect the schematic, netlist, footprints, board outline, stackup, mechanical drawings, connector locations, keep-outs, assembly rules, electrical constraints and relevant component datasheets. Identify fixed and locked components. Determine operating voltages, currents, frequencies, edge rates and thermal limits where relevant.

## Constraint priority
1. Mandatory electrical/mechanical constraints.
2. Datasheet requirements and fabrication/assembly limits.
3. Signal integrity, power integrity, EMC and thermal requirements.
4. Routing feasibility, accessibility and testability.
5. Area, cost and visual organization.

Never silently relax a hard constraint. Resolve conflicts with the user.

## Workflow

### 1. Analyze the design
- Verify schematic-to-footprint mapping, pin numbering, orientation and package dimensions.
- Build a connectivity graph and identify power domains, interfaces, clocks, sensitive analog nets and high-current paths.
- Group components into functional blocks using connectivity and schematic intent, not on reference designator proximity.
- Identify critical loops, reference planes, thermal sources and isolation boundaries.

### 2. Floorplan
- Check if there is already a board outline and/or placed components. If so, ask user what to do with that.
- Establish board coordinates, permitted layers and placement regions.
- Place fixed connectors, mounting holes, switches, indicators and mechanically constrained parts first.
- Allocate regions to functional blocks based on connectivity, noise sensitivity, heat and interface location.
- Preserve continuous reference-plane paths; do not introduce arbitrary ground splits.
- Minimize high-di/dt loop areas . Keep switching circuits away from sensitive signals and antenna cables.
- Minimize shared return impedance between power, switching and sensitive circuits during placement. Assume solid GND plane for this.

### 3. Place functional blocks
Place primary ICs, then their electrically critical support components, then remaining passives. Iterate placement and preliminary routing together.

| Block | Placement requirements |
| --- | --- |
| Digital IC | Place decoupling near associated supply pins; minimize complete supply-return loop; reserve escape routing space. |
| Switching regulator | Follow vendor reference layout; minimize critical switching loops; keep sensitive feedback away from noisy nodes. |
| Linear regulator | Follow input/output capacitor and thermal requirements in datasheet. |
| Analog amplifier / ADC | Keep sensitive input and feedback paths compact; separate noisy activity; preserve intended return paths. |
| Clock / oscillator | Follow oscillator layout guidance; keep associated parts close and avoid coupling into sensitive nets. |
| High-speed interface | Arrange parts to support impedance-controlled routing, reference continuity, pair symmetry and specified timing constraints. |
| RF / antenna | Follow module or antenna vendor keep-outs, ground and matching-network requirements. |
| Connector protection | Place protection components according to the interface and protection datasheets; plan a suitable return path. |
| Power / thermal | Reserve copper and thermal structures as required; avoid heating temperature-sensitive components. |

Do not invent universal spacing, impedance, trace width, capacitor distance or clearance values. Derive numerical requirements from the actual stackup, datasheets, manufacturer rules and applicable standards.

### 4. Check routing feasibility
- Inspect ratsnest congestion and footprint escape paths.
- Reserve room for vias, power distribution, differential pairs and layer transitions.
- Check that critical nets can be routed without crossing unsuitable reference-plane gaps.
- Use estimated wire length only as a secondary metric; short connections do not guarantee good return paths.
- Do not change schematic connectivity to improve placement without explicit approval.
- Use medium density

### 5. Manufacturing and serviceability
- Check courtyard overlap, edge clearance, height restrictions, assembly-side restrictions and component orientation.
- Preserve access to programming headers, test points, adjustment controls and replaceable parts.
- Check polarity and pin-1 markings and silkscreen readability.



## Completion criteria
All fixed components remain correct; no known hard constraints are violated; critical placement requirements are addressed; routing space is plausible; missing information and unverified checks are disclosed. Placement approval is not manufacturing approval. Final release requires routed-board verification and appropriate engineering review.


## KiCad headless execution protocol

### Discover capabilities
Run `kicad-cli version`, `kicad-cli pcb drc --help`, and `kicad-cli sch export netlist --help`. Use the installed version's help as authoritative. Locate the project, schematic, board, project rules and footprint libraries. Do not assume a GUI session or a particular KiCad major version.

Example commands (verify options locally):

```sh
kicad-cli sch erc -o erc.rpt project.kicad_sch
kicad-cli sch export netlist -o project.net project.kicad_sch
kicad-cli pcb drc --exit-code-violations -o baseline-drc.rpt project.kicad_pcb
```

### Select a board editing backend
- Prefer a locally available, version-compatible `pcbnew` Python module for headless editing. Probe import and required methods before editing. The legacy SWIG interface is version dependent.
- Use KiCad IPC only if the installed version and running service support the required operations; do not assume headless availability.
- Otherwise use a lossless, tested S-expression editor that preserves unknown nodes, UUIDs, properties and nested footprint geometry. Never use global regex replacement for board coordinates.
- If no backend is verified, produce a placement plan only and report the blocker.

### Extract board state
Read footprint reference, UUID, position, orientation, side, lock status, pad positions and net membership, courtyard, outline, holes, zones, existing tracks and keep-outs. Record units explicitly: millimetres and degrees in placement plans; convert using backend functions. Preserve footprint identities and net assignments. Treat existing routed footprints as fixed unless explicitly authorized to reroute.

### Plan before applying
Produce `placement-plan.json` with source board hash, backend, assumptions, functional blocks and moves. Each move contains reference, UUID, original and proposed x_mm, y_mm, rotation_deg, side, and reason. Default to preserving board side. Reject duplicate references, missing UUIDs, locked footprints, nonfinite coordinates and stale source hashes. Check transformed courtyards against board polygon, holes, keep-outs and other footprints. Respect mechanical anchors and connector access.

### Optimize
Use hard-constraint feasibility first. Rank feasible candidates by critical-net distance, estimated loop area, congestion, thermal separation, accessibility and total estimated wire length. HPWL is a proxy, not a proof of routability. Use actual pad locations rather than footprint centres for critical connections. Keep deterministic seeds and record score weights; never let a weighted score override a hard constraint. Iterate in small reversible batches.

### Make a backuop
Make a backup of the .kicad_pcb file

### Validate and report
Run `kicad-cli pcb drc --exit-code-violations -o candidate-drc.rpt candidate.kicad_pcb` after checking help. Use JSON report format if supported. Compare baseline and candidate violations by type and affected objects; do not hide new violations. Unconnected items are expected on an unrouted board but must be reported separately. Check schematic parity if supported and correctly configured. DRC alone cannot certify EMC, thermal performance, signal integrity or routing feasibility. Report all unresolved constraints and distinguish executed checks from recommendations.

Deliver the candidate board, placement plan, baseline and candidate DRC reports, and a concise placement summary. If any command fails, preserve the original, record stderr and stop before claiming success. Do not promote the candidate to the original without user approval.
