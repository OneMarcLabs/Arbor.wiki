A rules file describes how the repositories under a folder are organised into workspaces and groups. A checkout of hundreds of repositories is organised in one step, and kept organised as repositories are added. The file is plain JSON (comments and trailing commas are allowed), so it can be versioned and shared with a team.

## Example

```jsonc
{
  "root": "/work/platform",
  "unmatched": { "workspace": "Platform - Code", "group": "Unsorted" },
  "rules": [
    { "match": "Services/Services CI", "workspace": "Platform - Code", "group": "Services - CI" },
    { "match": "Services/*/**", "workspace": "Platform - Code", "group": "Services - {1}" },
    { "match": ["Docs/*", "Tools/* - Wiki"], "workspace": "Platform - Documentation", "group": "Documentation" }
  ]
}
```

With this file, `Services/Billing/Domain/Billing Domain` lands in the group `Services - Billing` of the workspace `Platform - Code`. A complete example is in [`examples/layered-platform.arbor-rules.jsonc`](https://github.com/OneMarcLabs/arbor/blob/main/examples/layered-platform.arbor-rules.jsonc).

## Fields

| Field | Meaning |
|---|---|
| `root` | Folder scanned for repositories, up to 10 levels deep. A relative path is resolved against the folder of the rules file |
| `rules` | Ordered list; the first rule whose pattern matches a repository decides where it goes |
| `rules[].match` | A pattern or a list of patterns, relative to `root`. `*` matches within one folder name, a `**` folder matches any number of folders, and everything else is literal and case-sensitive |
| `rules[].workspace` | Name of the workspace the repository goes to |
| `rules[].group` | Name of the group. `{1}`, `{2}`... are replaced by the text matched by the first, second... `*` of the pattern |
| `unmatched` | Optional `workspace` and `group` for repositories that match no rule. Without it, they are left out and listed in the preview |

## Applying and re-applying

In Workspaces, **Apply rules...** asks for a rules file and shows a preview: each workspace it creates or changes, its groups, and how many repositories are added, moved or removed. Nothing is written until you apply, and applying scans again so the result matches the disk at that moment.

Workspaces built from a rules file show the file in their toolbar and a **Re-apply rules** button. They are rebuilt on every apply: a repository moved by hand inside them returns to the group its rule gives, and a group made by hand, such as **Recently imported**, is replaced by what the rules say. Workspaces that the file does not name are never touched.

Git submodules are left out by rules: a submodule comes with the repository that declares it.

## Sharing rules with a team

A rules file is meant to live in a shared repository, but `root` is a path on one machine. Two ways to keep one file for everyone:

- Put the rules file in the folder that holds the repositories and set `"root": "."`. A relative `root` is resolved against the folder of the rules file, so it works wherever the checkout is.
- Keep the file in a separate repository with an absolute `root` that matches the usual checkout path, and agree on that path in the team. Anyone with a different path changes `root` in their local copy.
