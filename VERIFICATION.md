# Verification — File Cleanup Planner 0.3 RC1

## Executed before independent review
- Original CLI scan/select/clean suite: 25 checks passed.
- Live GUI/shared-state suite: 20 checks passed, including external CLI updates, human saves, cancellation, confirmed fixture cleanup and clearing selections.
- Additional generated F: duplicate suite: 9 checks passed (full content match, hardlink exclusion, preserved last-access for the tool's own hash reads, retained keeper, changed keeper refusal, stale-report refusal, missing-ID refusal, and truthful repeat-cleanup counts).

## Real F: data — no deletion or selection
`fcp scan F:\ --min-mb 20` reported 508 items: 361 protected, 142 needing judgement, 5 likely generated candidates. The scan warned about inaccessible paths; this is not a complete inventory or a deletion recommendation.

`fcp duplicates F:\ --min-mb 20` found 5 separate duplicate copies totalling 474,687,242 logical bytes. It omitted 111 unreadable paths. No selection or cleanup was run on existing F: data. This figure is not physical space already freed, excludes sub-20-MB matches and is bounded to readable, permitted files.

The drive contains an old Windows installation and a Hermes workspace, not an empty test disk. Destructive tests created unique `FileCleanupPlanner-test-<uuid>` directories and removed only those generated fixtures.

## Clean-environment attempt
A Windows Sandbox was launched with networking, vGPU and clipboard redirection disabled, read-only app inputs, and a dedicated mapped output directory. Its Application Control policy blocked fcp.exe before the first program test could run. The saved Sandbox result explicitly records `success: false`, stage failed, and the policy error. Launcher exit 0 is not treated as a pass.

No App Control rules, host security policy or signature settings were weakened. A clean-PC run that permits the binary remains unverified; this cannot be represented as a successful clean-machine test. A local extracted-package smoke test uses the same host runtime and is separately limited to that.

## Reviews
Haiku (functional/UX) and Flash (code) reviewed the finished additions and both produced reproduced findings. Corrections applied and re-tested:

- **High — window could delete a previously saved item:** `Gui.DoClean` now refuses to clean when the save failed or the saved IDs do not match the screen; it reports that nothing was deleted.
- **High — credentials in a `.log` file:** `credentials.log`, `secrets.log`, `tokens.log`, `api_key.log` are now recognised as credentials, and a build tree containing one is protected rather than offered.
- **High — duplicate walk aborted by one long/unreadable path:** each entry is now handled independently, matching the main scan.
- **Medium — duplicate plans reset the recency setting:** duplicate plans carry `mode:duplicates`; the window no longer overwrites the person's "recent changes" value.
- **Medium — cleanup left deleted rows ticked:** the list and counts rebuild after every operation; failed operations publish an explicit failure activity instead of a stuck "Scanning…".
- **Medium — truncated "choose all" command:** every clean candidate is listed, not the first 50.
- **Medium — duplicate recency:** copies changed within the recency window are marked `recent` and explain why.
- **Lower — flag parsing:** `--confirm 0/false/no` is a dry run; a missing `--items` value is an error rather than item 1.
- **Lower — misleading outputs:** skipped-path warnings now appear in plain text; `duplicates <file>` errors; `status` without an argument and `help` omissions fixed.
- **Lower — nested data:** a rebuildable tree containing a database, mail store or real model weights is demoted to the person's decision instead of deletion.

Regression suite `test_review_fixes.py` (7 checks) covers the credential, duplicate-recency, flag-parsing and duplicate-on-file findings. All suites pass after the fixes: 25 CLI, 9 F: duplicate, 20 GUI/shared-workflow, 7 review regressions, 5 extracted-package.

Not reproduced or not changed: Haiku's report of an over-50-character path abort is covered by the per-entry fix; its `Copy agent command`/welcome-text notes are cosmetic and left as-is. Haiku also disclosed sending an Enter keystroke to whatever window was foreground during its first GUI smoke run — it believes that was the owner's LMC Archive app; no visible change in its screenshots, but the owner should glance at that app.

Packaging note: `package.py` copies to the owner's designated sync folder; that destination is now a single explicit constant and is not part of the app itself. Haiku observed a `.tmp.driveupload` folder there, i.e. Google Drive was syncing the delivery during review; remote sync completion is not verified.

## Extracted package
The portable archive was extracted into a generated F: test folder, then run with a Windows-only PATH and isolated app-data directories, outside the development folder. CLI startup/version and a Unicode/spaced-path scan passed. Five checks passed. This still uses the same host Windows runtime and is not presented as a clean-PC pass. The local website download target and displayed SHA-256 were checked against the real ZIP.
