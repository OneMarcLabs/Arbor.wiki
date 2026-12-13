## Architecture

```
frontend/
  src/main       window, native dialogs, backend process, terminal (node-pty), updates
  src/preload    the only bridge exposed to the renderer
  src/renderer   features: repository, workspaces, accounts, settings, palette, shell
backend/
  src/Arbor.Domain          entities, value objects, graph layout, pure parsers
  src/Arbor.Application     one use case per class and segregated ports
  src/Arbor.Infrastructure  Git CLI, JSON storage, credentials, editor launcher
  src/Arbor.Host.JsonRpc    composition root and JSON-RPC over stdio
  tests/Arbor.Tests         unit, integration and architecture tests
e2e/                        Playwright suites that drive the built app
```

- The frontend is Electron and React; the backend is .NET 10. They talk JSON-RPC over the standard input and output of the backend process.
- Arbor runs the Git CLI, so hooks, configuration, credentials and SSH agents behave as in a terminal.
- Backend dependencies only point inwards, and `ArchitectureTests` fails the test run if a layer breaks that rule.
- The renderer calls `invoke(useCaseName, input)`. The name is the type name of the input record, and use cases are discovered by reflection, so adding one needs no change in the host. A new batch action is one new `IBatchOperation` class.
- Renderer state lives in Zustand stores, and logic worth a unit test goes into pure modules with a `*.test.ts` beside them.
- The terminal stays in the Electron process because it is bound to the interface and depends on `node-pty`.
- A new setting keeps a sensible default for `settings.json` files written by older versions.

## Branches and builds

Work goes from feature branches into `develop`, and from `develop` into `main`, through pull requests. The GitHub Actions workflows in `.github/workflows` treat each kind of ref differently:

| Ref | Build and tests | Packages | Published |
|---|---|---|---|
| Pull request | Yes | No | No |
| `develop` | Yes | Yes | On the develop update channel, as `X.Y.(Z+1)-develop.<run>` |
| Tag `vX.Y.Z` on a commit of `main` | Yes | Yes | On the stable channel, as `X.Y.Z` |

`X.Y.Z` is the version in `frontend/package.json`, so a develop build is always newer than the last release. Everything is published to GitHub Releases, and installed copies read their updates from there:

- A release is a GitHub release named after its tag. Installed copies follow the latest one through `releases/latest/download/`, where `latest.yml` and `latest-linux.yml` name its packages.
- Develop builds go to one rolling pre-release, `develop-channel`, with their own feeds (`develop.yml`, `develop-linux.yml`): stable installations never receive them, and an installed develop build updates itself to each new develop build. Only the three newest develop builds are kept.

The packages are built on native runners: an older Ubuntu for Linux, so they run on systems with an older C library such as RHEL 9, and Windows for the installer.

## Releasing

A release is a tag `vX.Y.Z` on a commit of `main` whose `frontend/package.json` has version `X.Y.Z`; the workflow rejects any other tag. To make one:

1. Raise the version in `frontend/package.json`, `frontend/package-lock.json` and `backend/Directory.Build.props`, and give the `Unreleased` section of the changelog its version and date. Pull request into `develop`.
2. Pull request from `develop` into `main`.
3. Push the tag `vX.Y.Z` on `main`.

The release is created as a draft and published once every package and feed is uploaded, and on the develop channel the feeds are uploaded last, so no installed copy sees a version before its packages exist. `ci/release-version.sh` holds the version rules.
