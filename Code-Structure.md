[中文](Code-Structure) | [English](EN-Code-Structure)

# 代码结构 (Code Structure)

面向贡献者与二次开发者的仓库结构说明。约定细节（命名、错误处理、i18n 规则）见仓库根目录的 `AGENTS.md` 与 [docs/CONTRIBUTING.md](https://github.com/SnishaperTeam/SniShaper/blob/main/docs/CONTRIBUTING.md)。

## 技术栈

| 层 | 技术 |
|---|---|
| 后端 | Go 1.27+，Wails v3 绑定 |
| 前端 | React 19 + TypeScript + **HeroUI v3**（`@heroui/react` + `@heroui/styles`，基于 React Aria Components）+ **Tailwind CSS v4** + Vite；`@iconify/react` 图标（Material Symbols / MDI，离线打包） |
| 核心 | Mihomo 衍生核心进程（`with_gvisor` 标签构建，TUN 依赖 gVisor） |
| 核心库 | [snishaper-core](https://github.com/SnishaperTeam/snishaper-core)（代理/规则/DoH/证书/TUN，独立仓库，经 `go.mod` 依赖） |
| 打包 | Windows MSIX（PFX 签名）、跨平台 CLI 12 目标矩阵、Android 通用 APK（gomobile + Gradle，`-Type android`） |

## 目录结构

```
SniShaper/
├── main.go              # 入口：会话守卫（无桌面→内置 CLI 模式）+ Wails 应用装配 + 托盘初始化
├── app/                 # Go 后端应用层
│   ├── app_api.go       #   App 结构体与全部前端绑定 API
│   ├── app_fragment.go  #   TLS 分片参数 API（读取/设置/重置）
│   ├── app_profiles.go  #   配置文件：命名快照（列表/创建/重命名/复制/切换/导入/导出）
│   ├── app_recovery.go  #   启动时恢复上次异常退出遗留的系统代理（崩溃安全）
│   ├── app_diag.go      #   诊断包导出（脱敏快照 + 日志，只读）
│   ├── app_system.go    #   系统代理开关（注册表写入）
│   ├── autostart_*.go   #   开机自启（Windows: 任务计划程序/服务/注册表三种可选方式，见设置页；Linux/macOS: 平台实现）
│   ├── app_tray*.go     #   托盘：构建、会话监听（解锁/Explorer 重启恢复）、reshow
│   └── app_update*.go   #   版本检查（releases.atom 免配额快路径 + GitHub API）、下载（含进度事件与镜像源）与自更新安装
├── core/                # 核心进程管理
│   ├── core_client.go   #   核心进程拉起、RPC 客户端（带 token 鉴权）
│   ├── core_api.go      #   核心内 RPC 服务（Ping/Shutdown 需 token 校验）
│   ├── core_runtime.go  #   核心运行时装配（TUN、证书、规则）
│   └── core_admin_*.go  #   管理员提权
├── common/              # 跨平台工具（打开文件/URL、路径、崩溃日志、共享 TLS 校验类型）
├── internal/rulesguard/ # 数据守卫测试：内置规则覆盖校验（基于 snishaper-core 的 proxy.MatchDomainScore）
├── internal/cliapp/     # CLI 分发器（无构建标签，双 flavor 共享）
│   ├── entry.go         #   Run 入口 + 命令路由（GUI 内置 CLI 模式复用）
│   ├── catalog.go       #   命令目录（help 与 TUI 的单一事实来源）
│   └── tui.go           #   交互面板（仅独立 CLI 二进制默认进入）
├── cli/                 # 独立 headless CLI（构建标签 headless）
│   └── main.go          #   薄壳入口，转调 internal/cliapp
├── updater/             # 便携更新器（Windows，产物 SniShaperUpdater.exe）
│   ├── main.go          #   CLI：-config <json> -package <本地包> -sha256 <哈希>
│   └── …                #   只做 sha256 校验、解压、Authenticode 验证、安装；零网络请求
├── gomobile/            # Android 共享核心绑定（独立 Go module，gomobile bind 出 AAR）
│   └── mobile/          #   绑定层：App 入口 + 订阅/证书/IP 池/IPv6/诊断/配置等 API
├── android/             # Snishaper-Droid Android 应用（Kotlin + Gradle，通用 ABI）
│   ├── app/             #   WebView 壳（AssetServer + WailsJavascriptInterface 桥接共享前端）、
│   │                    #   VpnService TUN、SnishaperEngine（AAR 引擎）；assets/ 内置默认配置与前端
│   └── scripts/         #   build-aar / build-frontend / build-apk 构建脚本（pwsh）
├── frontend/src/        # React SPA，12 个页面
│                        #   Dashboard、Proxies、Rules、Routing、DNS、
│                        #   Evolution、Logs、Connections、Profiles、
│                        #   Settings、About、Welcome
│   ├── components/      #   共享层：Modal、ToastProvider、Sidebar、WindowControls、
│                        #   Tutorial、RuleForm、ECHProfileForm、NAT64ProfileForm
│   ├── theme/           #   仅外观模式（light / dark / system → <html class="dark">）
│   ├── i18n/            #   zh / en / ru 三语文案与 useTranslation
│   ├── lib/             #   icons.tsx（iconify 图标集）、toast.ts、utils.ts
│   └── index.css        #   全局样式，只有 Tailwind + HeroUI 两条 @import
├── common/              # 跨平台工具（打开文件/URL、路径、崩溃日志）
├── rules/config.json    # 站点组规则（有效状态，~3800 行）：MITM/ECH/SNI 伪装配置；可直接手编，更新时自动保留本地修改
├── rules/config.upstream.json # 上游备份（运行时生成，gitignored）：规则更新整体替换；「恢复默认」从这里取回
├── config/settings.json # 应用设置：端口、TUN（栈/网卡名）、外观模式、TLS 分片、Cloudflare IP 等
└── docs/                # build / Platform / 贡献指南 / 协作条款等文档
```

核心代理逻辑（原 `proxy/` 与 `pkg/` 下的 certmanager、cfpool、dohresolver、rules、singtun、tlsfrag）已抽取为独立库 **[snishaper-core](https://github.com/SnishaperTeam/snishaper-core)**，本仓库经 `go.mod` 依赖（当前 `v0.7.0`）。自 v0.4.0 起 `sysproxy` 与 `evolution` 也收进该库：`pkg/sysproxy` 只剩薄封装（委托 core 的 `sysproxy.Manager`），`evolution/` 目录已移除。自 v0.7.0 起规则分有效状态/上游备份两个文件：`rules/config.json` 为可直接手编的有效状态，`rules/config.upstream.json` 为原样上游备份（规则更新整体替换）；用户差量不落盘，按需由两者求差得出，更新时本地修改与手编内容自动保留。详见 [Snishaper-Core 核心库](Snishaper-Core)。

## 数据流

```
前端 (React HashRouter)
   │  Wails 绑定：EventsOn 订阅 + 异步 Go 方法调用
   ▼
App API (app/app_api.go)
   │
   ├──► snishaper-core/proxy  代理服务器（HTTP + SOCKS5 混合端口、模式分发、规则匹配）
   ├──► core/                 核心进程（TUN、gVisor 栈、自动路由、DNS 劫持）
   └──► snishaper-core        证书 / DoH / CF 优选池 / GFWList / TUN 数据面
```

- 前端状态同步：后端通过 `emitFrontendState()` 发出 `app:state` / `app:state_changed` 事件，前端订阅后刷新 UI。
- TLS 分片参数三级回落：规则级 `frag` > 全局 `settings.json` 的 `fragment` 段 > `tlsfrag.DefaultTLSRF*` 预设；`NumRecords=1` 且 `NumSegments>=2` 表示「仅 TCP 分片」（字节不改，切点移到 SNI 之前）。
- TUN 数据面：TUN 只做**域名嗅探重建**（fake-ip 反查失败时读首包嗅探 SNI），**绝不改写 ClientHello** —— TLS 转录哈希覆盖整个握手包，中途改字节会导致 bad record MAC；SNI 伪装只在 TLS 端点侧（MITM 出站重放）进行。
- 上游拨号 DoH 回退：主候选（规则 upstream / CF 优选池 / DoH 解析）全部失败后，用 DoH 重新解析目标域名再试一次（绝不退回系统 DNS —— TUN 下会被劫持成 fake-ip）；仍失败才向客户端回 502，日志带 `502 (local)` 标记，用于区分本地错误与上游透传状态码。
- 核心进程 RPC 隔离：核心与客户端之间用一次性 token 鉴权（`Ping`/`Shutdown` 均需校验），避免重叠实例误杀新核心。
- 上游请求走系统代理：公告、更新检查/下载等所有访问上游服务（GitHub）的请求优先走系统代理（`pkg/sysproxy` 的 `UpstreamProxyFunc()`，探测结果带 TTL 缓存），系统代理不可用时回落直连。
- 自更新分工：主程序负责检查更新（`releases.atom` 快路径避免 GitHub API 限流，有新版才调一次 API）与下载（进度事件 + 镜像源）；更新器 `SniShaperUpdater.exe` 只负责 sha256 校验、解压与安装（`-package`/`-sha256`），自身零网络请求。安装分两种：包内含 Inno 安装器时走 runas 安装流程；扁平便携包（含 `snishaper.exe`、无安装器）则结束应用进程后原地覆盖应用目录，再重新拉起主程序（运行中的更新器先改名让位，旧文件重启后删除；`config/settings.json` 与 `rules/config.json` 属于用户数据，覆盖时保留不动，由应用内页面管理）。

## 前端样式约定

前端已统一到 **HeroUI v3（React Aria Components）+ Tailwind CSS v4**，MUI 与 emotion 已完全移除。

- 组件一律从 `@heroui/react` 导入；复合组件用点号子组件（`Card.Header`、`Modal.Dialog`、`Select.Trigger`、`Table.Row`），不用 v2 的扁平子组件，也不引 `@nextui-org/*`。
- 视觉只由 HeroUI 默认变体、尺寸与默认主题决定：禁止 `sx`、`styled()`、`makeStyles`、`createTheme` 的视觉定制，禁止覆盖 `.heroui-*` BEM 类或 `--heroui-*` / OKLCH 变量。
- HeroUI 不提供布局组件，布局用 Tailwind 工具类（`flex` / `grid` / `gap-*` / `p-*`），且不得侵入 HeroUI 组件内部去改其呈现。
- v3 无需 `<Provider>` 包裹；暗色走官方机制，即 `<html class="dark">`，由 `src/theme/index.ts` 的 `applyThemeMode()` 应用。应用只提供 亮 / 暗 / 跟随系统 三种外观模式（`localStorage.appearance-mode` + 后端 `SetAppearanceMode`），不再提供多套配色主题。
- 交互事件用 React Aria 语义：按钮 `onPress`，开关 `isSelected` + `onChange`，选择器 `selectedKey` + `onSelectionChange`，禁用用 `isDisabled`，加载态用 `isPending`。
- 全局样式只有 `src/index.css` 两行 `@import`（先 `tailwindcss` 后 `@heroui/styles`），不在此之上追加视觉补丁。
- 校验顺序：`cd frontend && ./node_modules/.bin/tsc --noEmit` → `bun run build`。

## 构建与测试

- 全量构建：`.\build_windows.ps1 -Build all -Silent`（加 `-BuildMsix` 出 MSIX 安装包）
- 仅后端 / 前端：`-Build backend` / `-Build frontend`
- Android APK（Snishaper-Android）：`.\build_windows.ps1 -Type android`——gomobile AAR → 共享前端（android 模式）→ 签名 Release APK，产物 `build\bin\android\apk\universal\release\Snishaper-Android-<version>.apk`（Linux/CI 用 `./build.sh --type android`，布局相同）
- Go 编译检查：`go build -tags with_gvisor ./...`
- 前端类型检查（权威）：`cd frontend && ./node_modules/.bin/tsc --noEmit`
- headless CLI：见 [CLI 命令参考](CLI-Reference) 的自建章节

## 贡献须知

- 提交信息使用英文 conventional-commit 风格（`feat:` / `fix:` / `refactor:` …）。
- 新增 UI 文案必须同步补齐 zh / en / ru 三份 i18n JSON，占位符保持一致。
- 安全敏感区（证书、TUN、系统代理、核心 RPC token）改动需维护者审查；成为 collaborator 的条款见 [docs/COLLABORATOR_AGREEMENT.md](https://github.com/SnishaperTeam/SniShaper/blob/main/docs/COLLABORATOR_AGREEMENT.md)。
