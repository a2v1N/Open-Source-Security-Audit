# LiteLLM — interim supply-chain assessment

Date: 2 December 2026. Status: SECURITY HOLD; incomplete qualification.

## Scope

Upstream: https://github.com/BerriAI/litellm

This assessment examined package metadata, dependency candidates, registry integrity information and published security history. It did not complete a line-by-line audit of LiteLLM or execute its vendor runtime.

## Published security incidents

The upstream project reported compromised releases in March 2026 (1.82.7 and 1.82.8) and on 21 October 2026 (1.107.0). The October incident involved the release pipeline itself. These are historical, version-specific incidents documented by the maintainer, not evidence that all later releases are compromised.

Primary references:

- [March 2026 security update](https://docs.litellm.ai/blog/security-update-march-2026)
- [October 21 incident report](https://docs.litellm.ai/blog/security-incident-oct-21-2026)
- [Upstream security advisories](https://github.com/BerriAI/litellm/security/advisories)
- [Subsequent security hardening announcement](https://docs.litellm.ai/blog/trail-of-bits-patch-the-planet)

## Candidate inventory

| Check | Recorded result |
|---|---|
| Dependency candidate graph | 51 packages; provisional resolution, not a reproducible lock |
| Distribution metadata | 58 artifacts |
| Metadata integrity comparison | 58 of 58 matched registry metadata |
| Provenance metadata claims matching artifact identity | 41 of 58 |
| Missing provenance metadata | 17 of 58 |
| Independently cryptographically verified provenance | Not completed |
| Approved artifacts | 0 |
| Public advisory lookup against candidate graph | No matches in the recorded lookup; not proof of security |
| Locally authored synthetic wheel-inspection tests | 8 of 8 passed; no vendor runtime tested |

Candidate recorded: litellm-core 1.112.0, metadata only. Registry-disclosed checksums for the selected artifacts were recorded as follows:

- Windows x64 cp310-abi3 wheel: SHA-256 `d4b3294493c964df5817251826d7a7ea021a02a3d29e42b6947fc7c14b7b8747`
- Source distribution: SHA-256 `636e6519d635adf399c508cfdce790dfd1312885fd6fb928399ef067dd0c3a0f`

These are recorded candidate metadata values, not a recommendation to download, install or execute the artifacts.

## Outstanding qualification

Independent publisher and attestation verification, exact dependency locking, license verification, package contents review, entry-point and native-component review, isolated functional tests and independent acceptance remain outstanding. Missing attestations alone do not establish tampering. No deployment of the candidate was approved.

## Disposition

The integration assessment was suspended before completion. Given the published supply-chain history and unresolved candidate checks, the proposed integration remains on hold. No new vulnerability, compromise of the candidate version, or compromise of the assessment host was established. The maintainer has not independently reviewed or endorsed this report.
