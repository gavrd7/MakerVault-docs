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
MAKERVAULT_IMAGE=ghcr.io/gavrd7/makervault:1.7.3
```

## Upgrading with MakerVault Slicer

The standard `docker-compose.yml` includes four long-running services: MakerVault, its separate slicer container, PostgreSQL and Redis. No local builds, extra Compose files or profiles are needed.

**Compose service-name migration:** The service is now `makervault-slicer`, matching its existing container/image name. Its worker and installer ports, engine-store volume, permissions and startup behaviour do not change; the legacy Docker-network hostname `slicer-worker` is retained as an alias for existing internal clients. When adopting the updated Compose file from a release with the old `slicer-worker` service key, **finish or cancel active slicing jobs first**. Because Docker Compose treats a changed service key as a new service and the existing container has the name `makervault-slicer`, run `docker rm -f makervault-slicer` **once**, followed by `docker compose up -d --remove-orphans` from the installation directory. This recreates only the slicer container and removes the old orphan record; it does **not** delete the persistent `makervault_slicer_engines` volume or configured `SLICER_ENGINE_STORAGE` bind mount. Existing projects, models and database remain untouched. New installations do not need this step. Do not use `docker compose down -v`.


```bash
sudo docker compose config --quiet
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
```

Installed native engine binaries and their registry persist in the separate engine-store named volume or bind mount. The image containing the storage migration prepares ordinary root-owned mounts without Compose changes; compliant installer-owned stores are retained. Check `docker compose logs makervault-slicer` if the filesystem rejects migration. Never delete engine storage to resolve permissions. Updating the application does not automatically change active native engine versions. The engine manager discovers compatible releases, verifies downloads, switches retained versions and explicitly uninstalls engines. Official profile search follows the active engine version selected by the installer. OrcaSlicer's reviewed custom build and independently published Prusa Linux runtimes retain their own integrity checks.

**Older staging deployments:** the previous Compose overlays are retired. Before upgrading, identify your existing private `.env`, any `.slicer-staging.env`, Docker volumes and installed engine identities. Preserve everything and verify the combined release image and permissions before removing legacy services. Do not run `docker compose down -v`: it can erase database, media, keys and slicer engine storage.

## Upgrading to v1.7.3

The [v1.7.3 release guide](../v1-7-3.md) covers included improvements to large plates, Creality single-filament multi-model slicing, lossless mobile G-code preview, external 3MF imports, source-derived thumbnails, native engine management and PrusaSlicer 2.9.7. Use matching **v1.7.3 application and slicer images**. Preserve `.env`, database, encryption keys, media and engine store, and verify native engine version/profile matches after updating.

## Check the result

Sign in, confirm the version, open a project, download a private file and inspect integrations.

`docker compose restart` does not pull a new image, rebuild source or reload changed environment settings.

## If an update fails

Read the application logs first. Preserve the original backup and avoid repeated destructive experiments. If you need to return to an earlier version, restore the matching database, files, key and configuration with that earlier application version on a clean target. Older code may not understand an upgraded database.
