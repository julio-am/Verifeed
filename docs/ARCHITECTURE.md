# Verifeed Architecture

> System overview for a photo-sharing app that only accepts uploads with verifiable camera-origin provenance (C2PA / Content Credentials).

**Product rule (prototype):** accept only images with a valid C2PA manifest whose `c2pa.created` action declares `digitalCapture`. Stricter trust, signer allow-lists, and edit-chain rules come later—see [POLICY.md](POLICY.md) and [VERIFIER.md](VERIFIER.md).

## Documentation map

| Document | Contents |
|----------|----------|
| [ARCHITECTURE.md](ARCHITECTURE.md) | This file — system shape, components, data flow |
| [VERIFIER.md](VERIFIER.md) | Rust verification crate, CLI/API wrappers, result schema |
| [POLICY.md](POLICY.md) | Acceptance rules, TOML policy, rejections, trust roadmap |
| [UPLOADS.md](UPLOADS.md) | Upload sessions, staging, promote/reject lifecycle |
| [METADATA.md](METADATA.md) | EXIF/XMP — supporting evidence only |
| [SECURITY.md](SECURITY.md) | Threat model and operational security |
| [ROADMAP.md](ROADMAP.md) | Implementation milestones |

---

## Goals

- Public posts must pass authenticity verification before appearing in the feed.
- Use C2PA / Content Credentials as the primary provenance mechanism.
- MVP: accept only verified `digitalCapture` images.
- Run all trust decisions **server-side**; clients display results only.
- Store the **exact uploaded bytes** so verification can be repeated.
- Keep authenticity logic reusable (CLI, API, tests, future mobile).

## Non-goals (prototype)

- No AI detector.
- No judgment about whether the *scene* was synthetic or on a screen.
- No acceptance based on EXIF, filenames, or user claims alone.
- No manual override for unverified images into the public feed.
- No full social product before the verification core works.

---

## Core principle

**Positive provenance:** reject unless there is cryptographically verifiable evidence of an approved capture workflow. MVP and production rules are defined in [POLICY.md](POLICY.md); implementation lives in [VERIFIER.md](VERIFIER.md).

---

## High-level flow

```text
Client upload
  -> API ingest
  -> private staging storage
  -> verification pipeline
      -> pass: promote original, create post, generate derivatives, feed
      -> fail: reject upload, safe reason, limited audit record
```

```mermaid
flowchart TD
    Client[Mobile/Web Client]
    API[API Service<br/>auth, users, posts, upload sessions]
    Staging[(Private Staging Storage<br/>unverified originals)]
    Verifier[Rust C2PA Verifier<br/>verifeed_verification crate]
    Policy[Policy Config<br/>allowed source types<br/>trust lists<br/>signer allow-list]
    DB[(Postgres<br/>users, posts, media, verification results)]
    Originals[(Permanent Original Storage<br/>verified originals)]
    Workers[Media Workers<br/>thumbnails, resized copies, metadata handling]
    Feed[Feed Service]
    Reject[Reject Response<br/>safe reason shown to user]
    Audit[Audit / Abuse Logs]

    Client -->|upload original photo| API
    API -->|write exact bytes| Staging
    API -->|verify staged object| Verifier
    Verifier -->|read exact bytes| Staging
    Verifier -->|evaluate policy| Policy
    Verifier -->|result + evidence| API
    API -->|accepted| Originals
    API -->|accepted metadata| DB
    API -->|rejected| Reject
    API -->|log outcome| Audit
    Originals --> Workers
    Workers --> DB
    DB --> Feed
    Feed --> Client
```

Upload steps and API behavior: [UPLOADS.md](UPLOADS.md).

---

## Repository layout

```text
verifeed/
  crates/
    verifeed_verification/    # see VERIFIER.md
  services/
    verifier-cli/
    verifier-api/               # optional HTTP wrapper
    api/                        # product API — see UPLOADS.md
  apps/
    mobile/
    web/
  infra/
    docker/
    migrations/
    policy/                     # TOML + trust anchors — see POLICY.md
```

**First milestone** (verification only):

```text
crates/verifeed_verification
services/verifier-cli
```

Prove verification before storage, accounts, or feed mechanics.

---

## Components

| Component | Role | Details |
|-----------|------|---------|
| `verifeed_verification` | C2PA parse, validate, policy, structured result | [VERIFIER.md](VERIFIER.md) |
| `verifier-cli` | Local file verification, JSON to stdout | [VERIFIER.md](VERIFIER.md) |
| `verifier-api` | Optional HTTP wrapper over the same crate | [VERIFIER.md](VERIFIER.md) |
| `api` | Auth, uploads, posts, feed; calls verifier; no trust rules in app code | [UPLOADS.md](UPLOADS.md) |
| `apps/mobile`, `apps/web` | Upload UI, badges, rejection copy; **never** final trust | below |
| Media workers | Thumbnails/resizes for **accepted** media only; canonical original immutable | below |
| Policy config | Data-driven allow/reject source types, trust lists | [POLICY.md](POLICY.md) |

### Clients (`apps/mobile`, `apps/web`)

- Select and upload original photos.
- Show verification progress, badges, and safe rejection reasons.
- Future: in-app camera capture for stronger guarantees.

### Media workers

- Run only after verification passes.
- Generate thumbnails and display sizes.
- Do not overwrite or mutate the canonical original.

---

## Open questions

- First supported formats: JPEG only, or JPEG + HEIC?
- Which real-world C2PA images become fixture corpus?
- Later: accept `computationalCapture`, film scans, or edited-but-camera-originated chains?
- Signer allow-list maintenance and transparency for end users vs operators?
- Retention for rejected staged uploads?

---

## References

- [C2PA specification](https://c2pa.org/)
- [Content Authenticity Initiative](https://contentauthenticity.org/)
- [Content Credentials](https://contentcredentials.org/)
- [IPTC Digital Source Type vocabulary](https://www.iptc.org/std/photometadata/documentation/userguide/)
- C2PA Rust SDK and C2PA Tool (see [VERIFIER.md](VERIFIER.md))
