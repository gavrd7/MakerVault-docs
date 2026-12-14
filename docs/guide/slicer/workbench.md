# Prepare, paint and slice models

The MakerVault Slicer workspace lets you prepare model geometry and choose native slicer settings inside MakerVault. **OrcaSlicer, Creality Print, Bambu Studio, PrusaSlicer, Snapmaker Orca, Elegoo Slicer, Anycubic Slicer Next and UltiMaker Cura** share the same desktop/mobile workbench, with each engine retaining its own native profiles and topology-specific restrictions.

## From a model to G-code

1. Open **MakerVault Slicer**, select an installed engine/version, and choose a printer and compatible native machine/process/filament profiles.
2. Add STL/3MF models from the Model Library or by uploading them. Review scale and placement; move, rotate, scale and arrange models on the build plate.
3. Check the build plate, nozzle and material colours/tools. Use the object tree to select the part or region to edit.
4. In **Basic** or **Advanced** print settings, edit supported global/per-object options. Create a custom process profile to preserve manufacturer defaults.
5. When supported for the current engine/topology, use colour painting, support enforcer/blocker regions, seam painting, fuzzy skin, variable-layer-height controls, directional flushing or prime-tower position. Assign real native filament profiles to each tool.
6. Choose **Save draft**, **Quick slice** or **Slice**. In interactive preparation, select **Slice and preview** to run the verified native binary.
7. Inspect G-code/toolpaths, material assignments, time/filament estimates, temperature metadata, supports and purge/prime tower. Correct any unsafe or incompatible settings before proceeding.
8. Explicitly save G-code in the library or choose a supported printer transfer/start action with final confirmation. Nothing is sent automatically.

## Build plate selection

For OrcaSlicer, Creality Print, Bambu Studio, Snapmaker Orca, Elegoo Slicer and Anycubic Slicer Next, MakerVault selects the default declared by the current printer profile when it can verify one. Check that the selected surface matches the plate fitted to your printer. If MakerVault cannot find a default, choose the fitted plate from the available options or select a compatible printer profile that declares one. You can still save a draft before making that choice, but **Quick slice** and **Slice** wait until the build plate is resolved.

The selection tells the engine which bed temperatures to use; it does not identify the hardware fitted to your printer. PrusaSlicer and UltiMaker Cura continue to use their native profile settings.

## Workbench actions

| Action | What it does |
| --- | --- |
| **Save draft** | Keep models, placement and settings without running a slicer |
| **Quick slice** | Generate G-code directly from valid selections for review |
| **Slice / Prepare** | Open the full plate editor, settings and painting controls |
| **Slice and preview** | Run the selected verified engine and review output |
| **Add G-code to library** | Save the resulting private G-code as a retained asset |
| **Upload / Upload and start** | Explicit printer operations subject to adapter, G-code identity and compatibility checks |
| **Device** | Open the selected printer live monitor over the slicer; closing it returns to the same workbench state |

## Materials and painting

Painting is a change to the native project's material/process data, not merely the preview colour. A single-nozzle filament changer may need flush/prime settings and firmware-specific tool-change commands; multi-nozzle machines have different requirements.

Support-enforcer and blocker regions, seams, fuzzy skin and variable heights are supported **only where the selected native engine honours them**. Make sure a requested change has affected the generated G-code rather than judging only by visible UI colours. MakerVault rejects selected native output mismatches where verified audits exist.

Physical spool records in MakerVault are separate from the engine's material presets. A spool suggestion does not automatically map a Creality CFS, Bambu AMS or other printer material slot, start a print or reduce stock.

## Prusa multicolour, support and variable layers

When PrusaSlicer is installed, select your **MMU** or independent **XL/INDX** printer profile first. The engine manager and official profile browser use the active installed engine version; the tool list then follows the printer's reported native logical tool count. Assign compatible filament presets to all used tools, not just a display swatch or spool name. A Prusa MMU colour job needs a verified purge tower, while XL/INDX independent heads are not MMU material changers.

