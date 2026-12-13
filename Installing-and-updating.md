Releases are published on [GitHub Releases](https://github.com/OneMarcLabs/arbor/releases). The commands below always install the latest one.

## Packages

The packages bundle everything Arbor needs except Git.

| Package | Platform | Updates |
|---|---|---|
| `Arbor-<version>-linux-x86_64.AppImage` | Any x64 Linux. Needs FUSE 2 (`fuse-libs` on RHEL, `libfuse2` on Ubuntu) | Updates itself |
| `Arbor-<version>-linux-x86_64.rpm` | RHEL, Fedora | By hand: install the new package |
| `Arbor-<version>-linux-amd64.deb` | Debian, Ubuntu | By hand: install the new package |
| `Arbor-<version>-win-x64.exe` | Windows 10 and 11, x64. Installs per user, no administrator rights needed | Updates itself |

There is no `dnf` or `apt` repository for Arbor yet, so the package manager installs the `.rpm` and `.deb` files but does not find new versions by itself. The installers are not code signed. macOS is not packaged yet.

## Before installing

- **Git** 2.23 or newer must be installed and on the `PATH`.
- **VS Code** is optional: the **Open in VS Code** button needs the `code` command on the `PATH`.
- **Git Credential Manager** stores the access tokens. It is needed for the Accounts page and for HTTPS remotes that have no other credential helper.

Git for Windows already includes Git Credential Manager. On macOS:

```bash
brew install --cask git-credential-manager
```

On Linux, with the .NET SDK installed:

```bash
dotnet tool install -g git-credential-manager
git-credential-manager configure
git config --global credential.credentialStore secretservice
```

The `secretservice` store needs a desktop keyring such as GNOME Keyring or KWallet.

## Linux

**AppImage (recommended: it updates itself)**

```bash
base=https://github.com/OneMarcLabs/arbor/releases/latest/download
file=$(curl -fsSL "$base/latest-linux.yml" | sed -n 's/^path: //p')
mkdir -p ~/Applications && curl -fL -o ~/Applications/Arbor.AppImage "$base/$file"
chmod +x ~/Applications/Arbor.AppImage
~/Applications/Arbor.AppImage
```

On RHEL 9 the AppImage needs `sudo dnf install fuse-libs`; on Ubuntu, `sudo apt install libfuse2`. Keep the file where it is: updates replace it in place.

**RHEL or Fedora package**

```bash
base=https://github.com/OneMarcLabs/arbor/releases/latest/download
version=$(curl -fsSL "$base/latest-linux.yml" | sed -n 's/^version: //p')
sudo dnf install "$base/Arbor-$version-linux-x86_64.rpm"
```

**Debian or Ubuntu package**

```bash
base=https://github.com/OneMarcLabs/arbor/releases/latest/download
version=$(curl -fsSL "$base/latest-linux.yml" | sed -n 's/^version: //p')
curl -fLO "$base/Arbor-$version-linux-amd64.deb" && sudo apt install "./Arbor-$version-linux-amd64.deb"
```

The `.rpm` and `.deb` packages do not update themselves: run the same commands again for a new version.

## Windows

In PowerShell, with no administrator rights needed:

```powershell
$base = 'https://github.com/OneMarcLabs/arbor/releases/latest/download'
Invoke-WebRequest "$base/latest.yml" -OutFile "$env:TEMP\arbor-latest.yml"
$file = ([regex]::Match((Get-Content "$env:TEMP\arbor-latest.yml" -Raw), '(?m)^path: (.+)$')).Groups[1].Value.Trim()
Invoke-WebRequest "$base/$file" -OutFile "$env:TEMP\$file"
Start-Process "$env:TEMP\$file"
```

SmartScreen warns that the installer is not signed: choose **More info** and **Run anyway**. Install Git for Windows first (`winget install Git.Git`).

## Starting Arbor

| Package | From the desktop | From a terminal |
|---|---|---|
| AppImage | **Arbor** in the applications menu after the first start (see below) | `~/Applications/Arbor.AppImage` (wherever you saved it) |
| `.rpm` or `.deb` | **Arbor** in the applications menu | `arbor` (a link in `/usr/bin` to `/opt/Arbor/arbor`) |
| Windows installer | **Arbor** in the Start menu or on the desktop | `& "$env:LOCALAPPDATA\Programs\Arbor\Arbor.exe"` in PowerShell, unless another folder was chosen during installation |

Add `--repo=<path>` to open a repository directly, for example `arbor --repo=/work/platform/Billing` or `Arbor.exe --repo=C:\work\platform\Billing`.

Started from a terminal, Arbor keeps it busy until it closes. To start it in the background on Linux:

```bash
~/Applications/Arbor.AppImage &>/dev/null & disown
```

On its first start, the AppImage adds itself to the applications menu: it writes `~/.local/share/applications/arbor.desktop` (under `$XDG_DATA_HOME` when set) and the icon next to it. When the file is moved, the next start fixes the entry. Arbor only changes entries it wrote itself, marked with `X-Arbor-Managed=true`: remove that line to keep a customised entry as it is, or set `ARBOR_NO_DESKTOP_ENTRY=1` to turn this off.

## First steps

1. To work with a GitLab server over HTTPS, open **Accounts** and add it with a Personal Access Token that has the `read_api` and `write_repository` scopes. The token is handed to Git Credential Manager; Arbor never writes it to its own files.
2. Open **Workspaces**, create a workspace and use **Import folder** to add the repositories under a folder. See [[Workspaces]].
3. If you have hundreds of repositories, describe their layout once in a rules file and use **Apply rules...** instead. See [[Workspace rules]].

## Updates

The AppImage and the Windows installer update themselves: Arbor checks when it starts, downloads the new version in the background and installs it when you quit. Only the parts of the package that changed are downloaded. Arbor never installs a version older than the one it is.

There are two channels, chosen in [[Settings]] under **Updates**:

| Channel | What it follows |
|---|---|
| Stable | The releases. This is the default |
| Develop | The build of every merged change. It comes first and may be unstable |

A copy on the develop channel that is switched to Stable stays as it is until a release newer than it comes out. Saving the channel checks for updates at once, without a restart.

**Update feed**, in the same section, is an address that replaces the feed the build was published with, for example a mirror. It is used for either channel, and leaving it empty goes back to the built-in feed.

Set the environment variable `ARBOR_DISABLE_UPDATES=1` to turn updates off.

The `.rpm` and `.deb` packages belong to the system package manager and ignore the channel.
