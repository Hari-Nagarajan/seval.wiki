# Architecture

## Overview

seval is a Rust TUI application built on an Elm-style unidirectional data flow architecture. All state changes flow through a central `Action` enum dispatched via an async MPSC channel.

```
User Input / Events
        |
        v
   Action Channel  ──>  App.update()  ──>  Component.update()
        ^                                        |
        |                                        v
   Tool Results / Stream Chunks           State Mutation
                                                 |
                                                 v
                                          App.draw()  ──>  Terminal
```

## Module Map

```
src/
├── main.rs              # Entry point, panic hook, logging init
├── app.rs               # Main event loop, layout, status bar
├── lib.rs               # Module declarations
├── action.rs            # Central Action enum
├── cli.rs               # CLI argument parsing (clap)
├── colors.rs            # Terminal color detection
├── errors.rs            # Panic hook with terminal recovery
├── logging.rs           # Tracing setup with daily file rotation
│
├── ai/
│   ├── mod.rs           # Module exports
│   ├── provider.rs      # AiProvider enum (Bedrock / OpenRouter)
│   ├── streaming.rs     # Streaming chat task, tool registration
│   ├── compression.rs   # Context compression logic
│   └── system_prompt.rs # Default system prompt, override loading
│
├── approval/
│   ├── mod.rs           # Module exports
│   ├── hook.rs          # PromptHook impl, tool classification
│   └── display.rs       # Approval prompt formatting
│
├── chat/
│   ├── mod.rs           # Module exports
│   ├── component.rs     # Main Chat component (state, update, draw)
│   ├── input.rs         # ChatInput (text, cursor, multi-line)
│   ├── message.rs       # ChatMessage struct, atomic ID generation
│   ├── commands.rs      # Slash command parser
│   ├── sessions.rs      # /sessions command handlers
│   ├── persistence.rs   # Message saving to SQLite
│   ├── context.rs       # Token tracking, context window lookup
│   ├── rendering.rs     # Message rendering helpers
│   ├── markdown.rs      # Markdown to ratatui Lines (syntax highlighting)
│   ├── syntax.rs        # Syntect integration for code blocks
│   ├── model_picker.rs  # /model interactive picker overlay
│   ├── approval.rs      # Approval UI overlay
│   ├── tools.rs         # Tool result display formatting
│   └── verbs.rs         # Random thinking verbs for streaming indicator
│
├── config/
│   ├── mod.rs           # Config loading, merging, saving
│   ├── types.rs         # Config structs and enums
│   └── defaults.rs      # Default deny rules, max_turns
│
├── session/
│   ├── mod.rs           # Module exports
│   ├── db.rs            # SQLite CRUD, migrations, schema
│   ├── models.rs        # Data models (SessionRecord, StoredMessage, etc.)
│   ├── memory_tool.rs   # save_memory tool implementation
│   └── import_export.rs # Session JSON import/export
│
├── tools/
│   ├── mod.rs           # Tool module, output truncation logic
│   ├── shell.rs         # Shell command execution
│   ├── read.rs          # File reading
│   ├── write.rs         # File writing
│   ├── edit.rs          # File editing (search-and-replace)
│   ├── grep.rs          # Regex search
│   ├── glob.rs          # Glob pattern matching
│   ├── ls.rs            # Directory listing
│   ├── web_fetch.rs     # Web page fetching (HTML to text)
│   └── web_search.rs    # Brave Search API
│
└── tui/
    ├── mod.rs           # Component trait definition
    ├── terminal.rs      # Terminal wrapper (init, restore, suspend)
    ├── home.rs          # Welcome screen
    ├── sidebar.rs       # Right pane (tools, context, session info)
    └── wizard/
        ├── mod.rs       # Config wizard component
        ├── input.rs     # Wizard input handling
        └── rendering.rs # Wizard UI rendering
```

## Key Design Patterns

### Elm-Style Actions

The `Action` enum in `src/action.rs` is the backbone of the app. Every state change -- user input, stream chunks, tool results, session events -- is represented as an Action dispatched through an unbounded MPSC channel.

The main loop in `App::run()` uses `tokio::select!` to multiplex:
- Unix signals (SIGTERM, SIGINT, SIGCONT)
- 30fps render ticks (33ms interval for smooth streaming)
- Crossterm terminal events (keyboard, paste, resize)
- Actions from the channel
- Approval requests from the hook

### Component Trait

All UI elements implement the `Component` trait:

```rust
trait Component {
    fn register_action_handler(&mut self, tx: UnboundedSender<Action>);
    fn init(&mut self, area: Size);
    fn handle_key_event(&mut self, key: KeyEvent) -> Result<Option<Action>>;
    fn update(&mut self, action: Action) -> Result<Option<Action>>;
    fn draw(&mut self, frame: &mut Frame, area: Rect) -> Result<()>;
}
```

### Chat State Machine

The chat component uses a three-state machine:

```
Normal  ──(send message)──>  Streaming
  ^                              |
  |                    (tool call requiring approval)
  |                              |
  |                              v
  |                      AwaitingApproval
  |                              |
  |                     (approve / deny)
  |                              |
  +──(stream complete)───────────+
```

### AI Provider Abstraction

`AiProvider` wraps both Bedrock and OpenRouter behind a common interface using [rig-core](https://github.com/0xPlaygrounds/rig). The streaming task in `src/ai/streaming.rs` spawns a tokio task that:

1. Builds a rig agent with all 10 tools registered
2. Runs `stream_chat().multi_turn(max_turns).with_hook(approval_hook)`
3. Forwards stream events as Actions back to the main loop

### Approval Hook

The approval system implements rig's `PromptHook` trait. Each tool call is classified as Read, Write, or Shell, then checked against the current approval mode and deny rules. If user interaction is needed, the hook sends an `ApprovalRequest` through a channel to the TUI, which renders an overlay and sends back the decision.

### Context Compression

Token usage is tracked via tiktoken. When context reaches 70% (proactive) or 85% (enforced), the oldest messages are summarized to free up space. The sidebar shows a color-coded usage bar.

### Session Persistence

SQLite at `~/.seval/seval.db` stores sessions, messages, tool calls, and project memories. The schema uses WAL mode for concurrent access. Sessions are scoped by project path (the directory seval was launched from).

## Key Dependencies

| Crate | Purpose |
|---|---|
| `ratatui` + `crossterm` | Terminal UI rendering and event handling |
| `tokio` | Async runtime |
| `rig-core` + `rig-bedrock` | LLM abstraction, tool use, streaming |
| `rusqlite` | SQLite database |
| `tiktoken-rs` | Token counting for context management |
| `clap` | CLI argument parsing |
| `tracing` + `tracing-appender` | Structured logging with file rotation |
| `syntect` | Syntax highlighting in code blocks |
| `pulldown-cmark` | Markdown parsing |
| `reqwest` | HTTP client for web tools |
| `html2text` | HTML to plain text conversion |
| `serde` + `toml` + `serde_json` | Configuration and serialization |
