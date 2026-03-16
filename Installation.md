# Installation

## Homebrew (macOS/Linux)

No Rust toolchain required. Installs a pre-built binary:

```sh
brew install Hari-Nagarajan/tap/seval
seval init
```

## Cargo

Requires Rust 1.85+:

```sh
cargo install seval
seval init
```

This installs the latest release from [crates.io](https://crates.io/crates/seval) and launches the configuration wizard.

## Prerequisites

- **AWS credentials** with Bedrock access, *or* an OpenRouter API key
- **Brave Search API key** (optional) -- enables the `web_search` tool

## Building from source

```sh
git clone https://github.com/Hari-Nagarajan/seval.git
cd seval
cargo build --release
```

The binary will be at `target/release/seval`. You can copy it anywhere on your `PATH`:

```sh
cp target/release/seval ~/.local/bin/
```

Or run directly without installing:

```sh
cargo run --release
```

## First-time setup

Run `seval` for the first time or use `seval init` to launch the interactive configuration wizard. This walks you through provider selection, credential entry, and basic settings, then writes `~/.seval/config.toml`.

```sh
seval init
```

To re-run the wizard and overwrite an existing config:

```sh
seval init --force
```

## Development setup

If you want to contribute:

1. Fork the repo and clone your fork
2. Enable the git hooks: `git config core.hooksPath .githooks`
3. Build and test: `cargo build && cargo test`

The pre-push hook runs `cargo fmt --check`, `cargo clippy`, and `cargo test` automatically.

See the [Contributing Guide](https://github.com/Hari-Nagarajan/seval/blob/main/CONTRIBUTING.md) for more details.
