# Changelog

All notable changes to this project are documented here.

This project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Release tags are `v<version>` (e.g. `v1.0.0`), and `claude-switch.ps1 -Version` reports the
version of the copy you have.

## [Unreleased]

### Fixed

- **The `.cmd` launchers now reach you with CRLF line endings.** They (and `examples/setup.cmd`)
  were stored with LF only, so `git clone` and GitHub's **Code → Download ZIP** gave LF-only batch
  files, which cmd.exe misreads. `시작하기.cmd` ran its first line, then jumped into the middle of
  a later one and ran fragments of lines as commands. In an LF-only file `goto` can also miss a
  label that sits just past a 512-byte boundary. A new `.gitattributes` (`*.cmd -text`,
  `*.bat -text`) stores them byte for byte, whatever `core.autocrlf` the committer or the
  downloader has. Only the line endings changed.

## [1.2.0] - 2026-09-27

### Changed

- macOS: `./claude-switch.sh` with no arguments opens the profile menu.
- macOS: Cowork session content is copied between profiles as APFS clones instead of full copies,
  so the canonical store and every profile share one set of disk blocks (`du` still counts each
  clone at full size). rsync is no longer used.
- The release workflow runs `tools/test-session-sync.ps1` on Windows PowerShell 5.1 and won't
  publish if it fails.

### Fixed

- **A stale session copy no longer overwrites real work.** Session files were merged
  newest-mtime-wins, but Claude Desktop re-saves a session file just for focusing it. After a
  switch was cut short, a stale copy that was merely clicked won on mtime and wiped the pointer
  to a day of conversation from every profile (the transcript itself survived). Copies are now
  compared by their own `lastActivityAt`; mtime only breaks ties.
- **A switch can't be cut in half any more.** On macOS, closing the Terminal window or pressing
  Ctrl-C mid-switch left the folders moved but the sessions not synced in. The switch now
  ignores SIGHUP/SIGINT. Windows ignores Ctrl-C the same way.
- macOS: the cross-process lock was released the moment it was taken. Under `emulate -L`, an
  EXIT trap set inside a function fires when that function returns, so no switch was ever
  guarded. The trap now lives at top level.
- A lock left behind by a run that died is reported, instead of silently removed after 5 minutes.
- Finish the initial Code-session import after a new profile logs in (Windows and macOS): the
  account/org directory does not exist before that first launch. The launcher now asks the user
  to finish login and press Enter to restart and import, without holding the switch lock.
- Import canonical sessions into the outgoing profile too, so a newly logged-in
  profile receives the existing tasks before it is stashed.

## [1.1.0] - 2026-09-03

### Changed

- **`claude-code` and `claude-code-vm` are no longer shared between profiles.** Claude Desktop's
  bundled Claude Code updater unpacks a release to `claude.exe.decompress.tmp` and renames it onto
  `claude.exe`; that atomic *new-file* write fails with `ENOENT` through a junction. Every download
  finished and only the rename died, so the app silently logged `Falling back to installed version`
  and kept running the last CLI that installed before the updater changed its write strategy — ten
  releases, until the API rejected a model the pinned version didn't support. Both are real
  per-profile folders now (~1.2 GB per profile). `vm_bundles` (~11 GB) stays shared; its own bundle
  downloads hit the same failure and still need finalising by hand.
- **`-Setup` converts profiles that still hold the old junctions.** The junction is dropped with
  `rmdir` (which never touches the target) and the shared content is copied in. The shared
  originals are deliberately left behind — other profiles may still point at them — so remove
  `ClaudeShared\claude-code` and `ClaudeShared\claude-code-vm` by hand once every profile is done.

### Fixed

- **`-Stop` keeps matching Claude Code children after a folder stops being shared.** Process
  detection read the same `$SharedFolders` list that drives junction creation, so un-sharing a
  folder would have stopped `Stop-ClaudeDesktop` from matching processes running out of it —
  leaving the MSIX package in use and reviving the "Another program is currently using this file"
  update failure. The two meanings now have separate lists (`$SharedFolders` for what gets
  junctioned, `$ChildHostFolders` for where our children run).

## [1.0.0] - 2026-07-31

First tagged release. Packaged so it can be downloaded and run without any developer tooling.

### Added

- **Move-based profile switching** for Claude Desktop (Microsoft Store / MSIX). The live
  `Claude` folder stays a real folder, so the app is reached through a single junction exactly
  like a normal install. This avoids the double-junction layout that breaks Claude's atomic
  writes (`write tmp -> rename`) and crashes fresh profiles with `ENOENT`.
- **Rollback on a failed switch.** If activating the target profile fails partway, the previous
  profile is moved back into place so you are never left without an active profile.
- **Shared infrastructure store.** The heavy, account-neutral folders (`vm_bundles` ~11 GB,
  `claude-code`, `claude-code-vm`) live once in `ClaudeShared` and are junctioned into every
  profile, so a new account doesn't re-download the VM bundle. Re-link any time with `-Setup`.
- **Claude Code session sharing** across profiles via a canonical store with newest-wins sync,
  plus a self-healing profile -> account/org UUID map that corrects itself on the next switch.
- **`-Stop`**: terminates the entire Claude Desktop process tree, including background MSIX
  package processes and spawned children (Claude Code CLI, Node helpers, sandbox VM). Run it
  before updating Claude Desktop to prevent the "Another program is currently using this file"
  failure, and to clear an already-stuck update without a reboot.
- **`-Menu`**: interactive numbered menu to switch profiles or add a new one, so you don't need
  a `.cmd` per account.
- **`-List`**, **`-NoLaunch`**, and profile-name validation (1-64 chars of letters, digits,
  `.`, `-`, `_`; reserved Windows device names rejected) to keep a profile name from escaping
  the store directory.
- **Cross-process lock** so two overlapping switches can't corrupt the layout, with stale-lock
  recovery after 5 minutes.
- **Automatic migration** of a legacy junction-based layout to the move-based one, and automatic
  labeling of an existing install as profile `main` on first run.
- Double-click helpers: `1-main.cmd`, `2-work.cmd`, `list.cmd`, `menu.cmd`, `stop.cmd`.
- **`시작하기.cmd`** (start-here): guided entry point for non-technical users. Confirms Claude
  Desktop is the Store build and that the archive was actually extracted (rather than run from
  inside the zip), explains what will happen, then opens the profile menu.
- **`사용설명서.md`**: Korean quickstart guide shipped in the release archive.
- **`-Version`** switch and a `$ScriptVersion` constant.
- Release packaging via `tools/build-release.ps1` and a GitHub Actions workflow that builds the
  archive and publishes the release when a `v*` tag is pushed.

[1.0.0]: https://github.com/lpaiu-cs/claude-switch/releases/tag/v1.0.0
