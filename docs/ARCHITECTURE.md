# Verifeed architecture (draft)

This document is scaffolding only—fill in decisions as you build.

## High-level flow

```
[Client upload] → [API: ingest] → [Verification pipeline] → pass → [Store + feed]
                                      ↓ fail
                                 [Reject + reason]
```

## Suggested components

### `packages/verification`

Single place for all trust logic:

- Parse image bytes (JPEG, HEIC, WebP, AVIF).
- Run C2PA manifest validation (trust store, cert chain, assertions).
- Extract and score EXIF/XMP (required fields, timeline sanity).
- Apply policy rules (e.g. require `c2pa.actions` with `c2pa.created`, block known AI tool signatures in metadata).
- Return structured result: `{ status: 'verified' | 'rejected' | 'review', reasons: string[], evidence: object }`.

### `services/api`

- Auth, users, posts, media storage (S3/R2/local).
- Upload endpoint streams file to verification before persisting.
- Webhooks or async queue if verification is slow.

### `apps/web` / `apps/mobile`

- Feed, profiles, upload UI.
- Show verification badge on posts that passed.
- Optional: in-app camera capture path for stricter guarantees later.

## Security notes

- Never trust client-only checks; verification runs server-side.
- Rate-limit uploads; scan for malware.
- Log verification outcomes for abuse analysis; avoid storing raw PII from EXIF in public APIs.
- Document false positives/negatives; allow appeal flow if you add human review.

## References

- [C2PA specification](https://c2pa.org/)
- [Content Credentials](https://contentcredentials.org/)
- EXIF: TIFF/EXIF standards; libraries like `exifr`, `sharp` metadata
