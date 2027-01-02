# Liebreich LocalREST — Zero-Login Git-Native API Client (VS Code / Cursor / Windsurf / VSCodium `.vsix`)

<p align="center">
  <img src="marketplace/icon-256x256.png" alt="Liebreich LocalREST" width="96" />
</p>

**No cloud login. No telemetry. No API keys leaving your machine. Ever.**  
Built for developers leaving forced-login REST clients across **VS Code, Cursor, Windsurf, VSCodium, WSL, and Remote-SSH** — pure JavaScript, **0 runtime dependencies**, and a standalone CI CLI runner (`localrest-cli`).

- **Live Zero-Egress Browser Converter (Try Now — 0 Network Requests):** https://liebreichsoftware.com/apps/localrest/ *(converts Thunder Client export JSON to clean `.http` with automatic `{{vault:*}}` secret masking right in your browser RAM!)*
- **Support & Security Docs:** https://liebreichsoftware.com/support.html · [PRIVACY_AND_SECURITY.md](PRIVACY_AND_SECURITY.md)

![Liebreich LocalREST Hero](marketplace/screenshot-1-hero.png)

---

## Install Now (1 Command — Free Forever Local Core)

Download the verified `v1.0.2` `.vsix` package directly from [GitHub Releases](https://github.com/Liebreich-Software/vscode-localrest/releases/tag/v1.0.2) (works in **VS Code, Cursor, Windsurf, VSCodium, WSL & Remote-SSH**):

```bash
curl -fsSLO https://github.com/Liebreich-Software/vscode-localrest/releases/download/v1.0.2/liebreich-localrest-1.0.2.vsix
curl -fsSLO https://github.com/Liebreich-Software/vscode-localrest/releases/download/v1.0.2/SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt
code --install-extension liebreich-localrest-1.0.2.vsix
```

*(Replace `code` with `cursor`, `windsurf`, or `codium` for your editor. Zero login, zero telemetry.)*

---

## Why Developers Switch to LocalREST

- **Ironclad Zero-Login Promise:** Local single-player is **100% free forever** — unlimited Git-native collections (`*.localrest.json` & `.http`), HTTP/GraphQL/REST runner, response inspector, `{{var}}` interpolation + automatic secret redaction, declarative zero-`eval` assertions, and 1-click local importers.
- **1-Click Local Migration (0 Cloud Upload):**
  - **Thunder Client** export JSON (`colName`, `folders`, `requests[]`, `headers`, `params`, `body`, `auth`, `tests[]`)
  - **Postman Collection v2.1** JSON (nested folders, auth inheritance, `{{var}}`, raw/urlencoded/graphql; JS event scripts skipped safely for zero-`eval` security)
  - **VS Code / RFC `.http` & `.rest`** files (`###` separators, `@var = value`, headers, body, `# @expect`)
  - **OpenAPI 3.0 / 3.1 JSON** (generates ready-to-run endpoint collection + embedded contract schemas)
- **Hardened Security by Default:**
  - `0` runtime npm dependencies, `0` `eval`/`new Function`, strict Webview CSP (`connect-src 'none'`), `<= 10 MiB` streaming cap, prototype-pollution stripping.
  - Cross-origin redirect credential stripping + optional `--block-private` SSRF protection with single pinned DNS lookup (TOCTOU DNS rebinding defense).
  - Tamper-evident encrypted Git secret vault (`.localrest.vault.json`, `AES-256-GCM` + `scrypt N=32768`, authenticated AAD).

---

## Screenshots

| 1-Click Local Importers (Thunder · Postman · `.http` · OpenAPI) | Encrypted Git Secret Vault & OpenAPI Contract Drift |
|---|---|
| ![Importers](marketplace/screenshot-2-importers.png) | ![Vault and OpenAPI Drift](marketplace/screenshot-3-vault-drift.png) |

![Standalone CI Headless Runner](marketplace/screenshot-4-ci-cli.png)

---

## Pricing (Still Zero Cloud Account!)

Instant self-serve checkout via **Stripe** at [liebreichsoftware.com/apps/localrest/#pricing](https://liebreichsoftware.com/apps/localrest/#pricing) (final EUR prices under German `§ 19 UStG`, no VAT charged, zero auto-renewal). Paid features unlock immediately in `v1.0.2` via an **offline Ed25519-signed `EdDSA` JWT license key** verified locally against the pinned Liebreich Software public key (`vscodeKid: fd8daa08e0f15e47`, published at `/api/v1/pro-license/pubkey`) — **zero login, zero phone-home**.

| Tier | Price | Included |
|---|---|---|
| **Local (Free Forever)** | **`€0`** | Unlimited Git-native collections, HTTP & GraphQL runner, response inspector, `{{var}}` interpolation + secret redaction, declarative assertions, `.http` export, and 1-click Thunder Client / Postman v2.1 / `.http` / OpenAPI 3.1 importers. |
| **Team (1-Year License)** | **`€90 / yr`** *(€7.50/user/mo, final § 19 UStG)* | Everything in Local + **OpenAPI 3.0/3.1 Contract-Drift Assertions**, **Encrypted Git Secret Vault** (`AES-256-GCM` + `scrypt` `.localrest.vault.json`), **CI Headless Runner** (`localrest-cli` JUnit XML + SARIF 2.1.0 + SHA-256 receipt), and **Request-Chain Regression Diff**. |
| **Enterprise (1-Year License)** | **`€180 / yr`** *(€15/user/mo, final § 19 UStG)* | Everything in Team + Air-gapped org license pack, custom **mTLS client cert profiles**, and **CWE-1236 formula-safe compliance audit CSV**. |

---

## Try With Included Sample Migration Files

Grab [`samples/sample-thunder-export.json`](samples/sample-thunder-export.json) and paste it directly into our live zero-egress browser converter at https://liebreichsoftware.com/apps/localrest/ — or inspect [`samples/sample-api.localrest.json`](samples/sample-api.localrest.json), [`samples/sample-api.http`](samples/sample-api.http), and [`samples/sample-openapi-3.1.json`](samples/sample-openapi-3.1.json). *(All sample files use synthetic `.invalid` hosts and placeholder variables only.)*

---

## Security, Privacy & Issues

- **Zero-Telemetry Guarantee:** See [PRIVACY_AND_SECURITY.md](PRIVACY_AND_SECURITY.md) and [SECURITY.md](SECURITY.md).
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/Liebreich-Software/vscode-localrest/issues) or `support@liebreichsoftware.com`.
- **Terms & Privacy:** https://liebreichsoftware.com/terms.html · https://liebreichsoftware.com/privacy.html
---

## Enterprise Security, Zero-Egress Trust Pack & B2B Partner Kit

Evaluating this repository for enterprise procurement, CISO review, or agency/ERP integration? Download our primary-source verification pack in one click:

- **1-Page Zero-Egress Security & GDPR AVV (PDF):** [liebreich-zero-egress-security-avv-2027.pdf](https://liebreichsoftware.com/assets/docs/liebreich-zero-egress-security-avv-2027.pdf)
- **2-Page Enterprise CAIQ-Lite v4.0.3 (PDF):** [liebreich-enterprise-caiq-lite-2027.pdf](https://liebreichsoftware.com/assets/docs/liebreich-enterprise-caiq-lite-2027.pdf)
- **CycloneDX 1.5 SBOM Index — 40 Artifacts (JSON):** [liebreich-sbom-index-2027.json](https://liebreichsoftware.com/assets/docs/liebreich-sbom-index-2027.json)
- **1-Page B2B2B Agency, ERP & Sovereign KYB Partner Kit (PDF):** [liebreich-b2b2b-agency-api-partner-kit-2027.pdf](https://liebreichsoftware.com/assets/docs/liebreich-b2b2b-agency-api-partner-kit-2027.pdf)
- **Security Policy & Direct Support:** [SECURITY.md](SECURITY.md) · `support@liebreichsoftware.com` · [liebreichsoftware.com/security.html](https://liebreichsoftware.com/security.html)

© 2027 Liebreich Software · Technical compliance engineering (no legal or tax advice, § 2 RDG; direct EUR prices final per § 19 UStG).
