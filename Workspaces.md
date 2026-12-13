A workspace is a set of repositories, organised in groups that mirror how your platform is built: one group for each service, one for documentation, one for tools. A repository is in one group of a workspace, and can be in several workspaces.

![A workspace with its groups, the branch and state of each repository, and the filters](https://raw.githubusercontent.com/OneMarcLabs/arbor/main/docs/screenshots/workspaces.png)

## What a row shows

Each repository shows its name and folder, the branch it is on (or the commit, when detached), how many commits it is ahead of and behind its upstream, and its pending changes. A repository that cannot be read shows the error instead.

Double-click a repository to open it in its own tab; see [[Repository view]].

## Finding repositories

- **Search** matches repository names and branch names.
- **Filters** cut the list to what has changes, is behind, is ahead, has no upstream or has errors. Each filter shows its count.
- **Sort** orders by name or by what needs attention first.
- **Collapse all / Expand all** closes or opens every group at once, which a workspace with dozens of groups needs. Since 0.0.14.

A filter also limits what a batch action can touch: repositories hidden by the search or the filter are never part of a batch.

## Selecting

Click a row or its checkbox to select it, Shift+click to select a range, and use the checkbox of a group to select the whole group. The checkbox above the list selects everything that is visible. The list also works from the keyboard: arrows move, Space selects, Enter opens a repository or expands a group.

## Importing repositories

**Import folder** scans a folder and lists the repositories found in it.

- Only repositories that the workspace does not have yet are offered, and the dialog says how many it left out. Since 0.0.13.
- In a workspace that already has repositories, the new ones go by default to a group called **Recently imported**, created on the first such import and reused after. You can pick any other group. After importing, the list shows the new repositories selected. Since 0.0.14.
- **Git submodules** declared by a repository are found too, marked as submodules and left unselected, because a submodule follows the commit its parent records and should not join batch actions by surprise. Since 0.0.14.

## Groups

**Group** adds a group. Repositories move between groups from their context menu (**Move to group**), and a group is renamed or removed from its own menu. Removing a repository from a workspace never deletes anything on disk.

## More

- [[Batch actions]] run Git on the selected repositories.
- [[Workspace rules]] build and rebuild workspaces from a file.
- [[Dependencies]] shows how the repositories of the workspace depend on each other.
- [[Code graphs]] builds a graph of the code of each repository.
