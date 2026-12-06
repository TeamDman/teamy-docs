# Find source before downloading

Look for an existing approved checkout before proposing a download. Match repository identity and the revision relevant to the question; a similarly named folder is insufficient.

Our prior art is [locate-git-projects-on-my-computer](https://github.com/TeamDman/locate-git-projects-on-my-computer), which combines indexed filesystem markers, Git metadata and Cargo package metadata. This topic is the entry point for “I want the source for this library.” The repository is an implementation reference, not a category the reader must know in advance.

The public baseline inspected on 1 October 2026 is [`d02d04d`](https://github.com/TeamDman/locate-git-projects-on-my-computer/tree/d02d04d738a8922e7e40f87eb4127727442e6eb8). Its [discovery implementation](https://github.com/TeamDman/locate-git-projects-on-my-computer/blob/d02d04d738a8922e7e40f87eb4127727442e6eb8/src/discovery.rs) shows indexed discovery and enrichment. Subsequent local updates (`0.2.0`, revision `64ca9d9`) added `--catalogue`, `--include-cargo-cache`, `source propose`, fast in-memory path/manifest filtering (~3 seconds across all indexed drives), case-insensitive `--name` matching, and cyan (`.git`) vs. orange (`Cargo.toml`-only) interactive terminal coloring. A companion agent skill (`locate-git-projects`) in [TeamDman/skills](https://github.com/TeamDman/skills) triggers this CLI before clones or slow filesystem walks.

## Inspect a Rust dependency

Read the package's locked source/version or Git revision, then check whether that implementation is already cached. Resolve `CARGO_HOME` for the current invocation; its default is `.cargo` under the runtime user's home. Do not assume a particular person's home path, and never read `credentials.toml` for source lookup.

Cargo keeps unpacked registry sources under `registry/src` and Git dependency checkouts under `git/checkouts`. Match the locked package version/revision and registry source; multiple versions or revisions may coexist. The internal layout is not stable, so an adapter must report unsupported layouts rather than guess.

Cached dependency sources are not necessarily independent Git repositories or projects authored by the local user. Include them only when implementation inspection is intended. Cargo cleaning removes target artifacts, not this download/source cache.

Sources: [Cargo home](https://doc.rust-lang.org/cargo/guide/cargo-home.html), [Cargo environment variables](https://doc.rust-lang.org/cargo/reference/environment-variables.html), [Cargo clean](https://doc.rust-lang.org/cargo/commands/cargo-clean.html).

## Installed locator workflow

Verify the installed `locate-git-projects-on-my-computer` executable and revision on `PATH`:

```powershell
Get-Command locate-git-projects-on-my-computer |
    Select-Object -ExpandProperty Source
locate-git-projects-on-my-computer --version
locate-git-projects-on-my-computer --help
```

Compare the revision and build time as well as the package version. Interactive terminals print `.git` repositories in **cyan** and `Cargo.toml`-only crates in **orange** (disable with `NO_COLOR=1` or force with `CLICOLOR_FORCE=1`), while redirected stdout defaults to pretty JSON.

### What `--catalogue` means

`--catalogue` selects a richer JSON report on standard output. Without it, discovery returns the existing array of project records. With it, discovery returns a version 1 object:

| Field | Meaning |
| --- | --- |
| `version` | The catalogue schema version, currently `1`. |
| `generated_at` | When this report was assembled. |
| `provenance` | Executable version/revision/build time and source-selection settings. |
| `coverage` | Discovery backend, completeness/freshness limits and other unknowns. |
| `projects` | Project records with marker evidence, source kind, opened Git topology, repository hints and unknowns. |

The flag selects the output shape; it does not refresh the MFT index or save a persistent catalogue by itself. Index freshness and completeness remain unknown. Nested packages can share a checkout, so a project count is not a repository count. Repository hints do not establish visibility or a publication audience. Review the report before sharing it.

### Common commands

The discovery commands below read the published Teamy MFT index and enrich discovered projects (~3s typical `--name` query). `--name` is a case-insensitive substring filter (normalizing `-` and `_`), not a filesystem scope boundary. Ordinary discovery excludes the resolved Cargo home. Include cached dependency source explicitly when you want to inspect its implementation:

```powershell
locate-git-projects-on-my-computer --name facet
locate-git-projects-on-my-computer --catalogue --name facet
locate-git-projects-on-my-computer --catalogue --name facet `
    --include-cargo-cache --cargo-home "<absolute-cargo-home>"
```

Replace `<absolute-cargo-home>` with the approved cache path. `--cargo-home` overrides source selection for this invocation only; omit it to use the runtime-resolved home.

To propose a destination, replace `<absolute-clone-root>` with an approved root:

```powershell
locate-git-projects-on-my-computer source propose `
    --repo-url https://github.com/example/project.git `
    --clone-root "<absolute-clone-root>"
```

`source propose` emits versioned inert proposal data. It does not scan, contact the remote or clone the repository.

If source is missing, produce an inert proposal with repository URL, unknown or verified visibility, proposed clone root and reason. Review its source/maintainer and destination before authorizing a clone. Finding a repository hint never authorizes downloading or executing it.
