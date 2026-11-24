# PostgreSQL image candidate

This image is a minimal rebase of the
[Docker Official Image for PostgreSQL](https://hub.docker.com/_/postgres),
using `POSTGRES_VERSION` as a required build argument. No upstream source,
entrypoint scripts, or migrations are copied or modified.

## Runtime contract

The base image's entrypoint, command, `PGDATA`, and initialization behavior
remain unchanged. Use the native `POSTGRES_PASSWORD` (or supported
`POSTGRES_PASSWORD_FILE`), `POSTGRES_USER`, and `POSTGRES_DB` environment
variables. Supply a password for initialization; this wrapper adds no
credentials and does not enable trust authentication or bypass TLS checks.
Initialization variables only take effect with an empty data directory.
For PostgreSQL 17, persist `/var/lib/postgresql/data`; consult the upstream
documentation before changing major versions, as storage layout may differ.
Major upgrades require the PostgreSQL upgrade procedure, not just a tag change.

## Workflow configuration

Set the repository Actions variable `POSTGRES_MATRIX` to real JSON:

```json
{"version":["17.11"]}
```

Do not use shell-escaped JSON or single-quoted pseudo-JSON. The workflow
fails if this variable is absent, empty, malformed, or contains anything
other than a nonempty array of unique numeric version strings under `version`.
Versions are not hardcoded in the workflow.

The workflow builds `linux/amd64` and `linux/arm64` for the trusted
`magenius-team/warden-images` repository on `main`. Relevant pushes build
without publication. Publication requires an explicit `workflow_dispatch`
on `main` with `publish: true`, outside `ACT`, and targets only
`ghcr.io/magenius-team/postgres:<version>`. The default is `publish: false`.
It does not log in to Docker Hub, update the shared README, or alter other
image workflows. Actions are pinned to full commit SHAs verified against
their upstream GitHub tag references.

## Provenance and licensing

The selected upstream `postgres:17.11` manifest was verified during the
parent investigation:

| Manifest | SHA-256 |
| --- | --- |
| Multi-platform index | `ff87138949ad9a46f32ff23bd6852b52ce024a13dffe9b4087be98292cdd3b4f` |
| linux/amd64 | `996e9dc583ba9f0265a2c75547a9c95fb22c251e394749cab205a0a00e1856a1` |
| linux/arm64 | `f998bd5067cabb2b023800c6fbf04f24bd22fbb7f8430cfd8c8503a6c3834777` |

These are provenance observations, not digest pins in the Dockerfile.
The base tag remains mutable, matching this repository's simple
version-argument image pattern; later builds may resolve different digests.
Upstream image definitions are maintained in
[docker-library/postgres](https://github.com/docker-library/postgres).
PostgreSQL uses the [PostgreSQL License](https://www.postgresql.org/about/licence/);
the upstream image definitions use
[MIT](https://github.com/docker-library/postgres/blob/master/LICENSE).
Base OS packages retain their respective licenses. All license and copyright
files present in the base image remain inherited unchanged; this repository's
license does not replace upstream component licenses.

## Verification status

This is source/workflow preparation only: no fork image has been built,
published, or runtime-tested as part of this change. Historical upstream
PostgreSQL 17.11 helper checks are not acceptance of this fork image.
Configure the matrix after review. Building, dispatching, and publishing
require separate authorization; a workflow definition is not evidence
that a GHCR tag exists.
