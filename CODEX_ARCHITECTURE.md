# Codex Architecture (Codebase Analysis)

> **Analysis Date**: 2025-12-27
> **Repository**: OpenAI Codex
> **Primary Language**: Rust
> **Build System**: Cargo workspace with multiple crates

---

## 1. Conceptual Model: How the Agent Works

### 1.1 Agentic Loop

Codex implements a **turn-based agentic loop** where the agent alternates between receiving model responses and executing tool calls until the task is complete. The core loop follows this pattern:

```
User Input → Model Turn → Tool Execution → Model Turn → ... → Completion
```

**Key Implementation Files**:
- `codex-rs/core/src/codex.rs:2205-2347` - `run_task()` function
- `codex-rs/core/src/codex.rs:2365-2469` - `run_turn()` function
- `codex-rs/core/src/codex.rs:2504-2700+` - `try_run_turn()` function

**Loop Logic** (`codex-rs/core/src/codex.rs:2262-2344`):

1. **Task Start**: Receive user input, check if auto-compaction is needed
2. **Turn Execution**: Send prompt to model, stream response
3. **Tool Detection**: If model requests tool calls, execute them
4. **Follow-up Decision**: If `needs_follow_up` is true, loop continues; otherwise task completes
5. **Error Handling**: Retry on transient errors with exponential backoff

```rust
// Simplified loop structure from codex.rs:2262
loop {
    let pending_input = sess.get_pending_input().await;
    let turn_input = sess.clone_history().await.get_history_for_prompt();

    match run_turn(sess, turn_context, turn_diff_tracker, turn_input, cancellation_token).await {
        Ok(turn_output) => {
            if !turn_output.needs_follow_up {
                break;  // Task complete
            }
            continue;  // More work to do
        }
        Err(e) => { /* handle errors */ }
    }
}
```

**Termination Conditions**:
- Model returns only text output (no tool calls) → `needs_follow_up = false`
- User interrupts via `CancellationToken`
- Unrecoverable error (quota exceeded, invalid request, etc.)
- Maximum retry count exceeded

### 1.2 Memory

Codex implements **three layers of memory**:

#### 1.2.1 Short-term Memory (Conversation Context)

**Location**: `codex-rs/core/src/context_manager.rs`

The `ContextManager` maintains the current conversation as a vector of `ResponseItem`:

```rust
// codex-rs/core/src/context_manager.rs
pub struct ContextManager {
    history: Vec<ResponseItem>,
}
```

- Updated after each model response and tool output
- Passed to model on each turn via `get_history_for_prompt()`
- Supports truncation policies (bytes-based or token-based)

#### 1.2.2 Session Persistence (Rollout)

**Location**: `codex-rs/core/src/rollout/recorder.rs`

Sessions are persisted as **JSONL files** in `~/.codex/sessions/YYYY/MM/DD/`:

```rust
// codex-rs/core/src/rollout/recorder.rs:46-50
pub struct RolloutRecorder {
    tx: Sender<RolloutCmd>,
    pub(crate) rollout_path: PathBuf,
}
```

**File Format**: Each line is a `RolloutLine` containing:
- `timestamp`: ISO 8601 timestamp
- `item`: `RolloutItem` (SessionMeta, ResponseItem, Compacted, TurnContext, EventMsg)

**Resume Capability**: Sessions can be resumed from rollout files (`RolloutRecorderParams::Resume`).

#### 1.2.3 Context Compaction (Summarization)

**Location**: `codex-rs/core/src/compact.rs`

When token usage exceeds `auto_compact_token_limit`, the conversation is summarized:

```rust
// codex-rs/core/src/compact.rs:31
pub const SUMMARIZATION_PROMPT: &str = include_str!("../templates/compact/prompt.md");
```

**Compaction Prompt** (`codex-rs/core/templates/compact/prompt.md`):
```markdown
You are performing a CONTEXT CHECKPOINT COMPACTION. Create a handoff summary for another LLM that will resume the task.

Include:
- Current progress and key decisions made
- Important context, constraints, or user preferences
- What remains to be done (clear next steps)
- Any critical data, examples, or references needed to continue
```

The summary replaces the conversation history, preserving user messages up to a token limit.

#### 1.2.4 Message History (Cross-session)

**Location**: `codex-rs/core/src/message_history.rs`

Stores messages across sessions for history lookup functionality:
- Append: `append_entry(text, conversation_id, config)`
- Lookup: `lookup(log_id, offset, config)`

### 1.3 Tools / Actions

Codex provides a **pluggable tool system** with three types of tools:

#### 1.3.1 Tool Types

| Type | Description | Example |
|------|-------------|---------|
| **Function** | JSON-schema parameterized tools | `shell`, `shell_command` |
| **LocalShell** | Direct shell execution | Built-in shell tool |
| **Freeform** | Free-text tools | `apply_patch` |
| **MCP** | External tools via MCP protocol | Any MCP server tool |

**Tool Registry** (`codex-rs/core/src/tools/registry.rs`):

```rust
pub struct ToolRegistry {
    handlers: HashMap<String, Box<dyn ToolHandler>>,
}

#[async_trait]
pub trait ToolHandler: Send + Sync {
    fn kind(&self) -> ToolKind;
    fn matches_kind(&self, payload: &ToolPayload) -> bool;
    async fn is_mutating(&self, invocation: &ToolInvocation) -> bool;
    async fn handle(&self, invocation: ToolInvocation) -> Result<ToolOutput, FunctionCallError>;
}
```

#### 1.3.2 Built-in Tools

| Tool | Handler | File |
|------|---------|------|
| `shell` | `ShellHandler` | `codex-rs/core/src/tools/handlers/shell.rs` |
| `shell_command` | `ShellCommandHandler` | `codex-rs/core/src/tools/handlers/shell.rs` |
| `apply_patch` | `ApplyPatchHandler` | `codex-rs/core/src/tools/handlers/apply_patch.rs` |
| `plan` | `PlanHandler` | `codex-rs/core/src/tools/handlers/plan.rs` |

**Tool Specs** (`codex-rs/core/src/tools/spec.rs:134-210`):

```rust
fn create_exec_command_tool() -> ToolSpec {
    // Properties: cmd, workdir, shell, login, yield_time_ms, max_output_tokens, sandbox_permissions, justification
}
```

