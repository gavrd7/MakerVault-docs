# Prepare, paint and slice models

The MakerVault Slicer workspace lets you prepare model geometry and choose native slicer settings inside MakerVault. **OrcaSlicer, Creality Print and Bambu Studio** share the original v1.7.0 workflow. **PrusaSlicer**, available with the release containing [MakerVault PR #213](https://github.com/gavrd7/MakerVault/pull/213), uses exactly that shared desktop/mobile workbench, with native profiles and topology-specific restrictions.

## From a model to G-code

1. Open **MakerVault Slicer**, select an installed engine/version, and choose a printer and compatible native machine/process/filament profiles.
2. Add STL/3MF models from the Model Library or by uploading them. Review scale and placement; move, rotate, scale and arrange models on the build plate.
3. Choose the build plate, nozzle and material colours/tools. Use the object tree to select the part or region to edit.
4. In **Basic** or **Advanced** print settings, edit supported global/per-object options. Create a custom process profile to preserve manufacturer defaults.
5. When supported for the current engine/topology, use colour painting, support enforcer/blocker regions, seam painting, fuzzy skin, variable-layer-height controls, directional flushing or prime-tower position. Assign real native filament profiles to each tool.
6. Choose **Save draft**, **Quick slice** or **Slice**. In interactive preparation, select **Slice and preview** to run the verified native binary.
7. Inspect G-code/toolpaths, material assignments, time/filament estimates, temperature metadata, supports and purge/prime tower. Correct any unsafe or incompatible settings before proceeding.
8. Explicitly save G-code in the library or choose a supported printer transfer/start action with final confirmation. Nothing is sent automatically.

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

## External 3MF projects, dense plates and complete previews (after v1.7.2)

The changes in [the post-v1.7.2 guide](../post-v1-7-2.md) apply only after installing the release that includes them:

- **Open project (.3mf)** accepts both MakerVault-saved projects and supported 3MF files created in other slicers. MakerVault projects preserve their saved editable data; **foreign projects import geometry into one new plate only**, with an explicit notice that original manufacturer profiles, painting, multiple plate/part editability and slicer settings were not reconstructed. Recheck all settings before slicing.
- **Dense/mixed plates** can admit up to 200 instances, while retaining source and combined geometry, memory, CPU, and native engine limits. This is not unlimited bed capacity; verify each position and result. Ordinary Creality **single-material** multi-model slicing uses placed STL without modifying CFS/paint/modifier routes.
- **Large G-code layer viewing** streams complete file layers losslessly and retains original moves. If a mobile request fails, select **Retry remaining layers** to continue loading, rather than reslicing or accepting a partial 70-of-240-layer view.
- **Thumbnail appearance** is generated from source geometry where possible, preserving true cavities, negative cuts and surface paint. The displayed colour favours physically loaded filament slots, then linked spools and saved/native swatches; a manual override affects the thumbnail **only**, not real printer tools or material settings.

## G-code inspection and printing

The G-code viewer shows supported estimates and comments, including generated filament use, printer/profile hints and, where present, actual versus profile-only temperature evidence. Preview analysis is bounded; it is not a full hardware simulation or guarantee of safe print-start G-code.

Printer dispatch uses separate supported adapters, review and explicit confirmation. Some connections are monitoring-only. For saved output and transfer options, read [G-code Library and printer submission](../using/gcode-and-print-submission.md).

## Mobile and screenshots

The workspace adapts to smaller screens. Verify the relevant painting and toolpath controls in your browser before relying on a printer-critical setting. Real, sanitised screenshots will illustrate engine selection, build-plate settings, painting and G-code review; do not publish printer addresses, account identifiers or private designs.
