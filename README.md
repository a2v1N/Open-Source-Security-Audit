# Open-Source Security Audit

Independent, AI-assisted security and dependency assessments, published under the GitHub account a2v1N.

**Assessment date:** 2 December 2026  
**Status:** Interim assessments; neither product has completed security qualification.

## Reports

- [Paperclip assessment](reports/Paperclip.md)
- [LiteLLM assessment](reports/LiteLLM.md)
- [Responsible disclosure policy](SECURITY.md)

## Scope and methodology

The assessments evaluate specific release artifacts, dependency inventories, public advisories, pinned source snapshots and restricted integration requirements. Source review, artifact integrity, vulnerability matching, synthetic tests and operational acceptance are distinct evidence categories.

A dependency advisory is not proof of a successful exploit. Missing provenance evidence is not proof of tampering. A matching checksum is not proof of safety. Historical compromise of a release does not imply that every release is malicious.

The integration decision for both products is SECURITY HOLD, not a general claim about their safety for all users. No new upstream vulnerability is claimed. No live production exploit tests, independent certification or complete source audit have been performed.

Only sanitized summaries and public references are published. Unverified exploit details, private infrastructure, credentials, third-party binaries, and unpublished sensitive technical evidence are excluded. This repository is not affiliated with either upstream project.
