Each repository has a terminal panel, opened with **Terminal** in the toolbar of the [[Repository view]]. Shells start in the folder of the repository.

![The terminal panel of a repository, with two shells in tabs](images/terminal.png)

## Tabs

Since 0.0.14 the panel has a header:

- **One tab for each shell.** The **+** button opens another, and each tab closes on its own.
- **The arrow beside +** lists the shells found on the computer and opens the one you pick.
- **Clear** empties the screen of the active terminal. The button at the far right hides the panel.

A shell keeps running while the panel is hidden, while the reflog is shown and while you work in another repository. Coming back shows it as you left it. A shell ends when its tab is closed, when you type `exit`, or when the tab of its repository is closed. Closing the last terminal hides the panel.

## Shells

| System | Shells offered |
|---|---|
| Linux and macOS | The shells listed in `/etc/shells` that are installed, with your own (`$SHELL`) as the default |
| Windows | PowerShell 7, Windows PowerShell (the default), Command Prompt, Git Bash and WSL, each when it is installed |

Git Bash is looked for where Git for Windows was installed, including an installation for one user only.

The default shell, or a command of your own, is set in [[Settings]] under **Terminal**. If that shell does not exist on the computer, the tab stays open and says why.

## Fonts and prompts with icons

Prompts such as powerlevel10k draw their icons and separators with glyphs that only patched fonts (Nerd Fonts) have. Arbor looks for the common ones (Meslo, FiraCode, JetBrains Mono, Hack, Cascadia, Source Code Pro, Ubuntu Mono, DejaVu and Symbols) and uses the first that is installed, with the system monospace font as the fallback.

If your font is not one of those, name it in [[Settings]] under **Terminal**, in **Terminal font**. Open terminals take the new font when it is saved.

The colours follow the theme of the app, light or dark.
