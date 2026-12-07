# Publishing, Rollback, and Backup Workflow

The owner publishes the local package manually through GitHub's website. Codex edits and verifies the working copy only; it does not write to GitHub, use repository credentials, merge changes, or publish releases. Keep branch protections and the owner-managed private backup process in place.

## Routine update

1. After local changes are ready, run `python tools/bump_version.py` from the web folder so `index.html`, `map.html`, `app.js`, and `home.js` advance together. Pass an explicit `YYYYMMDD-N` only when a specific version is required. Run `python tools/run_tests.py` and `python tools/validate_data.py`, then prepare the exact upload and deletion inventory.
2. On GitHub, create one short-lived `update/YYYY-MM-DD-description` branch from `main` for the complete change set. Never upload routine changes directly to `main`.
3. At the repository root containing `app.js`, upload the changed root files. Whenever a data file changes, upload the entire clean `Web Map Interface/data` folder; whenever a tool or test changes, upload the entire clean `Web Map Interface/tools` folder. Upload each folder at the repository root so paths remain `data/...` and `tools/...`; do not create nested `data/data` or `tools/tools` directories. Review every included file for publishability before recommending a folder upload.
4. Folder uploads add or replace matching paths; they do not synchronize directories or remove old remote files. For confirmed obsolete remote-only files, use GitHub's file view to propose deletion of each exact path on the same update branch. Commit or propose those deletions there, then include them in the same pull request as the uploads. Never delete a path solely because it is missing locally.
5. If the upload must be split, keep every commit on the same update branch. Do not substitute a ZIP for uploading the folder contents. Check the branch selector before each upload or deletion.
6. Review the branch's **Files changed** view for unexpected changes, missing files, duplicate nested folders, and the exact deletions. Open one pull request into `main`, review it, and merge it under the repository's protections. GitHub Pages publishes from `main`.
7. Confirm the published change on phone and desktop before closing applicable `BACKLOG.md` items.

In GitHub's file-delete view, seeing `This file was deleted` is only a proposed change. Select **Commit changes** or **Propose changes**, save it to the same update branch, and merge that branch's pull request before expecting the deletion on `main`.

## Codex update handoff format

For each testable update, the owner-facing package includes:

- One suggested update branch and one short commit/pull-request description.
- The changed root files and, when applicable, the complete clean `data` and `tools` folders to upload at the repository root.
- A separate exact list of confirmed remote deletions, or `None`.

If any file in a proposed whole-folder upload is unsuitable, do not recommend that folder until the contents have been safely prepared; identify the exception and provide the smallest safe alternative.

## Pre-publish checklist

- Bump all versioned local CSS/JavaScript references together when a versioned asset changes.
- Confirm the publish folder contains no raw GPX, `_candidates/`, `__pycache__/`, temporary diagnostics, or unexpected symlinks.
- Confirm no temporary diagnostic page or private source material is included.
- Update `data/README.md` whenever a data convention changes.
- Run `python tools/validate_data.py` and `python tools/run_tests.py`; both disable Python bytecode output and must finish cleanly.
- Keep applicable `BACKLOG.md` checks open until the published site is confirmed on phone and desktop.

## Roll back a problem

1. Open the merged pull request that introduced the problem.
2. Select **Revert** to create a pull request that undoes that change.
3. Review and merge the revert pull request under the usual protections.
4. Confirm the published site has returned to the prior behavior.

Avoid deleting files manually or rewriting Git history during a rollback. If GitHub cannot create the revert automatically, stop and inspect the conflict before proceeding.

## Stable milestone

Create a stable release only after a version has been confirmed on the published site.

1. In the public map repository, open **Releases** and draft a release.
2. Create a tag named `stable-YYYY-MM-DD-vN`, targeting the confirmed commit on `main`.
3. Briefly describe what was confirmed and publish the release.
4. Download the release's source ZIP.

Small interim updates remain recoverable through their reviewed branches and pull requests; they do not each need a stable release.

## Owner-managed backup

Keep the separate private backup under owner-only control. Codex and other external automations must not access it, modify it, or request its credentials.

After each stable milestone, the owner manually downloads the confirmed source ZIP from the public repository, creates the matching backup release, attaches the ZIP, and stores a second copy outside the project folder. This remains independent of the live repository and its automations.

## Restore sources

Use them in this order:

1. Revert the most recent pull request when one known change caused a problem.
2. Use a stable tag/release when several changes need to be rolled back together.
3. Use the owner-managed backup ZIP if the live repository or its history is unavailable.
