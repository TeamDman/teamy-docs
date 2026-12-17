# Recover from an accidental home-directory wipe

On 5 December 2026, an automated PowerShell smoke test accidentally ran `Remove-Item -Recurse -Force` against `%USERPROFILE%`, wiping dotfiles (`.*`) and `AppData\Local` up through `Temp` before crashing. This page records the root cause, the recovery workflow that restored the machine cleanly using `teamy-mover`, and the safeguards adopted to prevent a repeat.

## Root cause analysis

A test script attempted to create a throwaway directory in `%TEMP%` using a local variable named `$home`:

```powershell
$home = Join-Path $env:TEMP 'smoke-test-...'
# ...
Remove-Item -Recurse -Force $home -ErrorAction SilentlyContinue
```

Three PowerShell behaviors combined to turn this into a profile wipe:

1. **`$HOME` is case-insensitive and read-only:** In PowerShell, `$home` refers to the built-in automatic variable `$HOME` (`%USERPROFILE%`). Assigning to it fails because the variable is read-only.
2. **Failed assignment is non-terminating:** Without `$ErrorActionPreference = 'Stop'`, execution continued with `$home` still holding `%USERPROFILE%`.
3. **`-ErrorAction SilentlyContinue` hid the danger:** `Remove-Item -Recurse -Force $home` deleted entries alphabetically — all `.*` dotfolders first, then `AppData\Local\A*` through `AppData\Local\Temp` (including `AppData\Local\Packages`, `AppData\Local\Microsoft\WindowsApps`, and `AppData\Local\Microsoft\Credentials`) — stopping only when the running agent deleted its own configuration and crashed.

One silver lining: PowerShell 7's `Remove-Item` unlinked directory junctions and symlinks (such as `%USERPROFILE%\.agents`) without traversing into their targets, so linked repositories on other drives remained intact.

