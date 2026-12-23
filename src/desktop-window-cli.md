# Give desktop windows a semantic CLI

Agents should not need to steer the mouse to operate our own applications. The CLI and GUI should call the same typed operations. If an app button has an effect, give that effect a discoverable CLI operation with the same validation, permissions, and typed result. If the effect belongs to a live window, send the operation to that window's process. Running a new CLI instance should not open a second window just to change the first.

## Prior art and gaps

| App | What it demonstrates | What it does not establish |
| --- | --- | --- |
| **Cloud Terrastodon egui** | [Desktop commands](https://github.com/AAFC-Cloud/Cloud-Terrastodon/blob/1ca95d1be8685a0a98fddb600b5017c2a2746c92/docs/agent-context-and-window-control.md#desktop-commands) include `agent window list`, `navigate`, `move`, and `capture`; [typed tab actions](https://github.com/AAFC-Cloud/Cloud-Terrastodon/blob/1ca95d1be8685a0a98fddb600b5017c2a2746c92/crates/ui_egui/src/window_control.rs) carry semantic operations to the live egui owner. The capture command produces a PNG of the rendered client area and has a region option. | This is a window-control surface, not proof that every control is exposed. User-only operations, such as capturing a window, are not automatically available to an agent. CTMP provider operations and app-window control are distinct contracts. |
| **Teamy Transcriber** | The local CTMP build exports typed capture and bridge operations. Its bridge request can ask Studio to show consent, but cannot arm sharing. The CLI and Studio can use a common typed settings and bridge contract. | Provider status is not the state of an arbitrary open Studio window. The inspected installed export did not show a general window list, capture, or command surface. Those remain parity gaps. |
| **Super Factory Manager** | The installed [SFM](https://github.com/TeamDman/SuperFactoryManager) CLI exposes `sfm action list` and `sfm action invoke`, with `--instance-pid` and a start-scoped `--instance-id` to select a running Minecraft client. This is the same target-and-dispatch pattern even though the GUI is a game. | Installed help establishes the interface, not that arbitrary Minecraft windows or actions are available. This documentation pass did not launch Minecraft or invoke an action. See also [Minecraft client automation](minecraft-client-automation.md). |

## Run logical operations without a window

A window is a view of the application, not the owner of all its operations. Model the review, notebook, or capture session separately from the operating system window. The CLI should use the same domain operations directly or through an existing authorized state owner. It must not instantiate a GUI, synthesize clicks, or start a window just to apply an edit.

| Operation | What it targets | With no window open |
| --- | --- | --- |
| Change an app preference; list changed files; save an anchored review draft | Application data or a saved review | Run headlessly against the named object, with the same validation and permissions as in the GUI. |
| Select a document in a saved workspace; set a saved filter or tab | Logical session state | Run headlessly if the action concerns restorable state. The GUI reads that state when it opens. If a running session owns it, send the same typed operation to that owner or report a conflict rather than overwriting behind its back. |
| Raise a particular window, get its on-screen bounds, or capture the pixels it actually displayed | A live window | Require an explicit live target; return a typed missing or stale target result rather than implicitly starting a window. |
| Produce a preview image of a saved document or session | Model plus explicit render settings, such as size and theme | Offer headless rendering where useful. Label the artifact a render, not a screenshot of a live window; apply the same disclosure rules. |

Do not overload an operation to silently switch between a saved and a live target. For example, `review session select-file` changes the saved review, while `window focus` asks the OS to activate an existing window. A headless command can still require a legitimate dependency or user approval. It does not need a window of its own and must not counterfeit an OS prompt or approval.

**Teamy Git acceptance example.** With no Teamy Git window or GUI event loop running, open a pinned review, list its files, select one in the saved session, and save a local draft against a source byte range and blob. Start the GUI and verify the same file and anchor appear. Repeat the underlying action from the GUI and compare persisted results. Test concurrent edits and ensure stale revisions do not clobber the latest draft. Separately, prove live capture fails for a closed or stale window and does not open one.

## Test without interrupting the desktop

Choose the smallest test surface that answers the question:

1. **Domain and saved-session operations:** call the shared typed operations without initializing any GUI event loop. Test validation, permissions, persistence and CLI/GUI parity independently of a window.
2. **Virtual UI and IPC:** exercise the same egui view against a virtual viewport and isolated test application state, including explicit dimensions, inputs and repaint scheduling. A software renderer can turn the resulting shapes into a PNG for layout and pixel checks without opening a native window. Label it an offscreen render, not a screenshot of pixels displayed by an OS window; fonts, scaling, graphics backends, native integration and paint callbacks can differ. [egui's context](https://docs.rs/egui/latest/egui/struct.Context.html) provides input, UI and output primitives; a virtual host and renderer are application work, not automatic eframe behavior.
3. **Native frontend:** explicitly opt in to tests that create a real window, and check OS focus, input, renderer, DPI, clipboard, accessibility and actual displayed pixels where relevant. An eframe hidden, minimized or one-frame native window may still create an OS window, renderer or console and may steal focus, depending on the platform and launch path. [eframe's native entry point](https://docs.rs/eframe/latest/eframe/fn.run_native.html) starts a desktop app; hiding it is not equivalent to avoiding native initialization.

**Teamy Git work in progress.** The inspected local development changes add a virtual egui viewport for the shared launcher and review UI, with the same IPC path and a CPU painter for PNGs. The code says this path does not initialize winit, a GPU or a clipboard, and rejects clipboard export. The local tests use temporary application state and mark visible native-window and standalone-console tests ignored for explicit opt-in. This is source review of uncommitted work, not a published implementation or a claim that the build and tests passed.

Make the test boundary explicit: suppress or replace clipboard access, focus requests, tray icons and other OS-facing effects in virtual tests; use synthetic data and a separate app home so tests cannot modify a real session. Verify native side effects in their own opt-in tests, not by silently falling back to a visible window. Rust's [test runner documentation](https://doc.rust-lang.org/book/ch11-02-running-tests.html) explains ignored tests and test-thread limits. Bound worker count, repaint rate, duration, memory and output; lightweight does not mean free. While someone is gaming, defer heavy builds and GPU or native-window runs, and coordinate any visible tests for an agreed quiet time.

## Observe actual window placement

A process can remain healthy while its main window is minimized, hidden, offscreen, or not rendering. Presence in a taskbar or tray and a successful restore request are not evidence that a window is usable. An overlay may remain functional independently of the main Studio window.

Window discovery and read-only inspection SHOULD report, for each live target:

- Stable session-scoped window identity, OS handle where applicable, owning PID and title/role. PID and HWND alone are not durable identity.
- Actual, normal/restored and (if available) client-area bounds, with the coordinate space and units specified. On Windows, distinguish screen coordinates from workspace placement coordinates and account for mixed DPI, multiple monitors and negative origins.
- Visibility, minimized/maximized state, whether the actual bounds intersect an attached display, and whether the window is ready to render. Keep unknown or unsupported values explicit rather than substituting zero.
- Observation time and source, so clients can distinguish an instantaneous readback from a later screenshot or a verified frame.

A command that shows, restores, focuses, hides or moves a window MUST distinguish finding the target, requesting the effect, and observing the resulting state. Return the relevant before/after observations, alongside any error or unknown result; do not name an action receipt "success" just because the OS accepted the request. A screenshot remains a separate permitted action. Test fully offscreen and minimized windows, mixed-DPI monitor transitions, and restoring the same target across an update; do not routinely reposition a valid window.

When updating a GUI application, record whether the installer actually closed its own Studio window. Reopen that window only after installation and runtime verification succeed; do not restart unrelated CLI jobs or silently arm sensitive capture/sharing. Verify the reopened application's actual placement and provide an actionable warning if no usable window appeared. Preserve valid user-selected placements, and recover an entirely offscreen window onto a display's work area rather than relying on focus to make it visible.

Teamy Transcriber, Teamy Git and Cloud Terrastodon are useful places to apply this contract. The common lesson is about native window status, not a claim that every current implementation already provides all these fields. See [egui and eframe](egui-eframe.md) for UI tests, and [screen capture](screen-capture.md) for the distinction between semantic observations and pixels.

## Design the window surface, not a click recorder

- **Discover and target.** List the application's live windows or sessions under the caller's profile. Give them stable-for-the-session IDs distinct from PIDs; two windows may share a process, and a restarted process can reuse a PID. Return explicit ambiguity rather than guessing the foreground window. A third invocation of the same EXE can act purely as the client. Use typed IPC, such as [Vox](https://github.com/TeamDman/vox), if the live owner is another process.
- **Read state and capture pixels separately.** A typed snapshot tells a caller which tabs, selections, and actions exist. Provide a targeted screenshot command as a separate visual check, with explicit destination and no overwrite by default. Keep the screenshot scoped to the selected application's window and enforce its capture policy; pixels can reveal more than an authorized semantic snapshot. Do not make raw screenshots the only way to discover state.
- **Send named actions.** Prefer operations such as open a tab, change a filter, start or stop an allowed capture, or invoke a specific menu action. Route commands to the UI owner, check authorization and any revision precondition there, and return the actual outcome. Do not implement parity by adding arbitrary key injection, shell evaluation, or a back door around an approval. A UI approval can have a typed CLI response surface without giving the requester authority to approve itself.
- **Test the visible result.** Start two windows with different state. Enumerate both, change one by ID from a separate CLI invocation, verify the other is untouched, and capture the result. Restart the target and prove stale IDs fail. For each new action, test the GUI and CLI dispatch to the same operation, including denied, busy, or missing-target outcomes. Keep OS-mediated pickers and consent surfaces explicit about what can be staged and what requires a person.

Hypothetical shape, not installed commands:

```text
example-tool window list --output-format json
example-tool window show --id <window-id> --output-format json
example-tool window capture --id <window-id> --output example.png
example-tool window tab open --id <window-id> --address notebooks
```

This is part of [TeamyStyle](teamystyle.md#keep-one-meaning-across-front-ends), not a requirement to adopt a specific GUI toolkit. [egui and eframe](egui-eframe.md) covers the rendering side.
