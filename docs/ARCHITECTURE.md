# Verifeed Architecture

> Draft architecture for a photo-sharing app that only accepts photos with verifiable camera-origin provenance.

This document is scaffolding for the initial prototype and should evolve as implementation decisions are made. The current product goal is intentionally narrow:

**Only allow uploads that can be positively verified as digital camera captures using C2PA / Content Credentials provenance.**

For the first prototype, the acceptance rule is simple: require a valid C2PA manifest whose creation action declares `digitalCapture`. Film-scan support, trust-list enforcement, signer allow-lists, and edit-chain validation can be added after the core verifier works.

---

## Goals

- Build a photo-sharing app where public posts must pass authenticity verification before appearing in the feed.
- Treat C2PA / Content Credentials as the primary provenance mechanism.
- Start with a strict MVP policy: accept only verified `digitalCapture` images.
- Keep verification server-side; clients can display results but must not make trust decisions.
- Preserve the original uploaded file exactly as received so verification can be repeated later.
- Keep the authenticity logic reusable across CLI, backend service, tests, and future mobile/native integrations.

## Non-goals for the prototype

- Do not build an AI detector.
- Do not attempt to determine whether the photographed scene itself was synthetic, staged, or displayed on a screen.
- Do not accept uploads based only on EXIF, XMP, filename, camera model strings, or user claims.
- Do not support manual override into the public feed for unverified images.
- Do not require full social app functionality before the verification core is proven.

---

## Core principle

Verifeed should use a **positive provenance** model:

```text
Reject unless there is positive, cryptographically verifiable evidence
that the image originated from an approved capture workflow.
```

For the MVP, that means:

```text
Accept iff:
  C2PA manifest is present
  AND C2PA validation succeeds
  AND an active manifest exists
  AND a c2pa.created action declares digitalSourceType == digitalCapture
```

Later production policy should become stricter:

```text
Accept iff:
  C2PA manifest is present
  AND manifest validation succeeds
  AND trust validation succeeds
  AND origin source type is allowed
  AND origin signer is an approved camera/capture signer
  AND no manifest in the provenance chain declares generative-AI source types
  AND the chain has no untrusted gap
```

---

## High-level flow

```text
Client upload
  -> API ingest
  -> private staging storage
  -> verification pipeline
      -> pass: promote original, create post, generate derivatives, show in feed
      -> fail: reject upload, return reason, keep limited audit record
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

---

## Suggested repository layout

Initial repository shape:

```text
verifeed/
  crates/
    verifeed_verification/
      src/
        lib.rs
        c2pa_reader.rs
        policy.rs
        result.rs
        source_type.rs
      tests/
        fixtures/
        verification_tests.rs

  services/
    verifier-cli/
      src/main.rs

    verifier-api/
      src/main.rs

    api/
      src/
        uploads/
        posts/
        users/

  apps/
    mobile/
    web/

  infra/
    docker/
    migrations/
    policy/
      trusted_source_types.toml
      trusted_signers.toml
      trust_anchors/
