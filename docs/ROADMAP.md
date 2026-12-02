# Roadmap — PSBBV Applications

## M0 — Contract foundation
- [x] Define the node's domain and its boundary with PSBBV Core.
- [x] Add a versioned node manifest and pinned schema copy.
- [x] Validate the manifest and reject malformed contract fixtures.
- [x] Add identity/readiness regression tests.

## M1 — Portable domain model
- [ ] Define typed records and explicit error/state contracts for applications.
- [ ] Add fixture-driven parsers/validators and bounded-input tests.
- [ ] Keep all platform-specific calls behind small adapter interfaces.

## M2 — Vita integration
- [ ] Implement the built-in node against the current Core Node API.
- [ ] Add VitaSDK cross-build and VPK inspection gates.
- [ ] Keep unsupported operations visibly unavailable and fail closed.

## M3 — Hardware qualification
- [ ] Test controller focus, memory use, suspend/resume and error recovery on physical Vita hardware.
- [ ] Test interrupted operations and low-storage/network cases where applicable.
- [ ] Promote manifest availability from planned only after acceptance evidence exists.

## Acceptance
Manifest identity and schema checks pass; capabilities and permissions match the node's domain; host tests cover malformed input and failure states; VitaSDK builds; physical behavior is recorded separately from CI. No commercial content, credentials or unsupported privileged operations are shipped.

## Release target
Remain at the current 0.1.0 / planned baseline until the first portable domain model and Vita integration are both implemented and qualified.

## Evening integration evidence — 2026-11-28

- Verified [Applications node validation #46124407971](https://github.com/SilverCrow2323/PSBBV-Applications/actions/runs/46124407971) on `fcc6d89`.
- The node manifest and schema contract checks passed. Package inspection remains a distinct capability with its own acceptance tests.
- Remaining gate: integrate the Applications node with Core registration and validate VPK inspection/launch behavior on Vita.

## Release readiness verification — 2026-11-28

- Workflow evidence: https://github.com/SilverCrow2323/PSBBV-Applications/actions/runs/46179976407.
- The node-identity contract passed on `fdaecc8`. This is a manifest/contract result, not evidence that third-party application packages install or launch on Vita. Keep package inspection, provenance and on-device launch tests as separate gates.


## Core contract v1 synchronization — 2026-11-29

- Linked the Applications node to PSBBV Core's versioned manifest/lifecycle contract.
- Added identity regression coverage for manifest schema version, Core API version and node semantic version. The pinned schema remains byte-identical to the Core contract copy; package inspection, Core integration and physical Vita qualification remain separate gates.

## 2026-12-01 — node capability and permission boundary

- [x] Document the exact Core/node ownership boundary and the current least-privilege permission allowlist.
- [x] Add a host test for node identity, Vita built-in target, unique capabilities, domain-scoped capability names and reviewed permission scope.
- [x] Run the boundary test in the node's manifest validation workflow.
- [ ] Implement and qualify the built-in Core adapter; keep availability planned until VitaSDK and physical Vita evidence exists.


## 2026-12-01 — federated schema snapshot lock

- [x] Pin the local manifest schema to the shared Core Git blob 847b0c44fb8a36c7f6d7f35db7d0e6d92de5477f.
- [x] Add a host regression that fails if this repository's schema copy drifts from the coordinated snapshot.
- [ ] Update Core and all six nodes together for any future schema revision; keep manifest, API and implementation versions distinct.


## 2026-12-02 — coordinated PSBBV schema snapshot

- [x] Record the coordinated v1 schema snapshot shared by Core and all six capability nodes (Git blob SHA-1: `847b0c44fb8a36c7f6d7f35db7d0e6d92de5477f`).
- [x] Add a standard-library regression test that computes the Git blob identity from the checked-in bytes and fails on local schema drift.
- [ ] When the schema changes, update Core and all six node copies and their expected snapshot digest in one reviewed integration cycle.
- [ ] Complete runtime registration and physical Vita validation separately; schema parity does not prove node implementation readiness.
