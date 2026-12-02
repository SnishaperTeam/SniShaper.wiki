[中文](Linux-Packages) | [English](EN-Linux-Packages) | [Русский](RU-Linux-Packages)

# Linux Packages

Besides the archive distribution, SniShaper ships `.deb`, `.rpm` and AppImage packages for Linux (`amd64` / `arm64`). Packaging definitions live in `packaging/` in the repository; the release pipeline builds and uploads them on every release, and the manually dispatched `linux-packages` workflow remains available for one-off runs.

## Formats and coverage

| Format | Coverage | Notes |
| --- | --- | --- |
| `.deb` | Ubuntu 24.04+, Debian 13+ | GUI + CLI, desktop entry, 512x512 icon |
| `.rpm` | Fedora 40+ | Produced from the same config as the deb |
| AppImage | any distro | Single install-free file with bundled deps, GUI only |
| Flatpak / Snap | — | Not provided: sandboxing conflicts with TUN/system-proxy capabilities |

The GUI needs GTK4 + WebKitGTK 6.0; per-distro runtime dependencies and package-name differences are listed in `docs/linux-packages_EN.md` in the repository. The system proxy and TUN require **administrator rights**; plain proxy mode needs no elevation.

## Install / upgrade / uninstall

```bash
# deb (same command upgrades, replacing files in place)
sudo apt install ./snishaper_<version>_amd64.deb
# rpm
sudo dnf install ./snishaper-<version>_amd64.rpm
# AppImage
chmod +x SniShaper-<version>-amd64.AppImage && ./SniShaper-<version>-amd64.AppImage
```

- Upgrades: the package manager only replaces package-owned files under `/usr`.
- Uninstall: `apt remove snishaper` / `dnf remove snishaper`; for the AppImage, delete the file.
- **User data is never touched by upgrades or uninstalls**; delete it manually when you no longer need it — see the next section for where it lives.

## Data directory and migration

Matching Windows, config and rules use a **portable layout**: `config/settings.json` and `rules/config.json` live next to the binary directory (unpack-and-run, edit-and-apply). Certificates and logs stay in `~/.config/snishaper`.

When upgrading from an older version (data in `~/.config/snishaper`), the first run performs a **one-time migration** automatically:

- If `~/.config/snishaper/config/` and `rules/` exist, they are copied wholesale to the matching directories next to the binary (the old data is authoritative and overwrites the distribution seed files); on success the XDG-side directories are removed. The `cert` directory is not migrated.
- The migration is idempotent: once the XDG-side directories are gone it never runs again.
- When the binary directory is not writable (e.g. a deb / rpm install under `/usr` without root write access), the migration is **skipped and `~/.config/snishaper` keeps being used** (same as before, a graceful fallback); unpacked archives / AppImages fall back the same way.

## Soft-Router Bundle

For soft-router appliances (OpenWrt / Debian-style mini PCs), the release pipeline additionally ships `snishaper-softrouter-<arch>.tar.gz` (`amd64` / `arm64` / `armv7`): a static CGO-free headless CLI bundled with `config/` and `rules/` seed files plus two service scripts — `snishaper.init` (OpenWrt procd) and `snishaper.service` (systemd). The templates live in `packaging/softrouter/` in the repository.

```bash
tar -xzf snishaper-softrouter-amd64.tar.gz -C /opt/snishaper
# OpenWrt (procd)
cp /opt/snishaper/snishaper.init /etc/init.d/snishaper && chmod +x /etc/init.d/snishaper
/etc/init.d/snishaper enable && /etc/init.d/snishaper start
# Debian-style (systemd)
cp /opt/snishaper/snishaper.service /etc/systemd/system/snishaper.service
systemctl daemon-reload && systemctl enable --now snishaper
```

The service scripts run `snishaper --serve` in the foreground; `config/` and `rules/` are read from next to the binary (portable layout). TUN mode requires root.
