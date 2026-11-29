# MakerVault v1.7.3 — what's new

**MakerVault v1.7.3** combines the slicer improvements merged since
[v1.7.2](https://github.com/gavrd7/MakerVault/releases/tag/v1.7.2)
with the PrusaSlicer integration from [PR #213](https://github.com/gavrd7/MakerVault/pull/213).
The changes below are part of the **v1.7.3 release**, not older v1.7.2 installations.

## Improvements in v1.7.3

| Merged work | What to expect |
| --- | --- |
| [#201](https://github.com/gavrd7/MakerVault/pull/201) and [#216](https://github.com/gavrd7/MakerVault/pull/216) | Clearer thumbnails rendered from actual source geometry, true open cavities, negative cuts and painted facets; transparent/anti-aliased PNGs. Actual loaded filament-slot colour is preferred to linked spool, then saved/native preset; an explicit manual override changes thumbnails/display only |
| [#202](https://github.com/gavrd7/MakerVault/pull/202) and [#205](https://github.com/gavrd7/MakerVault/pull/205) | Larger and more varied plates: bounded admission for up to **200** model instances and improved conservative checks for rotated placement |
| [#206](https://github.com/gavrd7/MakerVault/pull/206) | Standard **single-filament Creality Print** multi-model plates use validated, placed STL; CFS, painted and modifier workloads retain their original native routes |
| [#208](https://github.com/gavrd7/MakerVault/pull/208) | Adaptive CPU/memory-aware slicing preparation and repeated-mesh reuse; lossless streaming of complete large G-code previews, smaller cached blocks, mobile resume using **Retry remaining layers** |
| [#214](https://github.com/gavrd7/MakerVault/pull/214) | Persistent slicer engine-store startup fixes, digest-verified official Creality/Bambu version discovery, and a profile browser that matches the **currently installed/active** engine release |
| [#215](https://github.com/gavrd7/MakerVault/pull/215) | **Open project (.3mf)** now has a safe *geometry import* fallback for supported external slicer 3MF archives lacking MakerVault's saved-project manifest |
| [#213](https://github.com/gavrd7/MakerVault/pull/213) | **PrusaSlicer 2.9.7** joins OrcaSlicer, Creality Print and Bambu Studio as a fourth native slicing engine; verified MMU, XL and INDX tool mapping, model-local painting, modifiers and compatible combined colour/support/seam/fuzzy operations |

Some PRs were development-only: [#204](https://github.com/gavrd7/MakerVault/pull/204)
and [#217](https://github.com/gavrd7/MakerVault/pull/217) reconciled branches
rather than adding separate UI functions. The prematurely merged
PrusaSlicer [#199](https://github.com/gavrd7/MakerVault/pull/199)
was deliberately reverted by
[#212](https://github.com/gavrd7/MakerVault/pull/212).
The completed, native-binary-tested PrusaSlicer integration is included in
**v1.7.3** via [PR #213](https://github.com/gavrd7/MakerVault/pull/213).
See [Prusa MMU, XL and INDX](slicer/engines.md#prusa-mmu-xl-and-indx-native-materials)
for verified operations, the known native 2.9.7 MMU variable-layer limitation
and the separate physical-printer qualification boundary.

## Open a foreign 3MF safely

1. In MakerVault Slicer, choose **Open project (.3mf)** and select the
   file exported by another slicer. You can also use **Add model**.
2. When it is a supported external 3MF rather than a MakerVault-saved
   project, MakerVault extracts its geometry into a **new single-plate**
   workbench and explains what could not be restored.
3. Reapply your native **printer, process and filament profiles**, tool
   assignments, painted regions, assembly/part structure and other
   manufacturer-specific choices. Do not assume that original foreign
   settings came across.
4. Inspect placement, preview and native G-code before saving or submitting.
   A valid MakerVault-authored project 3MF still restores its retained
   MakerVault project data instead of taking this fallback route.

Malformed/unsafe archives are rejected, not reclassified as external.
See [Models and 3MF](using/models.md) and
[Prepare, paint and slice](slicer/workbench.md).

## Large beds and G-code preview

- **200 model instances** is an upper admission bound, **not a guarantee**
  that 200 intricate models can all slice or fit. Input bytes, source/plate
  triangles, worker memory/CPU, transport bounds and individual engines still
  limit work. Review the placement of every transformed model.
- More than 32 MiB of G-code can use complete-source streamed layer indexing
  rather than only the first file segment. Batches preserve original path
  detail, including on iPhone/mobile; slow loads are possible.
- If Safari/mobile reports a transient error while loading, use
  **Retry remaining layers** to resume from successfully loaded batches.
  Inspect the reported **total layers** and final toolpath. The retry never
  reslices the file or triggers a printer.

See [G-code Library](using/gcode-and-print-submission.md).

## Thumbnails and physical material colours

The shared geometry-based fallback thumbnail can show genuinely empty holes,
cavities, boolean cuts and per-face colour, instead of inferring appearance
from a small collection of extrusion segments. Valid embedded native images
remain preferred; unknown formats are not blindly replaced. New or repaired
thumbnails may differ from earlier cached output.

The displayed material colour normally follows the **assigned loaded physical
filament slot**, then a linked physical spool, then saved/native swatches.
Use a **manual thumbnail-only colour override** only when you need to adjust
the visual representation. This does **not** change Prusa/Orca/Creality/Bambu
toolhead selection, temperature, native material settings or printer database.

## Upgrading and verification

1. Back up the database, uploaded media, encryption keys, `.env` and engine
   storage before changing release images; preserve the current install.
2. Use the matching **v1.7.3 application and slicer GHCR image tags**.
   Keep the normal **four-container** Compose topology;
   from the configured directory run `sudo docker compose pull` and
   `sudo docker compose up -d`, never `down -v`.
3. Check **View engine installations** for active native version and reopen
   **Search official profiles** after switching; saved profiles are not
   automatically rewritten.
4. For a complex plate, verify the generated G-code and its full-layer
   preview before saving or requesting an explicitly confirmed print start.

See [Update MakerVault](administration/updates.md),
[engine manager](slicer/engines.md) and
[slicer troubleshooting](slicer/troubleshooting.md).
