## Where Arbor keeps its data

| Platform | Folder |
|---|---|
| Linux | `~/.config/arbor` |
| macOS | `~/Library/Application Support/arbor` |
| Windows | `%APPDATA%\arbor` |

Set `ARBOR_DATA_DIR` to use another folder.

| File or folder | Content |
|---|---|
| `workspaces.json` | Workspaces, their groups and the repository paths in each group |
| `settings.json` | Application settings |
| `accounts.json` | Server URL and username of each account. Tokens are never stored here |
| `graphs/` | The [[Code graphs]], one folder for each repository of each workspace. Safe to delete: they are built again |

The JSON files are replaced atomically on every change, so they are safe to back up or copy at any time. Removing a repository from a workspace, or a workspace itself, never deletes anything from the repositories on disk.

## Credentials

Access tokens are handed to Git Credential Manager, which keeps them in the credential store of the system. Arbor never writes them to its own files. Commands that run in the background never prompt, so a remote needs a stored credential or an SSH agent.

GitLab Personal Access Tokens need the `read_api` and `write_repository` scopes. Accounts support GitLab servers only for now.

## The terminal shows boxes instead of icons

The prompt uses glyphs that the font does not have. Install a patched font (a Nerd Font) or name the one you use in [[Settings]] under **Terminal**. See [[Terminal]].

## A terminal tab says the shell was not found

The shell chosen in [[Settings]] under **Terminal** does not exist on this computer. Choose another one there, or open one from the arrow beside the **+** of the terminal panel.

## Arbor does not update

- Only the AppImage and the Windows installer update themselves. The `.rpm` and `.deb` packages are updated by installing the new package.
- An update is downloaded while Arbor runs and installed when it quits: after the download, close Arbor and open it again.
- Arbor never installs an older version. A copy from the develop channel that is switched to Stable waits for a release newer than it.
- The AppImage must stay where it was first run from; the update replaces that file.

## Graphs: "graphify was not found"

graphify is a separate tool and has to be installed; see [[Code graphs]]. If it is installed but not on the PATH that Arbor sees, give its full path in [[Settings]] under **Code graphs**. An app started from the desktop menu may not have the same PATH as your terminal.

## A repository shows an error in a workspace

The row shows the message Git gave. The usual causes are a folder that was moved or deleted, and a remote that needs a credential. **Refresh** reads every repository again.

## Reporting a problem

Open an [issue](https://github.com/OneMarcLabs/arbor/issues) with the version (bottom right of the window, or **About**), the system, and what you did. The [changelog](https://github.com/OneMarcLabs/arbor/blob/main/CHANGELOG.md) says what changed in each version.
