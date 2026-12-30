# Security Policy — `Liebreich LocalREST`

## Zero-Telemetry & Hardening Summary
- **0 runtime dependencies**, **0 telemetry**, **0 vendor cloud calls**.
- Strict Webview CSP (`default-src 'none'; connect-src 'none'`, per-render 128-bit nonce).
- Zero `eval` / `new Function` (imported Postman JS event scripts are skipped safely).
- Optional `--block-private` SSRF protection with single pinned DNS lookup (prevents TOCTOU DNS rebinding across IPv4/IPv6/NAT64/6to4/Teredo/metadata hosts).
- Encrypted `.localrest.vault.json` uses `AES-256-GCM` + `scrypt` (`N=32768, r=8, p=1`) with authenticated AAD binding.
- Optional Team/Enterprise Ed25519 keys verify strictly offline (`alg === "EdDSA"`).

## Reporting a Vulnerability
Email `support@liebreichsoftware.com` with subject `[SECURITY] vscode-localrest`.
Please do not post unpatched vulnerabilities or live credentials in public GitHub issues.
Target initial acknowledgement: within 2 business days (Mon–Fri, CET/CEST).
