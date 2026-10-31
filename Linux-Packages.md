[中文](Linux-Packages) | [English](EN-Linux-Packages) | [Русский](RU-Linux-Packages)

# Linux 软件包 (Linux Packages)

除压缩包分发外，SniShaper 为 Linux 提供 `.deb`、`.rpm` 与 AppImage 三种软件包（`amd64` / `arm64`）。打包定义在仓库 `packaging/`，发布流水线（release pipeline）在每次发布时构建并上传到 Release；手动触发的 `linux-packages` 工作流仍可单独产出。

## 格式与支持范围

| 格式 | 覆盖 | 说明 |
| --- | --- | --- |
| `.deb` | Ubuntu 24.04+、Debian 13+ | 含 GUI 与 CLI、desktop 入口、512x512 图标 |
| `.rpm` | Fedora 40+ | 与 deb 同一配置产出 |
| AppImage | 任意发行版 | 单文件免安装，自带依赖，仅含 GUI |
| Flatpak / Snap | — | 暂不提供：沙箱与 TUN/系统代理能力冲突 |

GUI 为 GTK4 + WebKitGTK 6.0；各发行版运行时依赖与包名差异见仓库 `docs/linux-packages.md`。系统代理与 TUN 需要**管理员权限**，普通代理模式无需提权。

## 安装 / 升级 / 卸载

```bash
# deb（升级同命令，原地覆盖）
sudo apt install ./snishaper_<版本>_amd64.deb
# rpm
sudo dnf install ./snishaper-<版本>_amd64.rpm
# AppImage
chmod +x SniShaper-<版本>-amd64.AppImage && ./SniShaper-<版本>-amd64.AppImage
```

- 升级：包管理器只替换 `/usr` 下的包属文件。
- 卸载：`apt remove snishaper` / `dnf remove snishaper`；AppImage 删除文件即卸载。
- **用户数据（配置/规则/日志/证书，位于 `~/.config/snishaper`）永不被升级或卸载触碰**，可手动删除。
