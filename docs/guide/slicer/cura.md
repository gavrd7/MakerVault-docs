# UltiMaker Cura in MakerVault

Cura is an independently installed native engine for the shared MakerVault Slicer. Use MakerVault’s usual Workbench, settings and profile search. MakerVault translates compatible settings into native Cura settings; you do not need a separate desktop Cura installation.

## Install the native engine

1. Use a matching MakerVault application and slicer release on the supported [Linux AMD64 slicer platform](installation.md#supported-platforms).
2. Open **MakerVault Slicer → View engine installations**, select **UltiMaker Cura** and a compatible version, then choose **Install**. MakerVault checks the native package against UltiMaker’s official signature. If your installation restricts engine management to administrators, ask an administrator to install it.
3. Select the installed version in the engine manager. Use the same controls to update, switch to an installed version or uninstall. A queued or running slice protects its runtime from removal.

Uninstalling a version does not delete your saved drafts or previously generated G-code. If a draft uses a removed runtime, reinstall that version or choose an installed version and compatible profiles before slicing again. See [Install and manage MakerVault Slicer](installation.md).

## Find profiles and printer artwork

Select your printer, then use **Search official profiles** in the shared [profile picker](engines.md#find-and-import-native-profiles). Choose a compatible native printer, filament and process combination from the active Cura release. Filament labels show diameter where provided by Cura. Match the diameter required by the printer profile (for example, 1.75 mm), not the nozzle diameter. The **Profile default** nozzle works without choosing an alternative. The available combinations depend on the actual profile catalogue; do not substitute a nearby model because its name is similar. A K1 Max profile, for example, does not match a K1 or K2.

Cura bed artwork is used when available. Otherwise the Workbench uses the standard MakerVault bed with the selected profile’s dimensions. Shaded areas can mark native no-print zones; keep models and adhesion paths inside the printable area.

## Use Workbench tools

Add and place models as usual. Adjust compatible settings under the shared headings, including layer height, walls, infill, supports and build-plate adhesion. Select **Slice**, then review the result in the [G-code Library](../using/gcode-and-print-submission.md). Check the actual toolpaths, print time and filament estimate before use.

- **Supports and painting:** Cura can generate Normal and Tree supports, and supports compatible seam and support paint combinations. Painting requests supports in a region; native clearance and placement rules still determine whether support fits. Review the support layers rather than relying on the brush overlay alone.
- **Modifiers and multiple materials:** Compatible model-local settings, selected negative volumes, regional infill modifiers and supported multi-tool colour/prime-tower combinations depend on the installed version, profiles and the plate. Logical tools in a slice do not establish a physical feeder mapping.
- **Native limits:** Selective fuzzy-skin painting, regional wall-count overrides and explicit per-object variable layer bands are not available in the qualified Cura workflow. Where available, whole-object fuzzy skin and plate-wide automatic adaptive layers are different controls, not substitutes for precise painted regions or per-object bands.

## Review, save and send G-code

A completed slice is private to its owner. Preview or reopen saved output from the **G-code Library** even after the original engine version is uninstalled. The file is the engine’s original toolpath; a thumbnail is not a complete simulation.

For eligible single-tool Cura output, use MakerVault’s normal [confirmed printer submission](../using/gcode-and-print-submission.md#start-print-g-code) workflow with the original owned printer, matching signed machine profile and matching explicitly selected nozzle. Upload or start still depends on the separate printer connection and its checks. Cura multi-tool jobs can be reviewed in the Library but are not eligible for direct printer submission because feeder mapping is unverified. Slicing or previewing never starts a print.
