# PostgreSQL image

This image wraps the configured Docker Official Image for PostgreSQL, preserving its
entrypoint, command, authentication defaults and data layout. Set
`POSTGRES_USER`, `POSTGRES_DB` and `POSTGRES_PASSWORD` for a new cluster.
Persist `/var/lib/postgresql/data` on PostgreSQL 17 and earlier or
`/var/lib/postgresql` on PostgreSQL 18 and later. A different PostgreSQL major
version requires an explicit database migration.

Set the repository Actions variable `POSTGRES_MATRIX` to a JSON object with
the full release versions to build, for example `{"version":["17.12"]}`.
`POSTGRES_BASE_DIGESTS` is an optional JSON object mapping version strings to
upstream multi-platform index digests. Without a configured pin for a version,
the workflow resolves its exact upstream tag once and reuses that index digest
for both native jobs and publication. Local Dockerfile builds take the
resolved official image reference through `POSTGRES_BASE_IMAGE`.

The reviewed PostgreSQL 17.12 base has these manifests:

| Platform | SHA-256 |
| --- | --- |
| Index | `97fb53376be3e4fb1a8a61421daa69dcc3bf2fa39bda3259f5245f9a455af1a9` |
| linux/amd64 | `e711be2c7ff64c9eb8883fc87571621be6caa2f943d825a49e5d20ac5b0221d7` |
| linux/arm64 | `e6bb6bb75193a073127c65d9b002789653507ef3db1dff4242c5a9a17cf3ed40` |

The workflow builds both architectures on native runners. Each initializes a
fresh cluster, executes SQL and replaces its container to check volume
persistence. Publication requires both checks and an explicit dispatch with
`publish: true` on `main` in `magenius-team/warden-images`. The run summary
records the GHCR index digest. Check package visibility and anonymous pulls
before using the digest in a distribution that requires public images.

Upstream image definitions use the [MIT license](https://github.com/docker-library/postgres/blob/master/LICENSE).
PostgreSQL uses the [PostgreSQL License](https://www.postgresql.org/about/licence/).
The base retains its included notices and other component licenses.
