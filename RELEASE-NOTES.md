# Release preparation — File Cleanup Planner 0.3 RC1

## What is built
- Portable Windows graphical app and agent CLI, backed by one shared plan.
- Full SHA-256 duplicate-content plans, excluding hardlinks. A retained keeper is recorded and rechecked before deletion.
- First-run guide and a Quick guide button; no built-in AI account.
- Local download page, checksums and manual-update instructions. Nothing is publicly hosted by this build.
- Free-use terms and privacy/safety notes supplied in the archive.

## Verification
See the delivered verification report for executed tests, F: scan observations and independent review findings. A pass on the developer's host is not a clean-PC test; any Sandbox run is separately identified. Existing F: data is scanned/hashed only. Deletion tests are confined to generated test trees.

## Use and updates
Extract the ZIP to a normal writable folder, then launch File Cleanup Planner.exe. fcp.exe is for terminal/agent use. Windows .NET Framework is used; no third-party runtime is bundled. Do not disable security controls to launch it. Review unsigned-app warnings yourself.

Manual updates: read the new release notes, close the old app and extract the new ZIP to a new folder. Saved reports/choices live separately. Keep the old version until you have checked the new one; never treat old selection IDs as IDs from a fresh scan. No promises of lifetime compatibility or automatic updates.

## Public posting still needs owner input
Publisher name, public contact channel and hosting location were not provided. They are intentionally not invented. The supplied page is a local publication draft. No paid code-signing certificate was purchased, no external terms accepted and no release published. Signing identifies a publisher but cannot guarantee SmartScreen will never warn; publishing source on GitHub does not guarantee removal of warnings either.

## Engineering licence inventory
The ZIP contains this project's executables and authored documentation. Executables reference system .NET Framework assemblies and Windows APIs; those runtime files are not redistributed. There are no embedded model weights, external fonts, copied UI assets or bundled third-party packages. package.py generates exact payload hashes. This is engineering evidence, not a legal certification.

The free-use licence preserves mandatory rights and qualifies the disclaimer by applicable law rather than claiming all liability can be excluded. A Haiku/Flash review is not qualified legal advice. No personal information or project content needs to be provided to use the app, but ordinary background project reads can change Windows access metadata unless suppressed by the hash handle.
