# Deployment & Operations

This guide summarizes air-gapped key management, catalog publishing, freshness rotation, and hosting `offutt-server`. For complete configuration templates, see [`docs/DEPLOYMENT.md`](https://github.com/TitanHold/Offutt/blob/main/docs/DEPLOYMENT.md).

## 1. Air-Gapped Key Generation

Keep private signing keys (`offutt-ed25519.key`, `offutt-mldsa87.key`, `update-payload-key.pem`) strictly offline:

```bash
offutt-ctl keygen --out-dir ./offutt-keys --rsa-bits 4096
```

- Deploy `offutt-ed25519.pub` and `offutt-mldsa87.pub` to `/etc/offutt/` on the server and `/usr/share/update_engine/` in TitaniumOS images.
- Deploy `update-payload-key.pub.pem` to `/usr/share/update_engine/update-payload-key.pub.pem` in TitaniumOS images.

## 2. Initialize, Publish, Verify, & Refresh Catalogs

```bash
# Initialize signed catalog (168h TTL)
offutt-ctl init-catalog \
  --app-id '{717A4105-A3D6-46E2-9E41-717A41050001}' \
  --board amd64-titanium \
  --ed25519-key ./offutt-keys/offutt-ed25519.key \
  --mldsa87-key ./offutt-keys/offutt-mldsa87.key \
  --mldsa87-pubkey ./offutt-keys/offutt-mldsa87.pub \
  --rsa-pubkey ./offutt-keys/update-payload-key.pub.pem \
  --out ./catalog.json \
  --ttl-hours 168

# Publish signed CrAU payload (v2 bound signatures)
offutt-ctl publish \
  --catalog ./catalog.json \
  --channel stable \
  --version 2026.12.08.1 \
  --file ./titaniumos-2026.12.08.1-full.bin \
  --rsa-key ./offutt-keys/update-payload-key.pem \
  --ed25519-key ./offutt-keys/offutt-ed25519.key \
  --mldsa87-key ./offutt-keys/offutt-mldsa87.key \
  --mldsa87-pubkey ./offutt-keys/offutt-mldsa87.pub \
  --storage-dir /var/lib/offutt/payloads \
  --ttl-hours 168

# Verify catalog and v2 bound payload offline before deployment
offutt-ctl verify-catalog \
  --catalog ./catalog.json \
  --pubkey ./offutt-keys/offutt-ed25519.pub \
  --mldsa87-pubkey ./offutt-keys/offutt-mldsa87.pub

offutt-ctl verify-payload \
  --file /var/lib/offutt/payloads/titaniumos-2026.12.08.1-full.bin \
  --rsa-pubkey ./offutt-keys/update-payload-key.pub.pem \
  --ed25519-pubkey ./offutt-keys/offutt-ed25519.pub \
  --mldsa87-pubkey ./offutt-keys/offutt-mldsa87.pub \
  --channel stable --version 2026.12.08.1 \
  --metadata-sig '<metadata_signature_rsa>' \
  --payload-sig '<payload_signature_ed25519>' \
  --mldsa87-sig '<payload_signature_ml_dsa_87>'
```

Re-sign freshness before `expires_at` (e.g., every 3–5 days for a 168-hour TTL) and atomically reload `offutt-server` via `SIGHUP`:

```bash
offutt-ctl refresh-catalog \
  --catalog ./catalog.json \
  --ed25519-key ./offutt-keys/offutt-ed25519.key \
  --mldsa87-key ./offutt-keys/offutt-mldsa87.key \
  --mldsa87-pubkey ./offutt-keys/offutt-mldsa87.pub \
  --ttl-hours 168
```

## 3. Storage & TLS 1.3 Reverse Proxy

- **Pinned Origin Requirement:** TitaniumOS patch `0002-update-engine-offutt-pinning.patch` rejects payload URLs outside the pinned `https://offutt.ca/` origin. In production, prefer local storage or **Option A** (`s3_public_base_url = "https://offutt.ca/payloads"` routed to Cloudflare R2) over Option B (`302` presigned redirect to a third-party storage host).
- **Post-Quantum TLS:** Terminate TLS 1.3 with `X25519MLKEM768` hybrid key agreement in front of `offutt-server` (`127.0.0.1:8080`).
- **Build & Test:** `cargo test --workspace && cargo build --release --bin offutt-server --bin offutt-ctl`.
