# Update MakerVault

**Goal:** move to the current deployable release while keeping a recoverable copy of your data.

MakerVault uses published application and slicer images from GHCR, managed by one Compose file.

1. Read the release notes/CHANGELOG for changes since your installed version.
2. If upgrading from before v0.7, read [the migration chapter](../advanced/legacy-upgrade.md) first.
3. Make and verify a [complete backup](backup.md), including media and keys.
4. Keep your existing `.env`; never overwrite it with `.env.example`.

## Recommended: update the pre-built GHCR image

From the directory containing your existing Compose configuration (no Git required):

```bash
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs --tail=100 makervault
```

`docker compose pull` downloads the current MakerVault application and slicer images and any newer PostgreSQL/Redis image allowed by the Compose file. `docker compose up -d` then recreates only what needs changing.

If you pin release images in `.env`, use the same release tag for both the application and slicer before pulling. For example:

```dotenv
MAKERVAULT_IMAGE=ghcr.io/gavrd7/makervault:1.9.6
MAKERVAULT_SLICER_WORKER_IMAGE=ghcr.io/gavrd7/makervault-slicer:1.9.6
```

## Upgrading with MakerVault Slicer

The standard `docker-compose.yml` includes four long-running services: MakerVault, its separate slicer container, PostgreSQL and Redis. No local builds, extra Compose files or profiles are needed.

**Compose service names are user-configurable.** The example Compose file now calls the service `makervault-slicer` to match the image and existing container name. **There is no required migration for existing installations:** a private Compose file using `slicer-worker` can continue using that key and its existing URLs indefinitely. The new example retains the legacy `slicer-worker` Docker-network alias, and the image, ports, credentials and persistent engine-store mount do not change.

**Only if you choose to adopt the renamed example:** Docker Compose will treat the renamed key as a different service, which can conflict with the existing `container_name: makervault-slicer`. After finishing active slicing jobs, run `docker rm -f makervault-slicer` once and then `docker compose up -d --remove-orphans`. This recreates a container, **not** the named volume or `SLICER_ENGINE_STORAGE` bind mount; no database, keys or model data are deleted. Continue to avoid `docker compose down -v`. Log commands must use the service name **in your own Compose file** (`docker compose logs makervault-slicer` for the new example, or `docker compose logs slicer-worker` for an unchanged older file).

```bash
sudo docker compose config --quiet
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
```

Installed native engine binaries and their registry persist in the separate engine-store named volume or bind mount. The image containing the storage migration prepares ordinary root-owned mounts without Compose changes; compliant installer-owned stores are retained. Check `docker compose logs makervault-slicer` if the filesystem rejects migration. Never delete engine storage to resolve permissions. Updating the application does not automatically change active native engine versions. The engine manager discovers compatible releases, verifies downloads, switches retained versions and explicitly uninstalls engines. Official profile search follows the active engine version selected by the installer. OrcaSlicer's reviewed 2.5.0, 2.5.3 and 2.5.4 compatibility binaries and PrusaSlicer's official signed Flathub/OSTree installation retain their own integrity checks.

**Older staging deployments:** the previous Compose overlays are retired. Before upgrading, identify your existing private `.env`, any `.slicer-staging.env`, Docker volumes and installed engine identities. Preserve everything and verify the combined release image and permissions before removing legacy services. Do not run `docker compose down -v`: it can erase database, media, keys and slicer engine storage.

Update the MakerVault application and combined slicer images as a matching released pair. Updating the application does not install or upgrade a native engine. To use Cura, install an official signed version in the engine manager. Back up persistent engine storage, verify native profile search and run a test slice before relying on a new engine. See [UltiMaker Cura](../slicer/cura.md) and [Anycubic Slicer Next](../slicer/anycubic.md).

## Verify your slicer after an update

The paired MakerVault application and slicer images carry their own release identity, while native slicer engines remain in persistent engine storage. The same manager offers **OrcaSlicer, Creality Print, Bambu Studio, PrusaSlicer, Snapmaker Orca, Elegoo Slicer, Anycubic Slicer Next and UltiMaker Cura**. No application upgrade silently replaces all active engine versions.

After updating the application and worker, check their health and open **View engine installations** to confirm installed/active versions. Open official profile search for the selected printer: it should use the active engine release and suggest a real matching machine preset where the native catalogue provides one. The **Generic** filament manufacturer option filters native profile results and does not create a new vendor. Inspect machine/nozzle and tool profiles before running a small test slice.

For OrcaSlicer, reviewed 2.5.0, 2.5.3 and 2.5.4 are separately managed and can be switched without replacing the rest of the stack. Hardware-specific material systems require separate physical validation before relying on print-start or purge behaviour.

## Check the result

Sign in, confirm the version, open a project, download a private file and inspect integrations.

`docker compose restart` does not pull a new image, rebuild source or reload changed environment settings.

## If an update fails

Read the application logs first. Preserve the original backup and avoid repeated destructive experiments. If you need to return to an earlier version, restore the matching database, files, key and configuration with that earlier application version on a clean target. Older code may not understand an upgraded database.

## After upgrading to v1.9.6

Update the **application and slicer worker together**. Keep your existing engine store; installed engines do not need to be downloaded again. The managed [Backup & restore](backup.md) workflow is unchanged. If you use the legacy host backup helper instead, it now accepts the standard Compose filenames, including `docker-compose.yml`.

## After upgrading to v1.9.5

Update the **application and slicer worker together** and keep your existing engine store. Installed versions appear independently of upstream release checks in Engine Manager. No engines need to be reinstalled for this upgrade.

If a Cura filament name appears in more than one diameter, choose the diameter required by the signed printer profile. This is separate from nozzle size. Leave the nozzle on **Profile default** unless you need a compatible alternative.

## After upgrading to v1.9.4

Update both MakerVault and `makervault-slicer` to the matching v1.9.4 images. The hotfix lets the restricted installer read Cura’s bundled signature verification key again. It also fixes discovery of releases with dotted version tags for PrusaSlicer and, when matched dynamically, Creality Print, Bambu Studio, Snapmaker Orca and Elegoo Slicer. Existing engine installations and pinned versions are not changed. If an install failed in v1.9.3, retry it in **View engine installations** once both services are updated.

## After upgrading to v1.9.3

Update the application and slicer worker together and keep the existing engine store. In Engine Manager, refresh available releases to download **OrcaSlicer 2.5.4**. Choose it explicitly after installation if you want to switch; existing versions remain available for rollback.

Re-slice affected Creality plates to get output eligible for reviewed CFS submission. Older G-code is not changed by the upgrade. Review the current CFS bay mapping before confirming a print-start.

## After upgrading to v1.9.1

Your account keeps the Original palette in Dark mode until you choose otherwise. Open [Settings → Appearance](../using/navigation.md#change-your-appearance) to try a different mode or palette. If you reopen an older slicer draft and its build plate cannot be resolved, [review the fitted build plate](../slicer/workbench.md#build-plate-selection) before slicing.

## After upgrading to v1.9.0

Existing SMTP settings in `.env` continue to apply until an administrator saves an override. [Test email delivery](../advanced/email.md) before relying on password resets. Each user must [select channels and events](../using/notifications.md) to start receiving alerts.
