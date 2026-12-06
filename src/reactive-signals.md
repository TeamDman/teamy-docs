# Reactive signals in Rust

Fine-grained reactive signals libraries for Rust, useful for UI state graphs, derived computations, and cancellable resource loads without heavy boilerplate.

## `flourish` and `flourish-unsend`

- [Tamschi/flourish](https://github.com/Tamschi/flourish) — Signals framework for Rust inspired by the JavaScript Signals proposal, backed by the `isoprenoid` signals runtime. Combines cleanly with `Option` and `Future` for derived state and cancellable resource loading.
- [flourish-unsend on crates.io](https://crates.io/crates/flourish-unsend/0.2.1) ([GitHub](https://github.com/Tamschi/flourish/tree/main/flourish-unsend)) — Thread-local (`!Send`) edition backed by `isoprenoid-unsend`. Avoids atomic/mutex synchronization overhead when values live on a single-threaded UI or event loop.

```toml
# Single-threaded / !Send applications with the built-in local runtime:
flourish-unsend = { version = "0.2.1", features = ["local_signals_runtime"] }
```
