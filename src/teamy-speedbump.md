# Tripwire runaway deletes with Teamy Speedbump

[TeamDman/teamy-speedbump](https://github.com/TeamDman/teamy-speedbump) is a driverless Windows "runaway truck ramp" daemon built after the [December 2026 home-directory wipe](home-directory-recovery.md). It acts as a last-line emergency brake when an agent or script starts recursively deleting a protected directory such as `%USERPROFILE%`.

## How it works

1. **Alphabetically-first sacrificial ramp (`!000-speedbump`):** `teamy-speedbump ensure` creates a hidden `!000-speedbump` folder (because `!` sorts before `.` in ASCII/NTFS) populated with **10,000 tiny canary files** across 100 buckets (`b00`–`b99`). An alphabetical `Remove-Item -Recurse %USERPROFILE%` hits `!000-speedbump` first and spends seconds chewing through disposable dummy files before reaching real dotfolders (`.agents`, `.ssh`, `.config`, `AppData`).
2. **Driverless Windows ETW monitor:** An auto-starting Windows Service (`TeamySpeedbump`, staged into UAC-protected `C:\Program Files\TeamySpeedbump\teamy-speedbump.exe` so `LocalSystem` never runs out of a user-writable folder) subscribes to `Microsoft-Windows-Kernel-File` with 4 KiB low-latency buffers and a 1-second flush ceiling.
   - Triggers **only** on real destructive syscalls (`DeletePath`, `RenamePath`, `SetLinkPath`, `SetDelete`) — never on read-only opens (so Backblaze, Defender, and Search Indexer never trip it) and never on Event ID `11` (`NameDelete`), which is a kernel filename-cache eviction event on arbitrary threads.
   - Uses a 5-second per-PID debounce window so a single burst produces one incident without permanently exempting that PID.
3. **Freeze first, decide later (`NtSuspendProcess`):** By default, the daemon suspends the offending process tree (`NtSuspendProcess`) rather than immediately killing it, writes an atomic per-incident JSON record under `incidents/`, and bridges Session 0 → the active desktop session to pop a clickable **Windows Notification Center toast** (`teamy-speedbump://incident/<ID>`). Clicking the toast opens a terminal showing `teamy-speedbump incident show --id <ID>`, from which you can either:
   - `teamy-speedbump incident resume --pid <PID>` (or `incident resume-all`) for a false alarm, or
   - `teamy-speedbump incident kill --pid <PID>` for a confirmed runaway.

## Common commands

```powershell
# Initialize config.json (defaults to %USERPROFILE%, 10,000 files, response_action = suspend)
teamy-speedbump config init
teamy-speedbump ensure

# Register clickable Windows Notification Center toast protocol handler
teamy-speedbump incident register-protocol

# Install or upgrade the hardened Program Files Windows Service (self-elevates via UAC)
.\install.ps1 -UpgradeService

# Check service state, active suspended incidents, and ramp integrity (read-only)
teamy-speedbump status
teamy-speedbump incident list
```
