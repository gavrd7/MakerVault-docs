# Slicer troubleshooting

MakerVault's Model Library, printer monitoring and G-code management work without an installed slicer engine. The slicer is available when the optional combined container and selected native engine are configured and healthy.

| Symptom | What to check |
| --- | --- |
| **No slicer installed or enabled** | Enable the standalone slicer container in the single `docker-compose.yml`; use approved credentials and a reviewed worker image |
| **Slicer service unavailable** | Container health, private network, installer/worker tokens, immutable image identity and engine registry |
| **Engine missing / Install failed** | Exact native engine version, approved source and SHA-256; installer UID's access to persistent engine storage |
| **No compatible profiles** | Engine/version match, machine/nozzle topology, native parent dependencies and profile source |
| **Installer not configured / dropdowns disabled** | Check the paired application/worker images, installer token, and internal `http://makervault-slicer:8091` service URL; the legacy `slicer-worker` alias remains supported |
| **Profile catalogue HTTP 500 / slow to open** | Confirm the active version has an approved exact native catalogue; check application logs for source-resolution errors and verify that the installer responds |
| **Known printer not preselected** | Verify the printer manufacturer/model/nozzle and whether the active native catalogue includes an unambiguous matching machine preset |
| **Generic filament search empty** | Confirm the profile type is Filament, clear or adjust the prefilled model filter, and check that the upstream catalogue contains selectable Generic presets |
| **Release catalogue unavailable / rate limited** | Keep existing engines installed. Cached verified releases may remain available; discovery retries after provider backoff. An optional GitHub token in Settings or the engine manager can increase API quota. |
| **Prusa installation fails** | Check installer logs for signed Flatpak acquisition or private runtime errors. Use engine management to retry after the operation finishes; preserve other engine storage. |
| **Printer submission fails** | Confirm the printer is idle and inspect the existing submission receipt and printer storage before retrying. LAN HTTP and HTTPS support secure submission IDs; HTTPS is recommended for network security. |
| **Model invalid / Slice rejected** | Mesh and 3MF integrity, material assignments, native settings and bounded model limits; 200 instances is a maximum admission count, **not** a guarantee a full complex plate will slice |
| **An imported 3MF needs a profile or settings are missing** | Open **Imported 3MF settings** to review omissions, find a compatible official profile and map source filaments. Some vendor-specific settings and paint cannot be carried over. |
| **Large preview stopped partway on mobile** | Choose **Retry remaining layers** and check the total layer count; preserve all original toolpaths rather than reslicing or accepting a truncated view |
| **Thumbnail wrong colour / missing cavity** | Confirm source geometry is watertight and a release includes PR #216; check the actual assigned loaded filament slot, linked spool, saved swatch and any thumbnail-only override. Display colour never changes physical tool mapping |
| **Paint not reflected in G-code** | Actual native binary capabilities, selected facet/support/seam/fuzzy settings and tool assignments; visual paint alone is not proof |
| **Unexpected variable layers** | Real G-code Z increments versus requested heights; Prusa 2.9.7 MMU multi-material + object-local variable-layer requests are explicitly incompatible and must not be forced through |
| **Prusa tool/colour mismatch** | Confirm the installed Prusa release, profile-derived MMU versus XL/INDX tool count, independent native filament assignments and source-painted regions; preview-only colour overrides do not select hardware tools |
| **Prusa paint/modifier combination rejected** | Check the exact native effect requested and verify support/seam/fuzzy/modifier geometry; MakerVault refuses unproven combinations instead of dropping changes or trusting G-code completion alone |
| **Prusa native version unavailable** | Confirm a compatible publisher-signed Flathub/OSTree Prusa version and matching GNOME runtime are available; do not substitute an arbitrary AppImage or a repackaged binary |
| **Unexpected flush or prime tower** | Native material changer mode, directional volumes, multiplier, tower placement and firmware commands |
| **Device returns to dashboard** | The in-place Device modal should retain your workbench when closed |
| **Upload / Start unavailable** | Compatible printer adapter, printer state, firmware, material/tool mapping and separate print authorisation |

## Safe checks

On the host in the MakerVault deployment directory:

```bash
sudo docker compose config --quiet
sudo docker compose ps
sudo docker compose logs --tail=100 makervault-slicer
# For an unchanged older Compose file, use: sudo docker compose logs --tail=100 slicer-worker
```

These checks do not start a print. Do not disable identity checks, grant the web app Docker-socket access, use a sample worker image as if it were approved, or run `docker compose down -v` to troubleshoot.

