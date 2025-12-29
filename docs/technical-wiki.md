# 技术 Wiki：Codex 项目概览（重点：Context 管理）

本文面向需要阅读/扩展 Codex 工程实现的开发者，目标是回答两个问题：

- **这个项目由哪些组件组成，它们如何协作？**
- **“上下文（context）”在 Codex 中到底是什么，如何被构建、截断、压缩与持久化？**

> 注：本文基于仓库当前实现撰写。涉及代码位置时，会给出对应文件路径，便于追踪。

## 术语速览

- **Session / Conversation**：一次会话（一个 `conversation_id`），包含多个 turn，Rust core 会维护该会话的可变状态与历史。
- **Thread**：在 TypeScript SDK 里对“会话”的抽象（`Thread.id` 对应后端线程/会话 id），一次 thread 可以包含多个 turn。
- **Turn**：一次“用户输入 → 模型响应（可能包含工具调用）→ 完成”的闭环。一个 turn 内部可能会经历多次“向模型发请求 / 执行工具 / 再向模型发请求”。
- **Item**：事件/历史条目。Rust 侧用于对模型发送 history 的核心类型是 `codex_protocol::models::ResponseItem`（消息、工具调用、工具输出、reasoning、compaction 等）。
- **Context（本文语境）**：**准备发送给模型的输入集合**，主要由：
  - 初始上下文（环境、项目指令、开发者指令等）
  - 会话历史（用户消息、assistant 消息、工具调用与输出、reasoning、compaction 结果等）
  - 本 turn 的新输入（用户消息、注入的 skills、pending 输入等）
  共同组成。

## 项目架构概览（从外到内）

一个典型的端到端链路可以理解为：

```
用户 / IDE / SDK
   |
   v
Codex CLI（JS/TS 包装与分发）
   |
   v
codex-rs（Rust 核心：会话、工具、上下文、与模型通讯）
   |
   +--> 工具执行（shell / apply_patch / read_file / grep_files / MCP tools / ...）
   |
   +--> 模型提供方（Responses API / Chat Completions / 远程 compact endpoint）
```

关键目录（高层）：

- `codex-cli/`：Node 侧包装、发布与容器脚本。
- `codex-rs/`：核心实现（会话、上下文、工具路由、TUI、exec server 等）。
- `sdk/typescript/`：TypeScript SDK（封装 thread/turn 与事件流）。
- `shell-tool-mcp/`：一个 MCP 相关的工具项目（便于扩展工具生态）。

本文重点聚焦 `codex-rs/core/`，因为上下文管理的核心逻辑在这里。

## Context 管理：整体设计目标

Codex 的上下文管理需要同时满足几个工程目标：

- **可回放**：将对模型发出的 input 与关键事件记录到 rollout/history，便于调试与复现。
- **可控体积**：工具输出（尤其是 shell、grep、MCP 返回）可能非常大，必须截断以避免污染上下文与超出 context window。
- **可恢复一致性**：工具调用与工具输出必须成对出现；流式中断/取消时要补齐或剔除不一致条目，避免后续 turn 进入异常状态。
- **可长期对话**：当 token usage 接近阈值时，通过 compaction（压缩）把历史转为更短的摘要，继续对话。
- **尽量利用缓存**：在触发 context window 超限时优先裁剪“最旧”的 history，尽量保留前缀稳定性（利于前缀缓存与减少重复 token）。

下面按数据结构与数据流拆开解释。

---

## 1) 历史的“权威来源”：ContextManager（会话内存历史）

会话内存中的历史由 `ContextManager` 维护：

- 位置：`codex-rs/core/src/context_manager/history.rs`
- 持有数据：
  - `items: Vec<ResponseItem>`：按时间从旧到新排列
  - `token_info: Option<TokenUsageInfo>`：从 API usage 叠加/维护的 token 使用信息

### 1.1 记录什么、不记录什么

`record_items` 在将条目写入 `items` 前会做过滤：

- **记录**：
  - 对模型可见的 API 消息（user/assistant message、reasoning、工具调用、工具输出等）
  - `GhostSnapshot`（用于 `/undo` 等能力的内部快照）
