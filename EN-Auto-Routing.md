# Auto Routing

The Auto Routing feature in SniShaper is designed to ensure most websites can be connected without manual configuration. When a requested domain does not match any user-defined "Site Rules," the `AutoRouter` automatically determines the processing logic based on the currently configured mode.

Currently, three Auto Routing modes are supported:

---

## 1. Default Mode
**Recommended for most users**

> [!IMPORTANT]
> **Priority Note**: Rules manually defined by the user in the "Rules Panel" have the **highest priority**. The Auto Routing (`AutoRouter`) only intervenes when the requested domain does not match any existing rules.

*   **Workflow**:
    1.  Listen for the requested domain.
    2.  **Rule Matching**: Check if the domain matches any user-defined site rules. If it matches, execute according to the rule and end the routing logic.
    3.  **GFWList Query**: If no rules match, query the built-in local **GFWList**.
    4.  **If not in list**: Connect directly (Direct).
    5.  **If in list**:
        *   Detect if the target is a **Cloudflare** node (queries IP via DoH and compares with CIDR).
        *   **If Cloudflare**: Apply `MITM + ECH Injection` mode; use Cloudflare optimized IP.
        *   **If not Cloudflare**: Apply `TLS-RF` (TLS Fragmentation) mode; use upstream DoH to query IP.

## 2. WARP Fallback Mode
**Suitable for scenarios where more usage of WARP is desired**

*   **Workflow**:
    1.  Basic process is consistent with "Default Mode."
    2.  **Core Difference**: For sites detected as blocked and non-CF, when applying `TLS-RF`, if the TLS fragmentation attempt fails (connection timeout or reset), the traffic is automatically directed to the locally running **WARP Masque tunnel**.
*   **Prerequisite**: WARP must be started and successfully connected in the software.

## 3. Server Fallback Mode
**Suitable for scenarios where more usage of Server is desired**

*   **Workflow**:
    1.  Basic process is consistent with "Default Mode."
    2.  **Core Difference**: For sites detected as blocked and non-CF, the routing engine prioritizes forwarding the traffic via `Server` mode to your configured **upstream Server node**.
*   **Prerequisite**: A valid upstream Server node must be configured in "Settings."

---

## Technical Details

### GFWList Update
Auto Routing relies on the local GFWList database. You can manually trigger an update through the UI to get the latest list of blocked domains.

### Cloudflare Auto-Identification
The software automatically identifies domains belonging to the Cloudflare infrastructure and prioritizes applying ECH injection strategies.

### AutoRouted Tag
In the "Connection Logs," requests processed by Auto Routing are tagged as `AutoRouted`, making it easy for users to trace routing strategies.
If auto-routing fails, you can manually configure a specific rule for that domain.
