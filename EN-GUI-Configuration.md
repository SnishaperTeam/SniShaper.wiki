[中文](Home) | [English](EN-Home) | [Русский](RU-Home)

# GUI Configuration Guide

SniShaper aims to provide a zero-configuration experience through a modern GUI. Here are the key configuration sections.

### 1. Main Dashboard
- **Switch Proxy**: Clicking "Start Proxy" initiates the local interception engine.
- **System Proxy**: When enabled, SniShaper automatically sets the system HTTP/HTTPS proxy.

### 2. Rule Management
- **Intelligent Priority System**: SniShaper uses a scoring algorithm to resolve conflicting rules. In general, **Exact Domain > Regex Prefix > Suffix**.
- **Mode Switching**: For each rule group, you can choose from `mitm`, `tls-rf`, `quic`, `migration`, etc.
- **Fake SNI**: Used to bypass GFW's SNI blacklist blocking by replacing the SNI with an allowed domain (e.g., `bing.com`).

### 3. ECH Configuration
- **ECH Mapping**: Automatically fetches and stores the `echconfig` (public name, HPKE config) for target domains.
- **Bootstrap ECH**: When enabled, the software uses built-in DoH to query ECH records for unknown domains.

### 4. Cloudflare IP Pool & Multi-CDN IP Pools
- **Edge Acceleration**: SniShaper intelligently optimizes its connection by periodically testing various Cloudflare edge IPs.
- **IP Management**: You can manually update or clear the IP pool if latency spikes occur.
- **Named IP Pools (v0.5.2+)**: In *Settings → Multi-CDN IP Pools*, add named preferred-IP pools (pool name + IP list), e.g. a `cloudfront` pool for CloudFront sites. The built-in fetch source only covers Cloudflare (managed by the Cloudflare IP Pool card above); pools for other CDNs are manually curated. In the rule editor, toggle the desired pool by name via "Select Named IP Pool"; a rule's `ip_pool` takes precedence over the Cloudflare pool switch. Pools are stored in the `ip_pools` field of `config/settings.json`; `cloudflare` is a reserved name.

### 5. First-Launch Tutorial
- After selecting the language on first launch, a spotlight tutorial highlights the real UI elements: you actually click the "Start Proxy" and "System Proxy" buttons and are guided past the rules, certificate, and TUN settings.
- Once finished (or skipped), a flag is written to the registry at `HKCU\Software\SniShaper` (`tutorial_done`), so the tutorial does not reappear after an app update.
- To replay it later: **Settings → General → Getting Started → Replay Tutorial**. For advanced topics, keep reading this Wiki.

### 6. Layered Rules & Update Protection (v0.6.0+)

Rules live in two layers; a rules update ("Check for Updates") replaces only the upstream layer and never loses your local changes:
*   `rules/config.json`: the **upstream layer**, replaced wholesale by rules updates.
*   `rules/config.user.json`: the **user layer** (created at runtime), storing your edits, additions and deletions; updates never touch it, and it wins on conflict with the upstream layer.

On the Rules page:
*   **"Modified" badge**: the rule comes from upstream, but you changed its parameters locally.
*   **"Custom" badge**: the rule was created manually by you.
*   **Revert to default**: rules with the "Modified" badge offer a history-icon action; after confirmation it discards your local changes and restores the upstream default.

---

> [!IMPORTANT]
> **Configuration Persistence**: All GUI changes are automatically persisted — rule edits go to the user layer (`config.user.json`), so a rules update never overwrites them. You do not need to manually edit any files.
