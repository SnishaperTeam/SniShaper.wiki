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
- **User data (config/rules/logs/certificates in `~/.config/snishaper`) is never touched by upgrades or uninstalls**; delete it manually when you no longer need it.
