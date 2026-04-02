[中文](Home) | [English](EN-Home) | [Русский](RU-Home)

# Server Deployment Guide

SniShaper's Server mode is an optional component for bypassing IP-based blocking. It uses a lightweight L7 relay instead of a conventional proxy protocol.

### 1. Cloudflare Workers (Recommended)
This is the easiest deployment method, leveraging Cloudflare's global edge network.

1. Create a Worker at [dash.cloudflare.com](https://dash.cloudflare.com/).
2. Copy the contents of `sni-server/worker.js` into the editor.
3. Add an environment variable `AUTH_SECRET` and set your password.
4. Deploy and get your Worker domain (e.g., `myserver.workers.dev`).

### 2. VPS Deployment (Binary)
For high-performance needs, use the `sni-server` binary.

1. Copy the `sni-server` executable to your VPS.
2. Run with environment variable: `AUTH_SECRET=yourpassword ./sni-server`.
3. It is highly recommended to use **Cloudflare Tunnel** to expose the service to a domain for ECH support.

### 3. Configuration Association
*   **Global Settings**: First, in the "Server Node" tab on the left, fill in your deployed **Server Hostname** and **Auth Secret**.
*   **Rule Application**: In Rule settings, switch the "Operation Mode" of a target group (e.g., Google) to **Server Node**.
*   **Logic**: When a rule hits Server mode, SniShaper automatically modifies the request and sends it to the configured server.
