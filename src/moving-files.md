# Plan file movement

When reorganizing, restoring, or cleaning up files, record the exact planned actions before mutating anything. `teamy-mover` provides three explicit subcommand families — `plan` (ordered move-plan metadata), `reconcile` (offline-oracle copy/restore and verification), and `delete` (Recycle Bin or permanent deletion with Recycle Bin inspection, restore, and targeted purge).

The public book describes the reviewed design and synthetic command examples. Real plans can disclose filenames and storage locations; keep them in records for their intended audience.

## Name the plan and its actions separately

`plan create` creates the plan. `plan action add` adds an action inside it. This prevents two similar verbs from hiding which object is being changed.

| Object | Current commands |
| --- | --- |
| Plan | `plan create`, `plan list`, `plan show`, `plan dry-run` |
| Action | `plan action add`, `plan action list`, `plan action show`, `plan action remove` |

Each move records an action ID, source, exact destination and reason. Relative input paths resolve against the plan's existing base directory; stored paths are absolute. A destination includes the new filename. It does not mean “place this source inside that directory.” Parent creation and wildcard expansion are not implicit.

From the local mover checkout, this example writes plan metadata only. Replace `<existing-root>` with an approved root containing `existing.txt`:

```powershell
$planFile = "review.plan.json"
cargo run -- plan create --plan-file $planFile `
  --name "Review" --base-dir "<existing-root>"
cargo run -- plan action add --plan-file $planFile `
  --source existing.txt --destination desired.txt `
  --reason "Place the existing file in its reviewed location"
cargo run -- plan action list --plan-file $planFile
cargo run -- plan action show --plan-file $planFile --action-id 1
cargo run -- --output-format json plan dry-run --plan-file $planFile
```

Root positional shorthand such as `teamy-mover src.txt dest.txt` is rejected. An unknown subcommand must not become an accidental move. See [argument parsing](cli-parsing.md).

## Check the future state in order

The planner checks metadata and simulates each valid action. `A -> B`, followed by `B -> C`, can be valid even when `B` does not exist yet. Moving an occupied destination away first can make it available to a later action. The report records those dependencies by action ID.

It reports missing sources, occupied exact destinations, missing parents, repeated source use and unsafe containment. Invalid actions do not alter the simulated state. A completed check returns exit 0 and typed fields such as `ready`, `valid`, `depends_on` and `issues`; an unrecoverable error propagates through `eyre`. See [output shapes](output-shape.md).

A successful preview is an observation, not approval or a guarantee of execution. This prototype does not lock or hash source objects, measure free space or prove permissions. Reparse points and symlinks are conservatively rejected. Cross-volume movement and robust filesystem identity remain executor design work.

## Preserve the editing history

Action IDs stay stable when another action is removed. New actions do not reuse removed IDs. Removing an action edits the plan and can invalidate later dependencies; run the preview again.

```powershell
cargo run -- plan action remove --plan-file review.plan.json --action-id 1
```

The example removes plan metadata, not a source file. Use the ID returned by `plan action list`.

Plan creation refuses an existing file. Edits take an exclusive sidecar lock, retain the previous JSON revision, write and sync a same-directory pending file, and replace the plan JSON. An interrupted edit can leave sidecars for an operator to inspect. This is metadata history, not resumable file execution or automatic recovery.

The local implementation boundaries are `src/planning.rs`, the `src/cli/plan/` command modules, and `schemas/move-plan-v1.schema.json`. The planner follows [the Rust CLI template](rust-cli-template.md) for typed output, tracing and command dispatch. Its command internals still need the cooperative checks described in [cancellation](cancellation.md).

## Read JSON from arguments, files or stdin

`plan action add` accepts either all three literal fields or one JSON `--input`, never both. The input can be literal JSON, a quoted `@file` reference or `-` for stdin. Read-only plan commands also accept `@file` and stdin; write commands require a literal plan path.

```powershell
cargo run -- plan action add --plan-file review.plan.json `
  --input '@examples/move-request.json'
Get-Content -Raw examples/move-request.json |
  cargo run -- plan action add --plan-file review.plan.json --input -
```

