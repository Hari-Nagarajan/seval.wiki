# Usage

## Running seval

```
seval [OPTIONS] [COMMAND]

Commands:
  init  Initialize configuration (interactive wizard)

Options:
  --profile <PROFILE>          AWS profile name
  --region <REGION>            AWS region
  --model <MODEL>              Bedrock model ID
  --approval-mode <MODE>       Tool approval mode [plan|default|auto-edit|yolo]
  --config <PATH>              Path to configuration file
  -h, --help                   Print help
  -V, --version                Print version
```

## TUI Layout

The interface is a split-pane terminal UI (minimum 80x24 terminal size):

- **Left pane** -- Chat conversation with streaming markdown rendering and syntax highlighting
- **Right pane (sidebar)** -- Tool execution output, approval prompts, context usage bar, and session info
- **Bottom bar** -- Input area and status indicators (provider, model, approval mode, token count, message count)

## Keybindings

| Key | Action |
|---|---|
| `Enter` | Send message |
| `Shift+Enter` / `Alt+Enter` | New line (multi-line input) |
| `Ctrl+C` | Quit (or cancel active stream) |
| `Ctrl+L` | Clear conversation |
| `Ctrl+Z` | Suspend to background |
| `Backspace` / `Delete` | Edit input |
| `Left` / `Right` | Move cursor |
| `Up` / `Down` | Navigate multi-line input or scroll chat history |
| `Home` / `End` | Jump to start/end of line |
| `PageUp` / `PageDown` | Scroll chat history |

## Slash Commands

Type these in the chat input:

| Command | Description |
|---|---|
| `/model [name]` | Switch AI model (shows current if no name given) |
| `/sessions` | List saved sessions |
| `/sessions resume <id>` | Resume a saved session |
| `/sessions delete <id>` | Delete a saved session |
| `/import <path>` | Import a session from JSON |
| `/export [id]` | Export session to JSON |
| `/memory` | List project memories |
| `/memory delete <id>` | Delete a memory entry |
| `/help` | Show help |
| `/clear` | Clear conversation history |
| `/quit` or `/q` | Quit |

## Tools

The AI has access to 10 built-in tools during agentic execution:

| Tool | Description |
|---|---|
| `shell` | Execute shell commands |
| `read` | Read file contents (supports offset/limit for large files) |
| `write` | Write or create files |
| `edit` | Apply targeted search-and-replace edits to files |
| `grep` | Search file contents with regex, with file type filtering |
| `glob` | Find files by glob pattern |
| `ls` | List directory contents with file metadata |
| `web_fetch` | Fetch and extract text from a URL |
| `web_search` | Search the web via Brave Search API |
| `save_memory` | Persist a finding for future sessions |

Tool output is automatically truncated when it exceeds size limits, preserving the first 80% and last 20% of the output.

## Approval Modes

Approval modes control which tools the AI can execute without asking:

| Mode | Behavior |
|---|---|
| `plan` | Read-only -- no tool execution allowed |
| `default` | Auto-approve reads, ask before writes and shell commands |
| `auto-edit` | Auto-approve reads and file edits, ask for shell commands |
| `yolo` | Approve everything automatically |

Tools are classified into three categories for approval:
- **Read**: `read`, `grep`, `glob`, `ls`, `web_fetch`, `web_search`, `save_memory`
- **Write**: `write`, `edit`
- **Shell**: `shell` (and any unknown tools)

When prompted for approval, you can:
- **Approve** the specific tool call
- **Deny** the tool call
- **Approve All** of that tool type for the rest of the session

### Deny Rules

Shell commands are checked against configurable deny rules before execution. These are substring matches -- if any rule matches the command arguments, the tool call is blocked. See [[Configuration]] for how to set deny rules.

## Agentic Execution

seval supports multi-turn agentic loops where the AI can chain multiple tool calls to complete a task. The `max_turns` setting (default: 5, configurable up to 25) limits how many turns the AI can take in a single agentic execution.

The sidebar shows the current turn count and tracks active/completed/denied/errored tool calls with execution durations.

## Context Compression

When the conversation approaches the model's context window limit, seval automatically compresses older messages:

- **Proactive compression** triggers at 70% context usage
- **Enforced compression** triggers at 85% context usage

The sidebar shows a color-coded context usage bar (green/yellow/red) so you can see how much context remains.

## Sessions

Sessions are automatically saved to a local SQLite database at `~/.seval/seval.db`. Each session is scoped to the project directory you launched seval from.

- Use `/sessions` to list recent sessions (up to 20)
- Use `/sessions resume <id>` to resume a previous session with full message history
- Use `/export` to save the current session as JSON for backup or sharing
- Use `/import <path>` to load a session from a JSON file

## Project Memories

The AI can save important findings using the `save_memory` tool. Memories are scoped to the current project directory and are automatically loaded into the system prompt at the start of each session.

- Use `/memory` to list all memories for the current project
- Use `/memory delete <id>` to remove a memory entry

## Logging

seval writes structured logs to `~/.seval/logs/` with daily rotation. Log files are named `seval.log.YYYY-MM-DD`. The log level defaults to `info` and can be overridden with the `RUST_LOG` environment variable.
