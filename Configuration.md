# Configuration

## Configuration Files

| File | Purpose |
|---|---|
| `~/.seval/config.toml` | Global config (credentials, provider, model, approval mode, deny rules) |
| `.seval/config.toml` | Project-local overrides (approval mode, deny rules, AWS settings) |
| `~/.seval/system.md` | Custom system prompt (replaces the default) |

Project-local config (`.seval/config.toml` in the current directory) overrides matching fields in the global config.

## Global Config Example

```toml
[provider]
active = "bedrock"   # or "open-router"

[bedrock]
access_key_id = "AKIA..."
secret_access_key = "..."
region = "us-east-1"

[openrouter]
api_key = "sk-or-..."

[tools]
approval_mode = "default"
max_turns = 25
deny_rules = [
  "rm -rf /",
  "rm -rf /*",
  "chmod 777 /",
  "mkfs.*",
  "> /dev/sd*",
  "dd if=* of=/dev/*",
]

brave_api_key = "BSA..."
```

## Provider Settings

### AWS Bedrock

```toml
[provider]
active = "bedrock"

[bedrock]
access_key_id = "AKIA..."
secret_access_key = "..."
region = "us-east-1"
```

You can also use CLI flags to override AWS settings:

```sh
seval --profile my-profile --region us-west-2 --model us.anthropic.claude-sonnet-4-20250514-v1:0
```

Default model: `us.anthropic.claude-sonnet-4-20250514-v1:0`

### OpenRouter

```toml
[provider]
active = "open-router"

[openrouter]
api_key = "sk-or-..."
```

Default model: `anthropic/claude-sonnet-4-6`

OpenRouter gives you access to models from many providers (Anthropic, OpenAI, Meta, Google, etc.). Model names use the `provider/model` format.

## Tool Settings

```toml
[tools]
approval_mode = "default"   # plan | default | auto-edit | yolo
max_turns = 5               # max agentic turns per execution (1-25)
deny_rules = [
  "rm -rf /",
  "rm -rf /*",
]
```

### Approval Mode

Set via config or CLI flag:

```sh
seval --approval-mode yolo
```

See [[Usage#Approval Modes]] for details on each mode.

### Deny Rules

Deny rules are substring matches applied to shell command arguments. If any rule matches, the tool call is blocked regardless of approval mode. The default rules block common destructive commands:

```toml
deny_rules = [
  "rm -rf /",
  "rm -rf /*",
  "chmod 777 /",
  "mkfs.*",
  "> /dev/sd*",
  "dd if=* of=/dev/*",
]
```

### Max Turns

Controls how many turns the AI can take in a single agentic execution loop. Default is 5.

## Brave Search

To enable the `web_search` tool, add your Brave Search API key:

```toml
brave_api_key = "BSA..."
```

Get an API key at [brave.com/search/api](https://brave.com/search/api/).

## Custom System Prompt

Create `~/.seval/system.md` to replace the default system prompt entirely. The default prompt is oriented toward security research methodology (reconnaissance, enumeration, exploitation, documentation).

Project memories are appended to the system prompt automatically regardless of whether you use a custom prompt.

## Project-Local Config

Create `.seval/config.toml` in your project directory to override settings for that project. This is useful for setting stricter approval modes or deny rules per-project:

```toml
[tools]
approval_mode = "default"
deny_rules = [
  "rm -rf /",
  "DROP TABLE",
]
```

## Data Locations

| Path | Contents |
|---|---|
| `~/.seval/config.toml` | Global configuration |
| `~/.seval/system.md` | Custom system prompt |
| `~/.seval/seval.db` | SQLite database (sessions, messages, memories) |
| `~/.seval/logs/` | Log files (daily rotation) |
| `.seval/config.toml` | Project-local config overrides |

The `~/.seval/` directory is created with `0700` permissions on Unix systems.
