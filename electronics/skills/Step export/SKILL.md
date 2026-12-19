---
name: kicad-step-export
description: Export an assembled KiCad PCB with component 3D models to STEP using kicad-cli. Export mechanical geometry only, never tracks, zones or pads. Check model coverage and validate without modifying source files.
---

# KiCad STEP export

## Goal
Create a mechanical STEP assembly of the PCB, including populated components on both sides, suitable for MCAD integration. Never claim complete component coverage without evidence.

## Mandatory mechanical-only policy
- Export only the PCB substrate with its outline, cutouts and mechanical holes, plus populated component 3D models on both sides. Preserve component transforms.
- Never export PCB tracks, copper zones or pads, including via pads. Do not export silkscreen, solder mask or other optional manufacturing geometry. This is a hard constraint, not a configurable preference.
- Never pass `--include-tracks`, `--include-zones`, `--include-pads` or equivalent enabling flags, including any combined option that enables these geometries. Do not enable optional copper or via geometry.
- Inspect installed CLI help to confirm that these geometries are excluded by default; use explicit exclusion options if required and supported. If the mechanical-only policy cannot be guaranteed, stop and report the blocker.
- Preserve mechanical holes and component model geometry (including pins and terminals integral to the models). Do not simplify or remove physical components merely to reduce file size.
- Prefer native STEP component models and avoid optional geometry to minimize file size.

## Inputs and defaults
- Input: existing `.kicad_pcb` file and its project directory.
- Output: `exports/<board-name>.step` and `exports/step-export-report.md`.
- Default: assembled board, excluding DNP components where supported; include board body and populated component models. Do not silently omit components marked excluded from position files or BOM: these flags do not necessarily imply mechanical absence.
- Preserve source PCB, project, libraries and model files. Do not overwrite an existing export without permission; use a new filename.

## 1. Discover the installed CLI
Run:

```sh
kicad-cli version
kicad-cli pcb export step --help
```

Use the actual help output as the authority for supported options. Do not assume a specific KiCad version. If STEP export is unavailable, stop and report the limitation.

## 2. Inspect the board and model coverage
Parse the board with a proper S-expression parser or a compatible KiCad API. Do not use regex to parse nested footprint records. Inventory each footprint reference, side, DNP status, model path, and model transform (offset, rotation, scale). Distinguish intentionally model-free footprints, such as fiducials, from missing physical component models.

Resolve model paths using the project directory (`${KIPRJMOD}`), the installed KiCad version's model variables (for example `${KICAD9_3DMODEL_DIR}`), and configured custom variables. Do not assume shell environment variables contain all KiCad path settings. Inspect the actual configuration when necessary. Resolve relative paths according to KiCad semantics; flag ambiguous paths. Check existence and readability. Do not download or fabricate replacement models without authorization. VRML models may need corresponding STEP models; verify availability and compatibility.

Report per-footprint status: resolved, missing, unresolved variable, unsupported format, intentionally model-free, or excluded by assembly policy. Do not equate file existence with successful import.

## 3. Export
Create the output directory. Example baseline command (POSIX shell):

```sh
mkdir -p exports
kicad-cli pcb export step --output "exports/board.step" "board.kicad_pcb"
```

Use actual paths. When invoking from Python, pass an argument list to `subprocess.run`, not a shell string. Capture exit code, stdout and stderr. Run in the project directory when appropriate.

Optional flags, ONLY if advertised by the installed CLI:
- `--subst-models`: allow substitution of VRML models with compatible STEP models; record substitutions or uncertainty.
- `--no-dnp`: exclude do-not-populate components according to the assembly policy.
- Forbidden flags: `--include-tracks`, `--include-pads`, `--include-zones` and any equivalent or aggregate geometry-enabling option. Never use them.
- `--board-only`: never use for the assembled export.
- Origin options: use the user-requested mechanical datum if supported; otherwise retain exporter default and report it. Do not combine incompatible origin options.

Never add an option that is absent from help. If a required assembly policy cannot be implemented, report it and ask before treating the export as final.

Before executing any export command, verify that it complies with the mandatory mechanical-only policy.

## 4. Validate
- Require successful exit status and a newly created, nonempty output file.
- Check STEP text structure for ISO-10303-21 header, DATA section and END-ISO-10303-21 terminator. This is a basic sanity check, not geometric validation.
- Check the exact executed command against the mandatory mechanical-only policy. Where geometric inspection is available, check for unwanted separate copper geometry. Do not mistake component model terminals for PCB pads.
- Review all export warnings and missing-model messages even when the exit code is zero.
- If a compatible FreeCAD or Open CASCADE reader is available, import the STEP and check nonempty geometry, board dimensions, component locations on both sides, and obvious transform or scale errors. Do not infer component count from solid count; assemblies and models can contain multiple solids or merged shapes.
- Compare model coverage against the expected populated footprints. If geometric inspection is unavailable, explicitly state that component geometry and placement have not been independently verified.
- Do not silently fix invalid board outlines, footprints, model paths or source files.

## 5. Report
Write a Markdown report containing:
- KiCad version, source board, output path, file size and exact executed command.
- Origin policy, assembly/DNP policy and enabled geometry options. Explicitly report tracks, zones and pads as excluded, the basis for that conclusion, and whether exclusion was independently verified. Report file size in bytes and MiB.
- Expected physical footprints, resolved models, missing or unsupported models, intentional exclusions and any substitutions.
- Export exit code, warnings, basic STEP checks and independent geometric checks (if performed).
- Final status: `validated`, `exported-with-limitations`, or `failed`. Use `validated` only when model coverage and geometric checks support it.

Return the STEP path and report path. If export fails, retain logs and explain the blocker. Never present an incomplete assembly as complete.
