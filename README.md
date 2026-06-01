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

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for a suggested system layout.

## Repository layout

```
apps/
  web/          # Web client (feed, upload UI)
  mobile/       # Mobile client (optional)
packages/
  verification/ # Shared verification library (C2PA, EXIF, rules)
services/
  api/          # Backend API (posts, auth, verification pipeline)
docs/           # Architecture, ADRs, roadmap
```

## Getting started (local)

1. Clone this repo (after you create the GitHub remote—see below).
2. Pick a stack for `apps/web` and `services/api` (e.g. Next.js + Node, or your preference).
3. Implement `packages/verification` first; wire it into the upload path in `services/api`.

## Create the GitHub remote

If the repo is not on GitHub yet, from this directory:

```bash
gh auth login
gh repo create Verifeed --public --source=. --remote=origin --push
```

Use `--private` instead of `--public` if you prefer. Repo name on GitHub is case-sensitive; use `Verifeed` as above or adjust to match your account naming.

## License

MIT — see [LICENSE](LICENSE).
