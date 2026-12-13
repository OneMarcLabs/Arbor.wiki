*Since 0.0.15.*

A code graph describes what is inside a repository: its files, types and functions, and how they call and reference each other. Arbor builds one for each repository of a workspace with [graphify](https://github.com/Graphify-Labs/graphify), a separate tool.

For how repositories relate to *each other*, see [[Dependencies]], which needs no extra tool.

## Installing graphify

Arbor does not include graphify. It is a Python tool under the Apache-2.0 licence:

```bash
pipx install graphifyy
```

`pip install graphifyy` works too. Then open [[Settings]], section **Code graphs**: it says whether graphify answers and which version. If graphify is installed somewhere that is not on the PATH, give the full path of the program there.

## Building the graphs

![The graphs of a workspace after a build: eight current of eight](images/graphs.png)

**Graphs**, in the toolbar of a workspace, shows the state of the workspace, such as "17 current, 1 stale, 3 missing of 21", and the buttons:

- **Build N graphs** builds the graphs that are missing or stale, a few repositories at a time. It can be stopped, and closing the dialog does not stop it.
- **Clear and rebuild** deletes every graph of the workspace and builds them all again, after asking.

One repository that fails does not stop the others; the failures are listed with their reason when the build ends. A repository with no commit yet is shown as "without a commit" and is left alone.

## From the list

![A workspace where every repository has a dot beside its name, for its code graph](images/workspace-marks.png)

Repositories with a graph have a small dot beside their name in the workspace list, in a warning colour when the graph is stale. The context menu of a repository has **Build code graph** (or **Rebuild code graph** when it is stale), and the menu of a group has **Build code graphs** for the repositories of that group.

## Looking at a graph

![The code graph of a repository in its own window: types, methods and files as nodes, grouped by colour](images/graph-window.png)

**View code graph**, in the context menu of a repository that has a graph, opens it in a window of its own: the files, types and functions of the repository as nodes, grouped by colour, with a search box and the details of the node you click.

- The page is made the first time a graph is opened, and again after the graph is rebuilt. That takes some seconds; a message says it is on its way. After that it opens at once.
- A stale graph still opens, with a note that it is older than the commit checked out.
- The window needs a connection to the internet the first time, to load the library that draws the graph (vis-network, from unpkg.com). Nothing about your code is sent: the graph is inside the page.
- Very large graphs, with thousands of nodes, have no page: graphify does not make one.

The window is isolated from the rest of Arbor. It has no access to the app, and it may load only its own page and that one library; any other request is refused.

## What a change affects

**What a change affects...**, in the context menu of a repository that has a graph, answers two questions at once.

![What depends on the type Invoice inside its repository, by file and line, and the two repositories that use the package](images/impact.png)

- **In this repository:** give the name of a type, a function or a file. The graph lists what depends on it directly, grouped by file, with the line and the kind of dependency (calls, references, imports and so on). A name the graph does not know, or one that several things share, gets a note saying so: try the exact or a more specific name.
- **Other repositories:** the repositories of the workspace that use a package this one publishes, from [[Dependencies]]. The code graph does not look across repositories, so this part is by package, not by type.

**Select with these** selects the repository and those others in the workspace, ready for a [[Batch actions|batch action]].

## Building when importing

**Build graphs when importing**, in [[Settings]] under **Code graphs**, builds the graph of each repository as it is imported into a workspace, in the background. It is off by default, because importing hundreds of repositories at once starts a long build.

## Rebuilding after Git actions

*Since 0.0.16. In the develop channel for now.*

**Rebuild graphs after Git actions**, in [[Settings]] under **Code graphs**, builds a graph again when an action in Arbor moves its repository to another commit: a commit, a pull, a checkout or a merge in the repository view, or a batch action in a workspace. It works in the background and says nothing when it goes well; the dot in the list goes back to its normal colour. It is off by default.

- Only graphs that already exist are built again. A repository that never had a graph does not get one this way.
- A repository that is in several workspaces has its graph built again in each of them.
- Changes made outside Arbor, in the integrated terminal or in another program, are not noticed at once: the graph is marked stale, and it is built again with the next action in Arbor on that repository, or when you ask.

## States

| State | Meaning |
|---|---|
| Current | The graph was built from the commit the repository is on |
| Stale | The repository has moved to another commit since the graph was built |
| Missing | The repository has no graph yet |
| Without a commit | There is nothing to build a graph from |

Unless **Rebuild graphs after Git actions** is on, nothing is rebuilt on its own: after a pull or a checkout the graph is marked stale, and it is built again when you ask.

## Where the graphs are

In Arbor's own data folder, under `graphs/<workspace>/<repository>/`. See [[Troubleshooting]] for where that folder is. **Nothing is ever written into a repository**: a repository is only read.

## Privacy

Building the graph of code happens on your computer and needs no AI service. graphify can also use AI models for other tasks, and by itself it picks a cloud service when it finds its credentials in the environment.

**Keep graphify on this computer**, in Settings and on by default, starts graphify without the API keys and cloud profiles of those services, so it has no account to send code to.

## Limits

- A build takes time: about a second for a small repository and longer for large ones. A workspace of hundreds of repositories takes minutes.
- The groups in a graph are numbered, not named: naming them needs a language model, which Arbor does not use.
- There is no view of the whole workspace as one graph.
- Not tested on Windows.
