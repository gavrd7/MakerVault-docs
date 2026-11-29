# MakerVault Slicer

**MakerVault v1.7.0 includes the integrated MakerVault Slicer**, a browser-based preparation, painting, native slicing and G-code review workspace. That baseline ships **OrcaSlicer**, **Creality Print** and **Bambu Studio**. **PrusaSlicer** is added through [MakerVault PR #213](https://github.com/gavrd7/MakerVault/pull/213), for versions released with that PR; it is not already in v1.7.0. Their executables are installed and verified individually in the combined slicer container rather than bundled into the MakerVault web application.

The slicer runs in its own container as part of the standard four-container deployment. All existing model, filament/spool, G-code Library, live printer monitoring and explicit printer-submission features remain usable without it.

**Platform compatibility:** The v1.7.0 slicer container targets **Linux AMD64 (x86-64)**, including x86-64 Docker Desktop hosts running Linux containers. **ARM64 slicer images are not available** for Raspberry Pi, Apple Silicon or other ARM64 hosts, even though the main MakerVault application offers an ARM64 image. See [supported platforms and limitations](installation.md#supported-platforms-v170).

## Start here

- [Install the slicer service](installation.md) — one `docker-compose.yml`, automatically generated separate secrets, persistent engine storage and safe upgrades.
- [Install engines and select profiles](engines.md) — versions, official native catalogue searches, saved defaults, per-engine lifecycle and build plates.
- [Prepare, paint and slice](workbench.md) — placement, per-object settings, colour/material painting, supports, seams, fuzzy skin, variable layers, flushing, towers and G-code review.
- [Troubleshooting](troubleshooting.md) — credentials, engine health, profile inheritance, unsupported native settings and print submission.

The main [3D Printing guide](../using/printing.md) explains printer and filament inventory and links here when it reaches slicing. The [Model Library guide](../using/models.md) explains selecting stored STL/3MF assets.

## Native engines and physical printing

The same workbench supports different installed engines, but each uses **its own native machine, filament and process profiles**. Choosing a printer brand does not lock you to that manufacturer's slicing engine. Imported presets must match the selected engine/version, nozzle, topology and printer firmware.

**PrusaSlicer (PR #213)** uses an independently installed verified Linux native runtime and the existing desktop/mobile toolset, not a separate browser slicer or modified desktop AppImage. Native PrusaSlicer 2.9.7 acceptance includes MMU colour/tower operations, independent XL and INDX-compatible heads, per-model logical tools, signed surface painting, typed modifiers/cavities and compatible support, seam, fuzzy and variable-layer behaviours. The MMU multi-material + object-local variable-layer combination is a verified 2.9.7 incompatibility and remains blocked rather than being silently ignored. Read the [Prusa material and tool guide](engines.md#prusa-mmu-xl-and-indx-native-materials).

Real executable regression tests validate selected capabilities. Bambu Studio 02.09.01.70, for example, has tests for material/tool deposition, painted facets, support-enforcer extrusion, seam/fuzzy effects, selected variable-layer bands, flush-volume multipliers and prime-tower placement. Other engine capabilities and printer topologies vary. These tests do not prove every profile or physical printer will print successfully.

**Slicing is not printing.** Generated G-code must be reviewed and any subsequent printer upload/start requires a separate, explicit action and printer-specific validation. Slicing never silently starts the printer, changes the printer material database or deducts filament stock.

## Screenshots

This guide is designed to include real, redacted desktop/mobile screenshots for engine installation, the workbench, profile search, painting and G-code preview. Until captured, the steps and labels are authoritative; do not substitute mock-ups or disclose printer addresses, credentials, private models or identifying account data.