#### 1.3.3 MCP Integration

**Location**: `codex-rs/core/src/mcp/mod.rs`

External tools are connected via the **Model Context Protocol**:

```rust
// codex-rs/core/src/mcp/mod.rs:17-18
const MCP_TOOL_NAME_PREFIX: &str = "mcp";
const MCP_TOOL_NAME_DELIMITER: &str = "__";
```

Tool naming: `mcp__server_name__tool_name`

The `McpConnectionManager` manages connections to MCP servers configured in `config.toml`.

#### 1.3.4 Tool Execution Flow

```
Model Response → ToolRouter.build_tool_call() → ToolRouter.dispatch_tool_call()
    → ToolRegistry.dispatch() → ToolHandler.handle() → ToolOutput
```

**Tool Router** (`codex-rs/core/src/tools/router.rs:59-127`):

```rust
pub async fn dispatch_tool_call(
    &self,
    session: Arc<Session>,
    turn: Arc<TurnContext>,
    tracker: SharedTurnDiffTracker,
    call: ToolCall,
) -> Result<ResponseInputItem, FunctionCallError>
```

### 1.4 Subagents / Delegation

Codex **does not implement multi-agent delegation** within the Rust core.

However, the codebase supports:

1. **Tasks**: Different task types run on the same session (`codex-rs/core/src/tasks/mod.rs`)
   - `RegularTask`: Normal chat turns
   - `CompactTask`: Context compaction
   - `ReviewTask`: Code review mode
   - `UndoTask`: Undo last changes
   - `GhostSnapshotTask`: Background git snapshots
   - `UserShellCommandTask`: User-initiated shell commands

2. **Review Mode**: A separate "child thread" for code review (`codex-rs/core/src/tasks/review.rs`)

**Task Trait** (`codex-rs/core/src/tasks/mod.rs:74-103`):

```rust
#[async_trait]
pub(crate) trait SessionTask: Send + Sync + 'static {
    fn kind(&self) -> TaskKind;
    async fn run(
        self: Arc<Self>,
        session: Arc<SessionTaskContext>,
        ctx: Arc<TurnContext>,
        input: Vec<UserInput>,
        cancellation_token: CancellationToken,
    ) -> Option<String>;
    async fn abort(&self, session: Arc<SessionTaskContext>, ctx: Arc<TurnContext>);
}
```

### 1.5 Prompt Construction & Context Management

#### 1.5.1 Prompt Structure

Prompts are assembled in the `Prompt` struct (`codex-rs/core/src/client_common.rs:27-44`):

```rust
pub struct Prompt {
    pub input: Vec<ResponseItem>,           // Conversation context
    pub(crate) tools: Vec<ToolSpec>,        // Available tools
    pub(crate) parallel_tool_calls: bool,   // Whether parallel calls allowed
    pub base_instructions_override: Option<String>,
    pub output_schema: Option<Value>,       // JSON schema for structured output
}
```

#### 1.5.2 Instruction Layers

1. **Base Instructions** (System Prompt):
   - Default: `codex-rs/core/prompt.md` (12KB)
   - Model-specific overrides:
     - `gpt_5_codex_prompt.md`
     - `gpt_5_1_prompt.md`
     - `gpt_5_2_prompt.md`
     - `gpt-5.1-codex-max_prompt.md`
     - `gpt-5.2-codex_prompt.md`

2. **Developer Instructions**: Injected as a separate system message (`codex-rs/core/src/codex.rs:1272-1274`)

3. **User Instructions** (from AGENTS.md): Project-specific instructions (`codex-rs/core/src/codex.rs:1275-1282`)

4. **Environment Context**: Working directory, approval policy, sandbox policy, shell info (`codex-rs/core/src/codex.rs:1284-1289`)

**Initial Context Assembly** (`codex-rs/core/src/codex.rs:1269-1291`):

```rust
pub(crate) fn build_initial_context(&self, turn_context: &TurnContext) -> Vec<ResponseItem> {
    let mut items = Vec::new();
    // 1. Developer instructions
    // 2. User instructions (AGENTS.md)
    // 3. Environment context (cwd, approval policy, sandbox, shell)
    items
}
```

#### 1.5.3 Prompt Templates

| Template | Location | Purpose |
|----------|----------|---------|
| Main System Prompt | `codex-rs/core/prompt.md` | Base agent instructions |
| Compaction Prompt | `codex-rs/core/templates/compact/prompt.md` | Context summarization |
| Summary Prefix | `codex-rs/core/templates/compact/summary_prefix.md` | Prefixes compacted summaries |
| Review Exit Success | `codex-rs/core/templates/review/exit_success.xml` | Review completion message |
| Review Exit Interrupted | `codex-rs/core/templates/review/exit_interrupted.xml` | Review interruption message |

#### 1.5.4 Context Truncation

**Truncation Policies** (`codex-rs/core/src/truncate.rs`):

```rust
pub enum TruncationPolicy {
    Bytes(usize),      // Truncate to N bytes
    Tokens(usize),     // Truncate to N tokens
}
```

Applied per-message to tool outputs to prevent context overflow.

### 1.6 Model/Provider Abstraction

#### 1.6.1 Provider Configuration

**Location**: `codex-rs/core/src/model_provider_info.rs`

```rust
pub struct ModelProviderInfo {
    pub name: String,
    pub id: String,
    pub wire_api: WireApi,        // Responses or Chat
    pub base_url: String,
    pub auth_url: Option<String>,
    pub headers: HashMap<String, String>,
    // ... more fields
}
```

**Supported Wire APIs** (`codex-rs/codex-api/src/provider.rs:11-15`):

```rust
pub enum WireApi {
    Responses,  // OpenAI Responses API (preferred)
    Chat,       // OpenAI Chat Completions API
    Compact,    // Compaction-specific endpoint
}
```

#### 1.6.2 Model Client

**Location**: `codex-rs/core/src/client.rs`

The `ModelClient` abstracts model communication:

```rust
pub struct ModelClient {
    config: Arc<Config>,
    auth_manager: Option<Arc<AuthManager>>,
    model_family: ModelFamily,
    otel_manager: OtelManager,
    provider: ModelProviderInfo,
    // ... more fields
}

impl ModelClient {
    pub async fn stream(&self, prompt: &Prompt) -> Result<ResponseStream> {
        match self.provider.wire_api {
            WireApi::Responses => self.stream_responses_api(prompt).await,
            WireApi::Chat => self.stream_chat_completions(prompt).await,
        }
    }
}
```

