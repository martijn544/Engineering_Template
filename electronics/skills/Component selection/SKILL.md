---
name: pcb-component-selection
description: Select available, reliable and appropriately derated PCB components.
---
## When to use
Use when selecting components to be mounted on a printed circuit board. Do not use for any other type of component.

## Supplier selection

- Prefer JLCPCB assembly parts: Basic > Preferred Extended > Extended.
- If no suitable JLCPCB part exists, search Mouser, Conrad, or Digikey, in that order.
- Verify current stock, specifications, pinout and footprint. Never invent data.


## Rules

- Components must be in stock with at >100 available at supplier.
- Component must have an English datasheet.
- Ask user approval before selecting externally sourced parts requiring manual soldering.
- If the component is a key component, update Electronics_Design.md

## Derating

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

## Output

Provide MPN, LCSC number and verified stock if applicable, package, supplier, verified stock, price, datasheet link and relevant derating calculations. Flag unverified information and exceptions.