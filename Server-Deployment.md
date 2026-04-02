[中文](Home) | [English](EN-Home) | [Русский](RU-Home)

# 服务端部署指南 (Server-Deployment)

SniShaper 的 Server 模式是可选组件，用于绕过基于 IP 的严密封锁。它通过轻量级的 L7 层协议转换进行转发，而非传统的代理协议。

### 1. Cloudflare Workers (推荐)
通过 Cloudflare 的全球边缘网络实现零成本、高匿名的中转。

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)。
2. 创建一个新的 Worker，并将 `sni-server/worker.js` 的内容复制到编辑器。
3. 添加环境变量 `AUTH_SECRET` 并设置密码。
4. 部署后得到你的 Worker 域名（如 `myserver.workers.dev`）。

### 2. VPS 部署 (二进制文件)
针对高性能需求，可以使用 `sni-server` 二进制程序。

1. 将 `sni-server` 拷贝到你的 VPS。
2. 运行并设置环境变量：`AUTH_SECRET=yourpassword ./sni-server`。
3. 强烈推荐配合 **Cloudflare Tunnel** 将服务映射到域名，以利用 ECH 穿透特性。

### 3. 配置关联

*   **全局设置**：首先需在主界面左侧的「Server节点」分页中填写你部署好的 **Server 主机名**（如 `myserver.workers.dev`）和 **鉴权密码**（AUTH_SECRET）。
*   **规则应用**：在「规则设置」中，将目标分组（如 Google/Telegram）的「工作模式」切换为 **Server 节点**。
*   **逻辑说明**：当规则命中 Server 模式时，SniShaper 会自动将请求修改并发送至配置的服务端。
