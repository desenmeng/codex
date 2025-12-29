# Codex CLI Technical Wiki

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture Overview](#architecture-overview)
3. [Context Management](#context-management)
   - [Overview](#context-management-overview)
   - [ContextManager](#contextmanager)
   - [History Management](#history-management)
   - [Normalization](#normalization)
   - [Truncation](#truncation)
   - [Token Management](#token-management)
   - [Environment Context](#environment-context)
   - [Conversation Management](#conversation-management)
   - [Context Flow](#context-flow)

---

## Project Overview

Codex CLI is a coding agent from OpenAI that runs locally on your computer. It provides an intelligent coding assistant that can understand codebases, execute commands, and help with software development tasks.

### Key Features

- **Local Execution**: Runs entirely on your machine without sending code to external servers (except for model API calls)
- **Multi-Model Support**: Works with various LLM providers (OpenAI, Anthropic, etc.)
- **Tool Integration**: Supports shell commands, file operations, MCP (Model Context Protocol) servers, and more
- **Sandboxing**: Provides secure execution environments with configurable access policies
- **Context Management**: Sophisticated system for managing conversation history and context windows

### Technology Stack

- **Language**: Rust (primary), TypeScript/JavaScript (CLI wrapper)
- **Architecture**: Async/await with Tokio runtime
- **UI**: Terminal UI (TUI) using ratatui
- **Protocol**: Custom protocol for communication between components

---

## Architecture Overview

### Core Components

1. **Codex Core** (`codex-rs/core`): Main business logic and orchestration
2. **App Server** (`codex-rs/app-server`): Server component for IDE integration
3. **TUI** (`codex-rs/tui`, `codex-rs/tui2`): Terminal user interface
4. **CLI** (`codex-cli`): Node.js wrapper for distribution
5. **Protocol** (`codex-rs/protocol`): Shared protocol definitions

### Key Architectural Patterns

- **Event-Driven**: Uses channels for async communication between components
- **Session-Based**: Each conversation is a session with its own state
- **Turn-Based**: Operations are organized into "turns" (user input → agent response)
- **Task-Based**: Complex operations are broken down into tasks (regular, review, compact)

---

## Context Management

### Context Management Overview

Context management is one of the most critical subsystems in Codex. It handles:

- **Conversation History**: Maintaining a chronological record of all messages, tool calls, and responses
- **Context Window Management**: Ensuring the conversation fits within model token limits
- **History Normalization**: Ensuring consistency and correctness of the conversation structure
- **Truncation**: Intelligently truncating large outputs to fit within token budgets
- **Token Tracking**: Monitoring and estimating token usage throughout the conversation

The context management system ensures that the AI model receives a coherent, properly formatted conversation history that fits within its context window while preserving important information.

### ContextManager

**Location**: `codex-rs/core/src/context_manager/history.rs`

The `ContextManager` is the central component responsible for maintaining conversation history.

#### Structure

```rust
pub struct ContextManager {
    /// The oldest items are at the beginning of the vector.
    items: Vec<ResponseItem>,
    token_info: Option<TokenUsageInfo>,
}
```

#### Key Responsibilities

1. **Recording Items**: Adds new conversation items (messages, tool calls, outputs) to history
2. **History Retrieval**: Provides normalized history for prompt construction
3. **Token Estimation**: Estimates token usage for the current history
4. **Truncation**: Applies truncation policies to large outputs
5. **Normalization**: Ensures conversation invariants are maintained

#### Core Methods

##### Recording Items

```rust
pub fn record_items<I>(&mut self, items: I, policy: TruncationPolicy)
where
    I: IntoIterator,
    I::Item: std::ops::Deref<Target = ResponseItem>,
```

Records new items into the history. Each item is processed according to the truncation policy before being added. Only API messages (user/assistant messages, tool calls, outputs) are recorded; system messages and other non-API items are filtered out.

##### History Retrieval

```rust
pub fn get_history(&mut self) -> Vec<ResponseItem>
pub fn get_history_for_prompt(&mut self) -> Vec<ResponseItem>
```

- `get_history()`: Returns the full normalized history
- `get_history_for_prompt()`: Returns history with ghost snapshots removed (used when sending to the model)

Both methods trigger normalization to ensure conversation invariants.

##### Token Estimation

```rust
pub fn estimate_token_count(&self, turn_context: &TurnContext) -> Option<i64>
```

Provides a coarse estimate of token usage using byte-based heuristics. This is used for planning and monitoring, not for exact token counting (which comes from the API response).

##### Item Removal

```rust
pub fn remove_first_item(&mut self)
```

Removes the oldest item from history (used when context window is full). Also removes corresponding call/output pairs to maintain invariants.

### History Management

#### ResponseItem Types

The history consists of `ResponseItem` enum variants:

- **Message**: User or assistant text messages
- **FunctionCall**: Tool/function invocation request
- **FunctionCallOutput**: Result of a function call
- **CustomToolCall**: Custom tool invocation
- **CustomToolCallOutput**: Custom tool result
- **LocalShellCall**: Shell command execution
- **Reasoning**: Model reasoning content (encrypted)
- **Compaction**: Compressed conversation summary
- **GhostSnapshot**: Internal state snapshots (not sent to model)
- **WebSearchCall**: Web search operations
- **Other**: Fallback for unknown items

#### Ordering

Items are stored chronologically with the oldest items at the beginning of the vector. This ordering is critical for:
- Proper conversation flow
- Context window truncation (oldest items removed first)
- Maintaining call/output pair relationships

#### Filtering

Only "API messages" are recorded in history:
- User and assistant messages (excluding system messages)
- Tool/function calls and their outputs
- Reasoning content
- Compaction items

Ghost snapshots and other internal items are filtered out when preparing history for the model.

### Normalization

**Location**: `codex-rs/core/src/context_manager/normalize.rs`

Normalization ensures conversation invariants are maintained:

#### Invariants

1. **Every call has a corresponding output**: All function/tool calls must have a matching output entry
2. **Every output has a corresponding call**: All outputs must have a matching call entry

#### Normalization Process

The `normalize_history()` method enforces these invariants:

1. **Ensure Call Outputs Present** (`ensure_call_outputs_present`):
   - Scans for function/tool calls without outputs
   - Inserts synthetic "aborted" outputs for missing pairs
   - Maintains proper ordering (output immediately after call)

2. **Remove Orphan Outputs** (`remove_orphan_outputs`):
   - Identifies outputs without corresponding calls
   - Removes orphaned outputs to maintain consistency

3. **Remove Corresponding Items** (`remove_corresponding_for`):
   - When removing an item, also removes its pair
   - Used during context window truncation

#### Why Normalization Matters

- **Model Expectations**: LLMs expect call/output pairs in sequence
- **Error Recovery**: Handles cases where operations are interrupted
- **Consistency**: Ensures the conversation structure is always valid
- **Debugging**: Makes it easier to identify and fix issues

### Truncation

**Location**: `codex-rs/core/src/truncate.rs`

Truncation prevents context window overflow by intelligently reducing content size.

#### TruncationPolicy

```rust
pub enum TruncationPolicy {
    Bytes(usize),
    Tokens(usize),
}
```

Policies can be specified in bytes or tokens, with automatic conversion between the two using heuristics (approximately 4 bytes per token).

#### Truncation Strategies

1. **Text Truncation** (`truncate_text`):
   - Preserves prefix and suffix
   - Truncates middle content
   - Maintains UTF-8 boundaries
   - Adds truncation markers

2. **Function Output Truncation** (`truncate_function_output_items_with_policy`):
   - Handles structured outputs (text, images, etc.)
   - Applies policy per content item
   - Preserves structure while reducing size

3. **Formatted Truncation** (`formatted_truncate_text`):
   - For formatted content (code, JSON, etc.)
   - Preserves formatting structure
   - Truncates at logical boundaries when possible

#### When Truncation Occurs

- **During Recording**: Items are truncated when added to history (based on model family defaults)
- **Before Sending**: Final check before sending to model API
- **Tool Outputs**: Large tool outputs are truncated to fit within budgets

#### Truncation Budgets

Budgets are determined by:
- Model family defaults (bytes or tokens)
- User configuration (`tool_output_token_limit`)
- Context window remaining space
- Policy multipliers (e.g., 1.2x for serialization overhead)

### Token Management

#### TokenUsageInfo

Tracks token usage throughout the conversation:

```rust
pub struct TokenUsageInfo {
    pub last_token_usage: TokenUsage,
    pub model_context_window: Option<i64>,
    // ... other fields
}
```

#### Token Tracking Methods

1. **Update from API Response** (`update_token_info`):
   - Updates with actual token counts from model API
   - Tracks input/output tokens separately
   - Maintains cumulative totals

2. **Estimation** (`estimate_token_count`):
   - Uses byte-based heuristics
   - Accounts for base instructions
   - Includes reasoning content estimates

3. **Total Usage** (`get_total_token_usage`):
   - Combines API-reported tokens
   - Adds estimated reasoning tokens
   - Provides total for context window management

#### Reasoning Token Estimation

Reasoning content is encrypted and stored separately. Token estimation uses:
- Encoded content length
- Decoding factor (3/4 ratio)
- Fixed overhead subtraction (~650 tokens)

This provides a reasonable estimate without decrypting content.

#### Context Window Management

When approaching context limits:
1. Estimate current usage
2. Compare against model context window
3. Remove oldest items if needed (`remove_first_item`)
4. Re-normalize after removal
5. Re-estimate and repeat if necessary

### Environment Context

**Location**: `codex-rs/core/src/environment_context.rs`

Environment context captures the execution environment state.

#### EnvironmentContext Structure

```rust
pub struct EnvironmentContext {
    pub cwd: Option<PathBuf>,
    pub approval_policy: Option<AskForApproval>,
    pub sandbox_mode: Option<SandboxMode>,
    pub network_access: Option<NetworkAccess>,
    pub writable_roots: Option<Vec<AbsolutePathBuf>>,
    pub shell: Shell,
}
```

#### Purpose

- **State Tracking**: Records changes in working directory, sandbox settings, etc.
- **Model Awareness**: Informs the model about execution environment
- **Change Detection**: Identifies when environment changes between turns
- **Serialization**: Converts to XML for inclusion in prompts

#### Environment Context Flow

1. **Initial Context**: Created from session configuration
2. **Turn Comparison**: Compared between turns to detect changes
3. **Change Serialization**: Only changed fields are serialized
4. **Prompt Inclusion**: Added as a user message in XML format

#### XML Format

```xml
<environment_context>
  <cwd>/path/to/workspace</cwd>
  <approval_policy>on-request</approval_policy>
  <sandbox_mode>workspace-write</sandbox_mode>
  <network_access>restricted</network_access>
  <writable_roots>
    <root>/workspace</root>
  </writable_roots>
  <shell>bash</shell>
</environment_context>
```

### Conversation Management

**Location**: `codex-rs/core/src/conversation_manager.rs`

The `ConversationManager` orchestrates multiple conversations and their lifecycles.

#### Responsibilities

1. **Conversation Creation**: Spawns new conversations with proper initialization
2. **Conversation Storage**: Maintains in-memory map of active conversations
3. **Conversation Resumption**: Restores conversations from saved state
4. **Conversation Forking**: Creates new conversations from existing ones

#### Conversation Lifecycle

1. **Creation** (`new_conversation`):
   - Creates new `Codex` instance
   - Initializes session configuration
   - Returns `NewConversation` with first event

2. **Resumption** (`resume_conversation_with_history`):
   - Loads history from rollout files
   - Recreates conversation state
   - Continues from saved point

3. **Forking** (`fork_conversation`):
   - Takes history up to nth user message
   - Creates new conversation with prefix
   - Allows branching from any point

#### Initial History

```rust
pub enum InitialHistory {
    New,
    Forked(Vec<RolloutItem>),
}
```

- **New**: Fresh conversation with no history
- **Forked**: Conversation starting from existing history

#### Rollout Items

Conversations are persisted as "rollout" files containing:
- Response items (messages, calls, outputs)
- Session configuration
- Metadata

This enables:
- Conversation resumption
- History inspection
- Forking and branching

### Context Flow

#### High-Level Flow

1. **User Input** → Parsed into `UserInput`
2. **Turn Creation** → New `TurnContext` created
3. **History Retrieval** → `ContextManager.get_history_for_prompt()`
4. **Prompt Construction** → History + instructions + environment context
5. **Model API Call** → Sends prompt, receives response
6. **Response Processing** → Parses tool calls, outputs, etc.
7. **History Update** → Records new items with truncation
8. **Token Update** → Updates token usage from API response
9. **Normalization** → Ensures invariants before next turn

#### Session State Integration

**Location**: `codex-rs/core/src/state/session.rs`

The `SessionState` wraps `ContextManager` and provides session-scoped access:

```rust
pub struct SessionState {
    pub session_configuration: SessionConfiguration,
    pub history: ContextManager,
    pub latest_rate_limits: Option<RateLimitSnapshot>,
}
```

#### Turn Context

**Location**: `codex-rs/core/src/codex.rs`

Each turn has a `TurnContext` containing:
- Current working directory
- Sandbox policy
- Approval policy
- Model configuration
- Submission ID

This context is used for:
- Environment context generation
- Token estimation
- Tool execution
- History normalization

#### Prompt Construction

When building prompts for the model:

1. **Base Instructions**: Model-specific system instructions
2. **Initial Context**: Environment context (if changed)
3. **History**: Normalized conversation history
4. **Current Turn**: User input and any new context

The prompt is constructed to:
- Fit within context window
- Maintain conversation coherence
- Include necessary environment information
- Preserve important historical context

#### Context Window Management

When context approaches limits:

1. **Estimate Usage**: Calculate current token usage
2. **Check Limits**: Compare against model context window
3. **Remove Oldest**: Remove oldest items if needed
4. **Normalize**: Ensure invariants after removal
5. **Re-estimate**: Check if more removal is needed
6. **Compaction** (optional): Compress old history into summaries

#### Compaction

For very long conversations, compaction can:
- Summarize old conversation turns
- Preserve key information
- Reduce token usage significantly
- Maintain conversation coherence

Compaction creates `Compaction` response items that replace multiple older items.

---

## Best Practices

### For Developers

1. **Always Normalize**: Call `get_history()` or `get_history_for_prompt()` before using history
2. **Respect Ordering**: Maintain chronological order when manipulating history
3. **Handle Pairs**: Always consider call/output pairs together
4. **Token Awareness**: Be mindful of token limits when adding content
5. **Truncation Policies**: Use appropriate truncation policies for different content types

### For Context Management

1. **Incremental Updates**: Add items incrementally rather than replacing entire history
2. **Normalization Timing**: Normalize before critical operations (sending to model, saving)
3. **Token Tracking**: Update token info from API responses, estimate for planning
4. **Error Recovery**: Handle missing outputs gracefully with normalization
5. **Performance**: Normalization is O(n²) in worst case; optimize for common paths

---

## Related Documentation

- [Configuration](./config.md): Configuration options affecting context management
- [Getting Started](./getting-started.md): User-facing documentation
- [Advanced Topics](./advanced.md): Advanced usage patterns
- [Sandbox Documentation](./sandbox.md): Sandbox policies and environment context

---

## Implementation Details

### Key Files

- `codex-rs/core/src/context_manager/history.rs`: Main context manager implementation
- `codex-rs/core/src/context_manager/normalize.rs`: Normalization logic
- `codex-rs/core/src/truncate.rs`: Truncation utilities
- `codex-rs/core/src/environment_context.rs`: Environment context handling
- `codex-rs/core/src/conversation_manager.rs`: Conversation lifecycle management
- `codex-rs/core/src/state/session.rs`: Session state wrapper
- `codex-rs/core/src/codex.rs`: Main orchestration and turn handling

### Testing

Context management is thoroughly tested:
- Unit tests in `history_tests.rs`
- Integration tests in `core/tests/suite/`
- Snapshot tests for TUI rendering

### Performance Considerations

- History is stored in-memory as `Vec<ResponseItem>`
- Normalization runs on-demand (lazy)
- Token estimation uses fast byte-based heuristics
- Truncation preserves important content (prefix/suffix)

---

*Last updated: Based on current codebase structure*
