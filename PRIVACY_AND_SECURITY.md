# Privacy & Security Policy — Liebreich LocalREST

## 1. Zero Vendor Cloud & Zero Telemetry
- **No Account Required:** There is no sign-up, login wall, OAuth flow, or cloud workspace sync.
- **Zero Telemetry:** LocalREST collects zero analytics, crash reports, usage metrics, or hardware identifiers.
- **Network Egress:** The extension, importers, vault, drift engine, exporters, license verifier, and Webview UI (`connect-src 'none'`) make **zero** outbound connections to Liebreich Software or any third-party vendor service. Outbound HTTP/HTTPS requests are initiated **exclusively** by you to target URLs configured inside your own requests.

## 2. Secret Protection & Vault Cryptography
- **Redaction by Default:** Variables marked `secret: true`, derived Basic Auth Base64 credentials, URL-encoded secret variants, and sensitive headers (`Authorization`, `Proxy-Authorization`, `X-API-Key`, `Cookie`, `Set-Cookie`) are scrubbed to `[REDACTED]` before writing logs, CLI summaries, JUnit XML, SARIF 2.1.0, or CSV exports.
- **Encrypted Git Vault (`.localrest.vault.json`):**
  - Cipher: `AES-256-GCM` with random 12-byte IV and 16-byte authentication tag.
  - Key derivation: `scrypt` (`N=32768`, `r=8`, `p=1`, `keyLen=32`, random 16-byte salt).
  - Authenticated Additional Data (AAD) binds `schema`, `env`, KDF parameters, and sorted `keyNames`. Any 1-byte modification to ciphertext, tag, IV, salt, `env`, or `keyNames` fails decryption strictly.
  - Plaintext secret values are never stored in the vault envelope or `.http` exports.

## 3. Input, Execution & UI Hardening
- **Zero Dynamic Code Evaluation:** No `eval`, `new Function`, or imported Postman JS script execution.
- **Size & Nesting Guards:** `10 MiB` hard ceiling on imported files, JSON parsing, and streaming HTTP response buffers (chunk-enforced + `Content-Length` pre-check); recursion/folder/`$ref`/validation-step/variable-expansion limits prevent stack, CPU, and memory exhaustion.
- **Prototype-Pollution Defense:** `__proto__`, `constructor`, and `prototype` keys are stripped during JSON parsing, schema traversal, variable resolution, HTTP header handling, and JSONPath evaluation.
- **HTTP Safety:** Strict `http:`/`https:` allowlist, method allowlist, CRLF/control-character rejection across URLs/headers/auth, duplicate `Content-Length` smuggling defense, wall-clock request deadline timeout, redirect cap (`<= 10`), cross-origin credential stripping (all sensitive auth headers + custom API-key headers + `Host`), and optional `--block-private` SSRF filter using single pinned DNS lookup (prevents DNS rebinding TOCTOU) while blocking loopback, RFC1918, CGNAT, link-local, metadata, octal/hex/decimal/shorthand IPv4, IPv4-mapped/compatible/translated IPv6 (`::ffff:...`, `::7f00:1`), NAT64, 6to4, Teredo, and `localhost.` variants.
- **Webview Hardening:** Per-render 128-bit cryptographic nonce, `default-src 'none'`, `connect-src 'none'`, zero external CDNs, zero inline event handlers, masked password input for auth secrets, explicit JSON validation errors, and strict HTML escaping.
- **CWE-1236 CSV Neutralization:** Audit CSV cells beginning with `=`, `+`, `-`, `@`, `|`, `\t`, `\r`, `\n`, `\v`, `\f`, or fullwidth formula triggers (including after leading ASCII/Unicode whitespace, BOM, NBSP, or zero-width characters) are neutralized with a leading `'`.
- **CLI Safety:** Unknown CLI flags exit `2` (preventing silent typo bypasses of `--openapi`/`--block-private`), `--flag=value` supported cleanly, invalid OpenAPI/baseline files exit `1`, and `stderr` is redacted against active secrets.

## 4. Offline Ed25519 License Verification
- Optional Team and Enterprise license keys are verified **strictly offline** using Node.js `crypto.verify` with Ed25519 (`alg === "EdDSA"` only).
- Workspace settings cannot override the pinned publisher public key.
- In staged builds, `PINNED_PUBLISHER_PUBLIC_KEY_PEM` is intentionally `null` so paid gates fail strictly closed until the release build embeds the publisher's offline-generated Ed25519 SPKI key.

## 5. Contact
Security inquiries: `support@liebreichsoftware.com`
