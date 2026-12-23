# Find a solution

This is reference material. Inclusion in an index or survey is not endorsement or adoption. [TeamyStyle](teamystyle.md) owns the engineering standards; recommendations here require a stated purpose, rationale, source evidence and decision/adoption status.


Start with the problem you want to solve. This book explains how Teamy projects have solved it before, why we chose that approach, and where to inspect the implementation. Repository names identify evidence within a topic; they are not the navigation hierarchy.

New Teamy CLI projects use Rust and [teamy-rust-cli](rust-cli-template.md). Extend those shared capabilities deliberately. For desktop and inference work, reuse the relevant prior art and connect it to our CLI, logging, cancellation and output conventions.

## Writing and review

| What you want to do | Read this | References and status |
| --- | --- | --- |
| Remove AI writing smells, de-slop prose, humanize text or review release notes | [Write and review precise prose](writing-and-review.md) | Imported de-slop and Humanizer source snapshots; fact-preserving review, provenance and profile junction arrangement. |

## Discord and assistant access

| What you want to do | Read this | References and status |
| --- | --- | --- |
| Read a Discord thread, inspect mentions or draft a reply using teamy-discord and teamy-broker | [Read Discord through the broker](discord-workflows.md) | Preferred assistant workflow, credential lease boundary, bounded reads and draft/send distinction. |

## Prompts and skills

