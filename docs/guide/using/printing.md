# Printers, filament and spools

!!! tip "Scan a spool RFID tag with MakerVault Terminal"
    In a spool's **Physical Identity** modal, **Scan using terminal** can fill its UID from a paired terminal. Check the correct physical reel, then **Save RFID identity**; scanning does not create or assign an inventory record automatically. See [Terminal interoperability](terminal-interoperability.md).

**Goal:** describe your equipment and materials, then record the physical things you own.

| Record | Meaning |
| --- | --- |
| Printer model | Shared specifications for a machine type |
| Owned printer | Your particular machine, with name, location and connection details |
| Filament product | A material/product/colour definition |
| Filament spool | Filament stock with its own weight, price and identity |
| Reusable spool design | Empty spool hardware specification, manufacturer or 3D-printed |
| Physical reusable spool | One owned refillable reel, with measured tare, location, condition and optional assigned filament |
| Slot | A position in a printer's multi-material system |

## MakerVault Slicer

MakerVault includes an optional native slicing service for **OrcaSlicer, Creality Print, Bambu Studio, PrusaSlicer, Snapmaker Orca, Elegoo Slicer and Anycubic Slicer Next**. Select a compatible installed engine/version and your printer, then choose its native printer, process and filament profiles. Use the shared workbench to arrange, paint, modify and slice models, inspect G-code and explicitly save or send the result to a supported printer.

The engine manager keeps the active native version and official profile catalogue in sync. Known printers can suggest a matching native manufacturer/model, and the **Generic** filament filter searches genuine publisher profiles. Each engine/version retains its own material system and supported combinations; software-only slices do not validate hardware toolchanges or physical purge quality.

See the dedicated [MakerVault Slicer guide](../slicer/index.md), [installation](../slicer/installation.md) and [engine/profile management](../slicer/engines.md). Slicing does not start a print or automatically deduct spool stock.

**Anycubic Slicer Next:** Supports compatible offline slicing, native installed profiles and bed artwork with a procedural fallback. Physical Anycubic ACE feeder/slot assignment and printer submission are not certified by an offline slice. See [engine compatibility](../slicer/anycubic.md).

**UltiMaker Cura:** Install the signed engine in MakerVault, then use the shared Workbench to choose profiles, slice and inspect G-code. A compatible single-tool job can use the standard confirmed printer connection workflow. See [UltiMaker Cura](../slicer/cura.md).

## G-code library and printing from MakerVault

MakerVault provides a shared **G-code library** for plain-text files and **Start print / G-code** per compatible live printer connection. Upload a new file, choose stored MakerVault G-code, or browse existing printer files. Upload-only and start are separate operations; start requires explicit confirmation and current printer readiness. Support varies by adapter and firmware.

See [G-code library and printer submission](gcode-and-print-submission.md).

## Add your printer

1. Open **3D Printing** and choose the add-printer action.
2. In **Add owned printer**, select the manufacturer and model. Use the custom-model option when necessary.
3. Give the machine a recognisable name and location.
4. Review its specifications and save.
5. Use **Manage printer** to correct details later.

A printer model may support a multi-material system without your particular machine having one installed. Record the installed hardware accurately. Add a local host/IP only if an integration needs it; a normal manual printer record does not require a network connection.

Printer catalogue names may come from OrcaSlicer profiles. MakerVault also carries a small supplemental FDM/FFF catalogue for known models that are missing from OrcaSlicer; Creality is the first manufacturer covered this way. Supplemental entries are presence/provenance records first, so technical specifications remain blank unless a reliable source provides them. Resin printers are intentionally outside the MakerVault printer catalogue.

A catalogue entry is not proof of a working live integration or complete build-volume data.

## Add filament, then add a spool

1. Open the filament area and choose **Add filament product** or the open catalogue browser.
2. Search/choose the product or enter a custom manufacturer, material and colour. Review appearance and other details, then save/import.
3. Return to physical spools and choose **Add physical spool**.
4. Select the filament product, enter initial and remaining filament weight, purchase cost/currency and status as appropriate.
5. Choose a storage location, printer assignment or leave it unassigned. Save.

Spool IDs are generated automatically. Two identical reels should be two spool records when you need to track them separately. Colour, manufacturer and material do not uniquely identify a reel. RFID/UID can identify a specific physical spool where available.

Weight fields refer to filament amounts; do not put the combined plastic-reel-and-filament scale reading into a filament-only remaining-weight field without accounting for the empty spool.

## Match a filament to catalogue data

Catalogue matching is optional. A manually created filament remains fully usable when it is **Unmatched**.