These are alternative input forms, not two steps to add the same action. UTF-8 JSON is limited to 16 MiB. Unsupported versions, unknown fields/operations and malformed requests fail before the plan update. This command-specific behavior implements the [CLI input conventions](good-cli.md#file-standard-input-and-argument-inputs); the base template does not add it automatically.

## Reconcile from a read-only offline oracle

`teamy-mover reconcile` restores or copies files from an untouched backup or oracle tree into a destination using a Terraform-style `plan` → review → `apply` → `verify` workflow:

- **Compile-time read-only oracle:** `OraclePath` exposes no mutating operations and cannot be converted into a write-enabled or deletable path. Internal helpers distinguish `ReadOnlyPath` from `WriteEnabledPath`.
- **Split write policy (plan schema v2):** `WritePolicy` separates missing-file creation (`missing`: `temp-rename` default, or `direct-create`) from existing-file updates (`existing`: `in-place-patch` default, which skips identical 1 MiB chunks and preserves NTFS file identity, or `temp-rename`). Existing v1 plans can be upgraded in place without re-scanning via `teamy-mover reconcile upgrade`.
- **Quarantine and preservation:** Overwritten destination files can be copied or moved into a quarantine root and byte-verified before the destination is touched. Creation/modification timestamps, Windows file attributes, and NTFS Alternate Data Streams (ADS) are compared and replicated by default.
- **Parallelism, ETAs, and cooperative cancellation:** `plan`, `apply`, and `verify` run over bounded Tokio worker pools, emit structured progress with human-readable byte/file throughput and dual ETAs, flush resumable checkpoints atomically, and drain in-flight tasks cleanly on Ctrl-C or global `--stop-after-duration <duration>`.
- **Fail-closed planning error gate:** Per-file destination lock or read errors (such as live Windows sharing violations) are recorded as `skip-plan-error` entries in `plan_errors` rather than aborting a large scan. `reconcile apply` refuses to run on a plan with `plan_errors` unless the caller explicitly acknowledges them with `--allow-plan-errors`.
- **Targeted applies:** Use `--only-missing` to restore missing files with zero overwrites, or repeatable `--target '<relative-path>'` (fail-closed if a target matches nothing) to apply specific reviewed files.

```powershell
teamy-mover reconcile plan `
  --oracle-root '<oracle-dir>' `
  --destination-root '<dest-dir>' `
  --plan-file '<plan.json>' `
  --quarantine-root '<quarantine-dir>' `
  --quarantine-mode copy

teamy-mover --stop-after-duration 15s reconcile apply `
  --plan-file '<plan.json>' --only-missing

teamy-mover reconcile apply `
  --plan-file '<plan.json>' --target '<relative/config.toml>'

teamy-mover reconcile verify --plan-file '<plan.json>'
```

## Plan deletions and manage the Recycle Bin

`teamy-mover delete` owns the deletion half of the lifecycle without ever accepting an `OraclePath`. Its capability types (`DeleteRootPath`, `RecyclePath`, and `PermanentDeletePath`) are disjoint from `reconcile`:

- **Safe defaults and protected roots:** `delete plan` defaults to `--mode recycle-bin` (recoverable via Win32 `SHFileOperationW` with `FOF_ALLOWUNDO`); `--mode permanent` reclaims space immediately. `DeleteRootPath` rejects drive roots, `%USERPROFILE%`, `C:\Windows`, `C:\Users`, and `C:\Program Files`, and scanning never follows symlinks or NTFS junctions.
- **Same operational controls:** Versioned `DeletePlanV1`, resumable `DeleteApplyStateV1`, `--exclude`, `--target`, `--allow-plan-errors`, `--stop-after-duration`, and human-readable ETAs.
- **Recycle Bin inspection, restore, and targeted purge:** `delete recycle-bin list`, `restore`, and `purge` parse Windows `$Recycle.Bin\<SID>\$I*` metadata so operators and automated tests can verify recycled items, restore them to their original paths, or permanently purge specific items by ID without emptying the whole Recycle Bin.

```powershell
teamy-mover delete plan --root '<target-dir>' --plan-file '<delete.plan.json>' --mode recycle-bin
teamy-mover delete apply --plan-file '<delete.plan.json>'
teamy-mover delete recycle-bin list --path-contains '<filename>'
teamy-mover delete recycle-bin restore --id '<recycle-id>'
teamy-mover delete recycle-bin purge --id '<recycle-id>'
```

For a real-world walkthrough of using `teamy-mover reconcile` and `delete` after an accidental profile wipe, see [Recover from an accidental home-directory wipe](home-directory-recovery.md).
