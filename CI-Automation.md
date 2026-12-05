# CI 与 PR 自动化

SniShaper 使用**单一 build 工作流**（microsoft/winget-pkgs 风格）驱动所有 CI 与 PR 机器人，没有 workflow_run 链，没有独立的状态监听工作流。

## 工作流总览

| 文件 | 职责 |
|------|------|
| `.github/workflows/build.yml` | 唯一的构建工作流：直推 main 构建、PR 的 CLA 门禁 + 全矩阵构建 + 机器人调用 |
| `.github/workflows/cla.yml` | 贡献者协议：PR 开启时发布签署指引，评论 `/agree` 后签署、分配审查者并重启 CI |
| `.github/workflows/review-status.yml` | 人工审查状态 → 标签（CHANGES_REQUESTED / APPROVED） |
| `.github/scripts/bots/common.sh` | 共享库：豁免名单、`gh_retry`、`sync_labels` 标签互斥组、`bot_comment` 锚点 upsert |
| `.github/scripts/bots/ci-diagnose.sh` | CI 失败诊断：下载失败任务日志，生成五要素诊断 |
| `.github/scripts/bots/labels.sh` | 标签工具 |
| `.github/workflows/sync-forks.yml` | 每周巡检所有 fork，落后则创建上游同步 PR，已有关联 PR 跳过 |
| `.github/workflows/codeql.yml` | CodeQL 代码扫描（高级设置）：三语言 matrix；java-kotlin 手动构建 gomobile AAR + Gradle 编译后分析 |

已删除：`pr-ci.yml`、`ci-status.yml`（旧的 workflow_run 链设计，已被合并进 `build.yml`）。

## build.yml 触发矩阵

| 事件 | 行为 |
|------|------|
| `push` 到 main | 仅构建（不跑机器人） |
| `pull_request`（opened / synchronize / reopened） | CLA 门禁 → 构建 → 机器人 |
| `workflow_dispatch`（手动） | 仅构建 |

要点：

- **门禁（gate）**：PR 作者在豁免名单中或带 `cla-signed` 标签才放行；否则整个矩阵跳过（中性灰，不是红叉）。
- **并发**：每个 PR 一个并发组（`build-<PR号>`），新推送取消旧的过期矩阵。
- **tests 任务**：已重新引入为 `test & vet` 任务（windows-latest，与构建矩阵并行）：`go vet -tags with_gvisor ./...` + `go test -tags with_gvisor ./...` + 前端 `npm ci` 后 `tsc --noEmit`，并纳入 `ci` 汇总任务的 needs；失败即红 `ci` 检查。`-race` 基准仍由开发者本地跑（`docs/regression-tests.md`、`docs/benchmarks.md`）。
- **android 任务**：Snishaper-Android 冒烟构建（ubuntu-latest）——统一走 `./build.sh --type android --android-build-type debug`（单 ABI 调试 APK：gomobile AAR → 共享前端 android 模式 → Gradle）；纳入 `ci` 汇总任务的 needs。发版流水线另有 `build-android` 任务：注入发版版本号（`versionName`）后跑 `./build.sh --type android` 出正式签名 APK（签名密钥用 `ANDROID_KEYSTORE_BASE64` 等 secrets，缺省回退每次运行生成的临时 keystore），产物 `build/bin/android/apk/universal/release/Snishaper-Android-*.apk` 随发布资产上传。
- **性能基准**：CI 不跑基准（共享 runner 噪声大），由开发者本机用 benchstat 对比验证性能改动，方法见仓库 `docs/benchmarks.md`。
- **ci 任务**：稳定的单点汇总检查名，供分支保护引用。
- **bot-report 任务**：构建结束后由 syntax-review-bot 发评论、写标签。
- **构建产物上传**：matrix-build / darwin / android 任务把产物上传为 workflow artifacts（`build-<platform>-<arch>`、`build-darwin-<arch>`、`build-android-debug-apk`），供人工下载排查。

## CLA 流程（cla.yml + policy-bot）

1. PR 开启 → policy-bot 发布签署指引评论 + `cla-pending` 标签。
2. **作者本人**评论包含 `agree` 的内容 → `cla-signed` 标签 + 确认回复 + 分配审查者（`Snishaper`，跳过作者）+ `reviewers-assigned` 标签。
3. 签署后 cla.yml **rerun 该 PR 的 pull_request 构建运行**（不是 workflow_dispatch——dispatch 的检查结果不会出现在 PR 合并框里；rerun 保留原事件，检查原地落入合并框）。