#### 1.6.3 Model Families

**Location**: `codex-rs/core/src/models_manager/model_family.rs`

Model families define behavior for model groups:

```rust
pub struct ModelFamily {
    pub slug: String,                                    // e.g., "gpt-5.1-codex-max"
    pub family: String,                                  // e.g., "gpt-5.1"
    pub context_window: Option<i64>,                     // Token limit
    pub supports_reasoning_summaries: bool,
    pub supports_parallel_tool_calls: bool,
    pub apply_patch_tool_type: Option<ApplyPatchToolType>,
    pub base_instructions: String,
    pub shell_type: ConfigShellToolType,
    pub truncation_policy: TruncationPolicy,
    // ... more fields
}
```

**Model Detection** (`codex-rs/core/src/models_manager/model_family.rs:192+`):

```rust
pub(super) fn find_family_for_model(slug: &str) -> ModelFamily {
    if slug.starts_with("o3") { /* o3 family */ }
    else if slug.starts_with("o4-mini") { /* o4-mini family */ }
    else if slug.starts_with("gpt-5.1-codex") { /* gpt-5.1-codex family */ }
    // ... pattern matching for all families
}
```

#### 1.6.4 Streaming

**Response Events** (`codex-rs/codex-api/src/common.rs`):

```rust
pub enum ResponseEvent {
    Created,
    OutputItemAdded(ResponseItem),
    OutputItemDone(ResponseItem),
    OutputTextDelta(String),
    ReasoningSummaryDelta { delta: String, summary_index: usize },
    ReasoningContentDelta { delta: String, content_index: usize },
    RateLimits(RateLimitSnapshot),
    Completed { response_id: Option<String>, token_usage: Option<TokenUsage> },
}
```

### 1.7 Termination, Retries, Safety Rails

#### 1.7.1 Retry Logic

**Location**: `codex-rs/core/src/codex.rs:2439-2466`

```rust
let max_retries = turn_context.client.get_provider().stream_max_retries();
if retries < max_retries {
    retries += 1;
    let delay = backoff(retries);
    tokio::time::sleep(delay).await;
} else {
    return Err(e);
}
```

**Backoff** (`codex-rs/core/src/util.rs`): Exponential backoff with jitter.

#### 1.7.2 Error Classification

**Unrecoverable Errors** (no retry):
- `CodexErr::ContextWindowExceeded`
- `CodexErr::UsageLimitReached`
- `CodexErr::QuotaExceeded`
- `CodexErr::InvalidRequest`
- `CodexErr::RefreshTokenFailed`

**Recoverable Errors** (with retry):
- `CodexErr::Stream` - Network/connection issues
- Other transient errors

#### 1.7.3 Safety Rails

1. **Sandbox Permissions** (`codex-rs/core/src/sandboxing/`):
   - `SandboxPolicy::ReadOnly` - No write access
   - `SandboxPolicy::WriteOnly(dirs)` - Limited write access
   - `SandboxPolicy::RequireEscalated` - Full access (requires approval)

2. **Approval Policies** (`codex-rs/core/src/protocol.rs`):
   - `AskForApproval::Never` - Auto-approve (full auto mode)
   - `AskForApproval::OnRequest` - Ask for approval per action
   - `AskForApproval::Always` - Ask for all actions

3. **Safe Command Detection** (`codex-rs/core/src/is_safe_command.rs`):
   - Heuristics to identify read-only commands (e.g., `ls`, `cat`, `git status`)

4. **Exec Policy** (`codex-rs/core/src/exec_policy/`):
   - Allowlists for commands that can run without approval

### 1.8 End-to-End Walkthrough (One Task)

**Scenario**: User asks "Create a new file hello.py with a hello world program"

```
1. CLI Startup
   └── codex-rs/cli/src/main.rs
       └── Parses CLI args, loads config, creates Session

2. Session Initialization
   └── codex-rs/core/src/codex.rs (Session::new)
       ├── Creates RolloutRecorder for persistence
       ├── Initializes MCP connections
       ├── Spawns submission_loop task
       └── Returns (Codex handle, event receiver)

3. User Input Submission
   └── UI sends Op::UserInput { items: ["Create a new file..."] }
       └── submission_loop receives submission
           └── handlers::user_input_or_turn()
               └── Session::spawn_task(RegularTask)

4. Task Execution
   └── RegularTask::run()
       └── run_task() [codex-rs/core/src/codex.rs:2205]
           ├── Check auto_compact_limit
           ├── Build skill injections (if any)
           ├── Record user input to history
           └── Enter main loop

5. Turn Execution
   └── run_turn() [codex-rs/core/src/codex.rs:2365]
       ├── Collect MCP tools
       ├── Build ToolRouter
       ├── Create Prompt { input, tools, ... }
       └── try_run_turn()

6. Model Request
   └── try_run_turn() [codex-rs/core/src/codex.rs:2504]
       └── turn_context.client.stream(prompt)
           └── ModelClient::stream_responses_api()
               └── OpenAI Responses API call (SSE stream)

7. Response Streaming
   └── Loop over ResponseEvent stream
       ├── OutputItemAdded → Emit ItemStarted event
       ├── OutputTextDelta → Emit AgentMessageContentDelta event
       ├── OutputItemDone → handle_output_item_done()
       │   └── If FunctionCall → tool_runtime.run()
       └── Completed → Break loop, return TurnRunResult

8. Tool Execution (apply_patch/shell)
   └── Model returns: FunctionCall { name: "apply_patch", arguments: "..." }
       └── ToolRouter::dispatch_tool_call()
           └── ApplyPatchHandler::handle()
               └── Execute patch, return ToolOutput

9. Follow-up Turn (if needed)
   └── needs_follow_up = true
       └── Loop continues to step 5

10. Completion
    └── needs_follow_up = false
        └── Break main loop
            └── Session::on_task_finished()
                └── Emit TaskComplete event

11. Persistence
    └── RolloutRecorder writes all items to JSONL file
        └── ~/.codex/sessions/2025/12/27/rollout-...jsonl
```

---

## 2. Codebase Architecture

### 2.1 Repository Map

