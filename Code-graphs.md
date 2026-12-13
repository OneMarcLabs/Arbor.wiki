*Since 0.0.15. In the develop channel for now, and still growing: graphs are built and kept up to date, and opening them comes next.*

A code graph describes what is inside a repository: its files, types and functions, and how they call and reference each other. Arbor builds one for each repository of a workspace with [graphify](https://github.com/Graphify-Labs/graphify), a separate tool.

For how repositories relate to *each other*, see [[Dependencies]], which needs no extra tool.

## Installing graphify

Arbor does not include graphify. It is a Python tool under the Apache-2.0 licence:

```bash
pipx install graphifyy
```

`pip install graphifyy` works too. Then open [[Settings]], section **Code graphs**: it says whether graphify answers and which version. If graphify is installed somewhere that is not on the PATH, give the full path of the program there.

## Building the graphs

**Graphs**, in the toolbar of a workspace, shows the state of the workspace, such as "17 current, 1 stale, 3 missing of 21", and the buttons:

- **Build N graphs** builds the graphs that are missing or stale, a few repositories at a time. It can be stopped, and closing the dialog does not stop it.
- **Clear and rebuild** deletes every graph of the workspace and builds them all again, after asking.

One repository that fails does not stop the others; the failures are listed with their reason when the build ends. A repository with no commit yet is shown as "without a commit" and is left alone.

## States

| State | Meaning |
|---|---|
| Current | The graph was built from the commit the repository is on |
| Stale | The repository has moved to another commit since the graph was built |
| Missing | The repository has no graph yet |
| Without a commit | There is nothing to build a graph from |

Nothing is rebuilt on its own. After a pull or a checkout the graph is marked stale, and it is built again when you ask.

## Where the graphs are

In Arbor's own data folder, under `graphs/<workspace>/<repository>/`. See [[Troubleshooting]] for where that folder is. **Nothing is ever written into a repository**: a repository is only read.

## Privacy

Building the graph of code happens on your computer and needs no AI service. graphify can also use AI models for other tasks, and by itself it picks a cloud service when it finds its credentials in the environment.

**Keep graphify on this computer**, in Settings and on by default, starts graphify without the API keys and cloud profiles of those services, so it has no account to send code to.

## Limits

- A build takes time: about a second for a small repository and longer for large ones. A workspace of hundreds of repositories takes minutes.
- The graphs are not opened from Arbor yet.
- Not tested on Windows.