You can use the shared paint, model-selection, modifier, support-enforcer, seam and fuzzy tools for the native Prusa behaviours covered by the selected engine version/profile. Verified PrusaSlicer 2.9.7 projects include multiple independently painted models, multi-swatch regions, signed modifier/cavity effects and compatible concurrent colour/support/seam/fuzzy requests. Native G-code deposition is checked; unsupported combinations return an explicit error rather than quietly omitting an operation.

**Important restriction:** PrusaSlicer 2.9.7's native MMU multi-material execution does not produce valid G-code for object-local variable-layer-height requests. Use compatible fixed layers for MMU multicolour, or choose a supported independent-toolhead or single-material route when variable layers are required. Physical printer start and PrusaLink acknowledgements still require a compatible adapter, explicit confirmation and real hardware evidence.

## Imported 3MF projects, full plates and previews

- **Open project (.3mf)** supports MakerVault-saved projects and geometry extraction from compatible third-party 3MF files. MakerVault's own projects retain editable workbench state; **external slicer archives import their geometry onto one new plate only**. The original native vendor settings, painted regions and editable multi-plate structure are not recovered; review and choose new profiles before slicing.
- **Dense and mixed plates** can include up to 200 positioned instances, subject to source-mesh limits, bed clearance, CPU, memory, archive limits and engine execution. This is a model-count ceiling, not a guarantee that every full bed slices successfully.
- **G-code preview** streams complete layers without intentionally truncating the original toolpaths. On a mobile connection interrupted while loading a large file, select **Retry remaining layers** rather than treating a partial preview as complete.
- **Source-based thumbnails** depict geometry, cavities, cuts and supported paint. Display colour follows physical filament information where available, linked spool and native presets, but a thumbnail-only colour override **never** alters the tool or material printed.

## Engine version and profile switching

When you install, remove or activate another native engine release, the workbench refreshes the active version, supported capabilities and native profile choices. **Search official profiles** uses the actual active installed release, not just a previously selected label. For a known printer it suggests an unambiguous matching manufacturer/model; for filament presets, the selected printer model prefills the editable search field and **Generic** filters real native catalogues across manufacturers without discarding upstream source information. Internal parent presets are hidden from search, but their inheritance remains available.

Check the printer/nozzle and print process after a version change. Re-import compatible profiles if needed; never rename an old engine's preset to make it appear native to a different version. OrcaSlicer 2.5.0 and reviewed 2.5.3 can both be retained and activated independently.

For Anycubic Slicer Next, native painting, modifiers, material assignments and prime-tower combinations require exact-binary qualification. Software-verified plain models can use as many as 16 logical material tools, but this does not verify physical ACE feeder mapping. The reviewed 2.0.0.7 native CLI rejects different per-object variable-layer schedules when the prime tower is enabled; do not silently turn it off. Stock manual directional flushing is not honoured; only a separately verified, narrowly bounded alternative tower-purge mode can be used. See [Anycubic Slicer Next](anycubic.md) before choosing unusual combinations.

For UltiMaker Cura, use the shared settings and normal **Slice** action. Open the resulting G-code from the private Library to verify the intended supports, infill, walls and adhesion. See [supported Cura tools and limits](cura.md#use-workbench-tools).

## G-code inspection and printing

The G-code viewer shows supported estimates and comments, including generated filament use, printer/profile hints and, where present, actual versus profile-only temperature evidence. Preview analysis is bounded; it is not a full hardware simulation or guarantee of safe print-start G-code.

Printer dispatch uses separate supported adapters, review and explicit confirmation. Some connections are monitoring-only. For saved output and transfer options, read [G-code Library and printer submission](../using/gcode-and-print-submission.md).

## Mobile and screenshots

The workspace adapts to smaller screens. Verify the relevant painting and toolpath controls in your browser before relying on a printer-critical setting. Real, sanitised screenshots will illustrate engine selection, build-plate settings, painting and G-code review; do not publish printer addresses, account identifiers or private designs.
