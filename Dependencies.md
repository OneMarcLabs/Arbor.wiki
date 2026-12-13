*Since 0.0.15.*

A workspace usually holds repositories that are tied together by the packages they publish and use. **Dependencies**, in the toolbar of a workspace, shows those ties.

## What it reads

Arbor reads the project files that Git tracks in each repository, so dependencies restored on disk (`node_modules`, `obj`) are never read:

| Ecosystem | Files | What a repository publishes | What it uses |
|---|---|---|---|
| .NET | `.csproj`, `.fsproj`, `.vbproj` | `PackageId`, or else `AssemblyName`, or else the name of the project file | Every `PackageReference` |
| npm | `package.json` | `name` | `dependencies`, `devDependencies`, `peerDependencies` and `optionalDependencies` |

A repository depends on another one of the workspace when it uses a package the other publishes. NuGet names ignore case and npm names do not, and a NuGet package never satisfies an npm dependency of the same name.

Nothing is written anywhere, and no other tool is needed. A workspace of several hundred repositories takes a couple of seconds.

## The map

![The dependency map of a workspace: the linked repositories, the most used first](images/dependencies.png)

The dialog opens with a summary, such as "48 of 60 repositories are linked, by 95 dependencies", and the linked repositories with the most used first. Those are the ones a change reaches furthest from.

The filter finds a repository by its name or by a package: type a package name to see who publishes it and who uses it.

## One repository

![One repository with what it depends on and what uses it, and the package behind each link](images/dependencies-repository.png)

Click a repository to see two lists:

- **Depends on:** the repositories that publish packages it uses.
- **Used by:** the repositories that use packages it publishes.

Each line names the package behind the link, and a click moves to that repository. **All dependencies** goes back to the map.

The same view opens from the context menu of a repository in the workspace, with **Related repositories...**.

## Select with related

**Select with related** closes the dialog and selects, in the workspace, the repository together with the ones it depends on and the ones that use it. The search and the filter are cleared and the groups are opened as needed, so nothing is selected out of sight. From there, a [[Batch actions|batch action]] runs on all of them.

## Limits

- Only .NET and npm are read. Repositories of other ecosystems show as not linked.
- A package name computed from MSBuild properties, such as `$(Company).Tools`, is ignored and the name of the project file is used.
- It is a list to walk through, not a drawing.
