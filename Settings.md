![The settings, grouped in sections that open and close, each with its own Save](images/settings.png)

Settings open from the button at the top right. Since 0.0.14 they are grouped in sections that open and close. **Each section saves on its own**, with its own **Save** button, and shows its own errors: a problem in one section does not keep another from being saved. The sections you close stay closed the next time.

## Workspaces

| Setting | What it does |
|---|---|
| Repositories processed in parallel | How many repositories a [[Batch actions|batch action]] works on at the same time. Default 6, maximum 12. Higher values put more load on the Git server |

## Commits

| Setting | What it does |
|---|---|
| Offer to push and open a merge request after a commit | On work branches, the message after a commit has **Push** and **Push and open merge request** buttons. On by default. See [[Repository view]] |

## Terminal

Since 0.0.14. See [[Terminal]].

| Setting | What it does |
|---|---|
| Terminal shell | The shell a new terminal starts: the default of the system, one of the shells found on the computer, or **Command...** for a program and its arguments (put quotes around a path that has spaces). Terminals already open keep their shell |
| Terminal font | A font name, or several separated by commas. Empty uses the first patched (Nerd) font found, and the system monospace font otherwise |

## Code graphs

Since 0.0.15. See [[Code graphs]].

The top of the section says whether graphify is installed and which version, or how to install it. Saving the section looks again.

| Setting | What it does |
|---|---|
| graphify command | Empty uses the graphify found on the PATH. Otherwise, the full path of the program |
| Graphs built in parallel | How many repositories graphify works on at the same time. Default 4, maximum 8 |
| Build graphs when importing | Repositories imported into a workspace get their code graph right away, in the background. Off by default |
| Rebuild graphs after Git actions | Builds a graph again, in the background, when an action in Arbor moves its repository to another commit. Only graphs that already exist. Off by default. Since 0.0.16, in the develop channel for now |
| Keep graphify on this computer | Starts graphify without the credentials of cloud AI services, so it has no account to send code to. On by default |

## Updates

See [[Installing and updating]].

| Setting | What it does |
|---|---|
| Update channel | **Stable** follows the releases. **Develop** follows the build of every merged change, which comes first and may be unstable. Saving it checks for updates at once |
| Update feed | Where this copy looks for new versions. Empty uses the feed it was published with. An address given here is used for either channel; **Use the built-in feed** clears it |

Only the AppImage and the Windows installer update themselves. The `.rpm` and `.deb` packages ignore these two settings.

## Where settings are kept

In `settings.json`, in Arbor's data folder; see [[Troubleshooting]]. A file written by an older version stays valid: a setting it does not have takes its default.
