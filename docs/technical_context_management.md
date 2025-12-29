# Technical Wiki: Context Management

This document details the context management system in the Codex project, which is responsible for maintaining the state of the conversation, the environment, and the interaction history with the LLM.

## Overview

Context management is critical for ensuring the LLM has the necessary information to perform tasks effectively while adhering to constraints (token limits, sandbox policies, etc.). The system is built around several core structures that manage the lifecycle of a "turn" (a single user-assistant interaction cycle) and the persistent session state.

## Core Structures

### 1. `TurnContext`
**Location:** `codex-rs/core/src/codex.rs`

`TurnContext` is the central struct that holds all the configuration and state required for a single turn of the conversation. It is immutable for the duration of the turn but is recreated or updated between turns.

Key components include:
*   **Identity**: `sub_id` (submission ID) tracks the specific request.
*   **Environment**: `cwd` (Current Working Directory) serves as the root for path resolution.
*   **Instructions**:
    *   `base_instructions`: Core system prompts.
    *   `developer_instructions`: Project-specific guidelines (e.g., from `AGENTS.md`).
    *   `user_instructions`: User-defined preferences.
*   **Policies**:
    *   `approval_policy`: Determines when to ask the user for permission.
    *   `sandbox_policy`: Controls file system and network access.
    *   `shell_environment_policy`: Manages environment variables for shell execution.
    *   `truncation_policy`: Handles output truncation to save tokens.
*   **Tools**: `tools_config` and `tool_call_gate` manage available tools and their execution state.

### 2. `EnvironmentContext`
**Location:** `codex-rs/core/src/environment_context.rs`

`EnvironmentContext` is a snapshot of the environment state that is serialized into XML and injected into the conversation history. This allows the model to "see" the current state of the system.

*   **Serialization**: It serializes to an XML block like:
    ```xml
    <environment_context>
      <cwd>/path/to/repo</cwd>
      <approval_policy>on-request</approval_policy>
      <sandbox_mode>workspace-write</sandbox_mode>
      <shell>bash</shell>
      ...
    </environment_context>
    ```
*   **Diffing**: The system can compute diffs between `TurnContext`s to update the `EnvironmentContext` efficiently.

### 3. `ContextManager`
**Location:** `codex-rs/core/src/context_manager/history.rs`

The `ContextManager` maintains the transcript of the conversation. It is responsible for:

*   **History Storage**: Stores a vector of `ResponseItem`s (messages, tool calls, tool outputs).
*   **Normalization**: Ensures the history is valid (e.g., every tool call has a corresponding output, no orphan outputs).
*   **Token Estimation**: Estimates token usage for the current history to manage context window limits.
*   **Truncation**: Applies truncation policies to tool outputs (e.g., long file reads or shell outputs) to prevent context overflow.

## Context Lifecycle

1.  **Session Initialization**: A `Session` is created with a `SessionConfiguration`. This initializes the `ContextManager`.
2.  **Turn Start**: When a user sends a request, a `TurnContext` is constructed based on the current session configuration and the request parameters.
3.  **Environment Injection**: An `EnvironmentContext` is generated from the `TurnContext` and added to the message history if the environment has changed (e.g., CWD change).
4.  **Execution**: The model generates tool calls. The `TurnContext` provides the policies (sandbox, approval) used during tool execution.
5.  **History Update**: Tool outputs are recorded in the `ContextManager`. The manager normalizes the history and estimates token usage.
6.  **Compaction (Optional)**: If the context window is exceeded, the `compact.rs` logic triggers to summarize older parts of the conversation, replacing them with a summary message to free up tokens.

## Advanced Features

### Compaction (`compact.rs`)
When the conversation history exceeds the model's context window, the system can trigger an auto-compaction task.
*   **Process**: It sends the conversation history to an LLM to generate a summary.
*   **Replacement**: The detailed history is replaced by a summary message, preserving the most recent turns and the "ghost snapshots" (informational context).

### Token Management
The system aggressively manages tokens by:
*   Truncating tool outputs (e.g., `grep` results, file reads) via `TruncationPolicy`.
*   Estimating usage using byte-based heuristics (`approx_token_count`) to avoid expensive tokenizer calls on every change.
