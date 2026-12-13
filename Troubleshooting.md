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

### workspaces.json

A list of workspaces:

```json
[
  {
    "id": "6f1c0d2a9b8e4f7a8c3d2e1f0a9b8c7d",
    "name": "Platform - Code",
    "groups": [
      {
        "id": "0a9b8c7d6f1c0d2a9b8e4f7a8c3d2e1f",
        "name": "Services - Billing",
        "repositories": ["/work/platform/Services/Billing/Domain/Billing Domain"]
      }
    ],
    "rulesFile": "/work/arbor-config/platform.arbor-rules.jsonc"
  }
]
```

| Field | Meaning |
|---|---|
| `id` | Unique id of the workspace or group. Arbor creates it; any unique text works when editing by hand |
| `name` | Name shown in Arbor |
| `groups[].repositories` | Absolute paths of the repositories, in the format of the operating system |
| `rulesFile` | Rules file the workspace was built from, or `null` for a workspace managed by hand. See [[Workspace rules]] |

The file is strict JSON, with no comments. Repository paths are absolute, so it only works on machines where the repositories are at the same paths: to share a layout between people or machines, share a rules file instead and let each person apply it. To edit the file by hand, close Arbor first: a change made in Arbor while the file is open in an editor replaces the edits.

### Environment variables

| Variable | Effect |
|---|---|
| `ARBOR_DATA_DIR` | Another folder for the data |
| `ARBOR_DISABLE_UPDATES=1` | Arbor does not look for updates |
| `ARBOR_NO_DESKTOP_ENTRY=1` | The AppImage does not add itself to the applications menu |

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
