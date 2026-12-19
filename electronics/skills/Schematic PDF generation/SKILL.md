---
name: kicad-schematic-pdf
description: Export saved KiCad schematics to PDF using the native kicad-cli plot command. Use for schematic hierarchy reviews, electrical schematic reviews, and requested PDF exports.
---

# KiCad schematic PDF export

## Procedure
1. Run from the repository root. Unless a different board is requested, use `electronics/boards/speaker-main/Small_Bluetooth_Speaker.kicad_sch`, which matches the `.kicad_pro` in the same directory. For other boards, identify the root `.kicad_sch` from the requested path or matching `.kicad_pro`. Ask only if ambiguous. Use saved files on disk; unsaved editor changes are not included.
2. Use `kicad-cli` from PATH. If unavailable, check the installed KiCad bin directory (Windows: `C:\Program Files\KiCad\<version>\bin\kicad-cli.exe`; macOS: `/Applications/KiCad/KiCad.app/Contents/MacOS/kicad-cli`). Use the installed executable matching the project version where possible. If unavailable, stop and report the blocker.
3. Create the board's `Output` directory if needed. Use `Small_Bluetooth_Speaker-schematic` as the base filename for the main board, or `<project>-schematic` for other boards. Respect an explicitly requested destination directory and base filename. If the requested filename already has a version suffix, use its unversioned base filename.
4. Name every exported PDF `<base>-V0.<n>.pdf`. Start with `V0.1`. Find the highest numeric version for the same base filename in the destination directory and increment it by one. For example, `V0.2` follows `V0.1`, and `V0.10` follows `V0.9`. Preserve all existing PDFs, including unversioned files and earlier versions. Never overwrite a file.
5. Create a unique temporary directory inside the destination directory and execute the native command with quoted paths (replace `<unique-temp-dir>` with the actual directory name):

   ```bash
   kicad-cli sch export pdf --no-background-color -o "electronics/boards/speaker-main/Output/<unique-temp-dir>/Small_Bluetooth_Speaker-schematic.pdf" "electronics/boards/speaker-main/Small_Bluetooth_Speaker.kicad_sch"
   ```

6. Export all sheets by default. Keep colors and drawing frames. Use `--pages 1,2` or `--black-and-white` only when requested. Check `kicad-cli sch export pdf --help` if an option is unsupported.
7. Require exit code 0 and a newly generated, nonempty PDF with a `%PDF-` header. If `pdfinfo` is already available, optionally verify page count. Do not install dependencies for routine exports. An existing PDF alone is not proof of success.
8. Move the verified PDF to the versioned destination using a file operation that fails if the destination already exists (on Windows, use `[System.IO.File]::Move(source, destination)` without overwrite). If another export has claimed that filename, determine the next version again and retry the move. Remove the temporary directory after successful publication. The first main-board export is `electronics/boards/speaker-main/Output/Small_Bluetooth_Speaker-schematic-V0.1.pdf`.
9. On failure, report the error; retry at most once if the cause is clear and correctable without changing the design. Use a fresh temporary directory for each export attempt.
10. Return the versioned PDF path and concise export status. Report warnings and any validation not performed. Stop for user review when required by the project workflow.

## Efficiency and boundaries
- Use one native export command for the entire hierarchy.
- Do not open the GUI, render screenshots, parse schematic contents, recreate drawings, or write a custom PDF generator for routine exports.
- Do not load PDF pages into model context unless visual review is explicitly requested.
- Never modify schematic files, libraries, or project settings to make an export succeed.
- Export success is not electrical validation or user approval.
- Do not launch subagents for this task.

## Reference
KiCad CLI documentation: https://docs.kicad.org/en/10.0/manual/cli/cli.html
