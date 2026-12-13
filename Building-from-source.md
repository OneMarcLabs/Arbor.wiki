For changing Arbor or running it without a package. To install a release, see [[Installing and updating]]. How to contribute is in [CONTRIBUTING](https://github.com/OneMarcLabs/arbor/blob/main/CONTRIBUTING.md).

## Requirements

| Tool | Version | Notes |
|---|---|---|
| .NET SDK | 10.0.114 or newer 10.0.x | Pinned in `backend/global.json` |
| Node.js and npm | 20.19 or newer 20.x, or 22.12 or newer | Required by Vite and electron-vite. Tested with Node.js 25 |
| Git | 2.23 or newer | Must be on `PATH`. Arbor uses `git switch` and `git restore`. Tested with Git 2.52 |
| Python | 3.9 or newer | Needed by node-gyp to compile `node-pty`. Tested with Python 3.9 |
| C++ toolchain | | Needed to compile `node-pty`, used by the integrated terminal |
| Git Credential Manager | Optional | Needed for the Accounts page and for HTTPS remotes without another credential helper. See [[Installing and updating]] |
| VS Code | Optional | The `code` command must be on `PATH` |

### Linux

Fedora, RHEL and compatible distributions:

```bash
sudo dnf install dotnet-sdk-10.0 nodejs npm git python3 gcc-c++ make
```

Debian, Ubuntu and compatible distributions:

```bash
sudo apt install git python3 build-essential
```

On Debian and Ubuntu, install the .NET 10 SDK by following the [Microsoft instructions](https://learn.microsoft.com/dotnet/core/install/linux) and install a current Node.js, for example with [nvm](https://github.com/nvm-sh/nvm). Distribution packages can be older than the versions above.

### macOS

```bash
xcode-select --install
brew install --cask dotnet-sdk
brew install node git python
```

### Windows

Run in PowerShell:

```powershell
winget install Microsoft.DotNet.SDK.10
winget install OpenJS.NodeJS.LTS
winget install Git.Git
winget install Python.Python.3.12
winget install Microsoft.VisualStudio.2022.BuildTools --override "--wait --passive --add Microsoft.VisualStudio.Workload.VCTools --add Microsoft.VisualStudio.Component.VC.Runtimes.x86.x64.Spectre --includeRecommended"
```

Open a new terminal afterwards so that `PATH` is updated.

## Build

The commands are the same on every platform and run from the repository root.

```bash
cd frontend
npm install
npm run rebuild:native
npm run build:all
```

| Command | What it does |
|---|---|
| `npm install` | Installs the frontend dependencies |
| `npm run rebuild:native` | Compiles `node-pty` for Electron. Run it again after changing the Electron version or reinstalling dependencies |
| `npm run build:all` | Publishes the .NET backend to `frontend/resources/backend` and builds the Electron app to `frontend/out` |

After changing only the frontend, `npm run build` is enough. After changing only the backend, use `npm run build:backend`.

## Run

From the `frontend` directory:

```bash
npx electron .
npx electron . --repo=/path/to/repository
```

Start Arbor from a terminal. It needs `dotnet`, `git` and `code` on `PATH`, and on macOS an app launched from Finder does not inherit the `PATH` of your shell. The first run downloads the Electron binary if it is not present yet.

A copy run from source uses the same data folder as an installed copy (see [[Troubleshooting]]), so workspaces and accounts are shared. Set `ARBOR_DATA_DIR` to keep them apart.

## Tests

From the repository root:

```bash
dotnet build backend/Arbor.slnx
dotnet format backend/Arbor.slnx --verify-no-changes
dotnet test backend
npm --prefix frontend run typecheck
npm --prefix frontend test
```

### End-to-end tests

The suites in `e2e/` drive the built app with Playwright, through real Electron windows, against Git repositories they create:

```bash
e2e/run-all.sh --build          # build the backend and the app, then run every suite
e2e/run-all.sh menu settings    # run only some suites, against the current build
```

| Suite | What it covers |
|---|---|
| `repository` | One repository: graph, sidebar, staging a hunk and committing, merge conflicts, branches from a commit, the terminal and the reflog |
| `toasts` | Informational toasts expire and never pile up |
| `workspaces` | Workspaces, groups, import, filters, batch actions, accounts and persistence |
| `keyboard` | Keyboard navigation and range selection in workspaces |
| `rules` | Workspace rules: preview, apply, re-apply and errors |
| `menu` | The repository context menu, multiple selection and the group submenu |
| `folder` | The folder under each repository and opening it in the file manager |
| `submodules` | Submodules in the import dialog and in the repository view |
| `dependencies` | The dependency map of a workspace |
| `graphs` | Code graphs, with a stand-in for graphify |
| `merge-request` | Commit & push, the offer to push and open a merge request after a commit, and the links GitLab prints |
| `about`, `changelog`, `settings` | About, What's new and the settings, including the update feed |

Each suite runs in a fresh, isolated environment: its own data folder, Electron configuration, global Git configuration and a stand-in `code` command. Your Arbor data, credentials and editors are never touched, and the file manager is never opened. Set `E2E_SHOTS=<folder>` to keep the screenshots. The windows take keyboard focus, so avoid typing while the suites run. `e2e/packaged.cjs` checks a packaged build: `node e2e/packaged.cjs <executable> <repository> <screenshot>`.

## Packages

```bash
cd frontend
ARBOR_UPDATE_URL=https://example.com/arbor/ npm run package:linux
ARBOR_UPDATE_URL=https://example.com/arbor/ npm run package:win
```

Both publish a self-contained backend to `frontend/build/backend/<os>-<arch>` and write the packages to `frontend/dist`. `ARBOR_UPDATE_URL` is the folder the packages and the update feeds (`latest.yml`, `latest-linux.yml`) are served from: installed copies check it for updates. The Linux packages need `rpmbuild` for the `.rpm`. The Windows installer can be built on Linux with Wine, for example in the `electronuserland/builder:wine` image:

```bash
podman run --rm -v "$PWD:/project:Z" -w /project -e ARBOR_UPDATE_URL docker.io/electronuserland/builder:wine npx electron-builder --win --publish never
```

How the published packages are made is in [[Architecture and releases]].
