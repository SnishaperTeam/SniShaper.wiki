[中文](Home) | [English](EN-Home) | [Русский](RU-Home)

# Core Proxy Modes Introduction

SniShaper supports 6 proxy modes to handle different network environments and bypass requirements.

### 1. Transparent (Direct)
- **Architecture**: Client -> Optimization Node -> Target Site.
- **Principle**: Modifies the local DNS resolution or directly connects to the destination IP without terminating the TLS session. Suitable for environments where only DNS poisoning exists.

### 2. MITM (Intermediate)
- **Architecture**: Client -> SniShaper (CA Decryption) -> Target Site.
- **Principle**: Decrypts the request using a local root certificate and then modifies the **Custom Host/SNI** or uses ECH injection before forwarding.
- **Prerequisite**: You must install the local root certificate.
- **Note**: If certificate verification fails, please click "**Reinstall Certificate**" in the settings.

### 3. QUIC (HTTP/3 Replay)
- **Architecture**: Client -> Local H3 Replay -> Target Site.
- **Principle**: The client-to-proxy connection is standard HTTPS, but the proxy-to-destination connection is forced to HTTP/3. It utilizes the scrambling features of `quic-go` to bypass SNI detection.
- **Scenario**: Use when the target site supports H3 (e.g., Google, YouTube) and TLS fragmentation is also ineffective.

### 4. TLS-RF (TLS Fragmentation)
- **Architecture**: Client -> Fragmented Handshake -> Target Site.
- **Principle**: A customized TLS handshake feature blurring scheme. It performs the following:
    - **Multi-layer Fragmentation**: Encapsulates the handshake packets into multiple TLS Record Layers or splits them into multiple TCP segments.
    - **Precise Point Cutting**: Tends to break at the last dot (`.`) of the SNI domain.
    - **Time Delay Interference**: Introduces a small delay (e.g., 50ms) between segments to disrupt real-time firewall reassembly.
    - **Feature Confusion**: Modifies TLS minor version numbers or uses OOB data injection.
- **Note**: Success rate depends on DPI iterations and may decrease over time.

### 5. Server (Reverse Proxy Relay)
- **Architecture**: Client -> Optimization Node (CF Workers / VPS) -> Target Site.
- **Principle**: 
    - **Featureless Connection**: Uses a custom L7 modification (format `/{token}/{target_host}/{path}`) instead of standard proxy protocols.
    - **Traffic Masquerading**: Appears as normal HTTPS traffic. Returns 404 Not Found for invalid tokens.
    - **Security Washing**: Strips identifying headers like `X-Forwarded-For` and removes restrictive CSP policies.
- **Use Case**: Bypassing IP-based blocking or high-latency direct connections.

### 6. WARP (Masque Tunnel Acceleration)
- **Architecture**: Client -> Local WARP Tunnel -> Target Site.
- **Principle**: Uses the built-in `usque.exe` to create a Cloudflare WARP Masque tunnel.
- **Use Case**: Obtaining a clean IP for specific site restrictions (e.g., ChatGPT).
