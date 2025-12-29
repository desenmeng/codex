# Codex Technical Wiki

## Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Core Components](#core-components)
- [Context Management (Deep Dive)](#context-management-deep-dive)
- [Session and Turn Lifecycle](#session-and-turn-lifecycle)
- [Tool System](#tool-system)
- [Model Integration](#model-integration)
- [Configuration and Features](#configuration-and-features)
- [Development Guidelines](#development-guidelines)

---

## Project Overview

**Codex CLI** is an AI coding agent from OpenAI that runs locally on your computer. It provides an interactive terminal user interface (TUI) and non-interactive automation mode for software development tasks.

### Key Features

- **Interactive TUI**: Full-featured terminal interface powered by [ratatui](https://ratatui.rs/)
- **Non-interactive Mode**: Automation via `codex exec` for CI/CD integration
- **Multi-language Support**: Works with any programming language and codebase
- **Sandboxed Execution**: Safe command execution with configurable policies
- **Model Context Protocol (MCP)**: Extensible tool system via MCP servers
- **Session Persistence**: Resume conversations and maintain context across sessions
- **TypeScript SDK**: Programmatic access for building automations

### Repository Structure

```
codex/
├── codex-rs/              # Rust implementation (core logic)
│   ├── core/              # Business logic and agent runtime
│   ├── protocol/          # Protocol definitions and types
│   ├── tui/               # Terminal UI (ratatui-based)
│   ├── cli/               # Command-line interface
│   └── [other crates]     # Supporting utilities
├── sdk/
│   └── typescript/        # TypeScript SDK for automation
├── shell-tool-mcp/        # MCP server for shell tools
├── docs/                  # User documentation
└── scripts/               # Build and utility scripts
```

---

## Architecture

### High-Level Architecture

Codex follows a modular architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────┐
│                    Frontend Layer                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │  TUI (v1/v2) │  │     CLI      │  │  TypeScript  │ │
│  │   (ratatui)  │  │   Interface  │  │     SDK      │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                 Core Business Logic                     │
│  ┌──────────────────────────────────────────────────┐  │
│  │            Session Management                    │  │
│  │  • Session State                                 │  │
│  │  • Turn Context                                  │  │
│  │  • Context Manager (History & Truncation)       │  │
│  └──────────────────────────────────────────────────┘  │
│                                                         │
│  ┌──────────────────────────────────────────────────┐  │
│  │            Tool Orchestration                    │  │
│  │  • Tool Registry                                 │  │
│  │  • Tool Router                                   │  │
│  │  • Parallel Execution                            │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                 Integration Layer                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐ │
│  │  Model   │  │   MCP    │  │  Shell   │  │  File  │ │
│  │ Providers│  │ Servers  │  │ Sandbox  │  │ System │ │
│  └──────────┘  └──────────┘  └──────────┘  └────────┘ │
└─────────────────────────────────────────────────────────┘
```

### Key Design Principles

1. **Async-First**: Built on Tokio runtime for concurrent operations
2. **Type Safety**: Leverages Rust's type system for correctness
3. **Modular Tools**: Tools are self-contained and composable
4. **Stateful Sessions**: Maintains conversation history and context
5. **Sandboxed Execution**: Security through isolation (Seatbelt/Landlock/WSandbox)

---

## Core Components

### Session (`codex-rs/core/src/codex.rs`)

The `Session` struct represents a conversation with the model. It:

- Manages conversation state and history
- Coordinates turn execution
- Handles user interrupts
- Maintains configuration and features

```rust
pub(crate) struct Session {
    conversation_id: ConversationId,
    tx_event: Sender<Event>,
    state: Mutex<SessionState>,
    features: Features,
    active_turn: Mutex<Option<ActiveTurn>>,
    services: SessionServices,
    next_internal_sub_id: AtomicU64,
}
```

### TurnContext (`codex-rs/core/src/codex.rs`)

Represents the context for a single turn in the conversation:

```rust
pub(crate) struct TurnContext {
    pub(crate) sub_id: String,
    pub(crate) client: ModelClient,
    pub(crate) cwd: PathBuf,
    pub(crate) developer_instructions: Option<String>,
    pub(crate) base_instructions: Option<String>,
    pub(crate) approval_policy: AskForApproval,
    pub(crate) sandbox_policy: SandboxPolicy,
    pub(crate) tools_config: ToolsConfig,
    pub(crate) truncation_policy: TruncationPolicy,
    // ... other fields
}
```

### SessionState (`codex-rs/core/src/state/session.rs`)

Mutable session-wide state:

```rust
pub(crate) struct SessionState {
    pub(crate) session_configuration: SessionConfiguration,
    pub(crate) history: ContextManager,
    pub(crate) latest_rate_limits: Option<RateLimitSnapshot>,
}
```

---

## Context Management (Deep Dive)

Context management is one of the most critical aspects of Codex's architecture. It handles conversation history, token budgets, truncation, and context window optimization.

### Overview

The context management system ensures that:
1. **Conversation history is preserved** across turns
2. **Token limits are respected** to avoid exceeding model context windows
3. **Important information is retained** while less critical data is truncated
4. **History integrity is maintained** (e.g., tool calls match outputs)
5. **Memory is efficiently managed** for long-running sessions

### Core Components

#### 1. ContextManager (`codex-rs/core/src/context_manager/history.rs`)

The `ContextManager` is the central component for managing conversation history:

```rust
pub(crate) struct ContextManager {
    /// Conversation items ordered from oldest to newest
    items: Vec<ResponseItem>,
    /// Token usage information
    token_info: Option<TokenUsageInfo>,
}
```

**Key Responsibilities:**

- **History Recording**: Store conversation items (messages, tool calls, outputs)
- **Normalization**: Ensure history consistency (calls match outputs)
- **Truncation**: Apply truncation policies to stay within token budgets
- **Token Estimation**: Estimate token usage for planning
- **History Retrieval**: Provide clean history for model prompts

#### 2. ResponseItem Types

The conversation consists of various item types:

```rust
pub enum ResponseItem {
    Message { role: String, content: Vec<ContentItem> },
    FunctionCall { call_id: String, name: String, arguments: String },
    FunctionCallOutput { call_id: String, output: FunctionCallOutputPayload },
    CustomToolCall { call_id: String, tool_name: String, input: String },
    CustomToolCallOutput { call_id: String, output: String },
    LocalShellCall { call_id: Option<String>, params: ShellToolCallParams },
    Reasoning { encrypted_content: Option<String> },
    Compaction { encrypted_content: String },
    GhostSnapshot { snapshot: GhostSnapshotData },
    WebSearchCall { call_id: String, query: String },
    Other,
}
```

### History Recording and Management

#### Recording Items

When items are received from the model or generated by tool executions:

```rust
pub(crate) fn record_items<I>(&mut self, items: I, policy: TruncationPolicy)
where
    I: IntoIterator,
    I::Item: std::ops::Deref<Target = ResponseItem>,
{
    for item in items {
        let item_ref = item.deref();
        
        // Only record API messages and ghost snapshots
        let is_ghost_snapshot = matches!(item_ref, ResponseItem::GhostSnapshot { .. });
        if !is_api_message(item_ref) && !is_ghost_snapshot {
            continue;
        }

        // Apply truncation policy before storing
        let processed = self.process_item(item_ref, policy);
        self.items.push(processed);
    }
}
```

**API Messages**: All non-system messages including:
- User/assistant messages
- Tool calls and outputs
- Reasoning blocks
- Shell commands
- Web search calls

#### History Normalization

The context manager enforces critical invariants:

**Invariant 1**: Every tool call has a corresponding output

```rust
// From normalize.rs
pub(crate) fn ensure_call_outputs_present(items: &mut Vec<ResponseItem>) {
    let mut missing_outputs_to_insert: Vec<(usize, ResponseItem)> = Vec::new();

    for (idx, item) in items.iter().enumerate() {
        match item {
            ResponseItem::FunctionCall { call_id, .. } => {
                let has_output = items.iter().any(|i| match i {
                    ResponseItem::FunctionCallOutput { call_id: existing, .. } 
                        => existing == call_id,
                    _ => false,
                });

                if !has_output {
                    // Insert synthetic "aborted" output
                    missing_outputs_to_insert.push((idx, 
                        ResponseItem::FunctionCallOutput {
                            call_id: call_id.clone(),
                            output: FunctionCallOutputPayload {
                                content: "aborted".to_string(),
                                ..Default::default()
                            },
                        }
                    ));
                }
            }
            // Similar handling for CustomToolCall and LocalShellCall
            _ => {}
        }
    }

    // Insert in reverse order to avoid index shifting
    for (idx, output_item) in missing_outputs_to_insert.into_iter().rev() {
        items.insert(idx + 1, output_item);
    }
}
```

**Invariant 2**: Every output has a corresponding call

```rust
pub(crate) fn remove_orphan_outputs(items: &mut Vec<ResponseItem>) {
    // Collect all call IDs
    let function_call_ids: HashSet<String> = items
        .iter()
        .filter_map(|i| match i {
            ResponseItem::FunctionCall { call_id, .. } => Some(call_id.clone()),
            _ => None,
        })
        .collect();

    // Remove outputs without matching calls
    items.retain(|item| match item {
        ResponseItem::FunctionCallOutput { call_id, .. } => {
            function_call_ids.contains(call_id)
        }
        _ => true,
    });
}
```

### Truncation System

Truncation is essential for managing long conversations within model context limits.

#### TruncationPolicy

```rust
#[derive(Debug, Clone, Copy)]
pub enum TruncationPolicy {
    Bytes(usize),   // Truncate based on byte count
    Tokens(usize),  // Truncate based on estimated tokens
}

impl TruncationPolicy {
    pub fn token_budget(&self) -> usize {
        match self {
            TruncationPolicy::Bytes(bytes) => 
                approx_tokens_from_byte_count(*bytes),
            TruncationPolicy::Tokens(tokens) => *tokens,
        }
    }

    pub fn byte_budget(&self) -> usize {
        match self {
            TruncationPolicy::Bytes(bytes) => *bytes,
            TruncationPolicy::Tokens(tokens) => 
                approx_bytes_for_tokens(*tokens),
        }
    }

    pub fn mul(self, multiplier: f64) -> Self {
        match self {
            TruncationPolicy::Bytes(bytes) => 
                TruncationPolicy::Bytes((bytes as f64 * multiplier).ceil() as usize),
            TruncationPolicy::Tokens(tokens) => 
                TruncationPolicy::Tokens((tokens as f64 * multiplier).ceil() as usize),
        }
    }
}
```

#### Item Processing and Truncation

When recording items, truncation is applied:

```rust
fn process_item(&self, item: &ResponseItem, policy: TruncationPolicy) -> ResponseItem {
    // Add 20% buffer for JSON serialization overhead
    let policy_with_serialization_budget = policy.mul(1.2);
    
    match item {
        ResponseItem::FunctionCallOutput { call_id, output } => {
            // Truncate text content
            let truncated = truncate_text(
                output.content.as_str(), 
                policy_with_serialization_budget
            );
            
            // Truncate structured content items
            let truncated_items = output.content_items.as_ref().map(|items| {
                truncate_function_output_items_with_policy(
                    items,
                    policy_with_serialization_budget,
                )
            });
            
            ResponseItem::FunctionCallOutput {
                call_id: call_id.clone(),
                output: FunctionCallOutputPayload {
                    content: truncated,
                    content_items: truncated_items,
                    success: output.success,
                },
            }
        }
        ResponseItem::CustomToolCallOutput { call_id, output } => {
            let truncated = truncate_text(output, policy_with_serialization_budget);
            ResponseItem::CustomToolCallOutput {
                call_id: call_id.clone(),
                output: truncated,
            }
        }
        // Other items are stored as-is
        _ => item.clone(),
    }
}
```

#### Text Truncation Algorithm

The truncation algorithm preserves both prefix and suffix:

```rust
pub(crate) fn truncate_text(content: &str, policy: TruncationPolicy) -> String {
    let byte_budget = policy.byte_budget();
    
    if content.len() <= byte_budget {
        return content.to_string();
    }

    // Reserve space for truncation notice
    let notice = "\n... [output truncated] ...\n";
    let available = byte_budget.saturating_sub(notice.len());
    
    // Split budget: 60% prefix, 40% suffix
    let prefix_budget = (available as f64 * 0.6) as usize;
    let suffix_budget = available - prefix_budget;

    // Take prefix and suffix on UTF-8 boundaries
    let prefix = take_bytes_at_char_boundary(content, prefix_budget);
    let suffix_start = content.len().saturating_sub(suffix_budget);
    let suffix = &content[find_char_boundary(content, suffix_start)..];

    format!("{}{}{}", prefix, notice, suffix)
}
```

### Token Estimation

Accurate token estimation helps manage context windows:

```rust
pub(crate) fn estimate_token_count(&self, turn_context: &TurnContext) -> Option<i64> {
    let model_family = turn_context.client.get_model_family();
    
    // Base instructions tokens
    let base_tokens = i64::try_from(
        approx_token_count(model_family.base_instructions.as_str())
    ).unwrap_or(i64::MAX);

    // Sum tokens from all history items
    let items_tokens = self.items.iter().fold(0i64, |acc, item| {
        acc + match item {
            ResponseItem::GhostSnapshot { .. } => 0,
            ResponseItem::Reasoning { encrypted_content: Some(content), .. } |
            ResponseItem::Compaction { encrypted_content: content } => 
                estimate_reasoning_length(content.len()) as i64,
            item => {
                let serialized = serde_json::to_string(item).unwrap_or_default();
                i64::try_from(approx_token_count(&serialized)).unwrap_or(i64::MAX)
            }
        }
    });

    Some(base_tokens.saturating_add(items_tokens))
}

// Heuristic: ~4 bytes per token on average
const APPROX_BYTES_PER_TOKEN: usize = 4;

pub fn approx_token_count(text: &str) -> usize {
    text.len() / APPROX_BYTES_PER_TOKEN
}

pub fn approx_tokens_from_byte_count(bytes: usize) -> i64 {
    (bytes / APPROX_BYTES_PER_TOKEN) as i64
}
```

### History Management Operations

#### Retrieving History

```rust
pub(crate) fn get_history(&mut self) -> Vec<ResponseItem> {
    // Normalize first to ensure invariants
    self.normalize_history();
    self.contents()
}

pub(crate) fn get_history_for_prompt(&mut self) -> Vec<ResponseItem> {
    let mut history = self.get_history();
    // Remove ghost snapshots (internal-only items)
    Self::remove_ghost_snapshots(&mut history);
    history
}
```

#### Removing Items

```rust
pub(crate) fn remove_first_item(&mut self) {
    if !self.items.is_empty() {
        // Remove oldest item (items are ordered oldest → newest)
        let removed = self.items.remove(0);
        
        // Remove corresponding call/output to maintain invariants
        normalize::remove_corresponding_for(&mut self.items, &removed);
    }
}
```

#### Replacing History

```rust
pub(crate) fn replace(&mut self, items: Vec<ResponseItem>) {
    self.items = items;
}
```

#### Image Placeholder Replacement

For memory efficiency, images can be replaced with placeholders:

```rust
pub(crate) fn replace_last_turn_images(&mut self, placeholder: &str) {
    let Some(last_item) = self.items.last_mut() else {
        return;
    };

    match last_item {
        ResponseItem::Message { role, content, .. } if role == "user" => {
            for item in content.iter_mut() {
                if matches!(item, ContentItem::InputImage { .. }) {
                    *item = ContentItem::InputText {
                        text: placeholder.to_string(),
                    };
                }
            }
        }
        ResponseItem::FunctionCallOutput { output, .. } => {
            if let Some(content_items) = output.content_items.as_mut() {
                for item in content_items.iter_mut() {
                    if matches!(item, FunctionCallOutputContentItem::InputImage { .. }) {
                        *item = FunctionCallOutputContentItem::InputText {
                            text: placeholder.to_string(),
                        };
                    }
                }
            }
        }
        _ => {}
    }
}
```

### Token Usage Tracking

The context manager tracks token usage across turns:

```rust
pub(crate) fn update_token_info(
    &mut self,
    usage: &TokenUsage,
    model_context_window: Option<i64>,
) {
    self.token_info = TokenUsageInfo::new_or_append(
        &self.token_info,
        &Some(usage.clone()),
        model_context_window,
    );
}

pub(crate) fn get_total_token_usage(&self) -> i64 {
    self.token_info
        .as_ref()
        .map(|info| info.last_token_usage.total_tokens)
        .unwrap_or(0)
        .saturating_add(self.get_non_last_reasoning_items_tokens() as i64)
}

fn get_non_last_reasoning_items_tokens(&self) -> usize {
    // Find last user message
    let Some(last_user_index) = self
        .items
        .iter()
        .rposition(|item| matches!(item, ResponseItem::Message { role, .. } if role == "user"))
    else {
        return 0;
    };

    // Sum reasoning tokens before last user message
    let total_reasoning_bytes = self
        .items
        .iter()
        .take(last_user_index)
        .filter_map(|item| {
            if let ResponseItem::Reasoning {
                encrypted_content: Some(content),
                ..
            } = item {
                Some(content.len())
            } else {
                None
            }
        })
        .map(estimate_reasoning_length)
        .fold(0usize, usize::saturating_add);

    approx_tokens_from_byte_count(total_reasoning_bytes) as usize
}
```

### Special Item Types

#### Ghost Snapshots

Ghost snapshots are internal-only items for state tracking:

```rust
ResponseItem::GhostSnapshot { snapshot: GhostSnapshotData }
```

They are:
- Recorded in history
- **Not** sent to the model
- Used for undo/redo operations
- Filtered out in `get_history_for_prompt()`

#### Reasoning Blocks

Reasoning blocks contain encrypted model reasoning:

```rust
ResponseItem::Reasoning { 
    encrypted_content: Option<String> 
}
```

Token estimation for reasoning uses a special heuristic:

```rust
fn estimate_reasoning_length(encoded_len: usize) -> usize {
    // Reasoning is base64-encoded; decode and account for structure
    encoded_len
        .saturating_mul(3)
        .checked_div(4)
        .unwrap_or(0)
        .saturating_sub(650)
}
```

#### Compaction

Compaction items represent summarized/compressed history:

```rust
ResponseItem::Compaction { 
    encrypted_content: String 
}
```

Used when history needs to be condensed to fit context windows.

### Context Management Flow

```
┌─────────────────────────────────────────────────────────┐
│                    Turn Execution                       │
└───────────────────┬─────────────────────────────────────┘
                    │
                    ↓
┌─────────────────────────────────────────────────────────┐
│            Record User Input                            │
│  • Create Message item                                  │
│  • Apply truncation policy                              │
│  • Add to ContextManager                                │
└───────────────────┬─────────────────────────────────────┘
                    │
                    ↓
┌─────────────────────────────────────────────────────────┐
│       Prepare History for Model                         │
│  • Get history (normalized)                             │
│  • Remove ghost snapshots                               │
│  • Estimate token usage                                 │
│  • Check context window limits                          │
└───────────────────┬─────────────────────────────────────┘
                    │
                    ↓
┌─────────────────────────────────────────────────────────┐
│           Send to Model                                 │
│  • Include base instructions                            │
│  • Include history                                      │
│  • Include user instructions                            │
└───────────────────┬─────────────────────────────────────┘
                    │
                    ↓
┌─────────────────────────────────────────────────────────┐
│        Record Model Response                            │
│  • Record assistant messages                            │
│  • Record tool calls                                    │
│  • Record reasoning blocks                              │
│  • Apply truncation                                     │
└───────────────────┬─────────────────────────────────────┘
                    │
                    ↓
┌─────────────────────────────────────────────────────────┐
│          Execute Tool Calls                             │
│  • Run tools in parallel                                │
│  • Collect outputs                                      │
└───────────────────┬─────────────────────────────────────┘
                    │
                    ↓
┌─────────────────────────────────────────────────────────┐
│         Record Tool Outputs                             │
│  • Apply truncation policy                              │
│  • Match to corresponding calls                         │
│  • Add to ContextManager                                │
└───────────────────┬─────────────────────────────────────┘
                    │
                    ↓
┌─────────────────────────────────────────────────────────┐
│          Normalize History                              │
│  • Ensure calls have outputs                            │
│  • Remove orphan outputs                                │
│  • Maintain invariants                                  │
└───────────────────┬─────────────────────────────────────┘
                    │
                    ↓
┌─────────────────────────────────────────────────────────┐
│          Update Token Info                              │
│  • Record usage from model response                     │
│  • Update running totals                                │
└─────────────────────────────────────────────────────────┘
```

### Configuration Options

Context management can be configured via `config.toml`:

```toml
# Truncation policy for tool outputs
tool_output_token_limit = 8000

# Model context window override
# (usually auto-detected from model)
# model_context_window = 128000
```

Per-model families, default truncation policies are defined in the code:

```rust
pub struct ModelFamily {
    pub truncation_policy: TruncationPolicy,
    pub context_window: i64,
    pub base_instructions: String,
    // ...
}
```

### Best Practices

1. **Always normalize history** before sending to model
2. **Apply truncation early** to avoid memory issues
3. **Preserve call/output pairs** for consistency
4. **Estimate tokens conservatively** to avoid overruns
5. **Monitor token usage** to detect context issues
6. **Use compaction** for very long sessions
7. **Replace images with placeholders** after first turn

---

## Session and Turn Lifecycle

### Session Lifecycle

```
┌─────────────┐
│   Create    │
│   Session   │
└──────┬──────┘
       │
       ↓
┌─────────────┐
│ Initialize  │
│   State     │
└──────┬──────┘
       │
       ↓
┌─────────────┐
│  Configure  │
│   Session   │
└──────┬──────┘
       │
       ↓
       ╔═════════════════════════════╗
       ║     Turn Loop               ║
       ║  ┌──────────────────────┐   ║
       ║  │   User Input         │   ║
       ║  └──────┬───────────────┘   ║
       ║         ↓                    ║
       ║  ┌──────────────────────┐   ║
       ║  │   Execute Turn       │   ║
       ║  └──────┬───────────────┘   ║
       ║         ↓                    ║
       ║  ┌──────────────────────┐   ║
       ║  │   Update History     │   ║
       ║  └──────┬───────────────┘   ║
       ║         │                    ║
       ║         └────────────────────╣
       ╚═════════════════════════════╝
       │
       ↓
┌─────────────┐
│   Persist   │
│   Session   │
└──────┬──────┘
       │
       ↓
┌─────────────┐
│     End     │
└─────────────┘
```

### Turn Lifecycle

Each turn follows this flow:

1. **Turn Start**
   - Create `TurnContext`
   - Load current configuration
   - Prepare tool registry

2. **Prompt Construction**
   - Get normalized history
   - Add base instructions
   - Add user message
   - Estimate tokens

3. **Model Invocation**
   - Send request to model API
   - Stream response events
   - Parse tool calls

4. **Tool Execution**
   - Dispatch tool calls (parallel)
   - Execute with sandboxing
   - Collect outputs

5. **History Recording**
   - Record all items
   - Apply truncation
   - Normalize history

6. **Turn Completion**
   - Update token usage
   - Emit completion event
   - Update UI state

---

## Tool System

### Tool Architecture

Tools are the primary mechanism for the model to interact with the environment.

#### Tool Types

1. **Function Tools**: Structured function calls with JSON schema
2. **Custom Tools**: Legacy tool format
3. **Local Shell**: Direct shell command execution
4. **MCP Tools**: External tools via Model Context Protocol

#### Tool Registry

```rust
pub struct ToolRegistry {
    specs: Vec<ToolSpec>,
}

pub struct ToolSpec {
    pub name: String,
    pub description: String,
    pub parameters: JsonSchema,
}
```

#### Tool Execution Flow

```
User Input → Model → Tool Calls → Router → Handlers → Outputs → Model
```

#### ToolInvocation Context

```rust
pub struct ToolInvocation {
    pub session: Arc<Session>,
    pub turn: Arc<TurnContext>,
    pub tracker: SharedTurnDiffTracker,
    pub call_id: String,
    pub tool_name: String,
    pub payload: ToolPayload,
}

pub enum ToolPayload {
    Function { arguments: String },
    Custom { input: String },
    LocalShell { params: ShellToolCallParams },
    Mcp { server: String, tool: String, raw_arguments: String },
}
```

#### Tool Output

```rust
pub enum ToolOutput {
    Function {
        content: String,
        content_items: Option<Vec<FunctionCallOutputContentItem>>,
        success: Option<bool>,
    },
    Mcp {
        result: Result<CallToolResult, String>,
    },
}
```

### Built-in Tools

- **read_file**: Read file contents
- **write_file**: Write/modify files
- **list_dir**: List directory contents
- **grep_files**: Search in files
- **apply_patch**: Apply diffs/patches
- **shell**: Execute shell commands
- **view_image**: Process image inputs
- **plan**: Structured planning tool
- **unified_exec**: PTY-based command execution

---

## Model Integration

### Model Providers

Codex supports multiple model providers:

- **OpenAI**: Default provider
- **Azure OpenAI**: Enterprise deployments
- **OpenRouter**: Multi-model proxy
- **Ollama**: Local models
- **LMStudio**: Local model server
- **Custom**: Any OpenAI-compatible API

### Model Families

Model families define default behaviors:

```rust
pub struct ModelFamily {
    pub name: &'static str,
    pub truncation_policy: TruncationPolicy,
    pub context_window: i64,
    pub base_instructions: String,
    pub supports_reasoning: bool,
}
```

### Wire Protocols

Two main protocols:

1. **Chat Completions API**: Standard chat interface
2. **Responses API**: Structured response streaming

---

## Configuration and Features

### Feature Flags

Experimental and optional features:

```toml
[features]
unified_exec = false
apply_patch_freeform = false
view_image_tool = true
web_search_request = false
enable_experimental_windows_sandbox = false
tui2 = false
skills = false
```

### Sandbox Policies

- **Never**: No sandboxing
- **Ask**: Prompt before execution
- **Always**: Automatic sandboxing

### Approval Policies

- **Never**: Auto-approve all actions
- **Ask**: Prompt for dangerous commands
- **Always**: Prompt for everything

---

## Development Guidelines

### Rust Conventions

- Crate names prefixed with `codex-`
- Inline format! arguments when possible
- Use method references over closures
- Prefer deep equality assertions in tests
- Use `pretty_assertions::assert_eq` for test diffs

### Testing

- **Unit Tests**: In-module `#[cfg(test)]` blocks
- **Integration Tests**: `tests/` directory
- **Snapshot Tests**: Via `cargo-insta` for UI/output validation
- **Test Utilities**: `core_test_support` crate

### Code Formatting

```bash
# Format code (automatic, no approval needed)
just fmt

# Fix linting issues (ask before running on full workspace)
just fix -p <project>

# Run tests
cargo test -p <project>

# Accept snapshot changes
cargo insta accept -p <project>
```

### TUI Style Conventions

- Use ratatui's `Stylize` trait
- Prefer `.into()` for simple conversions
- Avoid hardcoded `.white()`
- Chain style helpers for readability
- Use `textwrap::wrap` for text wrapping

### Commit Guidelines

- Clear, concise messages focusing on "why"
- Follow repository conventions
- Use `gh` CLI for PR creation
- Include test changes in commits

---

## Additional Resources

- [Getting Started Guide](./getting-started.md)
- [Configuration Reference](./config.md)
- [Sandbox & Approvals](./sandbox.md)
- [Exec Policy](./execpolicy.md)
- [TypeScript SDK](../sdk/typescript/README.md)
- [Contributing Guide](./contributing.md)

---

## Summary

Codex is a sophisticated AI coding agent with a robust architecture focused on:

1. **Context Management**: Intelligent history tracking, truncation, and token optimization
2. **Tool System**: Extensible tool framework with MCP integration
3. **Session Management**: Stateful conversations with persistence
4. **Sandboxed Execution**: Safe command execution with configurable policies
5. **Multi-Model Support**: Works with various AI model providers

The context management system is particularly critical, ensuring that conversations remain coherent and within token limits while preserving important information. Through careful normalization, truncation, and token tracking, Codex can handle long-running sessions efficiently.
