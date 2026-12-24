# IntelliToggle OpenFeature providers for Dart

This repository is the Dart workspace for IntelliToggle's OpenFeature
providers. Server and client integrations live in separate packages so
applications only depend on the OpenFeature API model appropriate to their
runtime.

## Packages

| Package | Runtime model | Status |
| --- | --- | --- |
| [`openfeature_provider_intellitoggle`](packages/server/) | Server-side, dynamic evaluation context | [Published](https://pub.dev/packages/openfeature_provider_intellitoggle) |
| [`openfeature_provider_intellitoggle_client`](packages/client/) | Dart and Flutter clients, remote OFREP and static snapshots | [Published 0.0.1](https://pub.dev/packages/openfeature_provider_intellitoggle_client) |

The server package retains its existing pub.dev package name, imports, and
version history after its move to [`packages/server`](packages/server/).

## Workspace commands

Resolve all workspace dependencies from the repository root:

```bash
dart pub get
dart pub workspace list
```

Run validation for a specific package from its package directory:

```bash
cd packages/server
dart analyze
dart test
dart pub publish --dry-run
```

The Dart client can consume snapshots resolved by a trusted backend or use a
short-lived backend-issued token for remote OFREP evaluation. Keep OAuth client
secrets and product authorization in the backend.

See each package README for configuration, security guidance, and usage.
