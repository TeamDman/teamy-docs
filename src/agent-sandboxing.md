# Sandbox and isolate coding agents

Prompt rules and skills reduce mistakes, but they are advisory. When an autonomous agent executes shell commands on a developer workstation, a single typo or PowerShell quirk (such as assigning to read-only `$HOME` before `Remove-Item -Recurse`) can destroy files outside the active workspace. Defense in depth requires **enforced boundaries** so that even a buggy command cannot mutate `%USERPROFILE%`, credentials, or unrelated repositories.

This page surveys isolation layers from lightest to strongest, prioritizing Rust-first tooling and practical Windows workstation workflows.

## Layer 1: Pre-tool hooks and safe CLI replacements

Hooks run deterministically before a shell or file tool executes, independent of model reasoning:

- **Antigravity hooks, Pi extensions, and OpenCode hooks:** Add a pre-tool hook (`pi.on("tool_call", ...)` in Pi extensions) on shell and file tools that parses commands structurally (for example PowerShell's `[System.Management.Automation.Language.Parser]::ParseInput` AST `.FindAll(..., $true)` walker) to reject high-blast-radius patterns (`Remove-Item -Recurse` with non-literal/variable paths, `rm -rf`, assigning to PowerShell automatic variables like `$home` / `$pwd` / `$pid`, or `-ErrorAction SilentlyContinue` on deletes), restricts delegated workers to an explicit command allowlist when appropriate, and steers multi-file copy, restore, and delete tasks to [`teamy-mover`](moving-files.md).
  - **[teamy-pi-extensions](https://github.com/TeamDman/teamy-pi-extensions):** The project contains a command guard for Pi with structural command checks and allowlist mode. It is an example of a pre-tool guard, not an operating-system sandbox.
- **Local decision-model triage (advisory escalation only):** After deterministic AST rules allow/deny obvious cases, grey-zone shell commands can be scored locally with [`teamy-llm decide --daemon`](finite-choice-models.md) (~50 ms resident on RTX 4090) to pause and ask for human confirmation when risk probability is elevated. Treat classifiers as escalation helpers, never as a hard security boundary.
- **Capability-typed CLI tools:** `teamy-mover reconcile` keeps oracles read-only at compile time (`OraclePath`), and `teamy-mover delete` defaults to the Recycle Bin, refuses protected roots (`%USERPROFILE%`, drive roots, `C:\Windows`), and never traverses symlinks or NTFS junctions.

Hooks catch common mistakes cheaply, but string-matching shell commands is bypassable by creative scripts. Treat hooks as the first guardrail, not the only boundary.

## Layer 2: OS-level user and filesystem isolation on Windows

Running agent subprocesses under the interactive user's full Windows token gives every smoke test write access to `%USERPROFILE%`, `AppData\Local\Microsoft\Credentials`, and every mounted drive.

- **Dedicated low-privilege sandbox user / restricted token:** Run agent shell commands under a dedicated Windows sandbox user (or restricted token / AppContainer SID, as used by Codex's Windows sandbox and Antigravity's built-in terminal sandbox) whose NTFS write ACLs are granted **only** to the active workspace and a dedicated scratch temp directory — never to `%USERPROFILE%`.
- **Copy-on-write Windows sandboxing:** [sandboxie-plus/Sandboxie](https://github.com/sandboxie-plus/Sandboxie) (C++) isolates Windows processes behind a copy-on-write filesystem and registry layer without full VM overhead, letting processes appear to write freely while keeping the real host profile untouched.
- **Built-in terminal sandboxes:** Keep the harness's built-in terminal sandbox enabled by default and reserve unsandboxed execution strictly for narrow commands that genuinely require host network, credentials, or port binding.
- **Runaway-delete tripwire ([`teamy-speedbump`](teamy-speedbump.md)):** Place an alphabetically-first hidden 10,000-file canary ramp (`!000-speedbump`) inside `%USERPROFILE%` monitored by an auto-starting Windows ETW service (`Microsoft-Windows-Kernel-File`) that freezes (`NtSuspendProcess`) any runaway process tree mid-sweep and pops a clickable Windows Notification Center alert.

## Layer 3: Containers with scoped volume mounts (Podman / Docker)

Rootless containers via **Podman** (or Docker) provide a clean filesystem boundary with near-native Linux performance (via WSL2 on Windows):

- **Scoped volume mounts:** Mount **only** the active repository read-write (`-v <repo>:/workspace:rw`), optionally mount shared build caches explicitly, and keep everything else ephemeral inside the container. A rogue `rm -rf` or `$HOME` bug destroys only the disposable container rootfs.
- **GPU passthrough for rendering workloads:** For GPU-heavy tasks such as video rendering and storytelling pipelines, pass the host GPU into the container (for example via NVIDIA Container Toolkit / CDI `--device nvidia.com/gpu=all`) so isolation does not sacrifice hardware acceleration.
- **Stronger container kernels:** Pair containers with [google/gvisor](https://github.com/google/gvisor) (Go, user-space application kernel) or [containers/bubblewrap](https://github.com/containers/bubblewrap) (C, unprivileged Linux sandboxing) when untrusted code runs inside the container.
- **Managed policy sandboxes & credential-substituting proxies:**
  - **[NVIDIA OpenShell](https://docs.nvidia.com/openshell/about/overview):** Local or remote sandbox gateway enforcing filesystem, process, network, credential, and inference-routing policies so raw provider credentials stay outside the sandbox while Pi (including built-in tools, `!` commands, and extensions) runs inside (`openshell sandbox create --from pi -- pi`).
  - **[Docker Sandboxes](https://docs.docker.com/ai/sandboxes/):** Managed sandbox whose host proxy substitutes provider tokens on outbound requests (`sbx secret set` / `sbx run --kit docker.io/sbx/pi-kit:latest pi`) so real API keys never enter the sandbox.
  - **[Gondolin](https://github.com/earendil-works/gondolin) (Pi micro-VM extension):** Keeps Pi's host UI and file-based provider credentials on the host while routing built-in file/shell tools and `!` commands into a local QEMU Linux micro-VM mounted to `/workspace` (note: strip sensitive host env vars before spawning commands inside the VM).

## Layer 4: Local microVMs and branchable sandboxes (Rust-first)

For the strongest local isolation with fast startup and snapshot/fork ergonomics, prefer Rust-based microVM and agent-sandbox runtimes:

| Project | Language | Focus |
| --- | --- | --- |
| [smol-machines/smolvm](https://github.com/smol-machines/smolvm) | Rust | Embeddable, portable, branchable local virtual machines designed specifically to run coding agents safely. |
| [zerobootdev/zeroboot](https://github.com/zerobootdev/zeroboot) | Rust | Sub-millisecond VM sandboxes for AI agents via copy-on-write forking. |
| [firecracker-microvm/firecracker](https://github.com/firecracker-microvm/firecracker) | Rust | Production-grade lightweight microVMs for strong hardware-virtualized isolation. |
| [strands-agents/box](https://github.com/strands-agents/box) | Rust | OS isolation with default-deny policies and credential injection that keeps secrets outside the agent process (macOS Apple silicon and Linux). |
| [pydantic/monty](https://github.com/pydantic/monty) | Rust | Secure Python execution sandbox written in Rust for AI-generated code. |
| [jamesstringer90/appsandbox](https://github.com/jamesstringer90/appsandbox) | C | Create full sandboxed virtual machines for development or computer-use models. |
| [trycua/cua](https://github.com/trycua/cua) | Python / Swift | Open-source cross-OS sandboxes, drivers, and benchmarks for computer-use agents. |
| [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | Go | Extensible sandbox runtime for AI agents. |
| [justinGrosvenor/nether](https://github.com/justinGrosvenor/nether) | Zig | Linux microVMs that snapshot warm and fork in ~10 ms like processes. |

## Practical adoption order on Windows

1. **Immediate (today):** Keep Antigravity's terminal sandbox on, run [`teamy-speedbump`](teamy-speedbump.md) on `%USERPROFILE%`, enforce `teamy-mover` via skills, and add pre-tool hooks in Antigravity and OpenCode to reject recursive PowerShell deletes and `$home` assignments.
2. **Short term:** Run untrusted or autonomous coding loops (including OpenCode delegations) inside **Podman** containers with only the target repo mounted read-write (and GPU passthrough enabled for rendering projects).
3. **Medium term:** Evaluate **Rust microVMs** (`smolvm`, `zeroboot`) and **Windows dedicated-user / Sandboxie** isolation for native Windows builds (MSVC / Win32 / `eframe` GUI testing) that cannot run inside Linux containers.

See also [Recover from an accidental home-directory wipe](home-directory-recovery.md) and [Delegate only the authority an action needs](delegated-authority.md).
