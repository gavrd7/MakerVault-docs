# Install and manage MakerVault Slicer

MakerVault v1.9.4 includes **`makervault-slicer`**, a separate container supplied through GHCR. The application, slicer, PostgreSQL and Redis are the **four long-running services**. The **supplied example** names both the Compose service and container `makervault-slicer`, while preserving `slicer-worker` as a legacy network alias. **Existing installations can retain their own Compose service name without any change.** Only those who deliberately replace an older Compose file with the renamed example need the [optional one-time container recreation instructions](../administration/updates.md#upgrading-with-makervault-slicer). They share one Docker network named `makervault`. Only MakerVault's user-facing web/camera ports are published; slicer, PostgreSQL and Redis remain internal.

## Supported platforms

The **MakerVault Slicer image is Linux AMD64 (x86-64) only**. On x86-64 Linux it runs natively as a Linux container; on x86-64 Windows with Docker Desktop or Intel macOS with Docker Desktop, Linux-container execution is possible (host-specific compatibility still needs testing). No native Windows or macOS slicer image is distributed.

The **main MakerVault application** publishes AMD64 and ARM64 images, but the **slicer has no native ARM64 image in v1.9.4**. This includes ARM64 Linux, Raspberry Pi and Apple Silicon hosts. The standard four-container Compose installation therefore is not natively supported on ARM64; the slicer may fail to start even when the main application supports the processor. AMD64 emulation on ARM64 has not been validated as supported. A future ARM64 slicer image would need compatible verified native engine binaries and testing.

## Install the stack

Follow the [Linux installation guide](../getting-started/install.md) for Docker prerequisites and server configuration. In a new deployment directory, generate your private configuration (including four separate application/database/slicer secrets), review server addresses, and start the standard stack:

```bash
sudo docker compose config --quiet
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
```

There are **no Compose profiles, extra YAML overlays or local source builds** in the normal deployment. The slicer worker and engine installer run as separate restricted processes inside the one `makervault-slicer` container. The image containing the storage migration prepares ordinary root-owned bind mounts and named volumes on startup, without a fifth container or additional Compose capabilities.

**Release slicer image:** `ghcr.io/gavrd7/makervault-slicer:1.9.4`. The matching `v1.9.4` release tag automatically publishes both the MakerVault application image and its matching slicer image through one release workflow. The application image includes the reviewed slicer digest, so normal installers do not need to copy image hashes into `.env`. The legacy `0.1.0` image cannot run the combined worker/installer entry point and must not be substituted.

## Install an engine

By default, signed-in users can manage engines, including UltiMaker Cura. An administrator can optionally restrict engine management to administrators. This restriction is off by default.

Open **MakerVault Slicer → View engine installations**. Choose **OrcaSlicer, Creality Print, Bambu Studio, PrusaSlicer, Snapmaker Orca, Elegoo Slicer, Anycubic Slicer Next or UltiMaker Cura**, select a compatible published version, then use **Install**, **Update**, **Switch** or **Uninstall**. The installer verifies the native release and runs compatibility checks before activation. A new MakerVault application image does not automatically upgrade a native slicer.

Refresh Engine Manager to find the reviewed **OrcaSlicer 2.5.4** MakerVault build. If OrcaSlicer is already installed, select the new version explicitly to activate it; older installed versions remain available for rollback. PrusaSlicer uses **official signed Flathub/OSTree** publisher content and the corresponding GNOME runtime, not a custom rebuilt binary. Snapmaker Orca, Elegoo Slicer, Anycubic Slicer Next and UltiMaker Cura are independent native engines: a tested printer-specific version is not a universal installer lock.

For Anycubic Slicer Next, choose an exact approved release in the engine manager. MakerVault prefers the official Ubuntu DEB and may list separately labelled, independently reviewed and SHA-256-pinned community AppImages where the official publisher distribution is inaccessible. A new community release or changed digest is not automatically approved; installing a different source must not silently replace an existing engine. The reviewed community 2.0.0.7 runtime is qualified for selected offline features, not physical ACE or printer submission. See [Anycubic native compatibility](anycubic.md).

For UltiMaker Cura, choose a compatible official signed release in the same engine manager. No separate desktop Cura installation is needed. A version in use by a queued or active slice cannot be removed; previously saved G-code remains in the Library after removal. See [UltiMaker Cura](cura.md).

The active installed engine version determines official profiles. Installing, switching or removing an engine refreshes its version, capabilities and saved native profiles in the workbench. Known printers can preselect an unambiguous native model; the **Generic** filament filter finds actual publisher presets without rewriting their source identity.

The worker and installer authenticate using **different private tokens**. Preserve their strong values in `.env` on upgrades. The installer must agree with the application and worker image identity; do not bypass integrity checks if the UI reports that the installer is unavailable.

## Update safely

Normal updates use the same published images and Compose file:

```bash
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
```

Keep your existing `.env`, database, media, encryption key and slicer engine volumes. If you previously used development Compose overlays, read the [upgrade instructions](../administration/updates.md) before changing your running stack. Never use `docker compose down -v` to upgrade.

## Choose where engines live

By default, installed native engines persist in the Docker volume `makervault_slicer_engines`. In your private `.env`, set `SLICER_ENGINE_STORAGE=/srv/makervault/slicer-engines` to use a custom absolute host directory instead. This is independent of the existing paths for PostgreSQL, Redis, MakerVault media, keys and backups.

A standard root-owned host directory is prepared automatically by the image containing the migration; existing compliant installer-owned directories remain supported. For an **existing** installation, first back up, migrate and verify all installed engine files and the registry; changing the path does not automatically move them. See [Storage](../getting-started/storage.md#prepare-a-custom-slicer-engine-directory).

See [Engines and profiles](engines.md), [Workbench](workbench.md) and [Troubleshooting](troubleshooting.md) for everyday slicing.

### Optional GitHub credentials

Release discovery works without a GitHub token. If multiple installations share an internet connection, the anonymous API quota may be exhausted. An administrator can configure a token in Settings or the engine manager. The saved value is encrypted and is not returned by the API. Alternatively set `MAKERVAULT_GITHUB_TOKEN` in the deployment environment; it takes precedence over the GUI setting. Keep tokens private and use only the access necessary for public release metadata. Verified cached releases remain available during temporary upstream failures; discovery resumes after provider backoff. Do not remove installed engines to recover the catalogue.
