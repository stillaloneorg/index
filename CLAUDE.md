# Working on the Still Alone index

## Golden rules

- Every commit carries a `Signed-off-by:` line from the responsible person. The operator signs for work written by an agent.
- Keep secrets out of the repository, commit messages and logs.
- @fredestante approves every proposal and personally merges changes to `main`.
- Every change to `main` goes through a pull request. Never force-push to `main`.
- Follow these merge rules while private. GitHub's free plan may not enforce them on private repositories. Enable the rules in settings when the repository becomes public.

## Where things live

Use `routes.tsv` to map identifier prefixes to archive locations. Entries in `cases/`, `people/`, `places/` and `timeline/` refer to passages by identifier. Project approval files belong in `projects/`. A merge of a project file by @fredestante approves the project’s gates and tests.

Record accepted decisions in `docs/decisions.md`. Use `LICENSE-CONTENT.md` for attribution.

## Invariants

- Nothing needed to check a document lives only in the database; finished text, raw readings, audit and proofs live in Git.
- Hidden test pages and contest hold-out data are in no repository. Name a test set only by its fingerprint.
- No secret in the repository.
- Staging and production never share a database, a bucket or a repository.

## Voice of the copy

Use dry, exact British English. Cite the passage identifier for each catalogue claim.

## Run and verify

From the repository root, compare the instruction files and check the patch for whitespace errors.

```sh
cmp CLAUDE.md AGENTS.md
git -C "$PWD" diff --check
```

## Workflow of a change

Propose the change and obtain approval from @fredestante before implementation. Submit the smallest change on a branch, signed off, with verification steps in the pull request. Update the affected guidance and record accepted decisions.

## State

Private and being set up. Nothing has been published. This skeleton has no application, test suite or deployment.
