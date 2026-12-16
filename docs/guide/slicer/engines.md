# Slicing engines and native profiles

MakerVault supports **eight independently managed native slicing engines**. Every engine uses the shared browser workbench, but machine, process and filament presets belong to the **particular engine and installed version**. A printer's manufacturer does not restrict which compatible slicer you can select.

| Engine | Native runtime and everyday use |
| --- | --- |
| **OrcaSlicer** | Reviewed MakerVault compatibility binaries **2.5.0**, **2.5.3** and **2.5.4** can coexist. Use the engine manager to install, activate or roll back. The reviewed [2.5.4 build](https://github.com/gavrd7/MakerVault/releases/tag/orcaslicer-2.5.4-mv1) supports the stock K2 30 mm cut-retraction setting; ordinary upstream AppImages are not automatically equivalent. |
| **Creality Print** | Installed independently from approved native releases. Select a native machine, print-process and filament set matching the printer and CFS/tool arrangement. |
| **Bambu Studio** | Installed from approved native releases with version-matched profiles. Multi-tool painting, layer schedules, flushing and towers depend on the qualified native release and printer topology. |
| **PrusaSlicer** | Uses **official GPG-verified Flathub/OSTree** Prusa application content and its matching GNOME runtime, not a separately rebuilt MakerVault slicer. Existing installed versions remain available; qualification is version-specific. |
| **Snapmaker Orca** | Native Snapmaker printer presets, shared painting and modifiers with U1-oriented software validation. A successful native slice is not proof of physical U1 tool pickup or start acknowledgement. |
| **Elegoo Slicer** | Uses upstream native binaries and profiles, including tested **Centauri Carbon 2/CANVAS** workflows. **1.5.3.5** is a tested native compatibility release, not a fixed installation version. Some combined features remain conditional and physical CANVAS validation is separate. |
| **Anycubic Slicer Next** | Prefers an exact approved official Ubuntu DEB, with separately identified reviewed, checksum-pinned community AppImages when the official source is unavailable. **2.0.0.7** has software-qualified native profiles, painting/modifiers and certain multi-material combinations; arbitrary combined features, stock manual flushing and physical ACE routing remain restricted. See [Anycubic Slicer Next](anycubic.md). |
| **UltiMaker Cura** | The installer verifies the official publisher signature for compatible Linux AMD64 runtimes. Cura uses MakerVault’s shared Workbench, version-matched profiles and private G-code Library. See [UltiMaker Cura](cura.md). |

## Install, switch and remove engines

Open **MakerVault Slicer → View engine installations**. Choose an engine and a published compatible version, then use **Install**, **Update**, **Switch** or **Uninstall** as appropriate. The engine manager reports installed versions and the active version; each operation affects only the selected engine.

- A new engine is not installed automatically merely because its name appears in the catalogue. New or updated releases must pass their own integrity and native compatibility checks.
- Previously installed versions can remain available for rollback, subject to stored identity verification. Installing 2.5.4 does not replace your active OrcaSlicer version.
- The engine manager refreshes available capabilities and native profile selections after an installation, switch, update or removal. Reopen the profile browser if a particular dropdown is already open while an installation finishes.
- Engine versions, saved machine/process/filament profiles, saved drafts, source models and previously generated G-code are separate. Uninstalling a native engine does not delete all those records.

Engines execute in the [separate slicer service](installation.md), not inside the web application. The restricted worker performs slicing; the installer has independent credentials to manage the persistent engine store.

## Find and import native profiles

1. Choose the engine and your **physical printer** (including its nozzle and material configuration) in the slicer workbench.
2. Open **Change printer/profile → Search official profiles**. The catalogue tracks the **active installed engine release**, not the most recently downloaded or merely selected version.
3. Choose **Printer**, **Filament** or **Process**. For a recognised printer, MakerVault suggests the matching manufacturer and exact native printer model where the upstream catalogue contains a clear match. Check it; ambiguous or missing models require manual selection.
4. For filaments, the editable search filter is prefilled with the selected printer model. Clear or change it to broaden the search, then choose a manufacturer or **Generic**. Generic searches genuine upstream presets labelled Generic across the available native manufacturer catalogues. It is a **search filter**, not a fabricated manufacturer; imported results retain their actual vendor and source path.
5. Search, review the native preset and its machine/nozzle, material or print-process requirements, and import it. Internal parent and template presets are hidden from the selectable results; required inheritance profiles still resolve from the same approved upstream source.
6. Choose the matching native printer, filament(s) and process in the workbench. Save personalised process settings in a custom profile rather than overwriting the manufacturer's source preset.

**Do not reuse a preset from another engine or release** just because its display name mentions the same printer or PLA. Profile source, native inheritance, layer settings, tool count and nozzle diameter are compatibility requirements.

## Painting, tools and materials

The workbench exposes compatible colour/material assignment, seam painting, support enforcers and blockers, fuzzy surfaces, modifiers/negative volumes, model-specific settings and variable-layer-height controls. **Availability depends on the actual installed engine/version, native machine/process profiles and feature combination.** MakerVault rejects known incompatible combinations rather than silently treating painted preview colours as printed material or accepting invalid native output.

For multi-material jobs, assign a real native filament preset to each logical tool. CFS, AMS, CANVAS, MMU and independent-toolhead printers differ: a tool number, slot colour or G-code preview cannot prove what physical material is loaded. Directional flushing and prime-tower settings must match the native material system. Inspect G-code toolchanges, deposition and purge before printer submission.

For Bambu Studio **02.09.01.70**, native regression tests include verified two-tool deposition, facet painting, seam/support/fuzzy behaviours, selected variable-layer bands, flushing and tower placement. Other releases require their own validation. For Elegoo **1.5.3.5**, verified painted masks, selected combined effects, flush requests and modifier geometries have specific native audits and constraints; a combination not admitted by the editor is not automatically safe to force.

### Anycubic Slicer Next

The initially reviewed community 2.0.0.7 binary supports individually evidenced offline colour, seam, support and fuzzy painting, layer schedules, modifiers, model-local tool assignments and specific multi-source configurations. Plain independently assigned models were tested with **5–16 logical tools**, which does not verify physical ACE feeders or any printer's actual spool slots. Stock manual directional flushing is not reliably honoured. Only the verified bounded alternative native tower-purge mode is allowed, where its profile, model and volume constraints are met. Different layer schedules with the prime tower enabled fail in the native executable, so this request remains blocked without silently changing your tower selection. Unsupported arbitrary combined features stay restricted. Read [the Anycubic-specific guide](anycubic.md).

### Prusa MMU, XL and INDX

A **Prusa MMU** uses multiple logical filament tools through a single nozzle and typically requires compatible native wipe/prime tower behaviour. **XL and INDX-style independent-head** profiles expose actual head counts; do not assume a four-tool maximum or add an MMU wipe tower to an independent-head configuration.

Choose the appropriate native Prusa printer profile before mapping tools and filaments. Supported native 2.9.7 tests include independently painted models, multi-swatch masks, modifiers and accepted seam/support/fuzzy combinations. **PrusaSlicer 2.9.7 cannot generate usable G-code for MMU multi-material combined with object-specific variable-layer-height scheduling**, so MakerVault blocks that combination. A different engine or printer topology is not automatically exempt without its own native acceptance.

### Printer-specific recommendations

MakerVault can recommend an engine for a recognised printer (for example, Creality Print for a compatible Creality printer, Snapmaker Orca for U1, or Elegoo Slicer for a corresponding Elegoo printer). Recommendations do not install engines, select unsupported printer presets, remove another engine or certify physical printer communication.

## Independent slicer projects and licences

MakerVault's slicer engine manager integrates independently maintained projects. **The upstream projects and contributors own their respective code and assets.** MakerVault does not claim an endorsement, sponsorship or trademark affiliation. Engine availability and installed versions are independent of the projects' software licences.

| Project | Source and project licence |
| --- | --- |
| OrcaSlicer | [Source](https://github.com/OrcaSlicer/OrcaSlicer) · [AGPL-3.0](https://github.com/OrcaSlicer/OrcaSlicer/blob/40ecc66f78ed72dc368e0c1ebe40d77f00cc8a19/LICENSE.txt) |
| Creality Print | [Source](https://github.com/CrealityOfficial/CrealityPrint) · [AGPL-3.0](https://github.com/CrealityOfficial/CrealityPrint/blob/6262848e302b8c0d593f2b341cd01310aa2f58a1/LICENSE.txt) |
| Bambu Studio | [Source](https://github.com/bambulab/BambuStudio) · [AGPL-3.0](https://github.com/bambulab/BambuStudio/blob/23a33758933e712c6041e1f8f135f7d6b50004aa/LICENSE) |
| PrusaSlicer | [Source](https://github.com/prusa3d/PrusaSlicer) · [AGPL-3.0](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.7/LICENSE) |
| Snapmaker Orca | [Source](https://github.com/Snapmaker/OrcaSlicer) · [AGPL-3.0](https://github.com/Snapmaker/OrcaSlicer/blob/v2.4.1/LICENSE.txt) |
| ElegooSlicer | [Source](https://github.com/elegooofficial/ElegooSlicer) · [AGPL-3.0](https://github.com/elegooofficial/ElegooSlicer/blob/v1.5.3.5/LICENSE.txt) |
| Anycubic Slicer Next | [Upstream source](https://github.com/ANYCUBIC-3D/AnycubicSlicerNext) · see the repository's [licence and attribution](https://github.com/ANYCUBIC-3D/AnycubicSlicerNext) for the selected release |
| UltiMaker Cura / CuraEngine | [Cura source](https://github.com/Ultimaker/Cura) · [LGPL-3.0](https://github.com/Ultimaker/Cura/blob/main/LICENSE) · [CuraEngine source](https://github.com/Ultimaker/CuraEngine) · [AGPL-3.0](https://github.com/Ultimaker/CuraEngine/blob/main/LICENSE) |

**Reviewed OrcaSlicer binaries:** MakerVault distributes compatibility-modified Orca 2.5.0, 2.5.3 and 2.5.4 builds to support Creality cut-retraction values while preserving the native printer profiles. Their exact upstream commits, modification, binary checksums, build instructions and source availability are documented in the [MakerVault corresponding-source record](https://github.com/gavrd7/MakerVault/blob/main/docs/development/orca-corresponding-source.md). The separate [third-party notices](https://github.com/gavrd7/MakerVault/blob/main/THIRD_PARTY_NOTICES.md) describe fonts, artwork, profiles and bundled runtime libraries. All independent material remains subject to its applicable terms.

## Review G-code before printing

A successful slice produces **G-code for review**, not a print-start command. Inspect the toolpaths, actual material/tool assignments, model placements, Z heights, supports and prime/purge structures. Saving to the G-code Library and uploading or starting on a compatible printer remain separate deliberate actions with printer-specific checks. Physical Snapmaker U1, Elegoo CANVAS and other unverified hardware behaviours are not proven by software-only CLI tests.

See [Prepare, paint and slice](workbench.md), [Slicer troubleshooting](troubleshooting.md) and [printer submission](../using/gcode-and-print-submission.md).

Compatible installed versions share native adapters and job-specific checks. Historical native feature verification does not automatically transfer to a different binary. Exact installed version, matching native profiles and applicable geometry, material and G-code audits remain required.
