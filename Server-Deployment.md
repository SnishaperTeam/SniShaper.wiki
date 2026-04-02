[中文](Home) | [English](EN-Home) | [Русский](RU-Home)

# 服务端部署指南 (Server-Deployment)

SniShaper 的 Server 模式是可选组件，用于绕过基于 IP 的严密封锁。它通过轻量级的 L7 层协议转换进行转发，而非传统的代理协议。

### 1. Cloudflare Workers 
通过 Cloudflare Workers实现中转。

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)。
2. 创建一个新的 Worker，并将 `sni-server/worker.js` 的内容复制到编辑器。
3. 添加环境变量 `AUTH_SECRET` 并设置密码。
4. 部署后得到你的 Worker 域名（如 `myserver.workers.dev`）。

### 2. VPS 自建 (sni-server)
*   **适用场景**：在自有海外服务器上部署，限制更少。
*   **一键安装脚本 (Ubuntu/Debian)**：
    ```bash
    curl -fsSL https://raw.githubusercontent.com/coolapijust/snishaper/main/sni-server/install.sh | sudo bash
    ```
*   **配合 CF Tunnel**：需要配合 `cloudflared` 使用，以利用软件的 ECH 和优选 IP 功能：
    ```bash
    bash <(curl -sSL https://github.com/sky22333/shell/raw/main/dev/cf-tunnel.sh)
    ```

### 3. 配置关联

*   **全局设置**：首先需在主界面左侧的「Server节点」分页中填写你部署好的 **Server 主机名**（如 `myserver.workers.dev`）和 **鉴权密码**（AUTH_SECRET）。
*   **规则应用**：在「规则设置」中，将目标分组（如 Google/Telegram）的「工作模式」切换为 **Server 节点**。
*   **逻辑说明**：当规则命中 Server 模式时，SniShaper 会自动将请求修改并发送至配置的服务端。
