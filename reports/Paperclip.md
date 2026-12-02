# Paperclip — interim security assessment

Date: 2 December 2026. Status: SECURITY HOLD; incomplete qualification.

## Scope

- Upstream: https://github.com/paperclipai/paperclip
- Installed package observed in the assessment: @paperclipai/server 2026.1117.0.
- Source snapshot: c0f132898d2a2677312d8c72096187b27a3d9a38.
- The pinned source inventory contained 14,835 Git blobs. Inventory is not equivalent to source review.
- 24 recorded source-review batches, 78 findings and qualification concerns, and 29 staged candidate source snapshots (28 unique paths at the last count).
- 283 synthetic tests passed at the last recorded combined test run. These test locally authored restricted candidate behaviour, not the original application's production security.

## Previously published dependency advisories

The installation inventory was matched against the following advisory identifiers during assessment. Applicability to deployed features and the current upstream releases requires renewed verification.

| Observed dependency version | Published advisory reference |
|---|---|
| better-auth 1.7.2 / @better-auth/drizzle-adapter 1.7.2 | [GHSA-44jh-23m7-hpcf](https://github.com/better-auth/better-auth/security/advisories/GHSA-44jh-23m7-hpcf) |
| better-auth 1.7.2 | [GHSA-965c-763c-88jm](https://github.com/better-auth/better-auth/security/advisories/GHSA-965c-763c-88jm) |
| better-auth 1.7.2 | [GHSA-r4xp-prcw-77qf](https://github.com/better-auth/better-auth/security/advisories/GHSA-r4xp-prcw-77qf) |
| uuid 10.0.0 | [GHSA-w5hq-g745-h8pq](https://github.com/advisories/GHSA-w5hq-g745-h8pq) |
| zod 4.1.11 / 4.4.3 | [GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5) |

These are third-party advisory matches, not five newly discovered vulnerabilities in Paperclip. No exploitation was reproduced. Candidate dependency upgrades were identified but the rebuilt dependency graph, packed artifact and functional compatibility were not qualified.

## Assessment coverage

| Review area | Evidence and limitations |
|---|---|
| HTTP admission, authentication and configuration | Source inspection and synthetic tests of a narrow, locally authored candidate. Not a whole-server audit. |
| Telemetry, logging, credentials and storage | Source review; restricted candidate excludes unnecessary integrations. No operational credential or external provider tests. |
| Startup, background jobs and shutdown | Startup and application entry files fully read; transitive execution and worker isolation incomplete. |
| Authorization and access management | Full reading of the principal authorization/access service files; no live database or concurrent authorization tests. |
| Secrets service | All 5,795 lines of the pinned main service read; dependent callers and runtime mediation not fully qualified. |
| Database driver and schema | DB client and prepared-query wrapper fully read; selected schema declarations compared with candidate query. Actual roles, migrations and SQL execution unverified. |
| Native components | Archive integrity and selected binary version indicators inspected. Publisher provenance, native closure and independent execution approval incomplete. |
| Restricted integration | Seven-module static import closure checked. No third-party runtime imports in this bounded subset; no full typecheck or application build. |

## Native runtime qualification

The bundled embedded PostgreSQL dependency was not approved. An alternative PostgreSQL 18.7 Windows archive matched its published archive checksum, but native provenance and dependency qualification remained incomplete. The observed OpenSSL version marker was 3.5.9, below the 3.5.10 branch baseline recorded at assessment time. Version markers do not prove the absence or presence of backported fixes.

References: [PostgreSQL versioning](https://www.postgresql.org/support/versioning/), [OpenSSL 3.5 release notes](https://www.openssl-library.org/news/openssl-3.5-notes/).

## Disposition

Do not treat the restricted candidate as an approved replacement or install an unqualified artifact. For this specific integration, retain the hold until package provenance, exact dependency versions, minimal privileges, full build, isolated testing and independent acceptance are verified.

The review was suspended before completion. No confirmed malicious code in the examined Paperclip artifact and no confirmed host compromise were established by this work. New technical findings remain private pending validation and coordinated disclosure. Upstream maintainers have not independently reviewed or endorsed this report.