```

For the first milestone, only these pieces are required:

```text
crates/verifeed_verification
services/verifier-cli
```

The CLI proves the verification logic before introducing storage, accounts, mobile UX, or feed mechanics.

---

## Components

### `crates/verifeed_verification`

Single source of truth for authenticity decisions.

Responsibilities:

- Read image bytes from a local path or stream-like source.
- Parse C2PA manifest data.
- Validate the manifest and content binding.
- Extract active manifest information.
- Extract C2PA actions, especially `c2pa.created`.
- Find `digitalSourceType` values.
- Apply policy rules.
- Return a structured result.

The library should not know about users, posts, feeds, object storage, or HTTP. It should expose a small API such as:

```rust
pub fn verify_photo(path: &Path, policy: &VerificationPolicy) -> VerificationResult;
```

Example result shape:

```json
{
  "status": "verified",
  "decision": "accept",
  "reason": "c2pa_created_digital_capture",
  "manifestPresent": true,
  "validationState": "Valid",
  "activeManifestLabel": "example:urn:uuid:...",
  "sourceTypes": [
    "http://cv.iptc.org/newscodes/digitalsourcetype/digitalCapture"
  ],
  "evidence": {
    "createdActions": 1,
    "matchedDigitalCapture": true,
    "signer": null,
    "warnings": []
  }
}
```

### `services/verifier-cli`

Simple executable for local testing.

Responsibilities:

- Accept a path to an image file.
- Call `verifeed_verification`.
- Print JSON result.
- Exit with non-zero status for rejected or invalid files.

Example usage:

```bash
verifeed-verify ./photo.jpg --pretty
```

### `services/verifier-api`

Future HTTP wrapper around the same Rust verification crate.

Responsibilities:

- Receive a reference to a staged upload.
- Load the exact bytes from staging storage.
- Call `verifeed_verification`.
- Return structured JSON to the main API.

This can be implemented later. It exists so the main API does not need to embed all C2PA logic directly.

### `services/api`

Main product API.

Responsibilities:

- Authentication and sessions.
- User profiles.
- Upload sessions.
- Post creation.
- Feed reads.
- Media storage orchestration.
- Calling the verifier before creating public posts.
- Returning safe rejection reasons to clients.

The API owns product state, but not the authenticity rules.

### `apps/mobile` / `apps/web`

Client applications.

Responsibilities:

- Select/upload original photos.
- Show verification progress.
- Display accepted posts and verification badges.
- Display rejection reasons.
- Later: provide an in-app camera capture path for stronger guarantees.

Clients must never be trusted to make final authenticity decisions.

### Media workers

Background processing for accepted media only.

Responsibilities:

- Generate thumbnails.
- Generate resized display copies.
- Preserve or attach provenance metadata where possible.
- Never overwrite or mutate the canonical original.

### Policy configuration

Policy should be data-driven where practical.

Initial policy:

```toml
allowed_source_types = [
  "http://cv.iptc.org/newscodes/digitalsourcetype/digitalCapture"
]

reject_source_types = [
  "http://cv.iptc.org/newscodes/digitalsourcetype/trainedAlgorithmicMedia",
  "http://cv.iptc.org/newscodes/digitalsourcetype/compositeWithTrainedAlgorithmicMedia",
  "http://cv.iptc.org/newscodes/digitalsourcetype/compositeSynthetic"
]
```

Future policy:

```toml
allowed_source_types = [
  "http://cv.iptc.org/newscodes/digitalsourcetype/digitalCapture",
  "http://cv.iptc.org/newscodes/digitalsourcetype/negativeFilm",
  "http://cv.iptc.org/newscodes/digitalsourcetype/positiveFilm"
]

allow_computational_capture = false
allow_print_scans = false
require_trusted_signer = true
require_allowed_origin_signer = true
```

---

## Upload and verification lifecycle

### 1. Client requests upload

Client asks the API for an upload session.

```text
POST /uploads
```

API returns an upload target or accepts the file directly, depending on the initial implementation.

### 2. API stores original in staging

The original file is stored unchanged in private staging storage.

Important:

- Do not resize before verification.
- Do not strip metadata before verification.
- Do not recompress before verification.
- Do not trust the filename or MIME type alone.

### 3. API calls verifier

The verifier reads the exact staged object and returns a structured result.

Possible results:

```text
verified
rejected
needs_review
error
```

For the MVP, `needs_review` should still block public posting.

### 4. API promotes or rejects

If verified:

- Move/copy original to permanent verified storage.
- Insert post/media records.
- Queue derivative generation.
- Make post eligible for feed.

If rejected:

- Return a safe reason to the user.
- Delete the staged object or keep it only briefly according to retention policy.
- Store minimal audit metadata for abuse analysis.

---

## Verification result model

Suggested result shape:

```ts
type VerificationDecision = "accept" | "reject" | "review";

type VerificationStatus =
  | "verified"
  | "rejected"
  | "needs_review"
  | "error";

type VerificationReason =
  | "c2pa_created_digital_capture"
  | "no_c2pa_manifest"
  | "invalid_c2pa_manifest"
  | "no_active_manifest"
  | "no_created_action"
  | "missing_digital_source_type"
  | "unsupported_digital_source_type"
  | "generative_ai_source_type"
  | "untrusted_signer"
  | "unknown_error";

