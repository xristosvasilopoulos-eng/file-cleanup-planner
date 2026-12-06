# Privacy and safety

File Cleanup Planner runs locally and has no network, account, telemetry or online update feature. It reads directory entries and file metadata to build reports, and reads file contents for SHA-256 duplicate matching. It does not parse credentials or upload file contents.

Reports contain full paths, filenames, sizes and timestamps. Keep them private where appropriate. Giving a report to an external AI agent can disclose those paths to that agent's provider under your own account and settings. The tool cannot control a separate agent's services.

Windows access timestamps may be delayed or disabled, and a program can use files in ways this tool cannot observe. The duplicate hasher attempts the documented per-handle no-atime-update flag so its own reads do not look like later user use; if file permissions deny that option, comparison still works but Windows may conservatively retain those files at cleanup. This flag does not reset stored times or suppress other programs' reads.

Classification is name-based, not a guarantee. Protected-file detection is not secret-content detection. No items are preselected and no deletion is scheduled automatically. Cleanup requires the person's approval through their agent or the graphical confirmation and removes eligible items permanently, not through the Recycle Bin.

Tree deletion is not transactional. If a failure occurs after deletion starts, some files may already be gone. A PARTIAL result states that fact and names the location to inspect. Keep backups of irreplaceable work.
