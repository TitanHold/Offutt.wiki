# Offutt Wiki

> [!WARNING]
> **Status: Alpha — Active Development, Not Ready for Public Use.** `Offutt` is in an early Alpha stage and under active development; APIs, catalog schemas, and CLI flags may change without notice and it is not yet ready for production or public use. Beta builds are planned for Q1 2027. Note: During Alpha, `offutt.ca` hosts static project documentation only—no public live OTA service is active yet.

**Offutt** is the pure-Rust, zero-telemetry, Omaha v3-compatible update server and post-quantum cryptographic release distribution toolkit for **[TitaniumOS](https://github.com/TitanHold/TitaniumOS)** ([titaniumos.org](https://titaniumos.org)).

## Canonical Identifiers

| Parameter | Canonical Value |
| :--- | :--- |
| **Target Board** | `amd64-titanium` |
| **Omaha App ID** | `{717A4105-A3D6-46E2-9E41-717A41050001}` |
| **Planned Production Endpoint** | `https://offutt.ca/service/update2` *(static docs only during Alpha)* |
| **Catalog Envelope Schema** | Schema v3 (`SignedCatalogEnvelope`) |
| **Release Channels** | `stable`, `beta`, `alpha`, `canary` |
| **Catalog & Freshness Signatures** | Hybrid **Ed25519** + NIST FIPS 204 **ML-DSA-87** |
| **Payload Signatures & Digests** | **RSA-4096** (`MetadataSignatureRsa`) + v2 bound **Ed25519** + **ML-DSA-87** + streaming **SHA-256** & **SHA-512** |
| **License** | MIT License (`Copyright (c) 2026 Andrew D. Paolucci`) |

## Workspace Crates

```mermaid
flowchart LR
    CTL["offutt-ctl (Air-Gapped Signer)"] -->|"Schema v3 SignedCatalogEnvelope"| CORE["offutt-core (Crypto, Omaha XML, Storage)"]
    CORE --> SRV["offutt-server (Axum/Tokio HTTP + SIGHUP Reload)"]
    SRV -->|"TLS 1.3 (X25519MLKEM768) Omaha v3"| DEV["TitaniumOS Devices"]
```

- **`crates/offutt-core`**: Deterministic `BTreeMap` catalog model, hybrid Ed25519 + ML-DSA-87 + RSA-4096 verification, streaming SHA-256 & SHA-512 hashing, anti-freeze freshness and monotonic epoch validation, Omaha v3 XML parser/renderer, and local/S3/R2 SigV4 storage abstraction.
- **`crates/offutt-server`**: Pure-Rust Axum/Tokio HTTP server exposing `POST /service/update2`, `GET /api/v1/channels`, `GET /api/v1/channels/{channel}/latest`, `GET /api/v1/catalog.json`, `GET /payloads/{filename}` (HTTP `Range` + immutable caching), `GET /healthz`, and aggregate-only `GET /metrics`.
- **`crates/offutt-ctl`**: Offline release CLI for key generation, catalog initialization, payload publishing, periodic catalog freshness re-signing, and standalone offline verification.

## Wiki Index

1. **[Protocol & Trust Chain](Protocol-and-Trust-Chain)** — Schema v3 catalog envelope, v2 bound payload signatures, offline-signed anti-freeze freshness statements (`OffuttEpoch`/`OffuttExpires`), anti-rollback floors, and Omaha v3 XML/JSON endpoints.
2. **[Deployment & Operations](Deployment-and-Operations)** — Air-gapped key generation, publishing & refreshing catalogs with `offutt-ctl`, systemd/container hosting, Cloudflare R2 / S3 storage options, and TLS 1.3 `X25519MLKEM768` reverse proxy setup.

## Security Disclosures

Report vulnerabilities privately via GitHub Private Vulnerability Reporting on [`TitanHold/Offutt`](https://github.com/TitanHold/Offutt/security/advisories/new), email `security@titanhold.ca`, or `+1 (437) 332-1211` (**Telegram `TitanHoldCA`** / **Signal**). Initial acknowledgement target: **72 hours**. See [SECURITY.md](https://github.com/TitanHold/Offutt/blob/main/SECURITY.md).