```
codex/
├── codex-rs/                     # Rust implementation (main codebase)
│   ├── cli/                      # CLI binary
│   │   └── src/main.rs           # Entry point
│   ├── core/                     # Core agent logic
│   │   ├── src/
│   │   │   ├── codex.rs          # Session, agentic loop, submission handlers
│   │   │   ├── client.rs         # ModelClient (API abstraction)
│   │   │   ├── config/           # Configuration loading
│   │   │   ├── compact.rs        # Context compaction
│   │   │   ├── context_manager.rs # Conversation history management
│   │   │   ├── mcp/              # MCP protocol integration
│   │   │   ├── models_manager/   # Model family management
│   │   │   ├── rollout/          # Session persistence
│   │   │   ├── tasks/            # Task implementations
│   │   │   └── tools/            # Tool registry and handlers
│   │   ├── prompt.md             # Base system prompt
│   │   └── templates/            # Prompt templates
│   ├── codex-api/                # API client library
│   │   └── src/
│   │       ├── endpoint/         # Responses, Chat, Models endpoints
│   │       ├── provider.rs       # Provider abstraction
│   │       └── sse/              # SSE parsing
│   ├── codex-protocol/           # Protocol types and schemas
│   ├── app-server/               # WebSocket server for UIs
│   ├── exec-server/              # Process execution server
│   ├── tui/                      # Terminal UI
│   └── (other utility crates)
├── docs/                         # Documentation
└── Cargo.toml                    # Workspace manifest
```

### 2.2 Key Components and Responsibilities

| Component | Responsibility | Key Files | Notes |
|-----------|---------------|-----------|-------|
| **Session** | Orchestrates agent lifecycle, manages state | `core/src/codex.rs` | Central coordinator |
| **ModelClient** | API communication with LLM | `core/src/client.rs` | Supports Responses & Chat APIs |
| **ToolRegistry** | Tool registration and dispatch | `core/src/tools/registry.rs` | Plugin architecture |
| **ToolRouter** | Routes tool calls to handlers | `core/src/tools/router.rs` | Builds tool calls from responses |
| **ContextManager** | Manages conversation history | `core/src/context_manager.rs` | Truncation support |
| **RolloutRecorder** | Session persistence | `core/src/rollout/recorder.rs` | JSONL format |
| **ModelsManager** | Model metadata and families | `core/src/models_manager/` | Remote + local models |
| **McpConnectionManager** | MCP server connections | `core/src/mcp_connection_manager.rs` | External tools |
| **Config** | Configuration loading | `core/src/config/mod.rs` | TOML + overrides |

### 2.3 Diagrams

#### 2.3.1 C4: Context

```mermaid
C4Context
    title System Context Diagram for Codex

    Person(user, "Developer", "Uses Codex for coding assistance")
    System(codex, "Codex", "AI coding assistant that executes shell commands and modifies files")
    System_Ext(openai, "OpenAI API", "LLM provider (GPT-5.x models)")
    System_Ext(mcp, "MCP Servers", "External tool providers via MCP protocol")
    System_Ext(fs, "File System", "Local files and directories")
    System_Ext(shell, "Shell", "Bash/Zsh for command execution")

    Rel(user, codex, "Sends prompts, approves actions")
    Rel(codex, openai, "Streams model responses", "HTTPS/SSE")
    Rel(codex, mcp, "Invokes external tools", "MCP Protocol")
    Rel(codex, fs, "Reads/writes files")
    Rel(codex, shell, "Executes commands")
```

**Explanation**: Codex acts as an intermediary between the user and AI models, with access to local system resources (file system, shell) and external MCP tools. The OpenAI API provides the LLM backbone.

**References**:
- User interaction: `codex-rs/cli/src/main.rs`, `codex-rs/tui/`
- OpenAI integration: `codex-rs/core/src/client.rs:116-135`
- MCP integration: `codex-rs/core/src/mcp/mod.rs`
- Shell execution: `codex-rs/core/src/tools/handlers/shell.rs`

#### 2.3.2 C4: Containers

```mermaid
C4Container
    title Container Diagram for Codex

    Person(user, "Developer")

    Container_Boundary(codex, "Codex System") {
        Container(cli, "CLI", "Rust Binary", "Command-line interface, parses args, spawns TUI or headless mode")
        Container(tui, "TUI", "Rust (Ratatui)", "Terminal user interface, renders output, handles input")
        Container(core, "Core", "Rust Library", "Agent logic, session management, tool execution")
        Container(api_client, "API Client", "Rust Library", "HTTP/SSE client for OpenAI APIs")
        Container(exec_server, "Exec Server", "Rust Binary", "Sandboxed process execution")
        Container(app_server, "App Server", "Rust Binary", "WebSocket server for web/desktop UIs")
    }

    System_Ext(openai, "OpenAI API")
    System_Ext(mcp, "MCP Servers")

    Rel(user, cli, "Runs commands")
    Rel(cli, tui, "Spawns")
    Rel(cli, core, "Uses")
    Rel(tui, core, "Uses")
    Rel(app_server, core, "Uses")
    Rel(core, api_client, "Calls")
    Rel(core, exec_server, "Delegates execution")
    Rel(api_client, openai, "HTTPS/SSE")
    Rel(core, mcp, "MCP Protocol")
```

**Explanation**: The CLI is the entry point that can spawn a TUI or run headlessly. The Core crate contains all agent logic and uses the API Client for model communication. Exec Server handles sandboxed process execution.

**References**:
- CLI: `codex-rs/cli/src/main.rs`
- TUI: `codex-rs/tui/`
- Core: `codex-rs/core/`
- API Client: `codex-rs/codex-api/`
- Exec Server: `codex-rs/exec-server/`
- App Server: `codex-rs/app-server/`

#### 2.3.3 C4: Components (Core Crate)