Open **Filament details** for a saved product and choose **Match catalogue**. MakerVault ranks candidates using manufacturer, material, product-name aliases and colour information. The catalogue merges SpoolmanDB with verified supplemental manufacturer-backed records, so a result may come from more than one source. Review the source and technical values before applying a match.

A match can fill missing density, nominal/spool weight, nozzle/bed temperatures, drying information, colour metadata and source links. Incoming decimal values are rounded to MakerVault's stored precision before validation, and scheduled enrichment does not silently replace deliberate manual corrections.

After matching, use **Rematch catalogue** to choose another record or **Unmatch catalogue** to remove the link. New reversible matches restore the saved pre-match values when unmatched; older matches without a snapshot keep their current descriptive values rather than guessing. Spool Inventory shows **✓ Matched** or **Unmatched** for the shared filament product behind each physical spool.

The filament colour swatch and the square candidate-selection tick are deliberately separate controls.

## Locations and slots

Create reusable printing locations such as a room, shelf or dry box. Update the placement when moving a spool. A discovered slot may display a material and colour before it has a physical spool linked.

Use **Add to inventory** / **Identify detected physical spool** to choose whether the detected reel is an existing unloaded spool or a genuinely new one. Confirm the physical identity before linking it.

## Optional connections

Live monitoring is implemented for Creality, Moonraker/Klipper, OctoPrint, Bambu Lab local, PrusaLink, Anycubic LAN and FlashForge local. Compatible Elegoo, QIDI, Sovol, Snapmaker U1 and Voron profiles reuse Moonraker. Spoolman, Creality CFS and SimplyPrint provide complementary inventory/service integrations. Most manufacturer hardware remains experimental pending testing; these are implemented adapters, not blanket promises for every model.

K1/K2 monitoring and camera playback have owner confirmation. Add a live source through **Live monitor**; the optional second step offers camera setup. Later, use the separate **Camera setup** printer action. Visible printer/dashboard cards automatically show the last configured enabled camera, with a Fullscreen control and no setup selectors. [Camera instructions](../integrations/printer-cameras.md) explain the transport limits.

Pause, Resume and confirmed Cancel are optional per-source controls for Creality, Moonraker and OctoPrint. Hardware control validation remains separate. See [controls](../integrations/printer-controls.md) and [adapter validation](../integrations/printer-adapter-validation.md).

[Printed parts](printed-parts.md) are created explicitly. Filament tracking does not require saving a model or retaining a part.

[Spoolman setup →](../integrations/spoolman.md) · [Creality CFS →](../integrations/creality.md) · [SimplyPrint →](../integrations/simplyprint.md)


<figure markdown>
  ![3D Printing overview with models, printers, filament, spools, print jobs and analytics.](../assets/screenshots/printing-overview.png)
  <figcaption>3D Printing overview.</figcaption>
</figure>

<figure markdown>
  ![Owned printers showing live state, controls, camera previews and CFS information.](../assets/screenshots/printing-printers-cameras.png)
  <figcaption>Printer cards combine status, optional controls, cameras and loaded material.</figcaption>
</figure>

<figure markdown>
  ![Spool inventory and model library sections of the 3D Printing page.](../assets/screenshots/printing-spools-models.png)
  <figcaption>Spool inventory and model library.</figcaption>
</figure>


## Reusable spool hardware

Reusable spool **hardware** and the **filament stock** loaded onto it are different records. Under **3D Printing → Reusable spools**, create a design for manufacturer-made or 3D-printed hardware, then add your individual physical reel. Record its measured empty (tare) weight, storage location and condition. Assign filament stock when loading a refill, and unassign it later without deleting the spool hardware; assignment history stays with the reel.

Open **Browse manufacturer catalogue** to search known designs, inspect images and provenance, and add a selected design to your collection. Missing measurements remain unknown, and dryer-temperature compatibility needs evidence for the *exact* spool design and material.

### Use a custom spool image

In a catalogue detail view or an owned spool design, select **Add Custom Image**. Choose a file upload **or** enter a public HTTPS image URL, confirm permission to use the image and select **Add Image**. MakerVault validates and caches the image. A personal image overrides the reference image for your own account only; **Remove personal image** restores the reference image or placeholder.

### Expand or correct the catalogue

Use **Suggest New Model** from the catalogue or **Suggest specification correction** from an existing design's details. Supply a source URL and only the known specifications; unknown values should stay blank. An administrator's submission takes effect immediately, while other users' submissions wait for review. Admins can open **Review Suggestions** beside the suggestion button; it lists pending submissions with source links and proposed fields. Approval/rejection removes an item from the pending queue, but does not independently verify suggested specifications.

General web discovery and automatic specification extraction are future enhancements, not part of v1.2.0.
