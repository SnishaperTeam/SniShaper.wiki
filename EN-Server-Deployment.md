[中文](Home) | [English](EN-Home) | [Русский](RU-Home)

# Server Deployment Guide

SniShaper's Server mode is an optional component for bypassing IP-based blocking. It uses a lightweight L7 relay instead of a conventional proxy protocol.

### 1. Cloudflare Workers
Use Cloudflare Workers for relay.

1. Create a Worker at [dash.cloudflare.com](https://dash.cloudflare.com/).
2. Copy the contents of `sni-server/worker.js` into the editor.
3. Add an environment variable `AUTH_SECRET` and set your password.
4. Deploy and get your Worker domain (e.g., `myserver.workers.dev`).

### 2. Self-hosted VPS (sni-server)
*   **Use Case**: Deployment on your own overseas server for fewer restrictions.
*   **One-click Install Script (Ubuntu/Debian)**:
    ```bash
    curl -fsSL https://raw.githubusercontent.com/coolapijust/snishaper/main/sni-server/install.sh | sudo bash
    ```
*   **With Cloudflare Tunnel**: Use with `cloudflared` to leverage ECH and IP optimization features:
    ```bash
    bash <(curl -sSL https://github.com/sky22333/shell/raw/main/dev/cf-tunnel.sh)
    ```

### 3. Configuration Association
*   **Global Settings**: First, in the "Server Node" tab on the left, fill in your deployed **Server Hostname** and **Auth Secret**.
*   **Rule Application**: In Rule settings, switch the "Operation Mode" of a target group (e.g., Google) to **Server Node**.
*   **Logic**: When a rule hits Server mode, SniShaper automatically modifies the request and sends it to the configured server.
