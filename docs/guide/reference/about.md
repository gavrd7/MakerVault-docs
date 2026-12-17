# About this guide

## Version and scope

This guide describes **MakerVault v1.9.6**, including the independently installed **OrcaSlicer, Creality Print, Bambu Studio, PrusaSlicer, Snapmaker Orca, Elegoo Slicer, Anycubic Slicer Next and UltiMaker Cura** engines in the optional MakerVault Slicer, G-code review, confirmed print submission, live printer/camera integrations, connected devices, MakerTag management and project and BOM templates, stock-aware alternatives and incoming stock orders. It also covers account-level [appearance settings](../using/navigation.md#change-your-appearance). Native engine verification and real printer compatibility are separately qualified; a passing test fixture is not certification of every machine or material combination. The deployment guide uses one `docker-compose.yml` with the standard four-container stack and no optional slicer Compose profile.

Linux with the supplied Docker Compose configuration remains the preferred always-on server deployment. Windows users can also follow the documented Docker Desktop, Docker Desktop + WSL2 integration, or direct WSL2 Docker Engine routes. NAS/Portainer and macOS remain platform-adaptation cases rather than fully validated walkthroughs. No measured minimum hardware specification is claimed.

## Development model

MakerVault is coded entirely through AI systems under human direction. The human maintainer supplies the feature ideas, product priorities and design decisions, and performs the hands-on acceptance checks, bug finding and practical testing used to validate releases.

This means support, investigation and future fixes are dependent on the capabilities of the available AI tooling as well as the quality of reproducible reports and human testing. Automated CI and AI-generated patches are useful checks, but they are not treated as proof that a real-world problem is solved.

## Verification

Content is checked against the source README, environment example, Compose/entrypoint, authentication settings, storage/recovery implementation and frontend workflows. Documentation build/link checks verify presentation and internal references. The v1 release also completed representative off-server backup/restore and clean-server installation acceptance. Hardware/provider testing remains separate for integrations explicitly marked experimental.

The Nginx configuration is a same-host example, and OIDC uses provider-neutral instructions. Neither is a claim that a specific user's domain, certificate or identity provider has been configured or tested.

## Keep it current

Chapters are Markdown files under `docs/guide`. Navigation and theme live in `mkdocs.yml`. The maintainer workflow is described in `docs/GUIDE_MAINTENANCE.md` in the repository. Update the affected chapter with each feature change, then check the guide version and release checklist.

K1/K2 monitoring and camera playback have owner confirmation, including acceptance of the compact camera layout. Other hardware and route/lifecycle checks remain tracked separately, and unvalidated printer adapters are labelled experimental. Screenshots remain sanitised and complement complete written steps so a small UI change does not make the manual unusable.

## Sources

- [MakerVault application repository](https://github.com/gavrd7/MakerVault)
- [MakerVault documentation repository](https://github.com/gavrd7/MakerVault-docs)
- [Docker Engine installation](https://docs.docker.com/engine/install/)
- [Docker Compose](https://docs.docker.com/compose/)
- [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- [Nginx HTTPS configuration](https://nginx.org/en/docs/http/configuring_https_servers.html)

Repository software is AGPL-3.0-or-later. Third-party media keeps its original licence/provenance; application media attribution is available in **About**.
