[中文](Home) | [English](EN-Home) | [Русский](RU-Home)

# macOS 菜单栏应用（SnishaperBar）

SniShaper 在 macOS 上以**菜单栏应用**形式交付：Swift 编写的菜单栏应用（SnishaperBar）负责状态展示与控制，实际的代理引擎由打包在应用内的 headless `snishaper` CLI 二进制承载。

## 架构

*   菜单栏应用**不实现任何代理逻辑**：启动/停止服务、代理与系统代理开关都通过执行 CLI 子命令完成。
*   状态轮询使用 `snishaper status --json` 的稳定 JSON 契约（每 3 秒），不解析人类可读文本。
*   `Info.plist` 中 `LSUIElement=true`：纯菜单栏应用，无 Dock 图标。

## 安装

1.  从 GitHub Release 下载 `SniShaper-macos-<arch>.zip` 并解压，将 `SniShaper.app` 拖入 `/Applications`。
2.  首次运行：**构建产物为 ad-hoc 签名、未公证**，Gatekeeper 会拦截。在 `SniShaper.app` 上右键 →「打开」→ 确认；或系统设置 → 隐私与安全性 →「仍要打开」。
3.  菜单栏出现 ⬢ 图标即运行中。

## 升级

1.  退出菜单栏应用；若服务在运行，先执行 `snishaper stop`（菜单栏退出不自动停止独立的服务进程）。
2.  用新版本 `SniShaper.app` 覆盖旧版本并重新打开。升级**不删除**任何用户数据。

## 卸载

1.  退出菜单栏应用并停止服务。
2.  删除 `SniShaper.app`；手动关闭系统代理（若启用）。
3.  可选：删除 CLI 生成的 `config/`、`rules/`、`log/` 等目录。

## 限制

*   **ad-hoc 签名/未公证**：每次升级后需重新放行 Gatekeeper。
*   开启 TUN / 修改系统代理需要管理员授权（系统代理经 `networksetup` 生效，TUN 依赖 utun）。
*   菜单栏应用当前提供核心控制（服务、代理、系统代理、诊断、日志），完整功能请配合 CLI 使用。

完整构建说明与打包脚本见仓库 `docs/macos-app.md`。