## 状态机标签

9 个标签，`sync_labels` 自动处理互斥组：

- `{cla-pending, cla-signed}` 互斥
- `{ci-running, ci-failed, ci-passed}` 互斥
- `{changes-requested, approved}` 互斥
- 新一轮 CI（加 `ci-running`）自动清除 `syntax-review`、`changes-requested`、`approved`

一轮生命周期：推送 → `ci-running` →（成功：`ci-passed` + `syntax-review` ／ 失败：`ci-failed` + `changes-requested`）→ 停止。

## CI 失败诊断

CI 失败时，syntax-review-bot 对该轮**新发一条**诊断评论（`<!-- snishaper-bot:ci-diagnostic:<run_id> -->` 锚点），每个失败任务给出五要素：流水线/平台/架构、错误类型、位置、摘要（日志原文行）、任务与运行链接。诊断日志用工作流自带 GITHUB_TOKEN（`actions: read`）经 curl 下载，**不要**加 `Accept: text/plain` 头（日志端点会返回 415）。

## Fork 同步巡检（sync-forks.yml）

每周一 04:19 UTC（北京时间 12:19）运行，也可手动 `workflow_dispatch` 触发；`dry_run=true` 只报告不建 PR。

- 通过 `GET /repos/SnishaperTeam/SniShaper/forks` 枚举全部 fork，跳过 archived / disabled。
- 用 compare API 比较 `fork 默认分支...SnishaperTeam:main`；`ahead_by == 0` 即视为最新。
- 落后者创建 PR：`head=SnishaperTeam:main`、`base=<fork 默认分支>`。若 fork 已有 open PR 且 head 仓库是主仓库（或 head 仓库已删除但 label 为 `SnishaperTeam:main`），跳过创建。
- PR 的 head 是上游默认分支，上游后续提交自动进入同一个 PR，无需重复创建；合并后 fork 即为最新，下一轮不再创建。
- 凭据优先级：`FORK_SYNC_TOKEN` → `RENOVATE_TOKEN` → `GITHUB_TOKEN`。跨仓库建 PR 需要 classic PAT（`public_repo`）；只有 `GITHUB_TOKEN` 时强制进入只报告模式。
- compare 返回 `No common ancestor`（fork 历史被重写）或仓库已不可访问时直接跳过；大响应读取失败时回退到分支 SHA 比较，仍能判定是否落后。
- 单个 fork 的 API 失败记为 warning，不中断整轮；结尾输出 checked / created / skipped 汇总。
- `SnishaperTeam/SniShaper-Fast` 不是 GitHub fork（无 fork 关系），跨仓库 PR 不适用，不在巡检范围内。

## CodeQL 代码扫描（codeql.yml）

高级设置（advanced setup）工作流，matrix 覆盖三种语言，替代默认设置（default setup 与 `.github/workflows/` 里的 CodeQL 工作流互斥——默认设置开启时本工作流被忽略，必须保持关闭）：

- `java-kotlin`（`build-mode: manual`）：Kotlin 代码 `import com.snishaper.core.mobile.*`，这些类只存在于 gomobile 现场生成的 AAR 中，默认设置的 `build-mode: none` 提取不到任何代码（即当初 "No Java/Kotlin code found" 报错的根源）。流水线：JDK 27（匹配 `android/gradle/gradle-daemon-jvm.properties` 的 toolchainVersion）→ 解析 runner 上最新 NDK → 按钉死版本安装 gomobile/gobind → 单 arm64 ABI `gomobile bind` 生成 AAR → CodeQL 跟踪 `:app:compileDebugKotlin` 完成提取。
- `go`（manual）：CodeQL 跟踪 `go build -tags with_gvisor ./...`。
- `javascript-typescript`（none）：免构建直接提取。

触发：push / pull_request 到 main、每周一 03:41 UTC 定时扫描、手动 `workflow_dispatch`。所有 action 按 SHA 固定（带 `# vX.Y.Z` 注释），Dependabot 的 `github-actions` 生态每日检查并自动升级。缓存：Go module 缓存由 setup-go 处理，go-build 编译缓存（按语言分键）与 Gradle 依赖缓存（`cache: gradle`）走 Actions cache；CodeQL 工具缓存由 action 自管。traced 的 Gradle 构建必须带 `--no-build-cache`：`cache: gradle` 连 build cache 一起缓存，FROM-CACHE 的 `compileDebugKotlin` 不产生编译事件，CodeQL 会空提取报错。

## 已知 GitHub 行为（避坑）

