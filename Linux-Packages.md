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
- **用户数据永不被升级或卸载触碰**，可手动删除；存放位置见下节。

## 数据目录与迁移

与 Windows 一致，配置与规则采用**便携式布局**：`config/settings.json` 与 `rules/config.json` 存放在二进制所在目录旁（解压即用、编辑即生效）。证书与日志仍在用户目录 `~/.config/snishaper`。

从旧版本（数据在 `~/.config/snishaper`）升级时，首次运行会自动完成**一次性迁移**：

- `~/.config/snishaper/config/` 与 `rules/` 若存在，整体复制到二进制旁对应目录（旧数据为权威，覆盖发行包种子文件），成功后删除 XDG 侧对应目录；证书目录 `cert` 不迁移。
- 迁移幂等：XDG 侧目录删除后不再重复迁移。
- 二进制目录不可写（如 deb / rpm 安装到 `/usr`，普通用户无写权限）时**跳过迁移，沿用 `~/.config/snishaper`**（与旧行为一致，优雅降级）；解压运行的压缩包 / AppImage 内置降级路径同理自动回退。