```mermaid
C4Component
    title Component Diagram for Core Crate

    Container_Boundary(core, "Core Crate") {
        Component(session, "Session", "Struct", "Manages agent state, spawns tasks, handles submissions")
        Component(task_runner, "Task Runner", "Trait", "Executes different task types (Regular, Compact, Review)")
        Component(model_client, "ModelClient", "Struct", "Abstracts API calls to LLM providers")
        Component(tool_router, "ToolRouter", "Struct", "Routes tool calls to appropriate handlers")
        Component(tool_registry, "ToolRegistry", "Struct", "Registers and dispatches tool handlers")
        Component(context_mgr, "ContextManager", "Struct", "Manages conversation history")
        Component(rollout, "RolloutRecorder", "Struct", "Persists session to JSONL")
        Component(config, "Config", "Struct", "Merged configuration from all sources")
        Component(mcp_mgr, "McpConnectionManager", "Struct", "Manages MCP server connections")
    }

    Rel(session, task_runner, "Spawns")
    Rel(task_runner, model_client, "Streams prompts")
    Rel(task_runner, tool_router, "Dispatches calls")
    Rel(tool_router, tool_registry, "Looks up handlers")
    Rel(session, context_mgr, "Updates history")
    Rel(session, rollout, "Persists items")
    Rel(session, config, "Reads settings")
    Rel(tool_router, mcp_mgr, "Calls MCP tools")
```

**Explanation**: The Session is the central coordinator. Tasks (Regular, Compact, etc.) run the agentic loop using ModelClient for LLM calls and ToolRouter for tool execution. State is managed in ContextManager and persisted via RolloutRecorder.

**References**:
- Session: `codex-rs/core/src/codex.rs:200-500`
- Task Runner: `codex-rs/core/src/tasks/mod.rs:74-103`
- ModelClient: `codex-rs/core/src/client.rs:57-93`
- ToolRouter: `codex-rs/core/src/tools/router.rs:28-41`
- ToolRegistry: `codex-rs/core/src/tools/registry.rs`
- ContextManager: `codex-rs/core/src/context_manager.rs`
- RolloutRecorder: `codex-rs/core/src/rollout/recorder.rs:46-50`
- McpConnectionManager: `codex-rs/core/src/mcp_connection_manager.rs`

#### 2.3.4 Sequence: Typical Run

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant Session
    participant TaskRunner
    participant ModelClient
    participant OpenAI
    participant ToolRouter
    participant ShellHandler
    participant RolloutRecorder
    participant ContextManager

    User->>CLI: codex "create hello.py"
    CLI->>Session: new(config)
    Session->>RolloutRecorder: new(params)
    Session->>Session: spawn submission_loop

    CLI->>Session: submit(Op::UserInput)
    Session->>TaskRunner: spawn_task(RegularTask, input)
    TaskRunner->>ContextManager: record user input

    loop Agentic Loop
        TaskRunner->>ContextManager: get_history_for_prompt()
        ContextManager-->>TaskRunner: history
        TaskRunner->>ModelClient: stream(prompt)
        ModelClient->>OpenAI: POST /responses (SSE)

        loop Stream Events
            OpenAI-->>ModelClient: OutputTextDelta
            ModelClient-->>TaskRunner: ResponseEvent
            TaskRunner->>Session: emit event to UI
        end

        OpenAI-->>ModelClient: FunctionCall(apply_patch)
        ModelClient-->>TaskRunner: OutputItemDone

        TaskRunner->>ToolRouter: dispatch_tool_call(apply_patch)
        ToolRouter->>ShellHandler: handle(invocation)
        ShellHandler->>ShellHandler: execute apply_patch
        ShellHandler-->>ToolRouter: ToolOutput
        ToolRouter-->>TaskRunner: ResponseInputItem

        TaskRunner->>ContextManager: record tool output
        TaskRunner->>RolloutRecorder: persist items

        alt needs_follow_up
            Note over TaskRunner: Continue loop
        else task complete
            Note over TaskRunner: Break loop
        end
    end

    TaskRunner->>Session: on_task_finished()
    Session->>User: TaskComplete event
```

**Explanation**: This diagram shows a complete flow from user input to task completion. The key insight is the loop structure: model responses may contain tool calls that are executed and fed back to the model until the model produces only text output.

**References**:
- Submission handling: `codex-rs/core/src/codex.rs:1578-1672`
- Task spawning: `codex-rs/core/src/tasks/mod.rs:106-156`
- Run task: `codex-rs/core/src/codex.rs:2205-2347`
- Stream handling: `codex-rs/core/src/codex.rs:2548-2694`
- Tool dispatch: `codex-rs/core/src/tools/router.rs:130-163`

---

## 3. Low-Level Implementation Details

### 3.1 Entrypoints

| File | Symbol | Description | Why it Matters |
|------|--------|-------------|----------------|
| `codex-rs/cli/src/main.rs` | `main()` | CLI entry point | Parses args, loads config, starts session |
| `codex-rs/app-server/src/lib.rs` | `AppServer::new()` | WebSocket server entry | For web/desktop UI connections |
| `codex-rs/exec-server/src/lib.rs` | `ExecServer::new()` | Execution server entry | Sandboxed command execution |

**Key Call Sites**:
- `main()` calls `Codex::new()` from core
- `Codex::new()` creates `Session` and starts `submission_loop`

### 3.2 Core Orchestrator / Run Loop

| File | Symbol | Description | Why it Matters |
|------|--------|-------------|----------------|
| `core/src/codex.rs:200-500` | `struct Session` | Central state container | Holds all services, state, active turns |
| `core/src/codex.rs:1578-1672` | `submission_loop()` | Main command handler | Routes all user operations |
| `core/src/codex.rs:2205-2347` | `run_task()` | Task execution loop | Outer loop for a complete task |
| `core/src/codex.rs:2365-2469` | `run_turn()` | Single turn execution | Handles retries, tool routing |
| `core/src/codex.rs:2504-2700+` | `try_run_turn()` | Core streaming loop | Processes SSE events, tool calls |

**Session State** (`codex-rs/core/src/codex.rs`):

```rust
pub struct Session {
    state: Mutex<SessionState>,              // Mutable state
    active_turn: Mutex<Option<ActiveTurn>>,  // Currently running turn
    conversation_id: ConversationId,
    features: Features,
    services: Arc<Services>,                 // Shared services
    tx_event: Sender<Event>,                 // Event output channel
}
```

**Key Call Sites**:
- `Session::spawn_task()` → `TaskRunner::run()` → `run_task()`
- `run_task()` → `run_turn()` → `try_run_turn()`

### 3.3 Prompt Builder

| File | Symbol | Description | Why it Matters |
|------|--------|-------------|----------------|
| `core/src/client_common.rs:27-44` | `struct Prompt` | Prompt container | Holds all prompt components |
| `core/src/client_common.rs:46-69` | `Prompt::get_full_instructions()` | Assembles instructions | Merges base + apply_patch instructions |
| `core/src/client_common.rs:71-87` | `Prompt::get_formatted_input()` | Formats input | Reserializes shell outputs for freeform tools |
| `core/src/codex.rs:1269-1291` | `Session::build_initial_context()` | Builds context items | Creates developer/user/env messages |

**Prompt Construction Flow**:
```
build_initial_context() → [developer_instructions, user_instructions, environment_context]
    + get_history_for_prompt() → [conversation history]
    + tools → [tool specs from ToolRouter]
    = Prompt { input, tools, parallel_tool_calls, ... }
