# Codex CLI Technical Wiki

This document provides a comprehensive technical overview of the Codex CLI project, with a special focus on the **Context Management** system.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture Overview](#architecture-overview)
3. [Core Components](#core-components)
4. [Context Management (Deep Dive)](#context-management-deep-dive)
5. [Tool System](#tool-system)
6. [Configuration System](#configuration-system)
7. [Communication Protocol](#communication-protocol)
8. [MCP Integration](#mcp-integration)

---

## Project Overview

Codex CLI is a local coding agent from OpenAI that runs on your computer. It provides:

- **Interactive TUI**: A terminal-based user interface for conversational coding
- **Non-interactive Mode**: Automation support via `codex exec`
- **IDE Integration**: Support for VS Code, Cursor, Windsurf
- **Multi-platform Support**: macOS, Linux, Windows

### Technology Stack

- **Rust**: Core implementation (`codex-rs/`)
- **TypeScript**: SDK and legacy CLI (`codex-cli/`, `sdk/typescript/`)
- **Ratatui**: TUI framework
- **OpenAI APIs**: Responses API and Chat Completions API

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         Codex CLI                                │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────┐  ┌─────────────┐  ┌──────────────┐  ┌───────────┐  │
│  │   TUI   │  │  Protocol   │  │     Core     │  │   Tools   │  │
│  │ (tui/)  │  │ (protocol/) │  │   (core/)    │  │  System   │  │
│  └────┬────┘  └──────┬──────┘  └──────┬───────┘  └─────┬─────┘  │
│       │              │                │                │         │
│       └──────────────┴────────────────┴────────────────┘         │
│                              │                                   │
│              ┌───────────────┴───────────────┐                   │
│              │       Context Manager          │                   │
│              │  (History, Truncation, etc.)   │                   │
│              └───────────────────────────────┘                   │
│                              │                                   │
│  ┌───────────────────────────┴───────────────────────────┐       │
│  │                    Model Client                        │       │
│  │  (OpenAI Responses API / Chat Completions / OSS)       │       │
│  └───────────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────────┘
```

### Key Crates

| Crate | Description |
|-------|-------------|
| `codex-core` | Core business logic, context management, tools orchestration |
| `codex-protocol` | Protocol definitions (SQ/EQ pattern) |
| `codex-tui` / `codex-tui2` | Terminal UI implementations |
| `codex-cli` | CLI entry point |
| `codex-exec` | Non-interactive execution engine |
| `codex-client` | HTTP client for model APIs |
| `codex-rmcp-client` | MCP client implementation |

---

## Core Components

### 1. Session Management

The `Session` struct is the central coordinator:

```rust
pub struct Codex {
    next_id: AtomicU64,
    tx_sub: Sender<Submission>,
    rx_event: Receiver<Event>,
}
```

Sessions handle:
- User input processing
- Model API communication
- Tool invocation
- Context/history management
- Rate limiting

### 2. State Management (`state/`)

```rust
pub(crate) struct SessionState {
    pub session_configuration: SessionConfiguration,
    pub history: ContextManager,        // <- Context management
    pub latest_rate_limits: Option<RateLimitSnapshot>,
}
```

---

## Context Management (Deep Dive)

The context management system is crucial for maintaining conversation history and optimizing token usage within the model's context window.

### Architecture Overview

```
┌────────────────────────────────────────────────────────────────────┐
│                       Context Management                            │
├────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────────┐    ┌──────────────────┐    ┌───────────────┐ │
│  │  ContextManager  │───▶│    Normalizer    │───▶│  Truncation   │ │
│  │  (history.rs)    │    │  (normalize.rs)  │    │   Policy      │ │
│  └──────────────────┘    └──────────────────┘    └───────────────┘ │
│           │                                               │         │
│           ▼                                               ▼         │
│  ┌──────────────────┐                         ┌───────────────────┐│
│  │ Message History  │                         │  Compact System   ││
│  │ (Persistence)    │                         │ (compact.rs)      ││
│  └──────────────────┘                         └───────────────────┘│
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

### Core Components

#### 1. ContextManager (`context_manager/history.rs`)

The `ContextManager` is the central component for managing conversation history:

```rust
pub(crate) struct ContextManager {
    /// The oldest items are at the beginning of the vector.
    items: Vec<ResponseItem>,
    token_info: Option<TokenUsageInfo>,
}
```

**Key Responsibilities:**

| Method | Purpose |
|--------|---------|
| `record_items()` | Records new conversation items with truncation policy |
| `get_history()` | Returns normalized history |
| `get_history_for_prompt()` | Returns history ready for model (without ghost snapshots) |
| `estimate_token_count()` | Estimates current context token usage |
| `remove_first_item()` | Removes oldest item when context is full |
| `replace_last_turn_images()` | Replaces images with placeholders to save tokens |

**Item Recording Flow:**

```
User/Model Input
      │
      ▼
┌─────────────────┐
│  Filter Items   │  ← Only API messages & ghost snapshots
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Process Items   │  ← Apply truncation policy
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Store Items   │  ← Append to history vector
└─────────────────┘
```

#### 2. History Normalization (`context_manager/normalize.rs`)

Ensures conversation history maintains structural integrity:

**Invariants Enforced:**

1. Every function/tool call **must have** a corresponding output
2. Every output **must have** a corresponding call
3. Orphan outputs are removed
4. Missing outputs are synthesized with "aborted" content

```rust
// Ensures call-output pairs are complete
pub(crate) fn ensure_call_outputs_present(items: &mut Vec<ResponseItem>);

// Removes outputs without corresponding calls
pub(crate) fn remove_orphan_outputs(items: &mut Vec<ResponseItem>);

// Removes paired item when one is deleted
pub(crate) fn remove_corresponding_for(items: &mut Vec<ResponseItem>, item: &ResponseItem);
```

**Supported Call Types:**

- `FunctionCall` ↔ `FunctionCallOutput`
- `CustomToolCall` ↔ `CustomToolCallOutput`
- `LocalShellCall` ↔ `FunctionCallOutput`

#### 3. Truncation Policy (`truncate.rs`)

Manages output size to prevent context overflow:

```rust
pub enum TruncationPolicy {
    Bytes(usize),   // Byte-based limit
    Tokens(usize),  // Token-based limit
}
```

**Truncation Features:**

| Feature | Description |
|---------|-------------|
| **Middle Truncation** | Preserves prefix and suffix, truncates middle |
| **UTF-8 Safe** | Always truncates at valid character boundaries |
| **Token Estimation** | Uses ~4 bytes per token heuristic |
| **Marker Insertion** | Adds `…N tokens/chars truncated…` marker |

**Truncation Example:**

```
Original:  "this is an example of a long output that should be truncated"
Truncated: "this is an…10 tokens truncated… truncated"
```

**Content-Aware Truncation:**

```rust
// For function outputs - handles both text and structured items
pub fn truncate_function_output_items_with_policy(
    items: &[FunctionCallOutputContentItem],
    policy: TruncationPolicy,
) -> Vec<FunctionCallOutputContentItem>
```

#### 4. Compaction System (`compact.rs`, `compact_remote.rs`)

When context approaches the limit, compaction summarizes the conversation:

**Compaction Strategies:**

| Strategy | Description |
|----------|-------------|
| **Local Compact** | Uses the model to generate a summary |
| **Remote Compact** | Server-side compaction (OpenAI feature) |

**Compaction Flow:**

```
Context Window Full
        │
        ▼
┌───────────────────┐
│ Check Compaction  │
│    Strategy       │
└────────┬──────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌───────┐ ┌───────────┐
│ Local │ │  Remote   │
│Compact│ │  Compact  │
└───┬───┘ └─────┬─────┘
    │           │
    ▼           ▼
┌───────────────────┐
│  Replace History  │
│  with Summary +   │
│  Recent Messages  │
└───────────────────┘
```

**Local Compaction Process:**

1. Model generates a summary using `SUMMARIZATION_PROMPT`
2. Collects user messages from history
3. Builds compacted history with:
   - Initial context (AGENTS.md, environment)
   - Recent user messages (up to 20K tokens)
   - Summary as final message

```rust
pub fn build_compacted_history(
    initial_context: Vec<ResponseItem>,
    user_messages: &[String],
    summary_text: &str,
) -> Vec<ResponseItem>
```

**Summary Prompt:**

```markdown
You are performing a CONTEXT CHECKPOINT COMPACTION. Create a handoff summary 
for another LLM that will resume the task.

Include:
- Current progress and key decisions made
- Important context, constraints, or user preferences
- What remains to be done (clear next steps)
- Any critical data, examples, or references needed to continue
```

#### 5. Message History Persistence (`message_history.rs`)

Long-term storage of conversation history in `~/.codex/history.jsonl`:

```rust
pub struct HistoryEntry {
    pub session_id: String,
    pub ts: u64,           // Unix timestamp
    pub text: String,
}
```

**Features:**

| Feature | Description |
|---------|-------------|
| **Atomic Writes** | Single `write(2)` syscall with `O_APPEND` |
| **File Locking** | Advisory locks prevent interleaved writes |
| **Size Limits** | Configurable `max_bytes` with soft cap at 80% |
| **Permission Security** | `0o600` on Unix systems |

**History Size Management:**

```rust
fn enforce_history_limit(file: &mut File, max_bytes: Option<usize>) -> Result<()>
```

When file exceeds `max_bytes`:
1. Reads all line lengths
2. Drops oldest lines until under soft cap (80% of limit)
3. Rewrites remaining content atomically

### Token Usage Tracking

```rust
pub(crate) fn update_token_info(&mut self, usage: &TokenUsage, model_context_window: Option<i64>)
pub(crate) fn get_total_token_usage(&self) -> i64
```

**Token Estimation for Reasoning:**

```rust
fn estimate_reasoning_length(encoded_len: usize) -> usize {
    encoded_len
        .saturating_mul(3)
        .checked_div(4)
        .unwrap_or(0)
        .saturating_sub(650)
}
```

### Ghost Snapshots

Special items for undo functionality that are:
- Stored in history
- Filtered out before sending to model
- Preserved during compaction

```rust
fn remove_ghost_snapshots(items: &mut Vec<ResponseItem>) {
    items.retain(|item| !matches!(item, ResponseItem::GhostSnapshot { .. }));
}
```

### Image Handling

Images in history can be replaced with placeholders to save tokens:

```rust
pub(crate) fn replace_last_turn_images(&mut self, placeholder: &str)
```

This handles:
- User message images (`ContentItem::InputImage`)
- Function output images (`FunctionCallOutputContentItem::InputImage`)

---

## Tool System

### Tool Router (`tools/router.rs`)

Routes tool calls to appropriate handlers:

```
Tool Call from Model
        │
        ▼
┌───────────────────┐
│   Tool Router     │
└────────┬──────────┘
         │
    ┌────┴────────────┬──────────────┬───────────────┐
    ▼                 ▼              ▼               ▼
┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐
│   Shell   │  │ Read File │  │Apply Patch│  │    MCP    │
│  Handler  │  │  Handler  │  │  Handler  │  │  Handler  │
└───────────┘  └───────────┘  └───────────┘  └───────────┘
```

### Built-in Tools

| Tool | Description |
|------|-------------|
| `shell` / `local_shell` | Execute shell commands |
| `read_file` | Read file contents |
| `list_dir` | List directory contents |
| `apply_patch` | Apply code patches |
| `grep_files` | Search files with patterns |
| `view_image` | Attach images to context |
| `web_search` | Web search (optional) |

### Tool Execution Context

```rust
pub struct ToolInvocation {
    pub session: Arc<Session>,
    pub turn: Arc<TurnContext>,
    pub tracker: SharedTurnDiffTracker,
    pub call_id: String,
    pub tool_name: String,
    pub payload: ToolPayload,
}
```

---

## Configuration System

### Configuration Layers

```
Priority (High → Low):
1. CLI flags (--model, --config key=value)
2. Active profile ([profiles.name])
3. config.toml root values
4. Built-in defaults
```

### Key Configuration Areas

| Area | Description |
|------|-------------|
| `model` / `model_provider` | Model selection |
| `approval_policy` | Command approval behavior |
| `sandbox_mode` | OS-level sandboxing |
| `[features]` | Feature flags |
| `[mcp_servers]` | MCP server definitions |
| `[history]` | History persistence settings |

### Context-Related Config

```toml
# Token limit for tool outputs stored in history
tool_output_token_limit = 2560

# History persistence
[history]
persistence = "save-all"  # or "none"
max_bytes = 1048576       # 1MB limit

# Ghost snapshot settings
[ghost_snapshot]
ignore_large_untracked_files = 10485760  # 10MB
ignore_large_untracked_dirs = 200        # 200 files
```

---

## Communication Protocol

Uses a **Submission Queue / Event Queue** pattern:

### Submission Types (User → Agent)

| Op | Description |
|----|-------------|
| `UserInput` | User message |
| `UserTurn` | Full turn with context |
| `Interrupt` | Abort current task |
| `ExecApproval` | Approve command execution |
| `PatchApproval` | Approve code patch |

### Event Types (Agent → User)

| Event | Description |
|-------|-------------|
| `SessionConfigured` | Session setup complete |
| `TurnStarted` / `TurnCompleted` | Turn lifecycle |
| `ItemStarted` / `ItemCompleted` | Item streaming |
| `ContextCompacted` | Compaction occurred |
| `TokenCount` | Token usage update |
| `Error` | Error notification |

---

## MCP Integration

Model Context Protocol allows connecting external tools and resources:

```toml
[mcp_servers.example]
command = "npx"
args = ["-y", "mcp-server"]
env = { "API_KEY" = "value" }
startup_timeout_sec = 20
tool_timeout_sec = 30
```

### MCP Tool Flow

```
Model requests MCP tool
         │
         ▼
┌─────────────────────┐
│ MCP Connection Mgr  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   MCP Server        │
│ (stdio or HTTP)     │
└──────────┬──────────┘
           │
           ▼
    Tool Result
         │
         ▼
   Added to Context
```

---

## Summary

The Codex CLI context management system provides:

1. **Efficient History Tracking** - Vector-based storage with oldest-first ordering
2. **Structural Integrity** - Automatic normalization of call/output pairs
3. **Size Management** - Flexible truncation policies (bytes/tokens)
4. **Graceful Degradation** - Compaction when approaching context limits
5. **Persistence** - Cross-session history with atomic writes
6. **Token Awareness** - Continuous tracking and estimation

This design enables long coding sessions while maintaining model performance through intelligent context window management.
