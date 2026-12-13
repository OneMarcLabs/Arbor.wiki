Opening a repository, from a workspace or with the **+** tab, gives a full client for it in a tab of its own.

![The commit graph, branches, tags and pending changes of one repository](https://raw.githubusercontent.com/OneMarcLabs/arbor/main/docs/screenshots/repository.png)

## Toolbar

**Fetch**, **Pull**, **Push**, **Branch**, **Stash** and **Pop** act on the repository. On the right, **Terminal** opens the [[Terminal]], **VS Code** opens the folder in the editor, the browser button opens the repository on its server, and **Reflog** shows where HEAD has been.

## Sidebar

The left side lists local branches, remote branches, remotes, tags, stashes, worktrees and submodules. Each has a context menu:

- **Branches:** check out, rename, push, force push (with lease), add a worktree, delete, and open or create the merge request.
- **Tags** can be deleted, **stashes** applied, popped or dropped, and **remotes** added and removed.
- **Submodules** open in a tab of their own with a double-click or **Open**. One that is not initialised has nothing to open yet. Since 0.0.14.

## Commit graph

The centre shows the history as a graph, with a filter above it. A commit with several branches or tags shows the first one and a **+N** count; the tooltip lists them all (since 0.0.14).

The context menu of a commit has: check out this commit, create a branch or a tag here, cherry-pick, revert, reset the current branch (soft, mixed or hard) and copy the hash.

## Changes and commits

The right side lists unstaged and staged files. Stage a whole file or single hunks, see the diff, and open **Blame** or **File history** for a file. Write the summary and description and choose **Commit**, or **Commit & push** to do both.

Merge conflicts open in a view with both sides and the result to edit.

## Merge requests

After a commit on a work branch (anything but `main`, `master`, `develop`, `development`, `trunk`, `release` and `hotfix`), a message offers **Push** and **Push and open merge request**. The offer can be turned off in [[Settings]] under **Commits**.

Arbor does not create merge requests itself and needs no token for them: it opens the server's own page, where templates, reviewers and approvals apply. After a push, GitLab prints a link to create the merge request or to the one already open, and Arbor uses that link, so none is created twice. GitHub's link to create a pull request works the same way.

An amended commit is never pushed from the commit box, because it replaces a commit the server may already have; use force push on the branch.
