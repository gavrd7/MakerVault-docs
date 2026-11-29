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

If you pin `MAKERVAULT_IMAGE` in `.env`, change that value to the release you intend to run before pulling. For example:

```dotenv
MAKERVAULT_IMAGE=ghcr.io/gavrd7/makervault:1.7.2
```

## Upgrading with MakerVault Slicer

The standard `docker-compose.yml` includes four long-running services: MakerVault, its separate slicer container, PostgreSQL and Redis. No local builds, extra Compose files or profiles are needed.

```bash
sudo docker compose config --quiet
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
```

Installed native engine binaries and their registry persist in the separate engine-store named volume or bind mount. The image containing the storage migration prepares ordinary root-owned mounts without Compose changes; compliant installer-owned stores are retained. Check `docker compose logs slicer-worker` if the filesystem rejects migration. Never delete engine storage to resolve permissions. Updating the application does not automatically change active native engine versions. The engine manager discovers compatible releases, verifies downloads, switches retained versions and explicitly uninstalls engines. Official profile search follows the active engine version selected by the installer. OrcaSlicer's reviewed custom build and independently published Prusa Linux runtimes retain their own integrity checks.

**Older staging deployments:** the previous Compose overlays are retired. Before upgrading, identify your existing private `.env`, any `.slicer-staging.env`, Docker volumes and installed engine identities. Preserve everything and verify the combined release image and permissions before removing legacy services. Do not run `docker compose down -v`: it can erase database, media, keys and slicer engine storage.

## Changes since the latest tagged v1.7.2 release

The [post-v1.7.2 slicer changes](../post-v1-7-2.md) describe merged but **as yet unreleased** improvements to large plates, Creality single-filament multi-model slicing, lossless mobile G-code preview, external 3MF project geometry imports, source-derived thumbnails and native engine management. Confirm that the relevant **new app and slicer image tags actually exist** before expecting these capabilities; do not install a main-branch source description as though it were a published release. Preserve `.env`, database, encryption keys, media and engine store, and verify native engine version/profile matches after updating.

## Check the result

Sign in, confirm the version, open a project, download a private file and inspect integrations.

`docker compose restart` does not pull a new image, rebuild source or reload changed environment settings.

## If an update fails

Read the application logs first. Preserve the original backup and avoid repeated destructive experiments. If you need to return to an earlier version, restore the matching database, files, key and configuration with that earlier application version on a clean target. Older code may not understand an upgraded database.
