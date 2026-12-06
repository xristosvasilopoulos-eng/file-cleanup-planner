# File Cleanup Planner — agent guide

You are helping a person reclaim space from AI-assisted project work. Use their existing project context to distinguish disposable working copies from unique data. The tool supplies measurements and checks; it does not know whether a project is finished.

## Work alongside the visible window

Use `fcp.exe`. The person can double-click `File Cleanup Planner.exe`. Both use the same engine and report files.

Ask for the **Shared plan** path shown in the window, or use the command copied by **Copy agent command**. Target that file with `--out`. The open window follows your scans, selections and results automatically.

If you choose a new shared location, launch:

```text
fcp window "C:\Cleanup\plan.json"
```

The path need not exist yet. The window waits for your scan. These are local commands, not a built-in AI integration.

## Conversation workflow

1. Establish the folder the user wants assessed. Scan it without changing project content:
   ```text
   fcp scan "D:\Projects" --out "C:\Cleanup\plan.json"
   ```
2. Read the JSON and plain-text summary. Lead with a few useful groups and their sizes. Explain likely rebuild steps, uncertain data and known dependencies. A folder called `build` is not proof that its contents can be recreated. Do not claim equal names mean byte-identical duplicates.
3. Use project records and the user's decisions to identify what is superseded or still needed. Databases, models and archives may be replaceable or unique. Do not label them important or disposable merely because of their type.
4. Obtain approval for the proposed items/groups and timing. Do not silently expand the approved list. Routine follow-through within an agreed cleanup needs no repeated approval ceremony.
5. Save the agreed selection:
   ```text
   fcp select "C:\Cleanup\plan.json" --items 3,7,12 --wait 7
   ```
   Nothing moves. The window ticks those items and displays the operation. The shared choice lives at `C:\Cleanup\plan.json.chosen.json`. Human choices saved in the window appear in that same file. Read them before cleaning.
6. When due, perform a dry run:
   ```text
   fcp clean "C:\Cleanup\plan.json.chosen.json"
   ```
7. Within the user's deletion authority, run:
   ```text
   fcp clean "C:\Cleanup\plan.json.chosen.json" --confirm
   ```
   Deletion is permanent. No notifications or scheduler are installed. Do not promise unattended cleanup unless you separately configure that with the user.
8. Report actual freed bytes, retained items and failures. A **PARTIAL** result means some files may be gone—inspect the reported remainder, do not say the item was kept intact.

## Settings and protection

- `--days` (default 7) flags recent modifications; `--min-mb` (default 20) controls report size. Adjust them to the user's work, not an arbitrary universal policy. Recently changed candidates can be chosen deliberately.
- `--wait` controls the earliest deletion date, not a scheduling service. The CLI default is 0, the window begins at 7 days.
- Recognised credentials, mail and repository history, including nested protected content, cannot be chosen. Do not edit JSON to bypass these checks.
- Paths outside the chosen root and paths through links are refused again at cleanup.
- Metadata changes and detected reads since the scan cause retention. Read detection depends on Windows access tracking; it can be disabled or deferred. Do not claim every use is guaranteed detectable.
- A protected item's classification is not a complete secret scan. Inspect project-specific risks using the context you have.

## Files and handoff

`<report>.chosen.json` holds the current selection and due dates. `<report>.activity.json` holds the latest operation/result. `fcp status REPORT` prints that activity.

Do not manually edit metadata fingerprints or baseline timestamps. Use the public commands to change choices. A new scan may renumber items; read the current report before choosing IDs. Coordinate changes with the person; avoid overwriting their saved decisions while they operate the window.

For duplicate matching, run `fcp duplicates "D:\Projects" --out "C:\Cleanup\plan.json" --min-mb 20`. This replaces that visible plan with separate duplicate files (not overlapping parent trees). Only equal-size peers are hashed, using full SHA-256. Hardlinks are excluded. Each candidate names a retained keeper; cleanup rehashes it and refuses removal if the keeper changed or is also selected. Do not assume equal purpose from equal bytes. Hash reads attempt per-handle last-access suppression so the tool's own comparison is not counted as later user use; read-only ACLs can cause conservative retention instead.

The tool still does not interpret all project completion records automatically. Be explicit about measured facts versus your judgement.
