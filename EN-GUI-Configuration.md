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

**Respect System Hosts (DNS page)**: enable *Respect System Hosts* to consult the OS hosts file before resolving a domain. Mapped names use the hosts address directly without DoH/system DNS, names blocked in hosts (for example mapped to `0.0.0.0` / `127.0.0.1`) stay unresolved, and mapped names bypass proxy rules/upstreams. The behavior also applies under TUN mode (DNS returns the hosts address instead of a fake-ip) and picks up hosts edits without a restart. The switch is stored as `respect_system_hosts` in `config/settings.json`.

### 5. First-Launch Tutorial
- After selecting the language on first launch, a spotlight tutorial highlights the real UI elements: you actually click the "Start Proxy" and "System Proxy" buttons and are guided past the rules, certificate, and TUN settings.
- Once finished (or skipped), a flag is written to the registry at `HKCU\Software\SniShaper` (`tutorial_done`), so the tutorial does not reappear after an app update.
- To replay it later: **Settings → General → Getting Started → Replay Tutorial**. For advanced topics, keep reading this Wiki.

### 6. Layered Rules & Update Protection (v0.7.0+)

Rules live in two files; a rules update ("Check for Updates") replaces only the upstream backup and never loses your local changes:
*   `rules/config.json`: the **effective state** (hand-editable working file) — GUI edits and hand edits alike are stored here.
*   `rules/config.upstream.json`: the **upstream backup** (created at runtime), replaced wholesale by rules updates.
*   The diff between the two is your local change set; updates re-apply it on top of the new upstream, and your local version wins on conflict.

On the Rules page:
*   **"Modified" badge**: the rule comes from upstream, but you changed its parameters locally.
*   **"Custom" badge**: the rule was created manually by you.
*   **Revert to default**: rules with the "Modified" badge offer a history-icon action; after confirmation it discards your local changes and restores the upstream default.

### 7. Live Connection Viewer

The "Live Connections" page in the sidebar (v0.9+) shows the connections currently flowing through the core in real time:

*   **Connection details**: host (domain or IP), destination (dialed ip:port), matched rule, effective proxy mode, up/down traffic counters, connection age, and state.
*   **Search & copy**: the search box filters live by host / rule / mode; each row has a one-click copy of its JSON details for troubleshooting.
*   **Honest rendering**: unknown or unavailable fields render as "—" instead of being presented as confirmed data.
*   **Bounded memory**: the core-side connection registry is capped at 4096 entries; the oldest finished connections are evicted, so it never grows without bound.

### 8. Rule Match Explanation

The "Test domain" button at the top of the Rules page (v0.9+): enter a domain (optionally a process name) to simulate how it would be handled.

*   **Consistent with the real engine**: the simulation runs through the exact same matching pipeline as real connections (process rules, auto-routing fallback, MITM downgrade included), so there are never two conflicting implementations.
*   **Result contents**: the matched rule, effective mode, source (manual/auto/default), upstream, DNS mode, Fake SNI, ECH, plus the candidate rules ranked by priority with their scores (exact > regex > keyword > suffix; a longer pattern wins within a class).
*   **Clearly marked as simulated**: the result carries a "Simulated" badge — it is a prediction, not the decision made for a real connection.

### 9. Diagnostic package export

The "Diagnostics" button on the Logs page (v0.9+) exports a zip for bug reports in one click:

*   **Preview before export**: the dialog lists the included files (diagnostics snapshot, sanitized configs, sanitized logs) and the redacted fields.
*   **Automatic redaction**: API keys, URL credentials, query-parameter tokens and bearer tokens become `[REDACTED]`; source config files are never modified.
*   **Read-only export**: exporting only reads runtime state and configs, so a failure never affects the running proxy.
*   Package format: `docs/diagnostics-export_EN.md` in the repository.

### 10. Automatic Network Recovery After a Crash

