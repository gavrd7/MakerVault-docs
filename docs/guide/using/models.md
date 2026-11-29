# Models and the 3D viewer

**Goal:** keep the history of a design, inspect printable geometry and send a compatible STL/3MF into MakerVault Slicer.

## Add a model

1. Open the Model Library in **3D Printing** and choose the add-model action.
2. Enter the model name and optionally choose a project.
3. Upload an STL/3MF directly, or create the record and attach an existing file later.
4. Open the model to inspect its revision and linked assets.

A model is the design's record. A model revision identifies a particular iteration. A file is the stored digital asset. This separation lets a revision retain its printable mesh, slicer project and CAD source together.

## Revisions and assets

In **Manage model**, add a revision and attach a compatible existing file. Choose the asset's role: printable model, slicer project, CAD/source, reference or other.

Use **Upload new version** when replacing the design with a new iteration. This creates a new immutable model revision and preserves the previous STL/3MF on its earlier revision. Attaching/detaching a file link does not duplicate or delete the underlying stored asset.

## Link G-code to a model revision

A model revision can reference optional plain-text G-code as its resulting toolpath. Attach an existing G-code file or upload one through the Model Library. This does not replace the STL/3MF source geometry and does not duplicate the underlying asset. Inspect it using the shared viewer and use [G-code library and printer submission](gcode-and-print-submission.md) for printer transfer. Saved G-code is not automatically re-sliced when the model changes.

## Inspect the geometry

Open **View** from the model, Files or Project where supported. Orbit, zoom and pan to examine the model. Reset returns to the initial view; grid, axes, wireframe and fullscreen aid inspection. STL/3MF previews are supported; a CAD source file is not necessarily directly renderable.

The Model Intelligence panel can show dimensions, triangle/vertex counts, surface area, approximate volume, units and mesh-health findings. Printer-fit checks use the owned printer's recorded build volume. Incorrect or missing printer dimensions make that comparison unreliable.

## Understand the limits

- Open edges or non-manifold geometry may need repair in a modelling tool or slicer.
- Approximate volume may be misleading for incomplete or invalid meshes.
- STL files do not reliably encode units; verify the interpreted dimensions before printing.
- Orientation guidance compares six axis-aligned candidates and estimates support risk, contact area and height. It does not test every possible rotation.
- Fitting inside a build volume does not prove the sliced job clears clips, exclusion zones, supports or a brim.

The Model Library analyses geometry locally; the separate **MakerVault Slicer** workspace generates G-code using an installed verified native engine. The viewer does not slice, repair geometry or certify a physical print. Confirm scale, orientation, support, materials and firmware settings using the [slicer guide](../slicer/index.md).

## Open a 3MF created in another slicer (after v1.7.2)

A valid 3MF from another slicer may contain geometry even though it is **not** a MakerVault saved-project 3MF. In an application release including [PR #215](https://github.com/gavrd7/MakerVault/pull/215), selecting **Open project (.3mf)** attempts a safe geometry-only import into a **new single-plate** MakerVault workspace, using the same bounded conversion as **Add model**. The interface tells you that original manufacturer printer/process/filament profiles, native paint and editable multi-part or multiple-plate structure were not restored. Choose profiles and validate tool assignments again before slicing.

MakerVault-created project 3MFs still round-trip their stored project settings. Invalid or unsafe archives must be rejected, not automatically interpreted as a foreign project. The fallback is **not present in v1.7.2**; see [merged post-release changes](../post-v1-7-2.md).

## Saved 3MF settings

Compatible 3MF packages may contain printer/process/filament profiles, layer height, nozzle, infill, wall counts, supports and brim settings. MakerVault reads available saved metadata; it does not calculate missing settings or ensure they match your printer now. Not every 3MF contains the same fields.

Re-analyse existing files when new analysis fields become available, using the analysis action where offered. A saved file remains useful even when analysis has limited information.


<figure markdown>
  ![MakerVault 3D viewer displaying a 3MF model with plate selection, grid, axes and wireframe controls.](../assets/screenshots/model-viewer.png)
  <figcaption>The local STL/3MF viewer.</figcaption>
</figure>

## Send a model to MakerVault Slicer

Open **MakerVault Slicer**, select the installed native engine and its compatible printer/process/filament profiles, then add your saved STL/3MF to the workbench's build plate. Position the model, apply supported settings, slice and inspect G-code. Your stored model revisions remain intact; slicing creates a separate G-code output and never automatically starts a printer.

See [Prepare, paint and slice](../slicer/workbench.md) for the full procedure.
