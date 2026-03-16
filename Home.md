# seval

AI-powered security research CLI built in Rust. Features a split-pane TUI dashboard, agentic tool execution via any LLM (AWS Bedrock or OpenRouter), session persistence, and context compression.

## Highlights

- **Streaming chat** with any LLM through AWS Bedrock or OpenRouter (Claude, GPT, Llama, Gemini, etc.)
- **10 built-in tools** the AI can invoke autonomously (shell, file ops, search, web)
- **Split-pane TUI** powered by ratatui -- chat on the left, tool output on the right
- **Session management** with SQLite persistence, resume/export/import
- **Context compression** via tiktoken to stay within model limits
- **Approval modes** to control tool execution safety
- **Project memories** the AI can save and recall across sessions
- **Configurable deny rules** to block dangerous shell commands

## Wiki Pages

- **[[Installation]]** -- Prerequisites, building, and installing seval
- **[[Usage]]** -- Running seval, keybindings, slash commands, tools, and approval modes
- **[[Configuration]]** -- Global config, project-local overrides, system prompt customization
- **[[Architecture]]** -- Codebase structure, design patterns, and module overview

## Quick Start

```sh
# Clone and build
git clone https://github.com/Hari-Nagarajan/seval.git
cd seval
cargo build --release

# Run the interactive config wizard
./target/release/seval init

# Start chatting
./target/release/seval
```

## Links

- [GitHub Repository](https://github.com/Hari-Nagarajan/seval)
- [Issue Tracker](https://github.com/Hari-Nagarajan/seval/issues)
- [Contributing Guide](https://github.com/Hari-Nagarajan/seval/blob/main/CONTRIBUTING.md)
- [Discord](https://discord.gg/c8zQwH4qvp)

## License

[GNU Affero General Public License v3.0](https://github.com/Hari-Nagarajan/seval/blob/main/LICENSE)