interface VerificationResult {
  status: VerificationStatus;
  decision: VerificationDecision;
  reason: VerificationReason;
  reasons: string[];
  evidence: {
    manifestPresent: boolean;
    validationState?: string;
    activeManifestLabel?: string;
    sourceTypes: string[];
    createdActions: number;
    matchedDigitalCapture: boolean;
    signer?: {
      subject?: string;
      issuer?: string;
      trusted?: boolean;
      allowed?: boolean;
    };
    warnings: string[];
  };
}
```

Even if the backend is not TypeScript, this schema is useful documentation for API responses.

---

## EXIF/XMP handling

EXIF and XMP are useful as supporting evidence, not proof.

Allowed uses:

- Show camera make/model internally.
- Compare timestamps for sanity checks.
- Detect contradictions with C2PA metadata.
- Help debug verification failures.
- Support abuse analysis.

Disallowed use:

```text
Accepting a photo because EXIF says it came from a camera.
```

EXIF/XMP can be edited or stripped. Public APIs should avoid exposing raw EXIF, GPS coordinates, camera serial numbers, or other potentially sensitive metadata.

---

## Rejection policy

The app should fail closed.

Reject uploads when:

- No C2PA manifest is present.
- The manifest cannot be parsed.
- Manifest validation fails.
- No active manifest exists.
- No `c2pa.created` action exists.
- No allowed `digitalSourceType` is found.
- The source type is known to be synthetic or generative AI.
- Future production mode: signer is not trusted.
- Future production mode: signer is trusted but not an allowed origin signer.

Suggested user-facing messages should be safe and non-accusatory.

Examples:

```text
This photo could not be verified as a camera capture.
```

```text
This file is missing the Content Credentials required by Verifeed.
```

```text
This file's authenticity metadata could not be validated.
```

Avoid messages like:

```text
This is fake.
```

or:

```text
This is AI-generated.
```

unless the provenance explicitly says so.

---

## Trust model roadmap

### Prototype

- Require C2PA manifest.
- Require manifest validation.
- Require `digitalCapture`.
- Do not require signer allow-list yet.

### Early beta

- Add trust-list configuration.
- Add signer extraction.
- Add signer allow-list.
- Add rejection for generative-AI source types anywhere in the active manifest.
- Add fixture corpus of accepted/rejected files.

### Production

- Require trusted certificate chains.
- Require approved origin signers.
- Distinguish camera capture, computational capture, and camera-derived edits.
- Add film scanning support using `negativeFilm` and `positiveFilm`.
- Add edit-chain validation.
- Preserve or re-sign provenance for app-generated derivatives.
- Add transparency logs or audit records if needed.

---

## Security notes

- Never trust client-only checks.
- Verify exact bytes stored in staging.
- Keep unverified uploads private.
- Rate-limit uploads.
- Enforce file size limits.
- Validate MIME type and magic bytes.
- Scan uploads for malware where practical.
- Store verification outcomes for abuse analysis.
- Avoid exposing raw EXIF or C2PA internals in public APIs.
- Avoid storing unnecessary PII from metadata.
- Keep original verified files immutable.
- Make derivative generation idempotent and reproducible.
- Treat verification failures as expected user-facing outcomes, not server errors.

---

## Open questions

- Which image formats should the first prototype support: JPEG only, or JPEG + HEIC?
- What real-world C2PA sample images will be used as fixtures?
- Should `computationalCapture` be accepted later, rejected, or shown under a different badge?
- Should film support accept only `negativeFilm` and `positiveFilm`, or also `print`?
- How will signer allow-listing be maintained?
- Should edited-but-camera-originated images be accepted in the first public beta?
- How long should rejected staged uploads be retained, if at all?
- What level of verification detail should be shown to end users versus internal tools?

---

## Milestones

### Milestone 1: Local verifier CLI

- Build Rust verifier executable.
- Read one image path.
- Parse C2PA manifest.
- Check for `digitalCapture`.
- Print structured JSON.
- Add basic accepted/rejected fixture tests.

### Milestone 2: Verification library hardening

- Separate CLI from reusable verification crate.
- Add reason enums.
- Add policy config.
- Add better error handling.
- Add snapshot tests for known fixture outputs.

### Milestone 3: Backend ingest prototype

- Add upload endpoint.
- Store original in staging.
- Call verifier.
- Promote accepted uploads.
- Reject unverified uploads with safe reason.

### Milestone 4: Minimal feed

- Users can upload verified photos.
- Accepted photos appear in feed.
- Verification badge shown on post.
- Rejected uploads are not public.

### Milestone 5: Production trust policy

- Add trust validation.
- Add signer allow-list.
- Add generative-AI source-type rejection across provenance chain.
- Add film-scan source-type support.
- Add derivative provenance handling.

---

## References

- C2PA specification
- Content Authenticity Initiative
- Content Credentials
- IPTC Digital Source Type vocabulary
- C2PA Rust SDK
- C2PA Tool
- EXIF / TIFF metadata standards
