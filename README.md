# publisher-generic-http

[![Latest Release](https://img.shields.io/github/v/release/SemRels/publisher-generic-http?label=version&color=blue)](https://github.com/SemRels/publisher-generic-http/releases/latest)
[![CI](https://github.com/SemRels/publisher-generic-http/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/publisher-generic-http/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/publisher-generic-http)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/publisher-generic-http/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/publisher-generic-http)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/publisher-generic-http)](https://api.reuse.software/info/github.com/SemRels/publisher-generic-http)

Generic HTTP publisher plugin for semrel. It uploads release artifacts to custom
endpoints via HTTP PUT/POST.

## Protocol

This plugin speaks only the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
hashicorp/go-plugin) and implements the `PublisherPlugin` service. It requires
a semrel core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)); the legacy
env/stdout/exit-code protocol is no longer supported.

Running the binary directly prints a hint and exits with code `2`;
`--version` prints the plugin name and version. `Publish` returns the URLs of
the uploaded artifacts in `published`.

## Repository Layout

```text
cmd/plugin/              Plugin entry point and gRPC PublisherPlugin server
internal/plugin/         Business logic scaffold
proto/v1                 Symlink to the SemRel protobuf contract
.github/workflows/       CI, release, and security automation
```

## Installation

```sh
semrel plugin install @semrel/publisher-generic-http
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

Published binaries are distributed through releases and synchronized to
`registry.semrel.io`.

## Development

```bash
go build ./cmd/plugin
go test ./...
```

Call the built plugin through semrel instead of running the binary directly:

```bash
semrel plugin call ./plugin --phase release --version 1.2.3 --dry-run \
  --arg 'url=https://uploads.example.com/releases/{version}/{artifact}' \
  --arg artifacts=dist/myapp-linux-amd64
```

## Configuration

Configure in `.semrel.yaml`:

```yaml
plugins:
  - uses: "@semrel/publisher-generic-http"
    phase: release
    args:
      url: https://uploads.example.com/releases/{version}/{artifact}
      method: PUT
      token: ${UPLOAD_TOKEN}
      artifacts: dist/myapp-linux-amd64,dist/myapp-linux-arm64
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes `args` to the plugin in the gRPC release context. You can also set the
environment variable shown in the table directly (for example as a CI secret);
`args` take precedence over the environment variable.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `url` | `SEMREL_PLUGIN_URL` | Required | Upload URL. Supports the `{version}` and `{artifact}` tokens. | None |
| `method` | `SEMREL_PLUGIN_METHOD` | Optional | HTTP method used for the upload. | `PUT` |
| `token` | `SEMREL_PLUGIN_TOKEN` | Optional | Bearer token sent with each request. | None |
| `headers_json` | `SEMREL_PLUGIN_HEADERS_JSON` | Optional | JSON object with custom request headers. | None |
| `artifacts` | `SEMREL_PLUGIN_ARTIFACTS` | Optional | Comma-separated list of artifacts to upload. | None |
| `artifacts_json` | `SEMREL_PLUGIN_ARTIFACTS_JSON` | Optional | JSON array of artifacts, used as a fallback for `artifacts`. | None |
| `artifact` | `SEMREL_PLUGIN_ARTIFACT` | Optional | Single artifact, used as a fallback. | None |

Release context (from the gRPC request, never from the process environment):

| Field | Description |
| --- | --- |
| `version` / `next_version` | Required release version. |
| `dry_run` | Report the upload plan without sending requests. |

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-generic-http/
