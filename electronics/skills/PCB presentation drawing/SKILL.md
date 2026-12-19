---
name: pcb-presentation-drawing
description: Create a polished, single-sheet color PCB overview with annotated assembly, probe map, assembly checks and aligned copper layer thumbnails, from the saved KiCad board and schematic.
---

# PCB presentation drawing

Produce an engineering review drawing suitable for sharing in chat and printing. Use the current project data and the user's visual reference for styling. This overview complements the full-size layer and assembly plots.

## Extract verified data

- Identify the active KiCad PCB, schematic, board revision, project name, board dimensions, thickness, stackup and populated sides. Use the saved design. Read existing review findings and assembly notes for relevant checks.
- Use the installed `kicad-cli pcb export svg --help` and export one native SVG for each copper layer with `Edge.Cuts` as a common layer, drawing sheet excluded, in a common coordinate system. Preserve saved copper fills. Record whether fills are current if known.
- Use KiCad's compatible pcbnew API to extract footprint references, sides, origins, rotation, pad positions, pad nets, DNP status and fabrication graphics. Derive the board outline from Edge.Cuts, including arcs, cutouts and holes. Use a schematic netlist or the board's assigned nets for test-point descriptions. Resolve ambiguous labels using the schematic.
- Preserve original design files. Build all presentation geometry in temporary files. Use pre-existing verified mechanical models or footprint fabrication outlines for component artwork. If simplified shapes are used, identify the assembly as an illustration. Avoid inventing package features or circuitry.

## Drawing composition

Use a single A4 landscape sheet, 297 × 210 mm, with 9–10 mm margins. For unusually complex boards or probe lists, use A3 or a second page if needed to keep text readable.

1. A compact header carries project name, engineering discipline, descriptive board title, drawing revision, actual date and page number. Include verified board dimensions, thickness and layer count.
2. The main panel shows the most populated assembly side, occupying approximately 60% of the width. Use a deep teal PCB, subtle traces, gold pads, neutral component bodies and high-contrast designators. Apply native footprint or model geometry from the board data. Draw exact outlines and avoid clutter. Highlight antenna keepouts and mechanical mounting features only where documented.
3. Use a smaller assembly inset for the other populated side, with clearly labeled orientation. Both views use the same top-view coordinate frame by default. Label a mirrored component-side view explicitly if requested. Print the actual drawing scale for each view.
4. The adjacent probe map uses short, clear tables grouped by circuit purpose. Gold numbered test-point markers correspond exactly to the reference numbers listed in the map. Separate service and programming connections where appropriate. Marker size may be enlarged for readability. Include concise assembly checks grounded in the saved design and existing review findings. Mark DNP positions distinctly.
5. Along the bottom, order copper thumbnails by the actual physical stack-up. Use consistent coordinate bounds, scale and orientation. A suggested palette is rust for F.Cu, blue for In1.Cu, purple for In2.Cu and teal for B.Cu. Preserve actual plotted copper and outline geometry. Include copper coverage percentages only when calculated from actual unioned copper area with a documented denominator.
6. Use restrained charcoal typography, subtle divider rules and a clear revision/review footer. Prefer white space, compact labels and consistent alignment. Include only relevant information.

## Export and verify

- Compose a vector SVG/HTML or equivalent using the exported KiCad geometry and board-coordinate transforms. Use a PDF renderer that embeds fonts. Use black/dark text on white outside the colored illustrations.
- Export a single landscape PDF and a PNG preview (at least 2000 px on its longest edge). Place them in the KiCad project's Output directory, named `<board-name>-pcb-overview-V0.<n>.pdf` and `<board-name>-pcb-overview-V0.<n>.png`. Increment the version without overwriting prior outputs.
- Check the PDF page dimensions and page count. Render the actual PDF; visually verify all labels, table rows, outlines, inset, copper layers, and header/footer. Correct clipping, overlaps, incorrectly mirrored text or misleading geometry.
- Verify every printed test-point entry against its reference and assigned net. Confirm the layer count/order, DNP indications, and scales calculated from the actual plotted dimensions and layout. Confirm that existing review findings are accurately represented.
- Report the paths and embed the PNG preview in chat. Explain any simplified mechanical artwork or unverified geometry. Require qualified human verification before fabrication or physical testing.
