# Roadmap

> Implementation milestones. System design: [ARCHITECTURE.md](ARCHITECTURE.md).

## Milestone 1: Local verifier CLI

- [ ] Rust verifier executable (`services/verifier-cli`)
- [ ] Read one image path; parse C2PA manifest
- [ ] Check for `digitalCapture`
- [ ] Print structured JSON
- [ ] Basic accepted/rejected fixture tests

## Milestone 2: Verification library hardening

- [ ] Extract `crates/verifeed_verification` from CLI
- [ ] Reason enums and policy config ([POLICY.md](POLICY.md))
- [ ] Improved error handling
- [ ] Snapshot tests for fixture outputs

## Milestone 3: Backend ingest prototype

- [ ] Upload endpoint ([UPLOADS.md](UPLOADS.md))
- [ ] Staging storage for exact originals
- [ ] Call verifier before promote
- [ ] Reject unverified uploads with safe reasons

## Milestone 4: Minimal feed

- [ ] Users upload verified photos only
- [ ] Accepted photos in feed with verification badge
- [ ] Rejected uploads never public

## Milestone 5: Production trust policy

- [ ] Trust validation and signer allow-list
- [ ] Reject generative-AI source types across provenance chain
- [ ] Film-scan source types (`negativeFilm`, `positiveFilm`)
- [ ] Derivative provenance handling

## Later (not scheduled)

- [ ] Choose and scaffold `apps/web` / `apps/mobile`
- [ ] In-app camera capture path
- [ ] Monitoring, appeal/review queue
- [ ] Privacy: strip GPS from public derivatives