| What you want to do | Read this | References and status |
| --- | --- | --- |
| Find hidden state machines, lifecycle bugs or invalid transitions | [State-machine prompt](prompts-and-skills.md#find-hidden-state-machines) | Trevin Chow's concise prompt, expanded from Steve Ruiz, with source links. |
| Describe all app behavior and control through CLI commands | [CLI companion framing](prompts-and-skills.md#describe-system-behavior-through-cli-commands) | Teamy's framing; distinguish existing commands from proposed controls. |
| Find reusable workspace skills or decide where a prompt belongs | [Prompts and skills](prompts-and-skills.md) | Docs retain the broader context; TeamDman/skills holds packaged instructions. |

## Command-line tools

| What you want to do | Read this | Implementation references |
| --- | --- | --- |
| Drive a Minecraft dev client, inspect its GUI or evaluate ClientDevBridge for SFM puppet/container checks | [Minecraft client automation](minecraft-client-automation.md) | Shell bridge, loader/version mapping, screenshots and JDWP hot-swap; untested candidate. |
| Compare agent harnesses, use OpenCode or retain retrievable chat memory | [Agent harnesses and memory survey](agent-harnesses.md) | OpenCode execution harness and OMP OptChat summary-tree extension; evaluation status and limits. |
| Flag malicious or mistaken Teamy Agent command requests before execution | [Agent command review reference](plan-records.md#flag-suspicious-agent-command-requests) | Unread discovery post and an unimplemented local decide idea; deterministic permissions and approval remain authoritative. |
| Stop an agent drifting, generate a burndown or choose the next migration item | [Keep a migration aligned and fast](migration-workflows.md) | SFM's local source oracle and a deterministic edit/check loop. |
| Speed up a slow agent loop, selector or repeated migration check | [Measure iteration overhead](migration-workflows.md#measure-the-complete-iteration) | SFM's observed selector delay; profiling, incremental validation, caching and measured reasoning/delegation choices. |
| Improve tooling while still completing the work it selects | [Optimize while advancing useful work](performance-analysis.md#optimize-while-advancing-useful-work) | Timed selection across real accepted changes, isolated candidates and a fixed optimization cutoff. |
| Apply TeamyStyle, structure domain types or review a software design | [TeamyStyle](teamystyle.md) | Established engineering rules, recommendations, concrete examples and review checklist. |
| Start a new Rust CLI | [Understand the template](rust-cli-template.md) | teamy-rust-cli. |
| Configure a machine or use a secret without rebuilding | [Application configuration](application-configuration.md) | Teamy Rust CLI app home, typed settings commands, and Teamy Broker leases. |
| Add or find a daemon, mod provider, or local IPC server | [Daemons and IPC](daemons-and-ipc.md) | Cloud Terrastodon CTMP, Teamy LLM, Transcriber, Codex, Broker, MFT, and TTS. |
| Try Rust expressions in a REPL or notebook, or embed Rhai scripting in Rust | [Explore Rust interactively](interactive-rust.md) | Evcxr and Rhai references; embedding remains unadopted. |
| Render Liquid templates or generate SFM source variants | [Liquid templates](liquid-templates.md) | liquid-rust and SFM's bounded source-projection profile. |
| Enforce Rust rules, reject print macros or make output testable | [Rust code standards](code-standards.md) | Local template lint policy, supplied writers and Clippy checks; CLI-package adoption in teamy-llm-service. |
| Parse arguments and expose clear help | [Command-line argument parsing](cli-parsing.md) | Facet, Figue, the template and Cloud-Terrastodon. |
| Check Facet/Figue fork versions, dependency migration status or the Vox-to-MFT blocker | [Facet ecosystem](facet-ecosystem.md) | Published versions, consumer pins and qualification gaps. |
| Design a Bend CLI parser or find argument-parsing prior art | [Bend CLI references](bend-references.md#design-a-bend-cli-parser) | viridale/bend-cli; reference only, with an owned clap/Figue-style interface preferred. |
| Add logs, file output or cross-process diagnostics | [Logging with tracing](logging.md) | The template, Piing and teamy-mft. |
| Convert styled logs into Ratatui without clobbering the screen | [TUI log representations](logging.md#choose-a-representation-before-styling-a-tui-log) | Cloud-Terrastodon's structured toasts and the LLM's bounded SGR-to-span conversion. |
| Capture logical spans in an eyre error or diagnose missing span traces | [Span traces and error hooks](logging.md#attach-tracing-spans-to-eyre-errors) | ErrorLayer, color-eyre and Cloud-Terrastodon's subscriber regression. |
| Preserve typed log fields and error context between processes | [IPC telemetry contracts](logging.md#preserve-field-types-before-crossing-ipc) | Current string-value limitations and a proposed Facet capture/rendering boundary. |
| Explain slow commands, find CPU hotspots or measure completed GPU work | [Optimize performance](performance-analysis.md) | Instant budgets, tracing/NDJSON, Tracy capture/viewer and teamy-profiler's Cargo harness and CPU decoder. |
| Investigate frontend latency, jank or performance traces with SQL | [Perfetto](performance-analysis.md#perfetto-for-latency-and-jank-investigations) | Timeline UI and Trace Processor; future evaluation reference with platform-specific recording limits. |
| Try a faster Rust heap allocator for allocation-heavy work | [Try mimalloc](performance-analysis.md#try-mimalloc-for-allocating-hot-paths) | Microsoft's application guideline and teamy-mft's executable allocator selection. |
| Warn when a command exceeds its reasonable runtime | [Command runtime expectations](performance-analysis.md#make-slow-commands-warn-during-normal-use) | The local template's small Instant-based guard, phase checkpoints and final check. |
| Stop work safely | [Cooperative cancellation](cancellation.md) | teamy-cancellation and consuming CLIs. |
| Return results to scripts and people | [Typed results and errors](output-shape.md) | The template and the local mover prototype. |
| Add a TUI, picker or interactive prompt | [Interactive terminal interfaces](terminal-interfaces.md) | Ratatui, Cloud-Terrastodon's pick/browser, teamy-tts and Ollama; K9s navigation reference. |
| Stop tracing logs from overwriting a TUI, or open a nested picker | [Terminal ownership and logs](terminal-ownership.md) | Cloud-Terrastodon's coordinator, suspension acknowledgements and structured terminal log buffer. |
| Open a GUI on double-click without making PowerShell return early for CLI commands | [One Windows executable for GUI and CLI](terminal-ownership.md#ship-one-windows-executable-for-gui-and-cli) | Piing, CM and Teamy Transcriber; owned-console log replay. |
| Show logs in terminal scrollback above a live Ratatui progress or status view without breaking native line wrapping | [Inline Ratatui with scrollback logs](inline-ratatui-logs.md) | Cloud Terrastodon `InlineTerminal::print_logs` (Excalidraw, object browser, Ollama chat), `teamy-tracing` `CaptureLayer`, `teamy-rust-cli` `inline-terminal`, and Ratatui `inline-stderr`. |
| Animate MFT sync or show drive regions as a terminal grid | [Inline drive progress](terminal-interfaces.md#show-drive-work-in-an-inline-grid) | Inspected storage-usage validity grid; proposed typed sync progress and half-block rendering. |
| Track shared terminal, tray, elevation and service foundations across Teamy apps | [Terminal and Windows foundation roadmap](terminal-foundation-roadmap.md) | Teamy Codex first slice, optional template extraction and planned Defibrillator consumer. |
| Keep keyboard input responsive while inference or searches run | [Async terminal work](async-terminal-ui.md) | Cloud-Terrastodon's EventStream, generation-tagged candidate handlers and engine/UI separation. |

## Cloud infrastructure and IaC

| What you want to do | Read this | References and status |
| --- | --- | --- |
| Find an Azure reference architecture, Terraform bootstrap or Azure DevOps deployment pipelines | [Reference Architecture](cloud-infrastructure.md#reference-architecture) | Public AAFC-Cloud deployment patterns; external prerequisites and environment adaptation, source review only. |
| Browse Azure resources, activate PIM or find Azure/Terraform CLI and SDK prior art | [Cloud Terrastodon](cloud-infrastructure.md#cloud-terrastodon) | Public Rust operator tooling; connects its cloud role to the existing CLI, logging and TUI guides. |

## Networks and remote access

| What you want to do | Read this | References and status |
| --- | --- | --- |
| Compare NetBird, Tailscale, a private mesh or public reverse tunnel | [Networking survey](networking-survey.md) | NetBird, Tunnet and OpenTunnel; descriptive evidence, not endorsement or adoption. |
| Bootstrap a Windows Azure lab VM, keep Tailscale/NetBird connected without login, or use private RDP | [Azure Windows lab access](networking-survey.md#bootstrap-an-azure-windows-lab-vm-then-choose-the-access-path) | Official VM-extension, Windows service/enrollment and RDP guidance; proposed combination, not deployed here. |
| Keep VM passwords and mesh enrollment keys out of ordinary Terraform output | [IaC credential boundaries](networking-survey.md#keep-windows-passwords-and-enrollment-keys-out-of-ordinary-iac-output) | Protected settings versus plan/state persistence; provider support must be checked. |

## Browser frontends

For browser agents, profile choices, screenshots and page capture, see [Control browsers and capture pages](browser-control.md).

| What you want to do | Read this | References and status |
| --- | --- | --- |
| Build SVG drag-and-drop interactions from reachable model states | [Browser frontend references](ui-frameworks.md#browser-frontend-references) | Declarative Dragging and Dragology; design reviewed, demos available for evaluation; not adopted or integration-tested. |
| Choose a TypeScript frontend with explicit state, messages and effects | [Browser frontend references](ui-frameworks.md#browser-frontend-references) | Foldkit, Effect and The Elm Architecture; pre-1.0 evaluation reference. |
| Diagnose a slow frontend interaction or frame jank | [Perfetto](performance-analysis.md#perfetto-for-latency-and-jank-investigations) | Trace visualization and SQL analysis; future evaluation reference, not local capture qualification. |

## Desktop applications

For desktop automation, live observation and isolated agent experiments, compare [computer-use agents and drivers](computer-use.md).

Want a faster screenshot hotkey or a Rust ShareX replacement? See [Plan a fast Rust screenshot workflow](sharex-replacement.md) for measurement, capture backends and reuse of Cursor Hero, WINC and Teamy Windows.

| What you want to do | Read this | Implementation references |
| --- | --- | --- |
| Investigate Bend on Windows, CUDA support or desktop GPU work | [Bend GPU and Windows references](bend-references.md#investigate-cuda-and-windows-support) | MattCozendey/bend feature branches; compatibility and quality unqualified. |
| Choose a Rust GUI, compare UI frameworks or evaluate Android companion support | [Choose a desktop UI framework](ui-frameworks.md) | GPUI Kit, GPUI Fast, BUI, Makepad, Rune, Bevy, egui/eframe, Iced and raw DirectX; dated evaluation evidence and gaps. |
| Build Blender-style desktop controls or evaluate BUI, tkinter compatibility and GPUI adapters | [BUI](ui-frameworks.md#bui) | Source-reviewed candidate; pre-1.0, GPL and accessibility/text limitations, no local qualification or adoption. |
| Inspect or test a Rust UI headlessly with anomalyco Rune | [Rune UI framework](ui-frameworks.md#rune) | Upstream headless inspection and scripted-input reference; no local execution or adoption. |
| Build an egui/eframe desktop app, tiled UI or log viewer | [egui and eframe in Teamy projects](egui-eframe.md) | Existing CM and Hyper Backup Explorer implementations and log collector limitations. |
| Test an egui UI without interrupting a game or opening a desktop window | [Headless and native UI testing](desktop-window-cli.md#test-without-interrupting-the-desktop) | Domain operations, virtual viewport and software render, and opt-in native checks; Teamy Git local work in progress. |
| List open app windows, capture one, or send it an action without the mouse | [Semantic CLI for desktop windows](desktop-window-cli.md) | Cloud Terrastodon egui, Teamy Transcriber and SFM action targeting. |
| Resume Cursor Hero v2 Bevy modelling, anatomy or hand articulation | [Modelling biology](modelling-biology.md#cursor-hero-v2) | Committed-base permalink, Humanoit, MS-Human-700 and live input versus replay. |
| Model a skeleton as Rust data, borrow individual joints, or project rig state into Bevy | [Who gets to move the hand?](typed-skeletons-and-partial-borrows.md) | Stable Rust and proposed view types, Facet reflection, ECS binding, and disclosure. |
| Compare cloth solvers, drape a garment or add cloth to Bevy | [Cloth simulation](cloth-simulation.md) | NeDO and XPBD evidence, Avian collision integration, and matched-scene qualification. |
| Design a dimensioned part or model a mechanical movement | [Modelling with CAD](modelling-cad.md) | Parametric solids and exchange formats; OpenPiano as visual mechanism prior art. |
| Stage a 3D model for an explainer, or keep post references offline | [Modelling for video](modelling-for-video.md) | Scene, time, camera and render; Teamy Storytelling and offline reference cards. |
| Evaluate incremental GPUI layout, retained rendering or a standalone GPUI fork | [GPUI Fast](ui-frameworks.md#gpui-fast) | Reuse unchanged layout and views; surveyed upstream design and performance claims, not adopted or benchmarked here. |
| Plot Rust datasets, use Polars data or generate chart assets for reports | [Charting references](charts-and-diagrams.md) | Charton's declarative graphics and charts-rs's typed/JSON charts; source-reviewed candidates. |
| Display Mermaid diagrams or fenced Mermaid Markdown inside egui | [egui-mermaid](charts-and-diagrams.md#egui-mermaid) | Native egui painting of a syntax subset; unsupported kinds and skipped directives need checking. |
| Compare syntax highlighting across editors and hosted viewers | [Syntax highlighting](syntax-highlighting.md) | GitHub, Discord, mdBook, SFM's two implementations, Arborium, and neural approaches. |
| Compile text diagrams, technical figures or mdBook diagrams to SVG | [Lini](charts-and-diagrams.md#lini) | A separate diagram DSL with SVG/HTML output; graph-layout and text limitations. |
| Load or extract the EXE icon without another `include_bytes!` embedding | [Executable icons and resources](executable-icons.md) | The template, tb and teamy-windows. |
| Add a system tray icon to this app | [Windows system tray icons](system-tray.md) | Piing, tb and teamy-windows. |
| Show a native message box or configuration-error dialog | [Native message boxes](native-message-boxes.md) | Piing's TaskDialogIndirect and Common-Controls v6 manifest. |
| Create a window and handle its events | [Window creation and event loops](window-creation.md) | tb and Piing's Windows helpers. |
| Take a screenshot, capture a window or inspect its controls | [Screen capture and typed observations](screen-capture.md) | WINC, Cursor-Hero's UI Automation and ShareX. |
| Embed a terminal or run an interactive child process | [Terminal integration](terminal-integration.md) | Teamy-Studio's PTY, terminal core and rendering boundary. |

## Machine learning and audio

For offline interface sounds and an isolated render worker, see [Generate offline sound effects](sound-effects.md). For separating a song into stems or exploring learned sound representations, see [Separate and explore music](music-tools.md).

| What you want to do | Read this | Implementation references |
| --- | --- | --- |
| Transcribe microphone and playback, or coordinate live voice and interruption | [Transcribe and orchestrate live voice](live-voice.md) | Teamy Transcriber, CTMP notebook, supervised playback and PIC's ASR-to-cache demo. |
| Stream ASR hypotheses into a KV cache, combine voice with screen observations, or compose interactive notebook jobs | [Live voice streaming](live-voice.md#what-actually-streams-into-a-kv-cache) · [Typed notebooks](agent-harnesses.md#compose-interactive-workflows-with-typed-notebooks) | PIC, Duplex-Qwen3-4B, Cua Driver, and CTMP; distinguish speculative computation, committed effects and playback. |
| OCR scanned PDFs or images on CPU, retain reading order or extract document layout | [Document processing and OCR](document-processing.md#indra-ocr) | Indra OCR implementation, model and discovery post; source-reviewed candidate with distinct code and weight licenses. |
| Pretrain an LLM, fine-tune with LoRA, or compare trainers, data and checkpoints | [LLM training and pretraining survey](llm-training.md) | Public repositories, papers and experiment notes; start with an inspectable baseline. |
| Generate images, evaluate Iris-3B or reuse a pixel-space prior for depth/restoration | [Image-generation survey](image-generation.md) | No-VAE architecture, fine-tunes, runtime requirements and source/weight licensing. |
| Reduce vector memory, compress a semantic-search index or find TurboQuant/MRL prior art | [Vector memory and search compression](native-multimodal-embeddings.md#vector-memory-and-search-compression-references) | Qdrant EmbeddingGemma 2 text-retrieval measurements; optional beta Edge Rust reference, no adoption. |
| Turn a timeline model announcement into a local Rust tool | [Model adoption workflow](model-adoption.md) | Evidence manifests, typed contracts, reference fixtures and resident speech runtimes. |
| Review a plan, retain a decision or check whether examples compile | [Plan records and decisions](plan-records.md) | Versioned data, quote anchors, validation coverage and approved public projections. |
| Choose the best way to run inference on a GPU | [GPU-enabled inference](gpu-inference.md) | teamy-tts and teamy-transcriber's published backends. |
| Run Jev-style decisions locally or score text and image choices | [Finite-choice models](finite-choice-models.md) | Julia-1, shared Qwen weights and Clef's trained multi-question head. |
| Reuse one input for several questions or compare Clef with our deciders | [Compare decision providers](finite-choice-models.md#compare-clef-with-our-decision-providers) | The announcement, model cards, reference head and compatible runtimes; external prior art. |
| Speed up choice scoring by skipping unused vocabulary outputs | [Remove unused decision work](performance-analysis.md#remove-unused-decision-scoring-work) | Qwen output projection and readback; proposed changes with numerical and timing gates. |
| Run a local text model, choose its prompt format or reuse its loaded runtime | [Generate text locally](local-text-generation.md) | Local teamy-llm prompt, pinned OrcaRouter GGUF and Makepad CUDA session. |
| Connect prompt, decision or interactive CLI clients to one running server | [Resident inference connections](resident-inference.md) | Typed Vox IPC, explicit daemon selection and request-scoped tracing from teamy-mft prior art. |
| Describe an image, compare screenshots or place images inside a prompt | [Prompt with local images](image-prompts.md) | Direct-path Liquid tags, typed prompt parts and the local Makepad vision adapter. |
| Prompt repeatedly, score choices interactively or set a default model | [Resident interactive inference](interactive-inference.md) | Local typed teamy-llm commands, Ratatui, captured worker diagnostics and explicit model defaults. |
| Convert a Python ML implementation to Rust | [Port Python ML to Rust](python-ml-to-rust.md) | Model loading, preprocessing, parity and profiling in our speech tools. |
| Produce independent Python model fixtures with limited host access | [Containerized Python references](python-reference-containers.md) | Observed isolated Podman/uv/Torch CPU and CUDA reference, explicit WSL2 GPU setup and frozen inputs. |
| Learn from Makepad and keep control of the runtime | [Reuse Makepad's inference patterns](makepad-patterns.md) | Makepad study references and our speech-tool implementations. |

## Email inspection, composition and protocols

| What you want to do | Read this | Implementation references |
| --- | --- | --- |
| Build teamy-email.exe, inspect or compose .eml messages, or own an email stack | [Plan an owned email CLI](email-planning.md) | Proposed Rust/Facet/Figue stages; Makepad MIME and source/index prior art, no implementation or adoption. |
| Find Makepad email, MIME, SMTP or IMAP support | [What Makepad provides](email-planning.md#what-makepad-already-provides) | App decoder and demo send behavior; separate networking crate with backend limits. |
| Find the Rust SMTP repository or plan secure submission and mailbox sync | [SMTP versus IMAP reference](email-planning.md#correct-the-smtp-versus-imap-reference) and [proposed stages](email-planning.md#start-with-offline-inspectable-behavior) | rust-imap is an IMAP client; lettre supplies SMTP integration-test fixtures. Mature TLS remains a separate boundary. |

## Video creation and animation

| What you want to do | Read this | External references |
| --- | --- | --- |
| Study pacing, match cuts or sound transitions for a video | [Editing craft and references](making-videos.md#edit-for-continuity-rhythm-and-sound) | Offline notes, linked examples and the visual-storytelling skill; references not independently watched. |
| Compare agent-assisted video editors, scripted timelines or scene renderers | [Agentic video editors](agentic-video-editors.md) | Scarlet, video-use, HyperFrames, vork, Blick and adjacent references; source-reviewed only. |
| Make videos with code, reuse React video layouts or animate data | [Make videos with code](making-videos.md) | Remotion; special licensing terms, not an adopted dependency. |
| Create explanatory vector motion graphics or synchronize animation with narration | [Compare animation references](making-videos.md) | Motion Canvas TypeScript animation. |
| Author Rust motion graphics, animate code diffs or present a scene interactively | [Psychopomp](making-videos.md#psychopomp) | Rust scene plans and wgpu rendering; early prototype, upstream tested on macOS/Metal and not locally executed here. |
| Create Python mathematical animations, evaluate Rust GPU rendering or study 3Blue1Brown's workflow | [Compare Manim editions and ManimGX](making-videos.md) | Manim Community, original Manim/ManimGL and ManimGX; separate APIs, behavior and licensing limits. |

## Source and file organization

| What you want to do | Read this | Implementation references |
| --- | --- | --- |
| Put docs.teamdman.ca on GitHub Pages using Namecheap IaC and 1Password | [Custom-domain IaC plan](publication.md#plan-the-custom-domain-through-existing-iac) | Existing SFM secret-loading/delegation reference; current domain/state ownership and a bounded record change still need verification. |
| Find the source for a library or project | [Find source before downloading](source-lookup.md) | The locator, teamy-mft and Cargo's source cache. |
| Read a takeout or GDPR export ZIP/TAR without full extraction | [Bounded archive access](takeout-archives.md#read-bounded-members-directly) | thrumzip's offset readers; bounded members and versioned provenance. |
| Validate an explicit Instagram ZIP and report optional export coverage | [First archive validation slice](takeout-archives.md#start-with-an-inspectable-vertical-slice) | Proposed teamy-instagram archive validate command, typed known-file models and synthetic tests. |
| Archive saved/bookmarked Instagram reels, sent or received shares, likes and watch evidence | [Normalize Instagram evidence](takeout-archives.md#normalize-observed-instagram-evidence) | Reviewed export shapes; direct reel likes and separate message reactions. |
| Preview resumable media downloads and retain video/JSON/transcripts as ordinary files | [Plan and materialize a local archive](takeout-archives.md#start-with-an-inspectable-vertical-slice) | teamy-youtube receipts, teamy-transcriber APIs and the proposed teamy instagram namespace. |
| Plan where existing files should go | [Plan file movement](moving-files.md) | The local planning-only teamy-mover prototype. |
| Avoid path-length failures | [Windows path length](windows-paths.md) | Git for Windows and the template's resource manifest. |
| Decide what can be cleaned or retained | [Repository hygiene and scratch](repository-hygiene.md) | Git/Cargo previews and explicit material lifecycles. |

## Keep the prior art useful

Use book search with the operation you want: `EXE icon`, `message box`, `tray icon`, `screenshot`, `UI Automation`, `GPU inference`, `Python ML`, `PTY`, `TUI`, `Ratatui`, `interactive prompt`, `terminal ownership`, `argument parsing`, `find source` or `plan moves`. Each topic should connect an intent to code and then to related decisions. If a capability is missing from the template, say so rather than implying every CLI already has it.

[Curate prior art](curating-prior-art.md) explains how we turn existing projects and GitHub stars into recommendations. A source snapshot, a tested outcome and a research candidate have different evidence. Keep those differences visible.

[Find an authored Stack Overflow answer](stackoverflow-prior-art.md) connects earlier answers to their purposes, including EXE icon extraction, terminal colours, UI Automation, Rust and formal languages. Inspect current source before adopting historical examples.

For a constrained grammar, parser, semantic checker or verified state machine, read [formal methods and language implementation](formal-methods.md). It connects Prolog, NuSMV, Alloy and the experimental Bend rewrite to their distinct purposes.

## Reason about actions and environments

| What you want to do | Read this | Evidence and status |
| --- | --- | --- |
| Solve Sudoku, express relationships or evaluate Scryer Prolog | [Explore relationships with Prolog](logic-programming.md) | Scryer example; solver and Minecraft integration are experiments. |
| Find operations that can produce a type, plan an inventory or explain a route | [Typed capability planning](decision-planning.md) | Cloud Terrastodon's offline graph and Excalidraw export; a Prolog comparison is proposed. |
| Limit a worker's permissions, compare object capabilities or understand Azure RBAC scope | [Delegated authority](delegated-authority.md) | Cap'n Proto and E are prior art; validate service-specific enforcement. |
| Check an agent action, delegate a grant or revoke access to a summary | [Teamy Agent](teamy-agent.md) | Synthetic broker checks on document reads, submissions and replay. |
| Find a transfer route or identify which step needs approval | [Teamy Capability Lab](teamy-capability-lab.md) | Offline route search with per-step permission checks and cost estimates. |
| Coordinate agents through shared state, explore Spacetime or Veilid, or synchronize media with Syncplay and mpv | [Shared coordination](shared-coordination.md) | Stigmergy and transport candidates; no integration claimed. |
| Move a file between desktop and cloud, or distinguish a task from its environment | [Execution environments](execution-environments.md) | Public OpenAI documentation and instance-specific transfer constraints. |

For hand-drawn browser animation, timestamp-addressable scene capture and resumable frame rendering, see the [PDoomVideo-inspired pipeline](making-videos.md#pdoomvideo-strategy). Remotion and Psychopomp qualification is recorded in [additional storytelling candidates](making-videos.md#additional-storytelling-candidates).
