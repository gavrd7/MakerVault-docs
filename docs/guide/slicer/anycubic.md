# Anycubic Slicer Next in MakerVault

MakerVault **v1.7.7** adds **Anycubic Slicer Next** to its shared, browser-based slicer workspace. The engine is installed and managed independently. Its native printer, process and filament profiles can be selected for compatible printers, including printers made by other manufacturers.

**Scope:** the initial integration qualifies **offline native slicing**, not physical Anycubic printer operation or ACE feeder/slot routing. A successfully generated G-code file is not proof that a printer or multi-material feeder can execute it. See [hardware validation issue #37](https://github.com/gavrd7/MakerVault/issues/37).

## Install the native engine

1. Make sure your deployment uses the matching MakerVault **v1.7.7 application and combined slicer images**. Follow [Slicer installation](installation.md) and [Upgrading MakerVault](../administration/updates.md).
2. Open **MakerVault Slicer → View engine installations**, then choose **Anycubic Slicer Next**.
3. Inspect the version and **source label**. MakerVault prefers the publisher's official Ubuntu DEB where available and independently verifiable. If the official release source is unavailable, an explicitly reviewed **community AppImage** may be offered as a separately identified fallback.
4. Install the approved version; select it using **Switch** when necessary. Other versions and previously installed engines are not silently removed, downgraded or overwritten.
5. Return to **Prepare** and choose the active Anycubic version, printer and matching native profiles.

The initially reviewed community package is the **MineTech13 2.0.0.7 AppImage**. It was subjected to static integrity inspection, native CLI/G-code acceptance and a disposable-store installation lifecycle test. **It is not claimed to be signed by Anycubic.** New or modified packages require independent source and checksum review; a higher version number or successful program startup does not approve new advanced features.

If the catalogue is temporarily unavailable, do not assume that installed engines were deleted. Check the engine manager's installed inventory and the [troubleshooting guide](troubleshooting.md). Do not bypass signature/checksum checks, execute arbitrary downloaded AppRuns or replace the installed binary manually.

## Find profiles and printer artwork

1. In the workbench choose the owned printer, including the correct nozzle and material configuration.
2. Open **Change printer/profile → Search official profiles**, choose **Printer**, **Process** or **Filament**, and select native presets belonging to the **active installed Anycubic engine version**.
3. Check machine model, nozzle diameter, process inheritance and all filament/tool mappings before slicing. A matching display name from OrcaSlicer or another engine is not sufficient evidence of profile compatibility.
4. When native installed artwork is valid, MakerVault uses its supported bed PNG textures and STL geometry. Where missing, invalid or incompatible, the shared **procedural MakerVault bed** remains available.

The reviewed native artwork audit found **15 textures and 15 bed geometries** in the tested installed resources. This does not mean all printer models have a bespoke image; missing assets are expected to use the fallback.

## Prepare and slice models

Use the same [Prepare, paint and slice](workbench.md) steps as other engines: place and transform your STL/3MF geometry, choose printer/process/filament presets, edit supported controls and review the generated native G-code. MakerVault checks supported conditions both before invoking the native executable and after slicing, rather than treating a coloured preview as evidence of an actual printed tool assignment.

The reviewed native 2.0.0.7 executable has software evidence for:

- Single and multiple logical-material native G-code.
- Individual **colour, seam, support and fuzzy-skin painting**, plus variable-layer bands.
- Positive modifier volumes and negative cutters, including specifically audited painted-region cases.
- Certain independently tested single-object and two-object combinations of painting, support, layers and materials.
- Prime-tower position control and a **separately bounded native tower-purge route** for qualifying two-model/profile/volume cases.
- Independently assigned **plain model** jobs with **5–16 logical tools** in native offline G-code experiments.

These are conditional capabilities, not blanket guarantees. The exact installed executable, source geometry, native profiles, printer topology and combination must pass MakerVault's admission checks. **Logical materials are not physical feeder slots**; 16-tool G-code evidence is not confirmation of 16-colour ACE hardware.

## Known native incompatibilities

| Native request | MakerVault behaviour | Supported choice |
| --- | --- | --- |
| Different variable-layer schedules on multiple objects **with prime tower enabled** | The reviewed 2.0.0.7 native CLI rejects the job (exit 205); MakerVault does not silently disable the tower | Use matching schedules, or explicitly select tower-off where permitted |
| Stock manual directional flushing values | The native stock route ignores some requested values; unverified overrides stay restricted | Use native automatic flushing or the **separately verified bounded alternative route** when all its conditions apply |
| Arbitrary mixed painting, modifiers, support, layers and material combinations | Passing individual feature tests do not automatically authorise a compound project | Simplify the job or use an explicitly qualified combination |
| Physical ACE feeder routing or printer submission | No physical approval from offline tests | Continue offline preparation and G-code review pending hardware validation |

These are limitations of **specific tested native effects**, not permanent bans for all future Anycubic engine versions. New installed binaries need fresh independent qualification before restrictions can be relaxed.

## G-code review and printer safety

After slicing, inspect tool changes, positive model extrusion, material assignments, modifier effects, supports, seam placement, Z heights and tower/purge structures. Missing, incomplete or unexpected changes are reasons to correct the native job, not to patch its G-code by hand to bypass an integrity check.

Save G-code to the library where supported. The Anycubic integration does **not** claim physical print start, ACE tool-to-slot routing or multicolour hardware behaviour. Continue to use the separate [printer and G-code submission guidance](../using/gcode-and-print-submission.md) only for a separately verified compatible printer workflow.

## Further reading

- [Slicing engines and native profiles](engines.md)
- [Slicer installation](installation.md)
- [Workbench and painting](workbench.md)
- [Slicer troubleshooting](troubleshooting.md)
- [MakerVault v1.7.7 release guide](https://github.com/gavrd7/MakerVault/blob/feature/anycubic-next-integration/docs/V1_7_7_RELEASE_GUIDE.md)
- [Native integration and acceptance PR #227](https://github.com/gavrd7/MakerVault/pull/227)
