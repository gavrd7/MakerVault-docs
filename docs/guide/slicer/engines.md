# Slicing engines and native profiles

The v1.7.0 release integrates **OrcaSlicer**, **Creality Print** and **Bambu Studio**. **PrusaSlicer 2.9.7** integration has completed native acceptance in [MakerVault PR #213](https://github.com/gavrd7/MakerVault/pull/213) and is available with the application release that merges it, not on v1.7.0 installations. Each engine is an independently installed native executable with its own version, source-verified integrity hashes, machine presets, processes and filament presets. Choosing a printer brand never forces a particular engine.

## Engine lifecycle

Open **MakerVault Slicer → View engine installations**. The engine manager dynamically discovers available compatible native releases and shows installed versions, including the currently active release, with supported actions to **Install**, **Update**, **Switch** and **Uninstall** one engine at a time.

- Installing one engine never silently installs or removes another engine.
- Switching to an older locally retained version verifies its recorded runtime identity; arbitrary upstream binaries are never silently substituted.
- Native profiles retain their source engine and version. Removing an engine does not delete its previously saved models or G-code output.
- An engine visible in the catalogue but not installed or approved cannot perform a real slice.

The combined service uses one `makervault-slicer` Docker container with separate restricted worker/installer processes; see [installation](installation.md).

## Choosing profiles

1. Select the engine, then the physical printer/nozzle. Official profile browsing follows the active version reported by the engine installer.
2. Open **Change printer/profile** and search existing printer, process and filament profiles.
3. If a profile is missing, use **Search official profiles** for the installed engine's active version or import a compatible engine-native profile. Required inheritance dependencies must resolve to the correct upstream source.
4. Choose the build-plate type and matching nozzle/filament settings. A visual build-plate match does not guarantee printer firmware compatibility.
5. Where available, use **Set as default**, **Import & set default**, or your own saved process overrides. Manufacturer presets remain intact when saving a custom copy.

OrcaSlicer, Creality Print, Bambu Studio and PrusaSlicer profiles are **not interchangeable** even if the physical printer model is the same.

## Multi-material and painting

For a multi-material slice, assign a verified native filament profile to **each logical material slot**. A physical MakerVault spool record can suggest a material and colour, but it does not automatically load a filament changer or alter the printer's material database.

Supported settings can include object/region colour assignment, support painting, seam painting, fuzzy skin, variable-layer-height bands, flush volumes and prime towers. Features depend on the engine, selected native profiles, nozzle/extruder topology and actual G-code emitted.

Bambu Studio **02.09.01.70** has executable tests proving two-tool model deposition, facet painting, support-enforcer extrusion, seam/fuzzy changes, selected 0.10/0.15 mm layer-height bands, directional flush multipliers and prime-tower placement. The native binary silently clamped one 0.30 mm request; MakerVault rejects that mismatch rather than claiming success. Tests are not blanket printer compatibility certification.

Creality Print has known successful maintainer-tested multi-colour prints on specified hardware. Flushing output and material mapping still require physical-printer review. Multi-nozzle and independent-toolhead workflows are not interchangeable with a single-nozzle CFS/AMS configuration.

## Prusa MMU, XL and INDX native materials

After installing PrusaSlicer using the common engine manager, choose a **native Prusa printer profile** with the correct nozzle size and tool topology. Use the same workbench on desktop and mobile; MakerVault maps its existing controls to native Prusa 3MF geometry, printer/process/filament INI settings and verified offline CLI slicing. There is no separate Prusa browser editor, independent app build or extra container to deploy.

1. **MMU / single-nozzle material changer:** Assign a native filament profile to each *logical* material tool, including the base tool and every alternate colour. The selected verified MMU profile controls available native tools. A real MMU multicolour job uses an audited purge/prime tower and authenticates per-tool extrusion; do not equate a logical tool index with a physically loaded slot or use the presence of a coloured preview as proof of a material change.
2. **Prusa XL / INDX / independent toolheads:** Select an independent-head printer profile and assign each actual native head's filament and compatible process. The available tool count comes from that profile (including verified XL and eight-head INDX-style combinations), not from a four-colour UI limit. An independent-head print must not inherit an MMU-only wipe tower.
3. **Model-local painting:** Colour selected full or partial surfaces using the existing MakerVault paint controls. Individually painted models may use different tool selections; supported multi-swatch signed surface regions, multiple models, typed infill modifiers, negative volumes, selected seam/support/fuzzy paint and per-object settings are transmitted through native Prusa geometry and checked against generated moving-extrusion G-code.
4. **Variable layers:** Verified independent-head and ordinary single-material model-local height bands remain supported. **PrusaSlicer 2.9.7 cannot generate usable multi-material MMU G-code for a request combining MMU materials and object-local variable-layer bands.** MakerVault rejects that specific combination; switch to a compatible topology/engine or remove that request, rather than accepting altered G-code.
5. **Preview and submit:** Inspect the native G-code, filament/tool changes and estimated print details before saving or dispatching. Real-world PrusaLink printing, start acknowledgements and firmware-specific tool pickup require compatible physical printer validation; offline tests cannot prove a printer started.

The renderer uses source geometry for library thumbnails, while any user-selected display-only filament colour is separate from native tool assignment. Machine/filament presets are **engine- and version-specific**; do not import Orca, Creality or Bambu process settings as if they were Prusa profiles. New Prusa native engine versions must pass their own verified installation and slicing acceptance and do not inherit automatic certification from the pinned 2.9.7 tests.

For daily work, see [Prepare, paint and slice](workbench.md). For missing profiles or rejected jobs, see [Troubleshooting](troubleshooting.md).

## Changes merged after application v1.7.2

Merged [PR #214](https://github.com/gavrd7/MakerVault/pull/214) discovers digest-verified compatible official Creality and Bambu native releases and matches catalogue profiles to the **active installed** engine version, not merely the engine selected in the workbench. Existing independently installed runtimes and saved drafts remain intact; a newly discovered binary may still need release-specific advanced painting or physical-printer qualification. This belongs to an application release **after v1.7.2**. See the [release-transition guide](../post-v1-7-2.md).

## Dynamic releases and custom runtime exceptions

Creality Print and Bambu Studio use version-matched official GitHub release assets on supported Linux platforms. The installer checks publisher-provided digests and tests headless CLI startup before activating a download. Matching native profile catalogues are resolved from the exact stable upstream release and recorded by immutable source commit. **A successful install is not proof of every advanced slicing feature**; the corresponding native project and output still need validation.

OrcaSlicer currently retains MakerVault's reviewed custom 2.5.0 build for the upstream cut-retraction incompatibility. This is an explicit binary-source exception; its native profiles still derive from the corresponding upstream Orca version.

PrusaSlicer upstream's 2.9.7 release does not publish a Linux AppImage. MakerVault therefore uses separately published, source-verified native Linux runtime archives with bounded extraction, per-file checksums and real extrusion smoke tests. New stable Prusa runtimes can be built and published through the manually dispatched independent runtime workflow, without a new MakerVault application release. Existing confirmed 2.9.7 XL/INDX and MMU feature evidence does not automatically certify a future Prusa version.

A profile search's **Matching official profile release** is read-only by design: it reports the active installed release obtained from the installer. Switching a retained version in **View engine installations** and reopening search updates that value. Previously imported profiles and saved drafts keep their original source identity.