```

### 3.4 Tool Registry & Execution

| File | Symbol | Description | Why it Matters |
|------|--------|-------------|----------------|
| `core/src/tools/registry.rs` | `struct ToolRegistry` | Handler storage | Maps tool names to handlers |
| `core/src/tools/registry.rs` | `trait ToolHandler` | Handler interface | Defines how tools are invoked |
| `core/src/tools/router.rs:28-41` | `struct ToolRouter` | Tool routing | Parses calls, dispatches |
| `core/src/tools/router.rs:59-127` | `ToolRouter::build_tool_call()` | Parses response items | Extracts tool call info |
| `core/src/tools/router.rs:130-163` | `ToolRouter::dispatch_tool_call()` | Executes tool | Routes to handler, returns output |
| `core/src/tools/handlers/shell.rs` | `ShellHandler` | Shell tool | Executes shell commands |
| `core/src/tools/handlers/apply_patch.rs` | `ApplyPatchHandler` | Patch tool | Applies file patches |

**Tool Execution Flow**:
```
ResponseItem::FunctionCall → ToolRouter::build_tool_call() → ToolCall
    → ToolRouter::dispatch_tool_call() → ToolInvocation
    → ToolRegistry::dispatch() → ToolHandler::handle()
    → ToolOutput → ResponseInputItem
```

### 3.5 Memory / Persistence

| File | Symbol | Description | Why it Matters |
|------|--------|-------------|----------------|
| `core/src/context_manager.rs` | `struct ContextManager` | In-memory history | Manages conversation state |
| `core/src/rollout/recorder.rs:46-50` | `struct RolloutRecorder` | Persistence layer | Writes JSONL files |
| `core/src/rollout/recorder.rs:180-197` | `RolloutRecorder::record_items()` | Write items | Persists filtered items |
| `core/src/rollout/recorder.rs:210-279` | `RolloutRecorder::get_rollout_history()` | Load session | Resumes from file |
| `core/src/compact.rs:42-188` | `run_compact_task_inner()` | Compaction | Summarizes conversation |
| `core/src/message_history.rs` | `append_entry()`, `lookup()` | Cross-session history | Input history persistence |

**Persistence Format** (JSONL):
```json
{"timestamp":"2025-12-27T...","item":{"SessionMeta":{...}}}
{"timestamp":"2025-12-27T...","item":{"ResponseItem":{...}}}
{"timestamp":"2025-12-27T...","item":{"TurnContext":{...}}}
```

### 3.6 Provider Adapters

| File | Symbol | Description | Why it Matters |
|------|--------|-------------|----------------|
| `core/src/model_provider_info.rs` | `struct ModelProviderInfo` | Provider config | URL, auth, headers, wire API |
| `core/src/client.rs:57-93` | `struct ModelClient` | API wrapper | Abstracts provider differences |
| `core/src/client.rs:116-135` | `ModelClient::stream()` | Stream entry | Routes to appropriate API |
| `core/src/client.rs:141-188` | `stream_chat_completions()` | Chat API | For Chat Completions wire |
| `core/src/client.rs:194-300+` | `stream_responses_api()` | Responses API | For Responses wire (preferred) |
| `codex-api/src/provider.rs:49-57` | `struct Provider` | HTTP config | Base URL, headers, retry |
| `codex-api/src/endpoint/responses.rs` | `ResponsesClient` | Responses endpoint | SSE streaming |
| `codex-api/src/endpoint/chat.rs` | `ChatClient` | Chat endpoint | SSE streaming |

**Provider Selection**:
```rust
match self.provider.wire_api {
    WireApi::Responses => self.stream_responses_api(prompt).await,
    WireApi::Chat => self.stream_chat_completions(prompt).await,
}
```

### 3.7 Data Types / Schemas

| File | Symbol | Description |
|------|--------|-------------|
| `codex-protocol/src/models.rs` | `ResponseItem` | Model response item (message, tool call, etc.) |
| `codex-protocol/src/models.rs` | `ResponseInputItem` | Input to model (user message, tool output) |
| `codex-protocol/src/protocol.rs` | `Op` | Submission operation types |
| `codex-protocol/src/protocol.rs` | `Event` | Output event types |
| `codex-protocol/src/protocol.rs` | `EventMsg` | Event message variants |
| `core/src/tools/context.rs` | `ToolPayload` | Tool call payload variants |
| `core/src/tools/context.rs` | `ToolOutput` | Tool execution result |

**Key Type Hierarchy**:
```
Op::UserInput { items } → Session processes
    → ResponseItem (stored in history)
    → ResponseInputItem (sent back to model)

ResponseEvent (from SSE) → Session processes
    → EventMsg (sent to UI)
    → ResponseItem (stored in history)
```

### 3.8 Error Handling / Retries

| File | Symbol | Description |
|------|--------|-------------|
| `core/src/error.rs` | `CodexErr` | Error enum | All error variants |
| `core/src/util.rs` | `backoff()` | Retry delay | Exponential backoff calculation |
| `core/src/codex.rs:2439-2466` | Retry logic in `run_turn()` | Stream retry | Handles transient failures |
| `codex-api/src/provider.rs:22-42` | `RetryConfig` | Provider retry config | Max attempts, delays, conditions |

**Error Categories**:
- **Fatal**: No retry possible (invalid request, quota exceeded)
- **Transient**: Retry with backoff (network errors, rate limits)
- **User-initiated**: Interrupt/abort (cancellation token)

### 3.9 Observability

| File | Symbol | Description |
|------|--------|-------------|
| `codex-otel/src/otel_manager.rs` | `OtelManager` | OpenTelemetry integration | Tracing, spans |
| `core/src/codex.rs` | `#[instrument]` annotations | Function tracing | Automatic span creation |
| `core/src/protocol.rs` | `EventMsg` variants | Event streaming | UI observability |
| `core/src/rollout/` | Rollout recording | Audit trail | Session replay capability |