- **不记录**：
  - 非 API 的杂项条目（例如某些内部 `Other` 等）
  - system role 的消息（避免系统层消息重复进入历史）

这意味着：**UI/telemetry 事件流与“对模型发送的历史”并不是同一个集合**；对模型输入会更克制。

### 1.2 规范化：保证 call/output 成对

为了保证后续 turn 的一致性，`ContextManager` 在导出 history 时会进行 normalize：

- 位置：`codex-rs/core/src/context_manager/normalize.rs`
- 主要不变量：
  1. 每个 `FunctionCall` / `CustomToolCall` / `LocalShellCall` 都应有对应的 output
  2. 每个 output 都应有对应的 call

对应策略：

- **缺 output**：插入一个合成 output（内容为 `"aborted"`）紧跟在 call 后面
- **孤儿 output**：剔除，必要时记录错误/告警

这一步非常关键：当流式响应中断、用户取消、或工具异常导致“call 有了但 output 没来得及写入”时，下一轮构建 prompt 才不会崩。

### 1.3 对模型发送的版本：get_history_for_prompt

`ContextManager` 提供两个导出接口：

- `get_history()`：返回 normalize 后的完整副本
- `get_history_for_prompt()`：在 `get_history()` 基础上 **移除 `GhostSnapshot`**（避免将内部快照发给模型）

> 结果：`GhostSnapshot` 仍留在会话历史里（支持 `/undo`），但对模型不可见。

---

## 2) 工具输出截断：避免“大输出毒化上下文”

### 2.1 截断策略来源：TruncationPolicy + 配置覆盖

工具输出截断的核心在：

- `codex-rs/core/src/truncate.rs`

`TruncationPolicy` 支持两种模式：

- **Bytes**：按字节估算
- **Tokens**：按 token 估算（实现仍用字节启发式估算，不做真实 tokenizer）

关键配置项：

- `tool_output_token_limit`（见 `docs/config.md` 与 `codex-rs/core/src/config/mod.rs`）：**强制给工具输出一个 token 预算上限**，用于防止超大输出进入上下文。

`TruncationPolicy::new(config, family_policy)` 会用 `tool_output_token_limit` 覆盖模型族默认值：

- family 级别默认在 `core/src/models_manager/model_family.rs`（例如默认 `Bytes(10_000)`）
- 用户可在 `config.toml` 中覆盖 token limit

### 2.2 截断发生在哪里

截断在 `ContextManager::process_item` 里对写入历史的条目进行处理：

- `FunctionCallOutput`：截断 `output.content`，并对 `output.content_items` 做全局预算裁剪
- `CustomToolCallOutput`：截断 `output` 文本
- 其他条目一般原样保留

这保证了：即使工具真实输出非常大，**写进 history 的版本也是受控的**，后续 turn 不会无限膨胀。

### 2.3 截断输出的格式特征

`truncate.rs` 的策略是“保留前后片段 + 中间 marker”：

- marker 形如：`…{N} tokens truncated…` 或 `…{N} chars truncated…`
- 对于部分输出还会附带 `Total output lines: ...`（取决于调用路径/格式化方式）

工程意义：

- 模型依然能看到“输出的头尾”用于诊断
- 同时能感知中间丢失了多少量级的信息，避免误判“输出只有这么点”

---

## 3) Token 使用统计：来自 API + 本地估算（reasoning 特殊处理）

### 3.1 API usage（权威但不总完整）

当模型返回 `Completed` 事件时，Rust 侧会更新 `TokenUsageInfo`：

- 位置：`core/src/context_manager/history.rs`（`update_token_info`）
- `SessionState` 通过 `update_token_info_from_usage` 挂接（`core/src/state/session.rs`）

### 3.2 本地估算（兜底）

在某些场景 API usage 可能不包含完整信息，或需要在 compaction 后重新估算“当前 context 大小”。此时会使用字节→token 的粗略估算：

- `approx_token_count` / `approx_tokens_from_byte_count`：`core/src/truncate.rs`
- `ContextManager::estimate_token_count`：对当前 items 做序列化估算，并把 base instructions 也算进去

