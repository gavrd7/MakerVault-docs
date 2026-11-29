# Slicer troubleshooting

MakerVault's Model Library, printer monitoring and G-code management work without an installed slicer engine. The slicer is available when the optional combined container and selected native engine are configured and healthy.

| Symptom | What to check |
| --- | --- |
| **No slicer installed or enabled** | Enable the standalone slicer container in the single `docker-compose.yml`; use approved credentials and a reviewed worker image |
| **Slicer service unavailable** | Container health, private network, installer/worker tokens, immutable image identity and engine registry |
| **Engine missing / Install failed** | Exact native engine version, approved source and SHA-256; installer UID's access to persistent engine storage |
| **No compatible profiles** | Engine/version match, machine/nozzle topology, native parent dependencies and profile source |
| **Model invalid / Slice rejected** | Mesh and 3MF integrity, material assignments, native settings and bounded model limits; 200 instances is a maximum admission count, **not** a guarantee a full complex plate will slice |
| **External 3MF project lost its slicer settings** | The post-v1.7.2 external project fallback imports geometry only into one new plate; original manufacturer profiles, paint and editable multi-plate structures must be reapplied |
| **Large preview stopped partway on mobile** | For a release containing PR #208, choose **Retry remaining layers** and check the total layer count; preserve all original toolpaths rather than reslicing or accepting a truncated view |
| **Thumbnail wrong colour / missing cavity** | Confirm source geometry is watertight and a release includes PR #216; check the actual assigned loaded filament slot, linked spool, saved swatch and any thumbnail-only override. Display colour never changes physical tool mapping |
| **Paint not reflected in G-code** | Actual native binary capabilities, selected facet/support/seam/fuzzy settings and tool assignments; visual paint alone is not proof |
| **Unexpected variable layers** | Real G-code Z increments versus requested heights; Prusa 2.9.7 MMU multi-material + object-local variable-layer requests are explicitly incompatible and must not be forced through |
| **Prusa tool/colour mismatch** | Confirm the installed Prusa release, profile-derived MMU versus XL/INDX tool count, independent native filament assignments and source-painted regions; preview-only colour overrides do not select hardware tools |
| **Prusa paint/modifier combination rejected** | Check the exact native effect requested and verify support/seam/fuzzy/modifier geometry; MakerVault refuses unproven combinations instead of dropping changes or trusting G-code completion alone |
| **Prusa native version unavailable** | Confirm a compatible verified Linux runtime exists for the selected engine version; Prusa upstream 2.9.7 offers no official Linux AppImage, so use the supported installer rather than substituting an arbitrary binary |
| **Unexpected flush or prime tower** | Native material changer mode, directional volumes, multiplier, tower placement and firmware commands |
| **Device returns to dashboard** | Use a release containing the slicer's in-place Device modal; closing it should retain your workbench |
| **Upload / Start unavailable** | Compatible printer adapter, printer state, firmware, material/tool mapping and separate print authorisation |

## Safe checks

On the host in the MakerVault deployment directory:

```bash
sudo docker compose config --quiet
sudo docker compose ps
sudo docker compose logs --tail=100 slicer-worker
```

These checks do not start a print. Do not disable identity checks, grant the web app Docker-socket access, use a sample worker image as if it were approved, or run `docker compose down -v` to troubleshoot.

If upgrading from earlier staging/development releases, the old multiple Compose overlays have been retired. Review your private `.env`, former `.slicer-staging.env`, installed engine volume and custom Compose settings before switching. The [single-Compose installation guide](installation.md) and [MakerVault update guide](../administration/updates.md) explain the migration safety boundaries.

When reporting a problem, include the MakerVault version/commit, exact slicer engine/version, printer model/topology, non-secret worker diagnostics and what native G-code did or did not contain. Redact accounts, file names, host addresses and tokens.

## Post-v1.7.2 slicer troubleshooting

The merged shared changes described in [the release-transition guide](../post-v1-7-2.md) are not installed automatically on existing v1.7.2 images. Confirm that a later published application/slicer pair was installed before expecting external 3MF **Open project**, source-geometry thumbnail repair or large-preview resume.

Dense-plate validation can still fail on actual model meshes, source/plate triangle limits, CPU, worker time or native engine constraints. A **200-model** editor limit is not an unlimited resource budget. For slow previews, distinguish a successful slice from a partially loaded toolpath. For mismatched colours, distinguish display-only thumbnails from actual native tool slots and filament presets.

## PrusaSlicer diagnostic checklist

First verify that your MakerVault application release actually includes [Prusa integration PR #213](https://github.com/gavrd7/MakerVault/pull/213); the published v1.7.0 baseline does not. Choose the active verified native Prusa release, then match its printer profile (MMU, XL or INDX), nozzle, source catalogue, process profile and all selected logical filament tools. Saved drafts retain their original source/version identity. For MMU, verify the purge tower is present and that the requested material changes match genuine tool paths; for independent heads, do not apply MMU-only tower assumptions. If a slice fails after adding multiple painting effects or modifier volumes, simplify the combination to isolate the incompatible native request; never remove printer safety/audit checks or silently discard a MakerVault edit. Physical PrusaLink start validation is separate from successful offline slicing.

## Official catalogue version mismatch

The profile browser reads the active installed engine version from the installer whenever official search opens. Installing an additional version without activating it does not change the profile source. Use View engine installations → Switch, then reopen profile search; the matching release should update automatically. Older saved drafts and native profiles retain their original version identity. Never relabel an incompatible native preset as another release. If the catalogue is absent, inspect the official upstream source and installer availability, not only the workspace selection.

## Engine-store startup permissions

Check `docker compose logs slicer-worker`. The image containing the storage migration prepares ordinary root-owned stores automatically; unrelated owners, unsafe write modes, extended ACLs and filesystems that refuse POSIX group changes require review. Keep the engine data and avoid recursive permission changes or `down -v`.