**Tracing Example**:
```rust
#[instrument(level = "trace", skip_all, fields(turn_id = %turn_context.sub_id))]
async fn run_turn(...) { ... }
```

---

## 4. "If I Had to Modify This" Notes

### Adding a New Tool

1. **Create Handler** in `codex-rs/core/src/tools/handlers/`:
   ```rust
   pub struct MyToolHandler;

   #[async_trait]
   impl ToolHandler for MyToolHandler {
       fn kind(&self) -> ToolKind { ToolKind::Function }
       fn matches_kind(&self, payload: &ToolPayload) -> bool { ... }
       async fn is_mutating(&self, invocation: &ToolInvocation) -> bool { ... }
       async fn handle(&self, invocation: ToolInvocation) -> Result<ToolOutput, FunctionCallError> { ... }
   }
   ```

2. **Register in Builder** (`codex-rs/core/src/tools/spec.rs:300+`):
   ```rust
   builder.register("my_tool", MyToolHandler, create_my_tool_spec());
   ```

3. **Add Tool Spec** (JSON schema for the tool):
   ```rust
   fn create_my_tool_spec() -> ToolSpec {
       ToolSpec::Function(ResponsesApiTool { name, description, strict, parameters })
   }
   ```

### Adding a New Model Provider

1. **Add Provider Info** in `codex-rs/core/src/model_provider_info.rs`:
   ```rust
   pub fn create_my_provider() -> ModelProviderInfo {
       ModelProviderInfo {
           name: "MyProvider".to_string(),
           wire_api: WireApi::Responses, // or Chat
           base_url: "https://api.myprovider.com".to_string(),
           // ...
       }
   }
   ```

2. **Add to Built-in List** (`built_in_model_providers()`)

3. **Handle Auth** in `codex-rs/core/src/api_bridge.rs` if needed

### Adding a New Memory Backend

1. **Create Recorder** similar to `RolloutRecorder`:
   ```rust
   pub struct MyStorageRecorder {
       // Connection to storage backend
   }

   impl MyStorageRecorder {
       pub async fn record_items(&self, items: &[RolloutItem]) -> Result<()> { ... }
       pub async fn get_history(&self, id: ConversationId) -> Result<Vec<RolloutItem>> { ... }
   }
   ```

2. **Wire in Session** (`codex-rs/core/src/codex.rs:200+`):
   - Replace or wrap `RolloutRecorder` in `Services`

3. **Update Config** to select backend

### Adding a New Task Type

1. **Create Task** in `codex-rs/core/src/tasks/`:
   ```rust
   pub struct MyTask { ... }

   #[async_trait]
   impl SessionTask for MyTask {
       fn kind(&self) -> TaskKind { TaskKind::MyTask }
       async fn run(self: Arc<Self>, session, ctx, input, cancel) -> Option<String> { ... }
   }
   ```

2. **Add TaskKind Variant** in `codex-rs/core/src/state.rs`

3. **Add Handler** in `codex-rs/core/src/codex.rs` (handlers module)

---

## 5. Unknowns / Gaps

### What I Could Not Confirm

| Item | What I Searched | Notes |
|------|-----------------|-------|
| **Long-term Memory** (cross-session context) | `memory`, `long_term`, `embedding` | Only message history exists; no semantic memory or embeddings found |
| **Multi-Agent Orchestration** | `agent`, `delegate`, `spawn_agent` | No multi-agent primitives found; tasks are single-agent |
| **Undo Implementation Details** | `core/src/tasks/undo.rs` | File exists but implementation uses git to undo changes |
| **Ghost Snapshot Details** | `core/src/tasks/ghost_snapshot.rs` | Background git commits for safety; exact trigger conditions unclear |
| **Remote Compaction** | `RemoteCompaction`, `remote_compact` | Feature flag exists but implementation details in `compact.rs` are inline-only |
| **Skills System** | `skills_manager`, `skills_for_cwd` | Skills are loaded but exact format/capabilities not fully traced |

### Known Limitations

1. **No Parallel Multi-Agent**: All tasks run sequentially within a session
2. **Memory is Per-Session**: No cross-session context besides message history
3. **Compaction is Lossy**: Summarization loses detail; no retrieval-augmented approach
4. **Single LLM Provider Per Session**: Cannot switch providers mid-conversation

---

## Appendix: Prompt Deep Dive

### A.1 Where Prompts Are Stored

| Prompt | File Path | Usage |
|--------|-----------|-------|
| **Base System Prompt** | `codex-rs/core/prompt.md` | Default instructions for all models |
| **GPT-5 Codex** | `codex-rs/core/gpt_5_codex_prompt.md` | Model-specific override |
| **GPT-5.1** | `codex-rs/core/gpt_5_1_prompt.md` | Model-specific override |
| **GPT-5.2** | `codex-rs/core/gpt_5_2_prompt.md` | Model-specific override |
| **GPT-5.1 Codex Max** | `codex-rs/core/gpt-5.1-codex-max_prompt.md` | Model-specific override |
| **GPT-5.2 Codex** | `codex-rs/core/gpt-5.2-codex_prompt.md` | Model-specific override |
| **Review Prompt** | `codex-rs/core/review_prompt.md` | Code review mode |
| **Compaction Prompt** | `codex-rs/core/templates/compact/prompt.md` | Context summarization |
| **Summary Prefix** | `codex-rs/core/templates/compact/summary_prefix.md` | Prefixes summaries |

### A.2 Prompt Loading

**Model Family Selection** (`codex-rs/core/src/models_manager/model_family.rs:12-17`):

```rust
const BASE_INSTRUCTIONS: &str = include_str!("../../prompt.md");
const GPT_5_CODEX_INSTRUCTIONS: &str = include_str!("../../gpt_5_codex_prompt.md");
const GPT_5_1_INSTRUCTIONS: &str = include_str!("../../gpt_5_1_prompt.md");
// ... more model-specific prompts
```

**Selection Logic** (`find_family_for_model()`):

