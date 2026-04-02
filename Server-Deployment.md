# 服务端部署 (Server Deployment)

SniShaper 支持通过 Server 模式绕过基于 IP 的严密封锁。你可以通过两种方式部署中转服务端。

### 1. Cloudflare Workers (推荐)
*   **适用场景**：通过 Cloudflare 的 CDN 网络中转，提供高性能且无需自行运维 VPS。
*   **部署步骤**：
    1.  登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)。
    2.  创建新 Worker，并粘贴 `sni-server/worker.js` 的源码。
    3.  设置环境变量 `AUTH_SECRET` 作为鉴权密码。
    4.  部署后获取 `xxx.workers.dev` 域名。
    5.  在 SniShaper 主界面的「服务端设置」中填写域名与密码。

### 2. VPS 自建 (sni-server)
*   **适用场景**：在自有海外服务器上部署，限制更少。
*   **一键安装脚本 (Ubuntu/Debian)**：
    ```bash
    curl -fsSL https://raw.githubusercontent.com/coolapijust/snishaper/main/server/install.sh | sudo bash
    ```
*   **配合 CF Tunnel**：需要配合 `cloudflared` 使用，以利用软件的ECH和优选ip功能：
    ```bash
    bash <(curl -sSL https://github.com/sky22333/shell/raw/main/dev/cf-tunnel.sh)
    ```

### 3. 配置关联

*   **全局设置**：首先需在主界面左侧的「Server节点」分页中填写你部署好的 **Server 主机名**（如 `myserver.workers.dev`）和 **鉴权密码**（AUTH_SECRET）。
*   **规则应用**：在「规则设置」中，将目标分组（如 Google/Telegram）的「工作模式」切换为 **Server 节点**。
*   **逻辑说明**：当规则命中 Server 模式时，SniShaper 会自动将请求修改并发送至配置的服务端。
