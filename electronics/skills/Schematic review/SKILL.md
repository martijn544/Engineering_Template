---
name: schematic-review
description: Independently review electronics schematics for electrical correctness and readability.
---

# Workflow

1. Read approved requirements, architecture and the complete schematic.
2. If available, also read the layout and component library.
3. Review checks should include, but is not limited to:
   - Check hierarchy and interface against architecture and intended functionality
   - Requirements coverage 
   - Schematic readability:
     - No overlapping text and/or symbols
     - Correctly named and numbered schematic pages
     - All component pins connected or provided with no-connect flag
   - Connectivity (verify against datasheets):
     - All nets should have a testpoint for production testing
     - Are all components connected correctly
     - Are connections between components correct (No RX/TX swap or similar mistakes)
     - Are LC-filters sufficiently dampened
     - Are digital signals properly terminated:
       - Single ended digital signals should at least have source termination
       - Transmission lines and other defined impedance signals should be terminated according to datasheets recommendations
   - Components (verify against datasheets):
     - Presence of interchangeable parts (i.e. can the BOM be smaller)
     - Symbol pin mapping
     - Are all the pins connected correctly
     - Absolute maximum ratings
     - Are components sufficiently derated (see table with derating guidelines below)
     - If available, check footprint mapping
   - Power supplies
     - Inrush current
     - Startup sequence and impact of startup sequence on the rest of the design
     - Correct feedback resistor values
     - Tolerance on voltage setting
     - Expected output ripple (calculate this and add to output)
     - Under and overvoltage limits
   - eFuses
     - Nominal tripping current including tolerance
     - Latching vs non-latching behaviour
     - Under and overvoltage limits
   - Opamp circuits
     - Correct implementation
     - Accuracy
     - Noise
     - Headroom
     - Stability (phase margin and gain margin)
     - Unnecessary complexity
   - EMC and electrical safety: 
     - Does the design conform to applicable EN standards
       - Check power and voltage limitations
       - Battery current limit
     - EMC
       - Are switching converters and switching amplifiers/motordrivers sufficiently filtered
       - Are external interfaces sufficiently filtered
   - Other
     - Spelling mistakes
     - Microcontroller/FPGA debug and programming facilities
     - All other aspects applicable to particular design
7. Generate markdown file and report findings. Include schematic version number. Stop for user review.




## Derating guidelines

Maximum utilization of rated values under worst-case operating conditions:

| Component | Parameter | Limit |
|---|---|---|
| Resistor | Power / voltage | 50% / 75% |
| Ceramic capacitor | Voltage | 50% |
| Electrolytic capacitor | Voltage | 80% |
| Tantalum capacitor | Voltage | 50% |
| Film capacitor | Voltage | 80% |
| Inductor | Saturation / RMS current | 70% / 80% |
| Ferrite bead | Current | 70% |
| Diode | Voltage / current | 70% / 70% |
| Transistor | Voltage | 70% |
| Connector | Current | 70% |
| Fuse | Continuous current | 75% |

- Account for tolerances, transients, temperature, DC bias, ripple and thermal dissipation.
- Maintain junction temperature ≤100°C where practical and ≥25°C below maximum.
- Operate ICs within recommended operating conditions.
- Verify transistor SOA and capacitor effective capacitance.
- Manufacturer-specific limits and derating curves take precedence when stricter.
- Ask user approval before deviating from these guidelines.

  

# Output

Only report a compact table:
Severity | Sheet/reference | Finding | Evidence | Recommended correction

Use Major, Minor or question:

- Major for issues which prevent the design from meeting the requirements and/or intended functionality
- Minor for issues for all other issues (readability, less-ten-optimal filters, undesired complexity, suggestions to improve design quality, manufacturability, testability, reduce cost of goods, improve reliability etc.)
- Questions to report any unclarities, open points or missing information 

 Mark unverified concerns separately. Include any review limitations. If no issues are found, state this without implying guaranteed correctness.

# Rules

- Do not modify the design files.
- Place the output in the same directory as the design files
- 
