Arbor is a graphical Git client for platforms made of many repositories. It gives you the overview of a whole platform (which repositories are behind, which have work not pushed, what branch each one is on), runs Git actions on many repositories at once without surprises, and has a full client for one repository a click away.

This wiki describes what Arbor does, how to use it and how to build it. How to contribute is in [CONTRIBUTING](https://github.com/OneMarcLabs/arbor/blob/main/CONTRIBUTING.md).

## Start here

- [[Installing and updating]]: packages for Linux and Windows, first steps, and the update channels.
- [[Workspaces]]: sets of repositories organised in groups, with filters and import.
- [[Batch actions]]: fetch, pull, push, branches and stashes on many repositories at once.

## Features

- [[Workspace rules]]: organise hundreds of repositories from one small file.
- [[Repository view]]: commit graph, staging, branches, submodules and merge requests.
- [[Terminal]]: shells in tabs inside each repository.
- [[Dependencies]]: which repositories use the packages others publish.
- [[Code graphs]]: a graph of the code of each repository, built with graphify.

## Reference

- [[Settings]]: every setting, section by section.
- [[Troubleshooting]]: where the data is, and what to check when something does not work.

## Development

- [[Building from source]]: requirements, build, run, tests and packages.
- [[Architecture and releases]]: how the code is organised, and how builds and releases are made.

## Status

Arbor is below 1.0 and used every day on Linux. Windows packages are built by every release and are tested less. Changes between versions are in the [changelog](https://github.com/OneMarcLabs/arbor/blob/main/CHANGELOG.md), plans are in the [roadmap](https://github.com/OneMarcLabs/arbor/blob/main/ROADMAP.md), and bugs and ideas are welcome as [issues](https://github.com/OneMarcLabs/arbor/issues).

Each page says from which version a feature exists when it is recent. A feature marked "develop channel" is in the builds of the develop channel and not yet in a release.
