# 安全 / Security

## 安全政策

漏洞报告与处理流程见仓库内的 [SECURITY.md](https://github.com/SnishaperTeam/SniShaper/blob/main/docs/SECURITY.md)（`docs/SECURITY.md`）。
核心库的安全政策见 [snishaper-core/SECURITY.md](https://github.com/SnishaperTeam/snishaper-core/blob/main/SECURITY.md)。

## 安全事件记录

### 2026-11 开发用 CA 私钥泄露事件

- **事件**：一个从未被产品代码引用的开发用 CA 私钥（`build/cert/ca.key`，CN=SniShaper CA）曾在 2026-06 至 2026-08 间误提交进 git 历史，存在于 v1.27 / v1.28 的源码归档中。
- **影响**：该私钥从未被运行时代码加载——应用的证书管理器（certmanager）始终在用户本机运行时自行生成 CA。该密钥无法用于 MITM 任何已安装实例。理论风险仅为"攻击者可用它伪造一个名为 SniShaper CA 的根证书进行社会工程"。
- **处置**：
  1. git 全历史重写移除该文件（35 个 tag 全部重写，`main` 与 `SniShaper-Fast` 已强推）；
  2. 作废该 CA：安装器不再信任、公告指引用户检查并删除同名旧证书；
  3. 发布热更新 **v1.30.3.3**（基于 v1.30.3.2 最小热更面：CI 加固 + linuxdeploy 钉扎 + core v0.8.7-security.1）；
  4. 同步公告：[docs/advisories/2026-11-26-ca-key-exposure.md](https://github.com/SnishaperTeam/SniShaper/blob/main/docs/advisories/2026-11-26-ca-key-exposure.md)（中英双语）。

### 用户自查指引

打开 Windows 证书管理器（`certmgr.msc`）→ 受信任的根证书颁发机构，检查是否存在名为 **SniShaper CA** 且签发日期在 **2026-06-13 至 2026-08-15** 之间的根证书。当前版本的 CA 名称均由本机运行时生成且带有版本化主题，不受此事件影响。如发现上述旧证书，直接删除即可。

## 供应链加固（2026-11）

- 全部 GitHub Actions 改为 SHA 钉扎引用；
- `packaging/fetch-linuxdeploy.sh` 改为按 tag + sha256 校验下载；
- core 仓库新增 SECURITY.md；proxy 对非回环混合端口监听输出警告；订阅缓存文件权限收紧至 0600；
- 证书加载失败时的静默重生成改为显式告警（core v0.8.13）。