```rust
pub(super) fn find_family_for_model(slug: &str) -> ModelFamily {
    if slug.starts_with("gpt-5.1-codex-max") {
        model_family!(slug, "gpt-5.1-codex-max",
            base_instructions: GPT_5_1_CODEX_MAX_INSTRUCTIONS.to_string(),
            // ... other settings
        )
    } else if slug.starts_with("gpt-5.1") {
        model_family!(slug, "gpt-5.1",
            base_instructions: GPT_5_1_INSTRUCTIONS.to_string(),
        )
    }
    // ... default to BASE_INSTRUCTIONS
}
```

### A.3 Example: Processing "Create a webpage with REST API and database"

Let's trace how a prompt like **"Create a new webpage with a REST API endpoint and database table"** would be processed:

#### Step 1: User Input Submission

```
User types: "Create a new webpage with a REST API endpoint and database table"
           ↓
CLI/TUI captures input as Op::UserInput { items: [UserInput::Text { text: "Create..." }] }
           ↓
submission_loop() receives submission
           ↓
handlers::user_input_or_turn() called
```

**Reference**: `codex-rs/core/src/codex.rs:1734-1788`

#### Step 2: Session Context Building

```rust
// From build_initial_context() - codex-rs/core/src/codex.rs:1269-1291
let mut items = Vec::new();

// 1. Developer instructions (if set in config)
if let Some(dev_instructions) = turn_context.developer_instructions.as_deref() {
    items.push(DeveloperInstructions::new(dev_instructions).into());
}

// 2. User instructions (from AGENTS.md in project)
if let Some(user_instructions) = turn_context.user_instructions.as_deref() {
    items.push(UserInstructions { text: user_instructions, directory: cwd }.into());
}

// 3. Environment context
items.push(ResponseItem::from(EnvironmentContext::new(
    Some(cwd),
    Some(approval_policy),    // e.g., OnRequest
    Some(sandbox_policy),     // e.g., WriteOnly
    shell,                    // e.g., /bin/bash
)));
```

#### Step 3: Prompt Assembly

The full prompt sent to the model looks like:

```
[System/Instructions]
{BASE_INSTRUCTIONS from prompt.md - ~12KB of instructions including:
 - Agent behavior guidelines
 - Tool usage instructions
 - apply_patch format
 - Safety rules
}

[Developer Message - if set]
{Developer-specific instructions}

[User Message - AGENTS.md content]
# AGENTS.md instructions for project

<INSTRUCTIONS>
{Project-specific instructions from AGENTS.md}
</INSTRUCTIONS>

[User Message - Environment]
<ENVIRONMENT_CONTEXT>
cwd=/home/user/myproject
approval_policy=on_request
sandbox_policy=write_only:/home/user/myproject
shell=/bin/bash
</ENVIRONMENT_CONTEXT>

[User Message - The actual request]
Create a new webpage with a REST API endpoint and database table
```

**Tools Provided**:
```json
[
  {"type": "function", "name": "shell", "parameters": {...}},
  {"type": "function", "name": "apply_patch", "parameters": {...}},
  // ... MCP tools if configured
]
```

#### Step 4: Model Response (Example)

The model might respond with a plan and tool calls:

```
I'll help you create a webpage with a REST API and database. Let me:

1. First, create the database migration
2. Create the API endpoint
3. Create the webpage

Let me start by creating the database table:

[FunctionCall: apply_patch]
{
  "patch": "--- /dev/null\n+++ migrations/001_create_items.sql\n@@ -0,0 +1,7 @@\n+CREATE TABLE items (\n+    id SERIAL PRIMARY KEY,\n+    name VARCHAR(255) NOT NULL,\n+    created_at TIMESTAMP DEFAULT NOW()\n+);\n"
}
```

#### Step 5: Tool Execution

```
ResponseEvent::OutputItemDone(FunctionCall { name: "apply_patch", ... })
           ↓
ToolRouter::build_tool_call() parses the call
           ↓
ToolRouter::dispatch_tool_call() routes to ApplyPatchHandler
           ↓
ApplyPatchHandler::handle() executes the patch
           ↓
Returns ToolOutput with success/failure and file diff
```

**Reference**: `codex-rs/core/src/tools/handlers/apply_patch.rs`

#### Step 6: Follow-up Turns

Since the task requires multiple files, the model continues:

**Turn 2**: Create API endpoint
```
[FunctionCall: apply_patch]
{
  "patch": "--- /dev/null\n+++ api/items.py\n..."
}
```

**Turn 3**: Create webpage
```
[FunctionCall: apply_patch]
{
  "patch": "--- /dev/null\n+++ templates/items.html\n..."
}
```

**Turn 4**: Final message (no tool calls = task complete)
```
I've created the following files:
1. migrations/001_create_items.sql - Database table definition
2. api/items.py - REST API endpoint with CRUD operations
3. templates/items.html - Webpage template

To run the migration and start the server, use:
...
```

#### Step 7: Completion

```
TurnRunResult { needs_follow_up: false, last_agent_message: Some("I've created...") }
           ↓
Break from main loop
           ↓
Session::on_task_finished()
           ↓
EventMsg::TaskComplete sent to UI
           ↓
RolloutRecorder persists entire session
```

#### Full Conversation in Rollout (JSONL)

```jsonl
{"timestamp":"2025-12-27T10:00:00.000Z","item":{"SessionMeta":{"id":"...","cwd":"/home/user/myproject",...}}}
{"timestamp":"2025-12-27T10:00:00.001Z","item":{"ResponseItem":{"Message":{"role":"user","content":[{"InputText":{"text":"Create a new webpage..."}}]}}}}
{"timestamp":"2025-12-27T10:00:01.500Z","item":{"ResponseItem":{"Message":{"role":"assistant","content":[{"OutputText":{"text":"I'll help you create..."}}]}}}}
{"timestamp":"2025-12-27T10:00:01.501Z","item":{"ResponseItem":{"FunctionCall":{"name":"apply_patch","arguments":"..."}}}}
{"timestamp":"2025-12-27T10:00:02.000Z","item":{"ResponseItem":{"FunctionCallOutput":{"call_id":"...","output":{"content":"Applied patch successfully"}}}}}
... (more turns)
{"timestamp":"2025-12-27T10:00:10.000Z","item":{"EventMsg":{"TaskComplete":{"last_agent_message":"I've created..."}}}}
```

---

*Document generated from codebase analysis of OpenAI Codex repository.*
