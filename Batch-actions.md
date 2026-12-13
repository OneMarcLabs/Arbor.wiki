A batch action runs the same Git action on every selected repository of a workspace: **Fetch**, **Pull**, **Push**, **Switch branch**, **New branch**, **Stash** and **Pop**. They are in the bar above the list and in the context menu of a repository or of a selection.

![The preview of a batch pull: which repositories will run and which are skipped, with the reason](https://raw.githubusercontent.com/OneMarcLabs/arbor/main/docs/screenshots/batch.png)

## Safe by default

- **A preview comes first.** It lists the repositories that will run and the ones that will be skipped, with the reason for each.
- **Each repository is checked again just before it runs**, so the preview cannot go stale.
- **Pull is fast-forward only**, and nothing is ever force pushed.
- **Repositories with uncommitted changes or an operation in progress are skipped** where the action would be risky.
- **One failure does not stop the others.**
- **Only what you can see is touched.** Repositories hidden by the search or by a filter are never part of a batch.

## While it runs

A batch runs in a dialog that can be sent to the background with **Run in background**. Its progress stays in the status bar, and a click there brings the dialog back. **Stop** cancels what has not finished.

A batch that finishes cleanly closes itself and leaves a summary message. One with failures stays open, with the failures first and the full error of each.

## How many at once

The number of repositories processed in parallel is in [[Settings]] under **Workspaces**. It defaults to 6 and cannot exceed 12. Higher values put more load on the Git server.

## Selecting related repositories

[[Dependencies]] can select a repository together with the ones it depends on and the ones that depend on it, ready for a batch action.
