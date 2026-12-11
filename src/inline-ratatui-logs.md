# Inline Ratatui with scrollback logs

Use a Ratatui inline viewport on `stderr` when a CLI needs live progress bars, status tables, or interactive controls while keeping normal `tracing` logs in the terminal's native scrollback history. Keep `stdout` reserved for the command's typed result (`text`, `json`, or `csv`) per [TeamyStyle](teamystyle.md#put-interactive-screens-on-stderr).

For log scrollback above an inline view, prefer writing the tracing formatter's own ANSI lines with explicit CRLF and re-anchoring the inline viewport (`terminal.resize(...)`), rather than routing log lines through `Terminal::insert_before`. That preserves native terminal line wrapping, selection, and copy-paste instead of forcing Ratatui to wrap or clip lines to cells.

All source links below were verified against clean checkouts on 9 December 2026:

- [Cloud Terrastodon `ca43c85`](https://github.com/AAFC-Cloud/Cloud-Terrastodon/tree/ca43c85c249d1d459e776dea42581885e3e90cfe) — native-wrapping inline log scrollback in production commands.
- [teamy-rust-cli `b8dd9d6`](https://github.com/TeamDman/teamy-rust-cli/tree/b8dd9d6014c2e7bfb803d113bd8cebfcef95a75c) — optional `inline-terminal` template foundation with bounded log buffering and `insert_before`.
- [teamy-tracing `0.3.1` (`0e8b3b1`)](https://github.com/TeamDman/teamy-tracing/tree/0e8b3b11d4fee4f26fec77154a458cc368dee2b5) — shared `CaptureLayer`, `LogBuffer`, and `format_record` used by Cloud Terrastodon.
- [Ratatui `v0.30.0` (`0a2a7c0`)](https://github.com/ratatui/ratatui/tree/0a2a7c0363a4806b0cf05c1915bf7cdd438f756c/examples/apps/inline/src/main.rs) and the `stderr` fork exploration [`teamy-v0.30.0-sfm-explore` (`0a299da`)](https://github.com/TeamDman/ratatui/blob/0a299da71f11a986e4d38607ce951e1bc838d740/examples/apps/inline-stderr/src/main.rs).

## Choose between native scrollback and `insert_before`

Ratatui gives an application a fixed-height `Viewport::Inline(height)` on the main screen buffer without entering the alternate screen. Two distinct patterns put lines into scrollback above that viewport:

| Mechanism | How it writes above the viewport | Wrapping and styling | Best fit | Reference |
| --- | --- | --- | --- | --- |
| Clear, write native CRLF, re-anchor | `autoresize()` → save viewport origin → `clear()` → move cursor to origin → write formatter bytes with `\r\n` → `terminal.resize(...)` | Preserves tracing ANSI colors, multiline spans, and **native terminal wrapping** across resizes. | Normal `tracing` logs, error chains, and long paths. | Cloud Terrastodon [`InlineTerminal::print_logs`](https://github.com/AAFC-Cloud/Cloud-Terrastodon/blob/ca43c85c249d1d459e776dea42581885e3e90cfe/crates/user_input/src/inline_terminal.rs#L68-L88) |
| Cell-based `Terminal::insert_before` | Ratatui renders a widget into a temporary `Buffer` of `N` rows and inserts those cells above the viewport. | Ratatui owns wrapping/clipping at the current width; does not reflow natively on terminal resize. | Structured Ratatui widget lines (for example, completed task summaries with custom spans). | `teamy-rust-cli` [`print_above`](https://github.com/TeamDman/teamy-rust-cli/blob/b8dd9d6014c2e7bfb803d113bd8cebfcef95a75c/src/terminal/inline_terminal.rs#L19-L41); Ratatui [`inline-stderr`](https://github.com/TeamDman/ratatui/blob/0a299da71f11a986e4d38607ce951e1bc838d740/examples/apps/inline-stderr/src/main.rs) |

Using native scrollback avoids reimplementing terminal line wrapping, preserves clickable URLs and copyable long Windows paths across soft wraps, and avoids parsing tracing ANSI sequences back into Ratatui `Span`s. Because raw mode leaves LF (`\n`) at the current column on some terminals, write explicit `\r\n` at each line boundary so every formatted line begins at column zero.

## How Cloud Terrastodon does it in practice

Cloud Terrastodon runs this pattern in three production commands, all backed by the same `InlineTerminal` and `teamy-tracing` capture layer:

- **Excalidraw live planning session:** [`excalidraw_interactive_session.rs`](https://github.com/AAFC-Cloud/Cloud-Terrastodon/blob/ca43c85c249d1d459e776dea42581885e3e90cfe/crates/entrypoint/src/cli/command/excalidraw/excalidraw_interactive_session.rs#L151-L313) opens an 8-row inline status panel on `stderr`, flushes formatted `tracing` logs above it on every tick, suspends cleanly when opening a nested target picker, and drains final logs before closing.
- **Object browser:** [`object_browser_terminal.rs`](https://github.com/AAFC-Cloud/Cloud-Terrastodon/blob/ca43c85c249d1d459e776dea42581885e3e90cfe/crates/ui_ratatui/src/object_browser/object_browser_terminal.rs#L15-L146) sizes the inline viewport to `rows.saturating_sub(4).max(6).min(rows.max(1))` so recent native log lines stay visible above the UI, recreates the viewport only when terminal height changes (because Ratatui clips on shrink but keeps its original requested height fixed), and calls `flush_after_close` for logs emitted during shutdown cleanup before releasing ownership.
- **Interactive Ollama chat:** [`ollama_interactive_chat.rs`](https://github.com/AAFC-Cloud/Cloud-Terrastodon/blob/ca43c85c249d1d459e776dea42581885e3e90cfe/crates/ollama_cli/src/ollama_interactive_chat.rs#L65-L140) renders the prompt and live streaming preview inline while pushing completed turns into native scrollback.

### 1. Capture human logs while the viewport owns the terminal

In [`init_tracing.rs`](https://github.com/AAFC-Cloud/Cloud-Terrastodon/blob/ca43c85c249d1d459e776dea42581885e3e90cfe/crates/tracing/src/init_tracing.rs#L58-L157), Cloud Terrastodon installs `teamy_tracing::capture::CaptureLayer` on the human stderr layer alongside an independent NDJSON file layer and `tracing_error::ErrorLayer`:

- When no terminal owner is active, `CaptureLayer` sends each record directly to its inactive sink (`stderr`).
- While the terminal-activity probe reports an active owner, `CaptureLayer` queues the record into a `LogBuffer` instead of writing directly to `stderr`.
- Optional debug history uses a separate `LogBuffer` in [`tracing_picker_log_buffer.rs`](https://github.com/AAFC-Cloud/Cloud-Terrastodon/blob/ca43c85c249d1d459e776dea42581885e3e90cfe/crates/app/src/tracing_picker_log_buffer.rs#L10-L48) so acknowledging printed terminal logs removes them from the display backlog without erasing diagnostic history.

### 2. Flush logs above the viewport and re-anchor

[`InlineTerminal::print_logs`](https://github.com/AAFC-Cloud/Cloud-Terrastodon/blob/ca43c85c249d1d459e776dea42581885e3e90cfe/crates/user_input/src/inline_terminal.rs#L68-L88) runs this exact sequence on a buffered `CrosstermBackend<BufWriter<Stderr>>`:

1. Call `terminal.autoresize()?` so Ratatui's viewport matches current dimensions.
2. Save `let origin = terminal.get_frame().area().as_position();`.
3. Call `terminal.clear()?` and `terminal.set_cursor_position(origin)?` to erase the inline widget cleanly without leaving stray rows.
4. Write each formatted record's lines directly to `terminal.backend_mut()`, terminating every line with `\r\n`, then flush.
5. Call `terminal.resize(terminal.size()?.into())?` and flush. Native output may have wrapped or scrolled the terminal by any number of rows; `resize` re-anchors Ratatui's inline viewport at the terminal's actual cursor position without guessing text widths or toggling raw mode.
6. Only after `print_logs` succeeds, call `logs.acknowledge_through(cursor)` so any write failure retains undelivered records for exit replay.

Then draw the Ratatui frame as usual with `terminal.draw(...)`.

### 3. Poll input instead of holding a background `EventStream`

Inline rendering and `terminal.resize(...)` can query the console cursor position over the terminal input stream. As noted in [`ollama_interactive_chat.rs`](https://github.com/AAFC-Cloud/Cloud-Terrastodon/blob/ca43c85c249d1d459e776dea42581885e3e90cfe/crates/ollama_cli/src/ollama_interactive_chat.rs#L123-L125) and [`excalidraw_interactive_session.rs`](https://github.com/AAFC-Cloud/Cloud-Terrastodon/blob/ca43c85c249d1d459e776dea42581885e3e90cfe/crates/entrypoint/src/cli/command/excalidraw/excalidraw_interactive_session.rs#L250-L256), draining Crossterm input via bounded nonblocking `event::poll(Duration::ZERO)` inside the single UI tick loop avoids racing cursor-position replies with a separate `EventStream` reader and avoids leaving an input worker alive across nested handoffs.

## How `teamy-rust-cli` packages the reusable pieces

New Teamy CLIs start from [teamy-rust-cli](rust-cli-template.md), which ships an opt-in `inline-terminal` feature documented in [`docs/terminal-foundation.md`](https://github.com/TeamDman/teamy-rust-cli/blob/b8dd9d6014c2e7bfb803d113bd8cebfcef95a75c/docs/terminal-foundation.md):

- [`InlineTerminal<W>`](https://github.com/TeamDman/teamy-rust-cli/blob/b8dd9d6014c2e7bfb803d113bd8cebfcef95a75c/src/terminal/inline_terminal.rs#L45-L148): caller-owned RAII wrapper around raw mode and `Viewport::Inline(height)` with a process-local `TERMINAL_OWNED` guard that rejects reentrant owners and keeps ownership locked if screen restoration fails.
- [`TerminalLogBuffer`](https://github.com/TeamDman/teamy-rust-cli/blob/b8dd9d6014c2e7bfb803d113bd8cebfcef95a75c/src/terminal/log_buffer.rs#L23-L145): a bounded `tracing_subscriber::fmt::MakeWriter` (configurable max records and max bytes per record) exposing `evicted`, `truncated`, and `lock_failures` counts, plus `snapshot(limit)`, `acknowledge(through)`, and `replay(writer)`.
- [`print_above`](https://github.com/TeamDman/teamy-rust-cli/blob/b8dd9d6014c2e7bfb803d113bd8cebfcef95a75c/src/terminal/inline_terminal.rs#L19-L41) and [`escape_terminal_text`](https://github.com/TeamDman/teamy-rust-cli/blob/b8dd9d6014c2e7bfb803d113bd8cebfcef95a75c/src/terminal/text.rs): single-line control-escaped `insert_before` helper.
- [`examples/inline_pty_probe.rs`](https://github.com/TeamDman/teamy-rust-cli/blob/b8dd9d6014c2e7bfb803d113bd8cebfcef95a75c/examples/inline_pty_probe.rs) and [`tests/inline_terminal.rs`](https://github.com/TeamDman/teamy-rust-cli/blob/b8dd9d6014c2e7bfb803d113bd8cebfcef95a75c/tests/inline_terminal.rs): synthetic PTY and `TestBackend` verification for normal exit, application errors, reentrant rejection, and injected screen-restoration failures.

When adopting `teamy-rust-cli` for a CLI that wants native-wrapped `tracing` scrollback rather than clipped `insert_before` lines, combine its bounded `TerminalLogBuffer` (or `teamy-tracing`'s `CaptureLayer` + `LogBuffer`) and `TERMINAL_OWNED` guard with Cloud Terrastodon's `print_logs` clear → CRLF write → `terminal.resize(...)` method.

## Stream, cancellation, and safety checklist

Apply these boundaries whenever adding an inline Ratatui view to a Teamy CLI:

1. **Gate on `stderr` and `stdin` interactivity, not `stdout`:** check `std::io::stdin().is_terminal() && std::io::stderr().is_terminal()`. Redirecting `stdout` to a file or pipe (`my-cli --output-format json > out.json`) must still allow the inline `stderr` progress view while emitting zero escape bytes to `stdout`.
2. **Fall back cleanly when non-interactive or using NDJSON:** when `stderr` is redirected, run without raw mode and let normal `tracing` write to `stderr`. When `--log-format ndjson` is selected, either disable the inline view automatically or reject an explicit `--ui` flag before entering raw mode so screen escapes never corrupt NDJSON.
3. **Sanitize untrusted strings before styling:** sanitize control and bidirectional characters in untrusted filenames or remote text *before* the tracing formatter applies ANSI SGR styles, so `print_logs` can pass trusted formatter ANSI sequences straight through safely.
4. **Bound memory and report loss:** bound buffered log records and per-record bytes, coalesce high-frequency worker progress into fixed-size state so the renderer never stalls background workers, and surface eviction/truncation counts if logs are dropped.
5. **Handle raw-mode `Ctrl+C` and suppress direct signal prints:** in raw mode, `Ctrl+C` arrives as a Crossterm key event; route it to the invocation's `CancellationScope`. Disable `teamy-cancellation`'s direct `eprintln!("^C")` while the inline view owns `stderr` (see [cooperative cancellation](cancellation.md#current-04-async-and-interruption-contract)).
6. **Flush final logs and restore before emitting results or errors:** on completion, error, or cancellation, flush remaining buffered logs, clear the inline viewport, reposition the cursor to the viewport origin, show the cursor, flush `stderr`, and disable raw mode before writing the `CliOutput` result to `stdout` or printing the final `eyre` error.
7. **Qualify in both `TestBackend` and a real PTY:** unit-test layout, tiny heights, resize, and eviction notices with `ratatui::backend::TestBackend`, then qualify raw-mode restoration, scrollback wrapping, `Ctrl+C`, and clean redirected `stdout` in a real PTY or target terminal host (see [async terminal work](async-terminal-ui.md#test-the-behavior-that-matters)).

## Related chapters

- [Build an interactive terminal interface](terminal-interfaces.md) — choosing between inline views, pickers, and full-screen TUIs.
- [Own the terminal and keep logs readable](terminal-ownership.md) — nested `TerminalCoordinator` handoff and separate console-UI process ownership.
- [Keep a terminal UI responsive during work](async-terminal-ui.md) — separating worker events, UI state, and rendering.
- [Terminal and Windows foundation roadmap](terminal-foundation-roadmap.md) — shared template and consumer adoption status.