### 3.3 reasoning 的估算规则（避免误触发 auto-compact）

`ResponseItem::Reasoning` 的 `encrypted_content` 会被特殊估算，并且 **只计入“最后一条 user message 之前的 reasoning”**：

这样做的直觉：

- 最后一轮生成中的 reasoning（在最后 user 之后）常常与“当前正在处理的 turn”绑定
- 将其纳入历史 token 统计会更容易误触发 auto-compact，甚至形成震荡

---

## 4) 初始上下文：Environment Context + 项目指令/技能注入

### 4.1 Environment Context（运行环境提示）

Codex 会把“运行环境信息”编码为一个 user message（XML）注入到历史里：

- 结构定义：`codex-rs/core/src/environment_context.rs`
- 内容包括：`cwd`、`approval_policy`、`sandbox_mode`、`network_access`、`writable_roots`、`shell`

这类信息的目的不是让模型“聊天”，而是：

- 明确当前工作目录与权限边界（能不能写、能不能联网）
- 让模型在提出工具调用时更贴合真实约束

### 4.2 Skills 注入（可选）

当启用 `Feature::Skills` 时，会在用户输入后额外注入一些 skill items（相当于可控的“项目局部知识/提示”）。

这部分属于 context 的一部分，但它与 history 的关系更像“当次 turn 的附加输入”，需要注意：

- Skills 的注入会影响 prompt 体积
- 在 compaction 测试中经常会把技能/项目指令前缀过滤掉，以避免快照不稳定

---

## 5) Compaction（压缩）：手动 / 自动 / 远程 三种路径

当对话变长时，历史会逼近模型的 context window。Codex 提供 compaction 机制把历史压缩成更短的“可继续对话”的上下文。

### 5.1 自动 compaction 的触发条件

触发位置：`codex-rs/core/src/codex.rs` 的 `run_task`。

核心逻辑：

- 计算 `auto_compact_limit`：
  - 优先使用 `config.model_auto_compact_token_limit`
  - 否则用模型族 `context_window * 0.9`（90%）作为默认阈值（见 `core/src/models_manager/model_family.rs`）
- 如果 `sess.get_total_token_usage() >= auto_compact_limit`，就先执行一次 auto-compact
- 在 turn 执行过程中，如果需要 follow-up 且 token 仍超阈值，会再次触发（但有“compaction 把 token 拉低后应避免无限循环”的约束）

### 5.2 本地 compaction（local summary）

实现：`codex-rs/core/src/compact.rs`

#### 5.2.1 如何生成 summary

- 读取会话当前 history
- 在 history 末尾追加一条 user message，其内容是 compact prompt
  - 默认 prompt：`core/templates/compact/prompt.md`
  - 可通过 `config.compact_prompt` 覆盖
- 发送给模型，等模型返回最后一条 assistant message 作为 summary 的主体

#### 5.2.2 如何替换历史

生成 summary 后，并不会简单地“把 summary 作为 assistant 消息追加”，而是构造一份更适合长期对话的新 history：

- `initial_context = sess.build_initial_context(...)`（环境/指令/等）
- 收集 user messages（过滤掉 summary 类前缀消息）：
  - `collect_user_messages(...)`
- 选取最近的 user messages（有 token 上限，超长会被截断）
- 追加一条 **user role** 的 summary message：`SUMMARY_PREFIX + "\n" + summary_suffix`
- 最后把 `GhostSnapshot` 追加回去（保证 `/undo` 可用）

最终 `sess.replace_history(new_history)`，并 `sess.recompute_token_usage(...)`。

> 为什么 summary 放在 user role？这是一个实现选择：它能让摘要更像“用户给出的事实陈述/需求约束”，在后续 turn 更稳定地被模型遵循，同时避免把“旧 assistant 说过什么”当成强指令重复叠加。

#### 5.2.3 Context window 超限时的裁剪策略（非常关键）

如果在 compaction 请求本身就触发 `ContextWindowExceeded`：

- 会从 history **最开头**开始丢弃条目（`remove_first_item`）
- 这样尽量保留前缀稳定性（利于缓存），也尽量保留近期消息
- 丢弃的数量会通过后台事件提示：`Trimmed N older conversation item(s) ...`

