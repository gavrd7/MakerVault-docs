# MakerVault Slicer

MakerVault provides one browser-based workspace for **OrcaSlicer, Creality Print, Bambu Studio, PrusaSlicer, Snapmaker Orca, Elegoo Slicer, Anycubic Slicer Next and UltiMaker Cura**. Install each native engine separately, choose matching printer/process/filament profiles, prepare and paint models, slice them with the actual engine and inspect the resulting G-code before saving or sending it to a printer.

The optional slicer runs in a separate `makervault-slicer` container within the standard four-container deployment. MakerVault's Model Library, filament/spool records, G-code Library and printer monitoring continue to work without an installed slicer engine.

**Platforms:** The published native slicer container uses **Linux AMD64 (x86-64)**, including suitable x86-64 Docker Desktop hosts. The main application also has an ARM64 image, but the native slicer container does **not** support ARM64 Linux, Raspberry Pi or Apple Silicon natively. See [installation and compatibility](installation.md).

## Start here

- [Install the slicer service](installation.md) — one `docker-compose.yml`, automatically generated separate secrets, persistent engine storage and safe upgrades.
- [Install engines and select profiles](engines.md) — versions, official native catalogue searches, saved defaults, per-engine lifecycle and build plates.
- [Prepare, paint and slice](workbench.md) — placement, per-object settings, colour/material painting, supports, seams, fuzzy skin, variable layers, flushing, towers and G-code review.
- [Troubleshooting](troubleshooting.md) — credentials, engine health, profile inheritance, unsupported native settings and print submission.

The main [3D Printing guide](../using/printing.md) explains printer and filament inventory and links here when it reaches slicing. The [Model Library guide](../using/models.md) explains selecting stored STL/3MF assets.

## Native engines and physical printing

Each engine has its **own version-specific machine, filament and process profiles**. The engine manager automatically reconciles active version and catalogue information when an engine is installed or switched; choosing a printer does not force a particular engine.

The official profile browser can suggest a model from the selected known printer and offers a **Generic** filament-manufacturer filter. OrcaSlicer supports the reviewed MakerVault 2.5.4 binary alongside earlier compatibility builds; PrusaSlicer uses publisher-signed Flathub content; Snapmaker Orca, Elegoo Slicer, Anycubic Slicer Next and UltiMaker Cura use the same workbench with their own native compatibility boundaries. Anycubic's initially reviewed community 2.0.0.7 binary is qualified for specific offline effects, not printer or ACE hardware operation. See [engine and profile selection](engines.md). For signed runtime setup, shared settings, known limitations and G-code review, see [UltiMaker Cura](cura.md).

Supported native painting, modifiers, towers, variable layers and material mappings depend on the engine, exact release, printer topology and feature combination. **Slicing is not printing:** finished G-code must be reviewed, and physical upload/start is always separate and explicitly authorised. Native software tests do not certify all printer firmware or hardware behaviour.

## Screenshots

This guide is designed to include real, redacted desktop/mobile screenshots for engine installation, the workbench, profile search, painting and G-code preview. Until captured, the steps and labels are authoritative; do not substitute mock-ups or disclose printer addresses, credentials, private models or identifying account data.
