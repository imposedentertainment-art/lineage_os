# Scripts

Scripts in this repository are divided into explicit stages:

- **bootstrap** — prepares Termux packages and host-side tools;
- **audit** — read-only inspection of the connected tablet;
- **download** — retrieves one pinned release and verifies checksums;
- **install** — writes partitions only after all release gates have passed;
- **verify** — checks the resulting installation.

At present, no bootstrap, audit, download, or install script is published. The installer stage is deliberately absent because the stock-to-Lineage partition preparation method is not yet verified.

## Script requirements

- Bash scripts must use strict error handling.
- No script may use an unbounded wait for USB/Fastboot.
- No script may silently choose a device when more than one is connected.
- No script may infer a partition's existence from a filename.
- No script may write if a checksum or preflight check fails.
- No script may erase `super`, `userdata`, or `metadata` as a fallback.
- No script may automatically reboot after an interrupted or failed write.
- Every write must be logged with the exact partition and image path.
- A dry-run mode must print the full planned actions without writing anything.

Do not run scripts copied from an older ROM package unless their release and device compatibility have been checked against this repository's pinned manifest.
