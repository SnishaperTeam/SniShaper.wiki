[中文](Home) | [English](EN-Home) | [Русский](RU-Home)

# Troubleshooting & FAQ

This page summarizes common issues users encounter during the configuration and use of SniShaper.

### 1. Insecure Connection or Certificate Error
- **Cause**: MITM/QUIC modes are active without the local CA root certificate being trusted.
- **Solution**:
    1. Click "Certificate Management" -> "Click to Reinstall Certificate".
    2. Restart your browser.

### 2. Rules Not Taking Effect
- **Rule Expiry**: Built-in rules may become invalid due to network changes or GFW iterations. You can manually fix them (e.g., by changing modes, SNI, or upstream IPs).
- **Check Proxy Status**: Ensure the "Start Proxy" button on the main dashboard has been clicked.

### 3. Cloudflare IP Pool Not Updating
- **Connectivity**: Check your network's ability to reach Cloudflare edge IPs.
- **Manual Reset**: Clear the IP pool and restart the search process.

### 4. Advanced ECH Incompatibility
- **Support**: Not all websites support ECH. If the connection fails consistently even with optimized IPs, try switching to MITM or TLS-RF mode.

### 5. Will a rules update overwrite my custom rules?
- **No**: since v0.6.0 rules live in two layers — `rules/config.json` (the upstream layer, replaced wholesale by updates) and `rules/config.user.json` (the user layer holding your edits/additions/deletions; never touched by updates, wins on conflict).
- **Reverting**: to discard the local changes of a single rule, use the "Revert to default" action (history icon) on the Rules page.
