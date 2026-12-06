# File Cleanup Planner — 0.3 RC1

A free local Windows tool for clutter left by AI-assisted project work. **One plan, two interfaces:** a window for the person, and commands for their existing AI agent. Both use the same scanner and cleanup checks.

## Open it

Extract the ZIP and double-click **File Cleanup Planner.exe**. No installer or administrator access is required. Choose a project folder, then **Scan folder**.

- **Likely generated:** dependencies, virtual environments, build folders and caches. Check the rebuild instructions; names are clues, not proof that files are disposable.
- **Data and other files:** databases, models, archives and large unidentified files. Discuss what they are before choosing them.
- **Recently changed:** candidates touched within your recent-days setting. They stay unticked but can be chosen deliberately.
- **Protected:** recognised credentials, mail stores and repository history. Not selectable, including when hidden inside a candidate folder.

First run opens an in-app walkthrough; **Quick guide** reopens it. **Find duplicates** creates a separate file-only plan in the same window: equal lengths are checked by full SHA-256, hardlinks are excluded, and every offered copy names a retained keeper. Both copies are rehashed before duplicate cleanup. Nothing is automatically chosen; two identical files can still be needed by different projects.

Nothing is preselected. Click a row for its full explanation. Tick the items you agree to, choose a waiting period and **Save chosen items**. Saving does not move or delete anything.

**Clean saved selection** asks for confirmation, then permanently removes eligible chosen items. It skips not-yet-due items, changed metadata, detected reads since the scan, and protected or linked paths. It does not use the Recycle Bin. No scheduler is installed: you or your agent runs cleanup when ready.

## Let your agent work while you watch

The **Shared plan** field names the file the window follows. **Copy agent command** copies a scan command targeting that exact plan. Give it and `AGENT-GUIDE.md` to your agent.

The agent can scan, explain findings, prepare an agreed selection and clean after your approval. **The open window updates automatically** when the agent writes a scan, saves a selection or finishes cleanup. You can also choose items in the window and save them for the agent to read. No Hermes-specific plugin or built-in chatbot is needed.

Example in PowerShell:

```powershell
.\fcp.exe window "C:\Cleanup\plan.json"
.\fcp.exe scan "D:\Projects" --out "C:\Cleanup\plan.json"
.\fcp.exe select "C:\Cleanup\plan.json" --items 3,7 --wait 7
.\fcp.exe clean "C:\Cleanup\plan.json.chosen.json"          # dry run
.\fcp.exe clean "C:\Cleanup\plan.json.chosen.json" --confirm
```

The window can watch a not-yet-created plan. The graphical executable opens `%LOCALAPPDATA%\FileCleanupPlanner\plan.json` by default. Use **Open shared plan** for another report.

Beside each report:
- `<report>.chosen.json` — saved selection, observation baseline and due dates.
- `<report>.activity.json` — latest scan, selection, dry-run or cleanup status/result.

The window watches only these small local files, not the candidates themselves. CLI and GUI are controllers for the same plan. Coordinate with your agent rather than issuing simultaneous conflicting choices.

## Settings

- `duplicates F:\Projects --out duplicates.json --min-mb 20`: a separate duplicate-file plan, usable with the same select/clean commands and visible window. It does not include the named keeper among removal candidates.
- `version`: display this build's version. Updates are manual ZIP replacements, described in RELEASE-NOTES.md.
- `scan --days N`: flag candidates changed within N days (default 7); not a permanent prohibition.
- `scan --min-mb N`: minimum candidate size (default 20 MB); small protected entries remain visible.
- `select --wait N`: earliest cleanup date. CLI default 0; window starts at 7 days. Files stay in place.
- `select --out FILE`: optional extra selection copy; the shared copy is still published beside the report.
- `select REPORT --items none`: clear the saved choice. In the window, untick everything and save.
- `clean` without `--confirm`: checks only; removes no candidate.
- `status REPORT`: prints the latest activity as JSON.

## Preview limits

- Windows only; exercised on Windows 11 using .NET Framework. Other Windows versions are untested.
- Read detection depends on Windows last-access timestamps, which can be delayed or disabled. The one-hour conservative margin cannot prove every read was recorded. Metadata fingerprints are not content hashes.
- Tree deletion is not a transaction. Rename-aside catches common open-handle failures first; later failures can still leave partial deletion. Such a result is labelled **PARTIAL**, with a path to inspect—not reported as fully retained.
- Protected-file recognition is name-based, not secret-content detection.
- This is a release candidate. See VERIFICATION.md for real-data tests, isolated-environment tests and independent reviews. Project-record interpretation, notifications and automatic scheduling are not included; your agent supplies project context.
- No network, telemetry, account or embedded AI. No digital signature; Windows may warn about unfamiliar executables.

## Build and tests

`build.cmd` uses the Windows .NET Framework compiler. `fcp.exe` is the terminal entry point; `File Cleanup Planner.exe` is the double-click entry point, compiled from the same source.

`test_sweep.py` tests scan/select/clean on generated fixtures. `GuiTests.cs` exercises a real window and external CLI process, including live updates, human selections, cancellation and confirmed cleanup. No destructive test runs against the owner's projects.

The personal Cleanup Planner and its scheduled cleanup are separate and were not changed.