- **携带 workflow 文件变更的推送会丢弃自身的 synchronize 触发**——新工作流定义从下一次推送才生效。
- **Dependabot 触发的运行拿不到仓库 secrets**——Dependabot 发起的 `pull_request` 运行不注入 secrets，syntax-bot 的 App 凭据为空。`mark CI running` 与 `bot-report` 两个作业的 `if` 因此加了 `github.actor != 'dependabot[bot]'`：Dependabot 运行中跳过这两步（构建矩阵照常跑），人类触发的运行正常执行状态机。
- **Fork PR 的 `pull_request` 运行同样拿不到仓库 secrets**——`mark CI running` 与 `bot-report` 因此还带 `!github.event.pull_request.head.repo.fork` 守卫：fork PR 跳过这两个作业，构建与测试照常跑。
- **`secrets` 上下文不可用于 job 级 `if`**（报 `Unrecognized named-value: 'secrets'`，工作流 0 作业直接失败）——需要按 secret 是否存在分流时只能在 step 级判断，或改用 `github.actor` 等条件。
- PR 分支的 merge-base 过旧时，与 main 的平行 cherry-pick 会使 merge ref 变脏，synchronize 触发被丢弃。**测试/功能分支务必基于最新 main**。
- 机器人写标签不会重新触发 build（`labeled` 不是触发器类型），因此不存在 标签→工作流→标签 的反馈环。

## 发版公告的 AI 多语言摘要（`_release_pipeline.yml`）

发布流水线在发版后会向公告服务（`/api/notices`）发布应用内公告。公告正文由 AI 总结：`.github/scripts/generate-notice-summaries.ps1` 用 LLM（优先 `LLM_API_KEY` 指向的 OpenAI 兼容 API，回退本地 Ollama）把发版说明的 Changes 部分总结成中文/英文/俄文三份**纯文本**，写入 `notice-summaries.md`（`## zh` / `## en` / `## ru` 三节）；公告步骤解析该文件分别填入 `body` / `body_en` / `body_ru`。LLM 不可用或输出不合法时自动回退为原始 Changes 文本，公告发布步骤 `continue-on-error`，绝不阻塞发版。

## Winget 提交（`_release_pipeline.yml` 的 winget 任务）

正式版（`channel == release`）发布成功后自动向 microsoft/winget-pkgs 提交（或刷新）winget 清单 PR，脚本 `.github/scripts/submit-winget.ps1`（纯 GitHub API，不 clone）：

- **凭据**：优先 `WINGET_APP_TOKEN`（policy-bot App token，fork `SnishaperTeam/winget-pkgs`），回退 `WINGET_USER_TOKEN`（`FORK_SYNC_TOKEN` classic PAT，fork `dongle-china/winget-pkgs`）；用空 PR 探测（返回 422 即有权建 PR）选第一个可用凭据。
- **新包 / 更新判定**：以 **microsoft/winget-pkgs 上游**为准（不看 fork）：`manifests/s/SnishaperTeam/SniShaper` 不存在 → 新包 PR（标题 `New package: SnishaperTeam.SniShaper version X`）；存在 → 更新 PR（标题 `SnishaperTeam.SniShaper version X`）。该版本已在上游发布则直接跳过（幂等，重跑安全）。
- **清单生成**：SHA-256 直接取自发版 API 的 `assets[].digest`；x64/x86/arm64 三个 Inno 安装器（每架构固定 ProductCode）；locale 覆盖 `en-US`（默认）/ `zh-CN` / `ru-RU`，ManifestVersion 1.12.0。本地化文本一律用单引号 YAML 标量输出（文本含 `": "`，纯标量非法，会导致 winget Schema Validation 失败）。
- **PR 复用**：搜索标题含 snishaper 的 open PR，head 仓库属于当前身份的 fork 才复用（改标题/正文并刷新内容），否则从 fork master 新建分支 + PR（先 merge-upstream 同步 fork）。
- **单版本约束**：winget 校验要求每个 PR 只含一个版本目录（多版本直接 `ManifestFailure`）；分支上**上游不存在**的旧版本目录会被删除，上游已发布的版本保留（不会出现在 PR diff 里）。
- **CLA**：轮询 PR 评论最多 15 分钟：policy bot 发 `needsCLA` 模板且尚无 agree 回复时才回 `@microsoft-github-policy-service agree`；已有签署（存在 agree 回复，或 bot 只发校验徽章未要求 CLA）则不回复；超时仅提示，不阻塞发版。