### 5.3 远程 compaction（remote compact endpoint）

实现：`codex-rs/core/src/compact_remote.rs`

启用条件：

- provider 是 OpenAI（`provider.is_openai()`）
- feature 开启：`Feature::RemoteCompaction`

行为特征：

- 不走“注入 summarization prompt + streaming”，而是调用一个 **unary** 的 compact API：
  - 客户端入口：`core/src/client.rs` 的 `compact_conversation_history`
  - 目标 endpoint：`/v1/responses/compact`
  - 返回值：新的 `Vec<ResponseItem>`（直接作为 replacement history）
- 同样会把旧 history 中的 `GhostSnapshot` 合并回去，保证 `/undo` 可用
- 会将 replacement history 记录到 rollout：`RolloutItem::Compacted { replacement_history: Some(...) }`

工程上的好处：

- compaction 质量与形态可以由服务端统一演进
- 本地无需维护“如何构造 summary 的提示词工程”细节

### 5.4 手动 compaction

用户显式触发的 compact（例如命令/按钮）本质上复用同一套逻辑，但会额外发出 task start、warning 等事件，便于 UI 呈现。

---

## 6) 会话外持久化：history.jsonl（用户消息日志）

除了“对模型发送的上下文历史（ContextManager）”，Codex 还有一个面向用户的历史记录文件：

- 实现：`codex-rs/core/src/message_history.rs`
- 文件：`~/.codex/history.jsonl`
- 格式：JSON Lines（每行一个 JSON object），并且通过文件锁与单次 write 来避免并发写入交错

配置项（见 `docs/config.md` 的 `history.*`）：

- `history.persistence = "save-all" | "none"`
- `history.max_bytes`：超限后会裁剪最旧行，并压到软阈值（约 80%）

重要区别：

- **ContextManager**：为了“对模型可见输入”服务，强调体积控制与一致性
- **history.jsonl**：为了“用户侧可追溯”服务，强调追加写与可查询

---

## 7) 常见问题与排查建议（工程视角）

- **为什么模型突然“忘了之前的 assistant 回复”？**
  - 本地 compaction 会构造新历史：保留 user messages + summary（user role），并清除旧 assistant 消息（这是设计行为）。
- **为什么工具输出看起来被截断了？**
  - 检查 `tool_output_token_limit`，以及截断 marker（`tokens truncated` / `chars truncated`）。
  - 这是为了防止上下文膨胀与污染后续推理。
- **为什么会出现 “Trimmed N older conversation item(s) ...” 的提示？**
  - compaction 请求本身触发 context window 超限时，会从最旧 history 开始丢弃以让 prompt 变短。
- **为什么 auto-compact 有时会在“下一次用户输入”前后触发？**
  - auto-compact 的触发点在 `run_task` 的开头，以及 turn follow-up 的循环中，会依据 `sess.get_total_token_usage()` 判断是否超阈值。
- **远程 compaction 为什么没生效？**
  - 确认 provider 为 OpenAI 且启用了 `features.remote_compaction`。

---

## 参考实现入口（建议阅读顺序）

- **对模型发送的历史（ContextManager）**
  - `codex-rs/core/src/context_manager/history.rs`
  - `codex-rs/core/src/context_manager/normalize.rs`
- **截断与 token 估算**
  - `codex-rs/core/src/truncate.rs`
  - `docs/config.md`（`tool_output_token_limit`）
- **自动 compaction 触发点**
  - `codex-rs/core/src/codex.rs`（`run_task` 中的 auto-compact 判断）
  - `codex-rs/core/src/models_manager/model_family.rs`（默认阈值为 90% context window）
- **本地 compaction**
  - `codex-rs/core/src/compact.rs`
  - `codex-rs/core/templates/compact/prompt.md`
  - `codex-rs/core/templates/compact/summary_prefix.md`
- **远程 compaction**
  - `codex-rs/core/src/compact_remote.rs`
  - `codex-rs/core/src/client.rs`（`compact_conversation_history`）
- **用户侧持久化历史**
  - `codex-rs/core/src/message_history.rs`