If upgrading from earlier staging/development releases, the old multiple Compose overlays have been retired. Review your private `.env`, former `.slicer-staging.env`, installed engine volume and custom Compose settings before switching. The [single-Compose installation guide](installation.md) and [MakerVault update guide](../administration/updates.md) explain the migration safety boundaries.

When reporting a problem, include the MakerVault version/commit, exact slicer engine/version, printer model/topology, non-secret worker diagnostics and what native G-code did or did not contain. Redact accounts, file names, host addresses and tokens.

## Large plates, previews and material colours

Dense-plate admission can fail on actual model meshes, triangles, bed limits, memory, CPU, time or native engine constraints. The **200-model** instance limit does not remove those budgets. A completed native slice and a completely loaded toolpath preview are distinct: if the browser has not loaded every layer, use **Retry remaining layers**.

Source-geometry thumbnails are independent of real tool and material mapping. If the display colour differs from the expected filament, inspect the physical loaded slot, spool link, saved swatch and native tool assignments before changing a preset.

## PrusaSlicer diagnostic checklist

Choose the active verified native Prusa release, then match its printer profile (MMU, XL or INDX), nozzle, source catalogue, process profile and all selected logical filament tools. Saved drafts retain their original source/version identity. For MMU, verify the purge tower is present and that the requested material changes match genuine tool paths; for independent heads, do not apply MMU-only tower assumptions. If a slice fails after adding multiple painting effects or modifier volumes, simplify the combination to isolate the incompatible native request; never remove printer safety/audit checks or silently discard a MakerVault edit. Physical PrusaLink start validation is separate from successful offline slicing.

## Anycubic Slicer Next diagnostic checklist

If Anycubic does not appear in the engine manager, verify the **matching application and slicer release images**, confirm the worker/installer connection, and inspect the source-labelled release catalogue. When the official DEB publisher endpoint is unavailable, only independently reviewed and checksum-pinned community artifacts are eligible. A successful download or native startup cannot substitute for exact-binary feature qualification. Re-check active installed source identity, native printer/process/filament profiles and bed artwork fallback before retrying the slice.

If **painting, modifiers or multiple materials** are unavailable, check the exact installed version and the specific operation or compound job. MakerVault may admit a successful individual effect while rejecting an unqualified mixed edit. A 5–16 logical material *offline* receipt is not evidence of physical ACE slot routing.

If a native job with **different per-object layer schedules and prime tower enabled** is refused (native exit 205 on reviewed 2.0.0.7), choose compatible schedules or explicitly turn off the tower when permitted; MakerVault will not change the setting silently. Stock manual directional flushing values may be ignored by the native executable; do not bypass the restriction. A separately verified alternative tower-purge route is allowed only for its bounded qualifying settings.

Do not infer real printer submission permissions from successful Anycubic offline G-code. See [Anycubic Slicer Next](anycubic.md) and [hardware acceptance issue #37](https://github.com/gavrd7/MakerVault/issues/37).

## UltiMaker Cura diagnostic checklist

- If Cura is unavailable, confirm the application and slicer images are a matching released pair, the server runs the Linux AMD64 slicer image, and an administrator installed and activated an official signed Cura runtime.
- If a nozzle, filament or process is missing, re-open **Search official profiles** and check the active version and exact native printer profile. A similarly named model or an identically named profile from another engine is not interchangeable.
- If a slice completes without the expected support paths, inspect the layers in the G-code viewer. Check support placement, overhang clearance, brush selection and Normal versus Tree support in the selected native profile. A visible brush region does not guarantee that Cura can place a support there.
- If **Uninstall** is unavailable, check administrator access and wait for any queued or running jobs on that version to finish. Do not delete the runtime from disk.

See [UltiMaker Cura](cura.md) for workflows and native limits.

## Official catalogue version mismatch

The profile browser follows the actual **active installed release**, with a cached engine version allowing a prompt modal opening. Installing a different version without activating it does not change the profile source. Use **View engine installations → Switch** to select the intended version; MakerVault refreshes capabilities and profile catalogues after the change. Older saved drafts and native profiles retain their original version identity. Never relabel an incompatible native preset as another release. If the catalogue is absent, inspect the official upstream source and installer availability, not only the workspace selection.

## Engine-store startup permissions

Check `docker compose logs makervault-slicer`. The image containing the storage migration prepares ordinary root-owned stores automatically; unrelated owners, unsafe write modes, extended ACLs and filesystems that refuse POSIX group changes require review. Keep the engine data and avoid recursive permission changes or `down -v`.
