Releases are published on [GitHub Releases](https://github.com/OneMarcLabs/arbor/releases). The commands below always install the latest one.

## Before installing

- **Git** must be installed.
- **Git Credential Manager** stores the access tokens. On Windows it comes with Git for Windows. On Linux it is installed separately; the [README](https://github.com/OneMarcLabs/arbor#git-credential-manager) has the steps.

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

The `.rpm` and `.deb` packages belong to the system package manager and ignore the channel.
