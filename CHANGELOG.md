# Changelog

## 1.0.2 — 2026-12-31 (SARIF / Receipt Canonical URL Fix)

### Fixed
- **Canonical URL Parity (`src/core/exporters.js`):** Updated `TOOL_INFO_URI` from `https://liebreichsoftware.com/localrest/` (`HTTP 404`) to `https://liebreichsoftware.com/apps/localrest/` (`HTTP 200`) and bumped `TOOL_VERSION` to `"1.0.2"` so SARIF 2.1.0 `informationUri`/`helpUri` and run receipts resolve cleanly.

## 1.0.1 — 2026-12-30 (Production Key-Pinned Release)

### Changed
- **Live Offline Ed25519 Key Pinning (`src/core/license.js`):** Embedded the public Liebreich Software production Ed25519 SPKI verification key (`vscodeKid: fd8daa08e0f15e47`, `jwksKid: lb-ed25519-50b16adf70182856`, verifiable at `https://liebreichsoftware.com/api/v1/pro-license/pubkey` and `/.well-known/jwks.json`) so Stripe-issued Team & Enterprise `EdDSA` license JWTs activate 100% offline immediately with zero phone-home.
- **Pricing Parity:** Aligned in-extension documentation with instant self-serve EUR Stripe Checkout (`€90/yr` Team, `€180/yr` Enterprise, final prices under German `§ 19 UStG`).

## 1.0.0 — 2026-12-30 (Staged Release Candidate)

### Added
- **Zero-Login Local Core (Free Forever):**
  - Pure-JS zero-dependency VS Code & Open VSX extension (`liebreich-software.liebreich-localrest`).
  - Swiss-editorial Webview panel with strict per-render CSP nonce (`connect-src 'none'`, zero external CDNs).
  - Async-only extension host (`0` `fs.*Sync` calls) with Git-native `TreeDataProvider` and `LocalREST: Local (0 Cloud)` status bar.
- **Universal Importers & `.http` Engine (`src/core/importers.js`):**
  - Thunder Client export JSON importer (`colName`, `folders`, `requests[]`, `auth`, `body`, `tests[]`).
  - Postman Collection v2.1 importer (nested folders, auth inheritance, raw/urlencoded/graphql; JS scripts skipped safely).
  - RFC / VS Code `.http` / `.rest` parser & round-trip serializer (`###`, `@var = value`, `# @expect`).
  - OpenAPI 3.0 / 3.1 JSON importer generating runnable collections + embedded contract schemas.
- **Environment Interpolation & Encrypted Git Secret Vault (`src/core/secretVault.js`):**
  - Loop-safe `{{var}}` resolver (max depth 5, missing/circular diagnostics) with strict secret redaction.
  - `AES-256-GCM` + `scrypt` (`N=32768, r=8, p=1`, random 16B salt + 12B IV, authenticated AAD) `.localrest.vault.json`.
- **HTTP Execution, OpenAPI Contract Drift & CI Exporters (`httpRunner.js`, `contractDrift.js`, `exporters.js`, `bin/localrest-cli.js`):**
  - Real HTTP/HTTPS runner with timeout, redirect cap, cross-origin credential stripping, `<= 10 MiB` response cap, optional SSRF private-network blocking, timing breakdown, and request chaining.
  - Zero-`eval` JSONPath assertions, OpenAPI 3.0/3.1 drift validator, and request-chain regression diff.
  - JUnit XML, SARIF 2.1.0, CWE-1236 safe audit CSV, and SHA-256 run receipts.
- **Fail-Closed Offline Ed25519 License Verifier (`src/core/license.js`):**
  - Staging build keeps `PINNED_PUBLISHER_PUBLIC_KEY_PEM = null` (Team/Enterprise CI features fail strictly closed until release key injection; Free Local stays 100% unlocked forever).

### Security Hardening
- Full SSRF defense: pinned DNS lookup (TOCTOU rebinding protection), URL-normalized/expanded IPv6-mapped (`::ffff:7f00:1`), NAT64, 6to4, Teredo, `fe80::/10`, octal/hex/decimal/shorthand IPv4, `localhost.` & cloud metadata host blocking.
- HTTP smuggling/injection hardening: CRLF/NUL checks, method allowlist, duplicate `Content-Length` stripping, custom API-key redirect stripping, chunked streaming cap, and wall-clock deadline timer.
- Vault & redaction hardening: strict `scrypt` memory/work bounds (`16384 <= N <= 65536`, `128*N*r <= 32 MiB`, `N*r*p <= 524288`), strict base64 & passphrase checks, Billion-Laughs variable expansion cap, header-array redaction, auto-secret extracted chain vars, and `.http` plaintext auth/header masking.
- Contract-drift & importer hardening: OpenAPI `servers` preservation, branching `$ref` budget & cycle guards, `allOf` property union (zero false strict warnings), strict `oneOf` exact-1 matching + parent constraint enforcement, and JSONPath length/token/match caps.
- Exporters, Webview, Extension & CLI hardening: CWE-1236 pipe/LF/BOM/NBSP/ZWSP/fullwidth CSV neutralization, JUnit `className` redaction & XML control stripping, Ed25519 `crit`/`exp>iat`/Enterprise seat checks, masked password input & JSON validation errors & `loadRequest` state reset in Webview, extension-host error guards & double-extension fix, CLI `--flag=value` + strict unknown-flag exit `2` + OpenAPI/baseline validation + redacted `stderr`.
