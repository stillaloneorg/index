# Still Alone · index

This is the catalogue and project registry for stillalone.org. It connects entries about cases, people, places and dates to identifiable passages in the archive.

The site reads its projects, collections and page lists from here every minute. No document is published yet.

## Project files

Each project has one file at `projects/<id>.yaml`. The field list is closed at every level.

| Field | Rule |
| --- | --- |
| `id` | Matches the filename stem and consists of lowercase ASCII letters, digits or hyphens. |
| `kind` | `collection`, `checking` or `contest`. |
| `title`, `holder`, `language`, `unit` | Non-empty text for each field. |
| `translation` | Boolean indicating whether an English translation is needed. |
| `credit` | Optional. The exact wording the holder asked for, shown on its own line on the collection, file and document pages; an `https` address in it becomes a link. |
| `unit_total`, `holder_units`, `famous_cases` | Optional. Respectively a non-negative integer or `null`, text describing the holder’s units, and a list of names. |
| `state` | A new project starts in `draft`. The permitted changes are `draft → approved`, `approved → open`, `open → paused` and `paused → open`. Edits may keep the current state. |
| `gate` | `criteria` lists public criteria as text. `thresholds` maps each name to a finite number or `null`. |
| `test_set` | Fingerprint and size only. `size` is a non-negative integer. `sha256` is `null` for size zero and 64 lowercase hexadecimal characters otherwise. |
| `kit` | Required for contests and forbidden for other kinds. Its only field is `sha256`, a 64-character lowercase hexadecimal fingerprint. |

Project files are permanent. Fred checks free text for hidden test material when he reviews the pull request.

## Page lists

Each holder file has one list at `projects/<id>/<file>.yaml`. The project must already be accepted or be accepted in the same commit. The list has seven fields. Its `file` matches the filename stem, `holder_url` links to the holder’s copy and `file_sha256` records its fingerprint, or `null` if it has never been downloaded.

The file sets default permissions in `scan` (`shown`, `holder_link` or `none`) and `text` (`publish` or `held`). The positive integer `page_count` gives the number of pages. In `pages`, each entry has a `page` number and may override either permission. Include every page from 1 to `page_count` exactly once. Include a page’s `sha256` exactly when its effective scan permission is `shown`. Showing any page also requires `file_sha256`. Both fingerprints use 64 lowercase hexadecimal characters.

Page lists and their page numbers are permanent. Permissions may change. While the scan verdict is FIX, production `br-an` requires `holder_link` for the file default and every page.

## Approval and recovery

Only Fred approves a project or page list, by merging its pull request into `main` as `@fredestante` (GitHub account ID `2853530`). The site checks the merger and validates each change before mirroring it. It refuses a direct push, even Fred’s, or a merge by another account, and records the refusal for each affected file.

A `base_changed` refusal means the file on which the edit was based differs from the last version the site accepted. Fred first merges a pull request restoring the exact last accepted file, including its absence if it had never been accepted. The check may fail on this restore. Fred may still merge it. The site recognises the restored version and Fred can then merge the fresh edit in a second pull request.

If `main` is rewritten or the gap exceeds 250 commits, the site stops advancing its cursor. Fred resets it by hand with one `wrangler d1 execute` on the site database for that environment. The site’s README names the database. Replace `<sha>` with the commit from which the site should resume.

```sql
UPDATE registry_cursor SET "commit" = '<sha>' WHERE id = 1;
```

## Run and check locally

From the repository root, with Node 24 and a local `origin/main` ref, run the same check as the pull request. It reads changes committed on the branch since the merge base.

```sh
npm ci
npm run check -- origin/main
cmp CLAUDE.md AGENTS.md
git -C "$PWD" diff --check
```

## Deploy

This repository has no deployment. Only `stillaloneorg/site` deploys.

## Where to change what

Use `routes.tsv` to map identifier prefixes to archive locations. Entries in `cases/`, `people/`, `places/` and `timeline/` refer to passages by identifier.

Edit contribution rules in `CONTRIBUTING.md`, agent instructions in both `CLAUDE.md` and `AGENTS.md`, and decision records in `docs/decisions.md`. The content terms and attribution form are in `LICENSE-CONTENT.md`.
