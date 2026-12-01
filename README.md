# Still Alone · index

This is the catalogue and project registry for stillalone.org. It connects entries about cases, people, places and dates to identifiable passages in the archive.

The repository is private and being set up. Nothing has been published. It contains only the repository skeleton.

## Run and check locally

There is no application to run or test suite to install. From the repository root, check that the instruction files match and that the patch passes Git’s whitespace check.

```sh
cmp CLAUDE.md AGENTS.md
git -C "$PWD" diff --check
```

## Deploy

This repository has no deployment. Only `stillaloneorg/site` deploys.

## Where to change what

Use `routes.tsv` to map identifier prefixes to archive locations. Entries in `cases/`, `people/`, `places/` and `timeline/` refer to passages by identifier. Project approval files belong in `projects/`. A merge of a project file by @fredestante approves the project’s gates and tests.

For changes to the skeleton, edit contribution rules in `CONTRIBUTING.md`, agent instructions in both `CLAUDE.md` and `AGENTS.md`, and decision records in `docs/decisions.md`. The content terms and attribution form are in `LICENSE-CONTENT.md`.
