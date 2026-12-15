# Protocol & Trust Chain

Offutt separates online HTTP serving from offline release authority using hybrid classical + post-quantum cryptography (`SignedCatalogEnvelope` schema v3).

## 1. Five-Layer Cryptographic Trust Chain

1. **Hybrid Ed25519 + ML-DSA-87 Catalog Envelope:**
   - The `Catalog` struct uses deterministic `BTreeMap` fields serialized as canonical JSON (`catalog_json`).
   - `signature_ed25519` signs the exact UTF-8 bytes of `catalog_json` (tagged by `key_id`).
   - `signature_ml_dsa_87` is a NIST FIPS 204 ML-DSA-87 (Category 5) signature with domain-separated context `offutt-catalog-v2` (tagged by `pqc_key_id`).
   - `offutt-server` requires **both** signatures at startup and on every `SIGHUP` reload, rejects epoch regressions, and returns `503 Service Unavailable` on `POST /service/update2` if the catalog expires.
2. **RSA-4096 Payload Metadata (`MetadataSignatureRsa`):**
   - Satisfies ChromiumOS `update_engine` PKCS#1 v1.5 SHA-256 verification over the `CrAU` metadata header against `/usr/share/update_engine/update-payload-key.pub.pem`.
3. **v2 Bound Payload Signatures & Dual Digests (`SHA-256` + `SHA-512`):**
   - Every `PayloadArtifact` records streaming `SHA-256` and `SHA-512` digests.
   - `payload_signature_ed25519` signs `b"offutt-payload-v2:" || SHA256(file) || len_le_u64 || fields`.
   - `payload_signature_ml_dsa_87` signs `b"offutt-payload-pqc-v2:" || SHA256(file) || SHA512(file) || len_le_u64 || fields` under FIPS 204 context `offutt-payload-pqc-v2`.
   - `fields` encodes `(app_id, board, channel, version, source_version)` as length-prefixed UTF-8 so a compromised mirror cannot re-label a payload across boards, channels, or versions.
   - `offutt-ctl sign-payload` produces v1 detached signatures for standalone disk images outside Omaha.
4. **Offline-Signed Freshness Statement (Anti-Freeze):**
   - `freshness_signature_ed25519` and `freshness_signature_ml_dsa_87` (context `offutt-freshness-v1`) bind `(app_id, board, epoch, expires_at_unix)` offline.
   - Every Omaha `<updatecheck>` (including `status="noupdate"`) emits `OffuttEpoch`, `OffuttExpires`, `OffuttFreshnessEd25519`, and `OffuttFreshnessMlDsa87`, preventing replay of stale "no update" responses once expired.
5. **Anti-Rollback Protection:**
   - `resolve_update` refuses to serve releases below `channel.min_allowed_version`, never proposes versions `<= client_version`, and skips deltas sourced below the floor.

## 2. Omaha v3 & HTTP Endpoints

| Endpoint | Method | Description |
| :--- | :---: | :--- |
| `/service/update2` | `POST` | Omaha v3 XML update check (`<= 65536` bytes, rejects `<!DOCTYPE`/`<!ENTITY`, depth `<= 32`). Emits `OffuttEpoch`/`OffuttExpires`/`OffuttFreshness*` and `OffuttSha512`/`OffuttSignature*`. |
| `/api/v1/channels` | `GET` | Channel summary, `latest_version`, `min_allowed_version`, `epoch`, `key_id`, `pqc_key_id`, and `expires_at`. |
| `/api/v1/channels/{channel}/latest` | `GET` | Latest release metadata including `sha512_hex`, `payload_signature_ml_dsa_87`, and dual catalog signatures. |
| `/api/v1/catalog.json` | `GET` | Raw schema v3 `SignedCatalogEnvelope` for independent auditors and mirrors. |
| `/payloads/{filename}` | `GET` | Content-verified payload download with `ETag`, `Cache-Control: immutable`, and HTTP `Range` support (or `302` to S3/R2 SigV4). |
| `/healthz` | `GET` | Liveness and catalog freshness check (`200` healthy / `503` expired). |
| `/metrics` | `GET` | Aggregate Prometheus counters only (zero IP, `machine-id`, `userid`, or RLZ logging). |

See the canonical specification in [`docs/PROTOCOL.md`](https://github.com/TitanHold/Offutt/blob/main/docs/PROTOCOL.md).
