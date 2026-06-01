# Verifeed

Instagram-style social feed where every post must prove the image came from a **real camera capture**, not AI generation or heavy synthetic editing.

## Product goal

Users upload photos to a shared feed. Before a post is published, Verifeed runs **provenance verification** and rejects (or flags) media that fails camera-origin checks.

## Planned verification signals (research & implement)

| Signal | Notes |
|--------|--------|
| **C2PA / Content Credentials** | Industry standard for capture device and edit chain; verify signatures and manifest. |
| **EXIF / XMP** | Camera make/model, lens, GPS, timestamps; watch for stripped or inconsistent metadata. |
| **File forensics** | Format quirks, compression artifacts, thumbnail mismatches, duplicate edits. |
| **AI / synthetic detectors** | Optional scoring layer; not sufficient alone—use with provenance. |
| **In-app capture (future)** | Strongest guarantee: only accept uploads from app camera with attestation. |

See [docs/README.md](docs/README.md) (index) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for system design.

## Repository layout

```
crates/verifeed_verification/   # C2PA verification library (Rust)
services/
  verifier-cli/                 # Local verification CLI
  verifier-api/                 # Optional HTTP verifier wrapper
  api/                          # Product API (auth, posts, uploads)
apps/
  web/                          # Web client
  mobile/                       # Mobile client (optional)
docs/                           # Architecture, policy, roadmap
```

## Getting started

1. Read [docs/README.md](docs/README.md) and [docs/ROADMAP.md](docs/ROADMAP.md).
2. Implement the Rust verifier (`crates/verifeed_verification`, `services/verifier-cli`) before the product API and clients.
3. Follow [docs/UPLOADS.md](docs/UPLOADS.md) when wiring verification into `services/api`.

## License

MIT — see [LICENSE](LICENSE).
