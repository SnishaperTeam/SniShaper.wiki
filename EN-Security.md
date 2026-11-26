# Security

## Security Policy

Vulnerability reporting and handling are described in the repo's [SECURITY.md](https://github.com/SnishaperTeam/SniShaper/blob/main/docs/SECURITY.md) (`docs/SECURITY.md`).
The core library policy lives at [snishaper-core/SECURITY.md](https://github.com/SnishaperTeam/snishaper-core/blob/main/SECURITY.md).

## Incident Record

### 2026-11 Development CA Key Exposure

- **What happened**: a development CA private key never referenced by product code (`build/cert/ca.key`, CN=SniShaper CA) was accidentally committed to git history between 2026-06 and 2026-08 and shipped inside the v1.27 / v1.28 source archives.
- **Impact**: the key was never loaded at runtime — the app's cert manager always generates its CA locally on the user's machine. The key cannot be used to MITM any installed instance. The residual risk was theoretical: an attacker could use it to forge a root certificate named "SniShaper CA" for social-engineering purposes.
- **Response**:
  1. full git history rewrite removing the file (all 35 tags rewritten; `main` and `SniShaper-Fast` force-pushed);
  2. the CA is revoked: installers no longer trust it, and the advisory instructs users to check for and remove the old certificate;
  3. hotfix release **v1.30.3.3** shipped (minimal delta on top of v1.30.3.2: CI hardening + pinned linuxdeploy + core v0.8.7-security.1);
  4. full advisory: [docs/advisories/2026-11-26-ca-key-exposure.md](https://github.com/SnishaperTeam/SniShaper/blob/main/docs/advisories/2026-11-26-ca-key-exposure.md) (zh + EN).

### User self-check

Open the Windows certificate manager (`certmgr.msc`) → Trusted Root Certification Authorities and look for a root named **SniShaper CA** issued between **2026-06-13 and 2026-08-15**. Current versions generate their CA at runtime with a versioned subject and are unaffected. If you find such an old certificate, simply delete it.

## Supply-chain Hardening (2026-11)

- all GitHub Actions pin action refs by commit SHA;
- `packaging/fetch-linuxdeploy.sh` downloads by tag and verifies sha256;
- the core repo gained a SECURITY.md; the proxy warns on non-loopback mixed-port listening; subscription cache file permissions tightened to 0600;
- silent CA regeneration on load failure now emits an explicit warning (core v0.8.13).