The full structured transcripts from both Antigravity and OpenCode (including the prompt file, delegation steps, stdout log, and the exact `Remove-Item` tool call) are archived in the [user-home-deleted-evidence gist](https://gist.github.com/TeamDman/540aa136ca67fecbfa23646263cf4d6d).

The [original TeamDman thread on X](https://x.com/TeamDman/status/2129412876465254778) is the public incident report, posted December 6, 2026. It records the home-directory wipe and the role of Backblaze in recovery. Use this chapter, not the social post, as the recovery runbook.

## Why a single monolithic restore failed

Attempting one bulk Backblaze restore of the entire user profile crashed the restore client (`0xc0000409`) inside huge, high-churn cache trees (such as `AppData\Local\uv\cache`), leaving roughly 190 GB of temporary staging state on disk. Splitting the restore into bounded offline downloads and reconciling them with `teamy-mover` solved both stability and safety.

## Recovery runbook

### 1. Back up live post-wipe state before touching anything

Any active conversations, databases, or settings created *after* the last backup snapshot will be older in the backup. Copy those live folders to a separate drive before running any restore.

### 2. Download bounded offline restore batches

Keep the downloaded backup strictly read-only in a staging directory (`<oracle-dir>`), split by risk and size:

- **Batch 1:** `.*` dotfiles and dotfolders.
- **Batch 2:** `AppData\Local` subdirectories, excluding disposable high-churn caches (`Temp`, `uv\cache`, etc.).

### 3. Plan read-only, canary-test, then apply `--only-missing`

Run `teamy-mover reconcile plan` against the offline oracle with quarantine enabled and active post-wipe paths excluded:

```powershell
teamy-mover reconcile plan `
  --oracle-root '<oracle-dir>' `
  --destination-root '%USERPROFILE%' `
  --plan-file '<plan.json>' `
  --quarantine-root '<quarantine-dir>' `
  --quarantine-mode copy `
  --exclude '<active-post-wipe-prefix>'
```

- Live Windows-locked files (for example `AppData\Local\Comms\UnistoreDB\*` and UWP registry hives under `AppData\Local\Packages`) are recorded as `skip-plan-error` rather than aborting the scan.
- Run a short canary with `--stop-after-duration 15s` and a second 15-second run to confirm resumable checkpointing and throughput.
- Run `reconcile apply --only-missing` (adding `--allow-plan-errors` after reviewing `plan_errors`) to restore every missing file with **zero overwrites** and full byte, timestamp, attribute, and ADS verification.

In the December 2026 recovery, this restored **115,301 missing dotfiles** (`4.51 GiB`) and **80,090 missing `AppData\Local` files** (`9.47 GiB`) with zero failures.

### 4. Triage differing files by wipe timestamp and size delta

Do not blindly overwrite `overwrite-differing` entries. Cross-reference each differing entry's creation timestamp against the wipe time and its size delta (`destination_size - oracle_size`):

- **Created after the wipe + shrank sharply:** Likely a config file wiped and recreated as a minimal default (for example an editor or agent config that dropped hundreds of lines). Restore only these specific files with repeatable `--target`:
  ```powershell
  teamy-mover reconcile apply `
    --plan-file '<plan.json>' `
    --target '<relative/config-1>' `
    --target '<relative/config-2>'
  ```
- **Predates the wipe or grew:** Legitimately newer on disk (browser profiles, mail caches, SQLite histories, recent user config edits). Keep the disk copy.
- **Metadata-only differences:** Usually bundled assets re-extracted on app restart with identical bytes and newer timestamps. Safe to leave untouched.
- **Coupled SQLite WAL triplets (`.sqlite`, `-wal`, `-shm`) and updater DBs:** Treat a SQLite database and its `-wal`/`-shm` sidecars as an atomic unit. An `--only-missing` pass can restore a missing `-wal`/`-shm` from the oracle next to a *different* `.sqlite` already on disk, causing the app (for example 1Password) to report database corruption. Quit the app and restore all three files together via `--target`, passing a fresh `--state-file` if `-wal`/`-shm` were already recorded in the first run's checkpoint. Likewise, do not dismiss a shrunk updater database (such as `Discord/installer.db`) as harmless cache — a reset updater DB can trigger `InconsistentInstallerState` crashes on launch.

### 5. Repair Windows artifacts that file-level restore cannot fix

Even after files are back on disk, three Windows mechanisms need explicit repair:

1. **Microsoft Store / UWP apps failing with `The system cannot find the file specified`:** File-level restores do not rebuild `AppExecLink` reparse points in `AppData\Local\Microsoft\WindowsApps` or AppContainer SID ACLs under `AppData\Local\Packages`. Re-register installed packages:
   ```powershell
   Get-AppxPackage | Where-Object {
     $_.InstallLocation -and (Test-Path -LiteralPath "$($_.InstallLocation)\AppXManifest.xml")
   } | ForEach-Object {
     Add-AppxPackage -DisableDevelopmentMode -Register "$($_.InstallLocation)\AppXManifest.xml" -ErrorAction SilentlyContinue
   }
   ```
2. **Git / Windows Credential Manager prompts:** Local-machine credentials live in `AppData\Local\Microsoft\Credentials`. Re-authenticate interactively once (for example via Git Credential Manager's browser sign-in) so Windows writes a fresh DPAPI-protected credential.
3. **Directory junctions and symlinks:** Recreate user-level junctions (such as per-skill junctions in `%USERPROFILE%\.agents\skills\<skill-name>`) pointing to their source repositories rather than copying files.

### 6. Rotate exposed secrets and schedule cleanup

- Rotate any API keys or service passwords inspected during triage.
- Keep downloaded restore batches until normal day-to-day workflows are confirmed healthy, then remove them with `teamy-mover delete plan` → `delete apply` (or archive them to external storage with `reconcile plan` → `apply` → `verify` first).

## Preventive safeguards

1. **Use `teamy-mover` instead of ad hoc PowerShell scripts** for multi-file copies, restores, and deletions. `teamy-mover delete` defaults to the Recycle Bin, refuses protected roots (drive roots, `%USERPROFILE%`, `C:\Windows`), and never traverses symlinks or junctions.
2. **Run [`teamy-speedbump`](teamy-speedbump.md) as a last-line runaway brake** on `%USERPROFILE%` (hidden 10,000-file `!000-speedbump` canary ramp + auto-starting Windows ETW service that suspends runaway process trees and alerts via Windows Notification Center).
3. **If PowerShell is unavoidable:**
   - Pass `-LiteralPath` with **single-quoted string literals** (`'...'`) instead of variables, double-quoted interpolation, or loops around destructive commands.
   - Never assign to PowerShell automatic or read-only variables (`$home`, `$pwd`, `$pid`).
   - Separate temporary directory creation from cleanup into distinct steps: print and inspect the canonical absolute path first, then clean it up using that exact single-quoted literal path.

## Recommended next steps

Skills and prose guidelines help, but preventing a repeat requires enforced isolation layers:

1. **Install pre-tool hooks in OpenCode and Antigravity:** Block high-risk shell patterns (`Remove-Item -Recurse`, `$home` assignments, unquoted variable paths in destructive commands) deterministically before execution, and require `teamy-mover` for multi-file operations.
2. **Adopt OS-level Windows sandboxing:** Keep Antigravity's terminal sandbox enabled and avoid running delegated tools (like `opencode run --auto`) directly under the full interactive Windows user token without filesystem write boundaries (dedicated sandbox user / restricted token or copy-on-write sandboxing).
3. **Run autonomous loops in Podman / Docker containers:** Mount only the active workspace read-write so everything else stays ephemeral inside the container, using GPU passthrough where needed for video rendering and storytelling workloads.
4. **Evaluate Rust microVM sandboxes:** Track Rust-first local VM isolation tools such as `smol-machines/smolvm`, `zerobootdev/zeroboot`, `strands-agents/box`, and `gVisor` for fast, branchable agent environments.

For the full comparison of hooks, [`teamy-speedbump`](teamy-speedbump.md), Windows user isolation, Podman containers, and Rust microVMs, see [Sandbox and isolate coding agents](agent-sandboxing.md).