At startup the app automatically detects system proxy settings left behind by an unexpected exit or crash (v0.9+):

*   **Safe recovery**: the leftover system proxy is disabled only when it still matches the marker recorded when the app enabled it — only changes verifiably made by SniShaper are ever restored.
*   **User settings are never overwritten**: if the system proxy has since been changed by you or another program, it is left untouched and only reported in the UI.
*   **Visible results**: detection and recovery are surfaced through UI notifications and logs; a failed recovery (e.g. missing administrator rights) shows an actionable error message.
*   Nothing happens when there is no leftover state (clean shutdown, or system proxy was never enabled).

### 11. Configuration Profiles

The "Configuration Profiles" tab at the top of the "Subscriptions" page saves named configuration snapshots for different networks or scenarios (card-grid layout; the active profile is highlighted with a check mark):

*   **Full toolset**: create from current, rename, duplicate, switch, import, export and delete (non-active profiles only; deletion asks for confirmation); each profile stores its own rules (including per-site-group DNS modes), upstreams and port.
*   **Safe switching**: switching stops the proxy and drops active connections, snapshots the current config back into the outgoing profile (unsaved edits are kept), then replaces the live config with the target profile. Restart the proxy manually afterwards (the UI says so).
*   **Validated imports**: imported files are checked through the same load pipeline as live matching; invalid or future-version profiles are rejected with the reason shown.
*   **Opt-in and isolated**: installations that never use profiles are completely unaffected; storage layout and export format are documented in `docs/profiles.md` in the repository.

### 12. Configuration Migration Report

When loading the configuration at startup involves a version migration, field fixes, backups or validation findings, a dismissible migration report appears at the top of the dashboard:

*   **Graded content**: applied changes (info), warnings (yellow), errors (red — the configuration could not be migrated safely and was left untouched).
*   **Upgrade protection**: a configuration version newer than this build refuses to load with a "upgrade SniShaper first" message — never a silent downgrade.
*   **Automatic backups**: the original config files are backed up before a migration rewrites them; the backup paths are shown with the report.
*   Nothing is displayed when no migration happened. Rule-file imports (the profiles feature) validate through the same pipeline.

---

> [!IMPORTANT]
> **Configuration Persistence**: All GUI changes are automatically persisted — rule edits go to the effective rules file (`rules/config.json`), so a rules update never overwrites them. You do not need to manually edit any files.

### 13. Announcements

The announcement strip at the top of the dashboard shows official maintenance notices, release updates and subscription changes, fetched from `https://jetcpp.ccwu.cc/api/notices` with a 10-minute cache:

*   **Unread first**: the strip always shows the newest unread announcement; "View all" opens the history list and the close button marks the current one as read.
*   **History archive**: history is sorted by publish time (pinned first); expired announcements stay listed but are dimmed.
*   **Multilingual**: each announcement ships Chinese, English and Russian texts, following the UI language with Chinese fallback.
*   **Offline fallback**: when the fetch fails, the local cache (`config/notices_cache.json`) is used with a staleness notice; nothing is shown when nothing was ever fetched.
*   **Fetch order**: local proxy (when the proxy runs) → direct → CDN mirror, so censored networks need no extra configuration.

### 14. Listen Address

The "Listen Address" input on the Settings page (next to the port setting) controls the address the local proxy binds to, stored as `listen_address` in settings.json (default `127.0.0.1`):

*   **Accepted values**: an IPv4 / IPv6 address, or empty for the default. The frontend does a basic format check, the backend `net.ParseIP` check is authoritative, and saving an invalid address shows an error toast.
*   **All interfaces**: with `0.0.0.0` (all IPv4) or `::` (all IPv6), local consumers such as the system proxy and TUN still point at `127.0.0.1`, so no extra configuration is needed.
*   **Wiring**: after saving, a running proxy restarts on the new address (otherwise the config reloads); the dashboard connection info and the CLI `status` output show the actual address.
