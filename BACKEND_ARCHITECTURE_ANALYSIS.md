# Gemini CLI Desktop: Backend Architecture Analysis

## Overview
The Gemini CLI Desktop backend is a sophisticated Rust-based system that provides a unified interface for interacting with multiple AI backends (Gemini CLI, Qwen Code, LLxprt Code) through the Agent Communication Protocol (ACP). It features real-time event streaming, session management, and a modular architecture supporting both desktop (Tauri) and web deployments.

---

## 1. Backend Crate Structure

### Directory Layout
```
crates/backend/src/
├── lib.rs                 # Main module declarations and GeminiBackend struct
├── acp/mod.rs            # ACP Protocol implementation
├── session/mod.rs        # Session and process management (2673 lines)
├── events/mod.rs         # Event system and event types
├── cli/mod.rs            # CLI output types and parsing
├── filesystem/mod.rs     # File operations and directory navigation
├── projects/mod.rs       # Project discovery and metadata
├── search/mod.rs         # Full-text search across chats
├── rpc/mod.rs            # JSON-RPC protocol and logging
└── test_utils.rs         # Testing utilities
```

### Main GeminiBackend Struct

**File:** `/home/user/gemini-cli-desktop/crates/backend/src/lib.rs`

```rust
pub struct GeminiBackend<E: EventEmitter> {
    emitter: E,                              // Event emission system
    session_manager: SessionManager,         // Manages all active sessions
    next_request_id: Arc<Mutex<u32>>,       // Request ID counter for JSON-RPC
    touch_throttle: TouchThrottle,          // Rate-limiting for project updates
}
```

**Key Methods:**
- `initialize_session()` - Creates a new CLI process with ACP handshake
- `send_message()` - Routes user input to active session
- `handle_tool_confirmation()` - Processes user approvals for tool calls
- `get_process_statuses()` - Lists active session statuses
- `kill_process()` - Terminates a session
- `parse_mentions_to_content_blocks()` - Converts @-mentions to ACP content blocks

---

## 2. ACP Protocol Implementation

### Location
`/home/user/gemini-cli-desktop/crates/backend/src/acp/mod.rs`

### Protocol Types

The ACP (Agent Communication Protocol) is a JSON-RPC 2.0-based protocol with the following key message types:

#### Initialize Phase
```rust
pub struct InitializeParams {
    pub protocol_version: u32,
    pub client_capabilities: ClientCapabilities,
}

pub struct InitializeResult {
    pub protocol_version: u32,
    pub auth_methods: Vec<AuthMethod>,
    pub agent_capabilities: AgentCapabilities,
}
```

#### Authentication
```rust
pub struct AuthenticateParams {
    pub method_id: String,  // "oauth-personal", "gemini-api-key", "vertex-ai", "cloud-shell"
}
```

#### Session Management
```rust
pub struct SessionNewParams {
    pub cwd: String,
    pub mcp_servers: Vec<McpServer>,  // Model Context Protocol servers
}

pub struct SessionNewResult {
    pub session_id: String,
}
```

#### Content Exchange
```rust
#[serde(tag = "type", rename_all = "snake_case")]
pub enum ContentBlock {
    Text { text: String },
    Image { data: String, mime_type: String },
    Audio { data: String, mime_type: String },
    ResourceLink { uri: String, name: String },  // For @-mentions
    Resource { resource: ResourceInfo },
}
```

#### Session Updates (Streaming)
```rust
#[serde(tag = "sessionUpdate", rename_all = "snake_case")]
pub enum SessionUpdate {
    AgentMessageChunk { content: ContentBlock },
    AgentThoughtChunk { content: ContentBlock },
    ToolCall { tool_call_id, status, title, content, locations, kind, ... },
    ToolCallUpdate { tool_call_id, status, content, ... },
}
```

#### Tool Call Permission Flow
```rust
pub struct SessionRequestPermissionParams {
    pub session_id: String,
    pub options: Vec<PermissionOption>,
    pub tool_call: PermissionToolCall,
}

pub enum PermissionOutcome {
    Selected { option_id: String },  // User choice
    Cancelled,                        // User rejected
}
```

---

## 3. Session Management

### Location
`/home/user/gemini-cli-desktop/crates/backend/src/session/mod.rs` (2673 lines)

### Core Session Structures

#### PersistentSession
Represents a single active CLI process with all associated state:

```rust
pub struct PersistentSession {
    pub conversation_id: String,           // Frontend-facing session ID
    pub acp_session_id: Option<String>,   // ACP protocol session ID
    pub pid: Option<u32>,                 // Process ID
    pub created_at: u64,                  // Unix timestamp
    pub is_alive: bool,                   // Process status flag
    pub stdin: Option<ChildStdin>,        // Write handle to CLI process
    pub message_sender: Option<mpsc::UnboundedSender<String>>,  // Message queue
    pub rpc_logger: Arc<dyn RpcLogger>,   // RPC call logging
    pub child: Option<Child>,             // Tokio process handle
    pub working_directory: String,        // Session's working directory
    pub backend_type: String,             // "gemini", "qwen", or "llxprt"
    pub _environment: Option<SessionEnvironment>,  // RAII guards for env vars
}
```

#### SessionManager
Thread-safe manager for all sessions:

```rust
pub struct SessionManager {
    processes: Arc<Mutex<HashMap<String, PersistentSession>>>,
}

impl SessionManager {
    pub fn get_process_statuses() -> Result<Vec<ProcessStatus>>
    pub fn kill_process(&self, conversation_id: &str) -> Result<()>
}
```

### Initialization Workflow

The initialization is a 3-step handshake process:

#### Step 1: Initialize ACP Protocol
```
Frontend -> Backend.initialize_session()
  ↓
Backend spawns CLI process (gemini, qwen, or llxprt)
  ↓
Send JSON-RPC initialize request:
  {
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": 1,
      "clientCapabilities": { "fs": { "readTextFile": false, ... } }
    }
  }
  ↓
Receive initialize response with auth methods
```

#### Step 2: Authenticate (if required)
```
Check if authentication is needed based on response
  ↓
Determine auth method:
  - Gemini: "oauth-personal", "gemini-api-key", "vertex-ai", "cloud-shell"
  - Qwen: "gemini-api-key" (API key auth)
  - LLxprt: "gemini-api-key" (API key auth)
  ↓
Send JSON-RPC authenticate request with selected method
```

#### Step 3: Create Session
```
Send session/new request with working directory
  ↓
CLI responds with sessionId
  ↓
Store PersistentSession in SessionManager
  ↓
Spawn I/O handler task for bidirectional communication
```

### Backend Configuration Types

#### Environment Variable Setup (RAII Pattern)

**Location:** `session/mod.rs` lines 16-172

```rust
struct EnvVarGuard {
    var_name: String,
}

impl Drop for EnvVarGuard {
    fn drop(&mut self) {
        unsafe { std::env::remove_var(&self.var_name); }
    }
}

pub struct SessionEnvironment {
    _guards: Vec<EnvVarGuard>,  // Automatically cleared on drop
}
```

**Configuration Types:**

```rust
pub struct QwenConfig {
    pub api_key: String,
    pub base_url: String,
    pub model: String,
    pub yolo: Option<bool>,
}

pub struct GeminiAuthConfig {
    pub method: String,  // Auth method ID
    pub api_key: Option<String>,
    pub vertex_project: Option<String>,
    pub vertex_location: Option<String>,
    pub yolo: Option<bool>,
}

pub struct LLxprtConfig {
    pub provider: String,  // "anthropic", "openai", "openrouter", "gemini", etc.
    pub api_key: String,
    pub model: String,
    pub base_url: Option<String>,  // For custom providers
}
```

### Message Flow: User Input to AI Response

#### Step 1: Send Message
```rust
pub async fn send_message(
    &self,
    session_id: String,
    message: String,
    _conversation_history: String,
) -> Result<()>
```

**Data Flow:**
1. Frontend calls `send_message(session_id, "User prompt", ...)`
2. Backend parses @-mentions and converts to ACP ContentBlocks:
   ```rust
   fn parse_mentions_to_content_blocks(&self, message: &str) -> Vec<ContentBlock>
   ```
3. Creates SessionPromptParams:
   ```rust
   SessionPromptParams {
       session_id: acp_session_id,
       prompt: [
           ContentBlock::Text { text: "..." },
           ContentBlock::ResourceLink { uri: "@file.rs", name: "file.rs" },
           ...
       ]
   }
   ```
4. Wraps in JSON-RPC request:
   ```json
   {
       "jsonrpc": "2.0",
       "id": 1001,
       "method": "session/prompt",
       "params": { ... }
   }
   ```
5. Sends to CLI via stdin through message channel

#### Step 2: CLI Output Processing

**Location:** `session/mod.rs` lines 1227-1591 (`handle_session_io_internal` and `handle_cli_output_line`)

The I/O handler runs in a separate async task and uses `tokio::select!` to multiplex:
- Incoming messages from frontend (via mpsc channel)
- CLI output lines (via stdout reader)

```rust
async fn handle_session_io_internal(
    session_id: String,
    mut reader: AsyncBufReader<ChildStdout>,
    mut message_rx: mpsc::UnboundedReceiver<String>,
    processes: ProcessMap,
    event_tx: mpsc::UnboundedSender<InternalEvent>,
)
```

**Output Processing in `handle_cli_output_line`:**

Lines from CLI are parsed as JSON. Based on the `method` field:

1. **`streamAssistantMessageChunk`** (Legacy)
   - Extracts `thought` and `text` fields
   - Emits `InternalEvent::GeminiThought` and `InternalEvent::GeminiOutput`

2. **`session/update`** (ACP Notification)
   - **AgentMessageChunk** → `InternalEvent::GeminiOutput`
   - **AgentThoughtChunk** → `InternalEvent::GeminiThought`
   - **ToolCall** → `InternalEvent::AcpSessionUpdate`
   - **ToolCallUpdate** → `InternalEvent::AcpSessionUpdate`

3. **`session/request_permission`** (Permission Request)
   - Parses `SessionRequestPermissionParams`
   - Emits `InternalEvent::AcpPermissionRequest`
   - Waits for user response via frontend

#### Step 3: Event Emission

Events are converted from `InternalEvent` enums to EventEmitter notifications:

```rust
// In event forwarding task
match internal_event {
    InternalEvent::GeminiOutput { session_id, payload } => {
        emitter.emit(&format!("ai-output-{session_id}"), payload.text)
    }
    InternalEvent::AcpSessionUpdate { session_id, update } => {
        emitter.emit(&format!("acp-session-update-{session_id}"), update)
    }
    InternalEvent::AcpPermissionRequest { session_id, request_id, request } => {
        emitter.emit(&format!("acp-permission-request-{session_id}"), 
                     json!({ "request_id": request_id, "request": request }))
    }
    // ... other event types
}
```

---

## 4. Event System

### Location
`/home/user/gemini-cli-desktop/crates/backend/src/events/mod.rs`

### EventEmitter Trait
```rust
pub trait EventEmitter: Send + Sync + Clone {
    fn emit<S: Serialize + Clone>(&self, event: &str, payload: S) -> Result<()>;
}
```

### Event Types
```rust
pub enum InternalEvent {
    // I/O events
    CliIo { session_id: String, payload: CliIoPayload },
    
    // Legacy message events
    GeminiOutput { session_id: String, payload: GeminiOutputPayload },
    GeminiThought { session_id: String, payload: GeminiThoughtPayload },
    
    // ACP protocol events (primary)
    AcpSessionUpdate { session_id: String, update: SessionUpdate },
    AcpPermissionRequest { session_id: String, request_id: u64, request: SessionRequestPermissionParams },
    
    // Status events
    GeminiTurnFinished { session_id: String },
    Error { session_id: String, payload: ErrorPayload },
    SessionProgress { session_id: String, payload: SessionProgressPayload },
}
```

### Event Emission

**Tauri Implementation** (`crates/tauri-app/src/event_emitter.rs`):
```rust
pub struct TauriEventEmitter {
    app_handle: AppHandle,
}

impl EventEmitter for TauriEventEmitter {
    fn emit<S: Serialize + Clone>(&self, event: &str, payload: S) -> Result<()> {
        self.app_handle.emit(event, payload)
    }
}
```

**WebSocket Implementation** (`crates/server/src/main.rs`):
```rust
pub struct WebSocketsEventEmitter {
    sequence_counter: Arc<AtomicU64>,
    event_sender: mpsc::Sender<String>,
}

impl EventEmitter for WebSocketsEventEmitter {
    fn emit<S: Serialize + Clone>(&self, event: &str, payload: S) -> Result<()> {
        let sequence = self.sequence_counter.fetch_add(1, Ordering::SeqCst);
        let ws_event = WebSocketEvent {
            event: event.to_string(),
            payload,
            sequence,  // Ensures ordering
        };
        let message = serde_json::to_string(&ws_event)?;
        self.event_sender.send(message)
    }
}
```

### Event Flow Architecture

```
CLI Process
    ↓ (JSON-RPC notifications)
I/O Handler Task (tokio::spawn)
    ↓
Parses JSON lines
    ↓
Creates InternalEvent
    ↓
Sends to event_tx (mpsc channel)
    ↓
Event Forwarding Task (tokio::spawn)
    ↓
Matches InternalEvent variant
    ↓
Converts to frontend event + payload
    ↓
EventEmitter::emit()
    ↓
[Tauri Event]  OR  [WebSocket Broadcast]
    ↓
Frontend receives via listener/WebSocket
```

---

## 5. API Entry Points

### 5.1 Tauri Commands (Desktop)

**Location:** `crates/tauri-app/src/commands/mod.rs`

Tauri commands are async functions decorated with `#[tauri::command]`:

```rust
#[tauri::command]
pub async fn check_cli_installed(state: State<'_, AppState>) -> Result<bool, String> {
    state.backend.check_cli_installed().await.map_err(|e| format!("{e:#}"))
}

#[tauri::command]
pub async fn start_session(
    session_id: String,
    working_directory: Option<String>,
    model: Option<String>,
    backend_config: Option<QwenConfig>,
    gemini_auth: Option<GeminiAuthConfig>,
    llxprt_config: Option<LLxprtConfig>,
    state: State<'_, AppState>,
) -> Result<(), String> { ... }

#[tauri::command]
pub async fn send_message(
    session_id: String,
    message: String,
    conversation_history: String,
    model: Option<String>,
    _app_handle: AppHandle,
    state: State<'_, AppState>,
) -> Result<(), String> { ... }
```

**Key Commands:**
- `check_cli_installed` - Verify CLI availability
- `start_session` - Initialize new session
- `send_message` - Send user input to AI
- `get_process_statuses` - List active sessions
- `kill_process` - Terminate session
- `send_tool_call_confirmation_response` - User approval for tools
- `execute_confirmed_command` - Run approved commands
- `generate_conversation_title` - AI-generated title
- File system operations (validate_directory, list_directory_contents, etc.)

### 5.2 REST API Endpoints (Web)

**Location:** `crates/server/src/main.rs`

Rocket web framework with typed request/response:

#### Session Management
```rust
#[post("/start-session", data = "<request>")]
async fn start_session(
    request: Json<StartSessionRequest>,
    state: &State<AppState>,
) -> AppResult<()>

#[post("/send-message", data = "<request>")]
async fn send_message(
    request: Json<SendMessageRequest>,
    state: &State<AppState>,
) -> AppResult<()>

#[get("/process-statuses")]
async fn get_process_statuses(state: &State<AppState>) -> AppResult<Json<Vec<ProcessStatus>>>

#[post("/kill-process", data = "<request>")]
async fn kill_process(request: Json<KillProcessRequest>, ...) -> AppResult<()>
```

#### Tool Confirmation
```rust
#[post("/tool-confirmation", data = "<request>")]
async fn send_tool_call_confirmation_response(
    request: Json<ToolConfirmationRequest>,
    state: &State<AppState>,
) -> AppResult<()>

#[post("/execute-command", data = "<request>")]
async fn execute_confirmed_command(
    request: Json<ExecuteCommandRequest>,
    state: &State<AppState>,
) -> AppResult<String>
```

#### Projects & Chat History
```rust
#[get("/projects?<limit>&<offset>")]
async fn list_projects(limit: Option<u32>, offset: Option<u32>, ...) -> AppResult<Json<...>>

#[get("/projects-enriched")]
async fn list_enriched_projects(state: &State<AppState>) -> AppResult<Json<Vec<EnrichedProject>>>

#[get("/recent-chats")]
async fn get_recent_chats(state: &State<AppState>) -> AppResult<Json<Vec<RecentChat>>>

#[post("/search-chats", data = "<request>")]
async fn search_chats(request: Json<SearchChatsRequest>, ...) -> AppResult<Json<Vec<SearchResult>>>

#[get("/conversations/<chat_id>")]
async fn get_detailed_conversation(chat_id: String, ...) -> AppResult<Json<DetailedConversation>>
```

#### File Operations
```rust
#[post("/validate-directory", data = "<request>")]
#[post("/is-home-directory", data = "<request>")]
#[get("/get-home-directory")]
#[post("/list-directory", data = "<request>")]
#[post("/list-files-recursive", data = "<request>")]
#[get("/list-volumes")]
#[post("/read-file-content", data = "<request>")]
#[post("/write-file-content", data = "<request>")]
#[post("/read-binary-file-as-base64", data = "<request>")]
#[post("/get-git-info", data = "<request>")]
```

### 5.3 WebSocket Endpoint (Real-time Events)

**Location:** `crates/server/src/main.rs` lines 834-880

```rust
#[get("/ws")]
fn websocket_handler(
    ws: WebSocket,
    state: &State<AppState>,
    mut shutdown: Shutdown,
) -> Stream!['static] {
    let ws_manager = state.ws_manager.clone();
    
    Stream! { ws =>
        let (tx, mut rx) = tokio_mpsc::unbounded_channel::<String>();
        
        // Register connection
        let _connection_id = ws_manager.add_connection(tx.clone()).await;
        
        // Forward backend events to WebSocket
        while let Some(message) = rx.recv().await {
            yield Message::Text(message);
        }
        
        // Cleanup on disconnect
        ws_manager.remove_connection(&tx).await;
    }
}
```

**Event Format:**
```json
{
    "event": "acp-session-update-conv-123",
    "payload": {
        "sessionUpdate": "agent_message_chunk",
        "content": { "type": "text", "text": "..." }
    },
    "sequence": 42
}
```

---

## 6. Data Flow: User Input to AI Response

### Complete End-to-End Sequence

```
┌─────────────────────────────────────────────────────────────────┐
│ FRONTEND (React/TypeScript)                                     │
│  User types message and presses Enter                           │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       │ invoke("send_message", { session_id, message })
                       │
┌──────────────────────▼──────────────────────────────────────────┐
│ TAURI COMMAND / REST API                                        │
│  send_message(session_id, message, conversation_history)       │
└──────────────────────┬──────────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────────┐
│ BACKEND (Rust)                                                  │
│ 1. Parse @-mentions from message                                │
│    "Check @src/main.rs" → ContentBlocks[Text, ResourceLink]    │
│                                                                  │
│ 2. Create SessionPromptParams with ContentBlocks               │
│                                                                  │
│ 3. Wrap in JSON-RPC Request:                                    │
│    { "jsonrpc": "2.0", "id": 1001,                            │
│      "method": "session/prompt",                               │
│      "params": { "sessionId": "...", "prompt": [...] } }       │
│                                                                  │
│ 4. Send to CLI via message_sender channel                      │
└──────────────────────┬──────────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────────┐
│ HANDLE_SESSION_IO_INTERNAL (async task)                        │
│  • tokio::select! multiplexes:                                  │
│    - message_rx.recv() → send to CLI stdin                     │
│    - reader.read_line() → parse CLI output                     │
│                                                                  │
│  5. I/O handler receives JSON lines from CLI stdout            │
│                                                                  │
│  6. For each line, call handle_cli_output_line()               │
└──────────────────────┬──────────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────────┐
│ HANDLE_CLI_OUTPUT_LINE                                          │
│  Parse JSON from CLI output line                               │
│                                                                  │
│  7. Match method field:                                         │
│                                                                  │
│     a) "session/update" with AgentMessageChunk                 │
│        → Extract text content                                   │
│        → Send InternalEvent::GeminiOutput                      │
│        → event_tx.send(InternalEvent {                         │
│            GeminiOutput {                                       │
│              session_id: "conv-123",                           │
│              payload: GeminiOutputPayload { text: "..." }      │
│            }                                                    │
│          })                                                     │
│                                                                  │
│     b) "session/update" with ToolCall                          │
│        → Send InternalEvent::AcpSessionUpdate                  │
│        → event_tx.send(InternalEvent {                         │
│            AcpSessionUpdate {                                  │
│              session_id: "conv-123",                           │
│              update: SessionUpdate::ToolCall { ... }           │
│            }                                                    │
│          })                                                     │
│                                                                  │
│     c) "session/request_permission"                            │
│        → Send InternalEvent::AcpPermissionRequest              │
│        → Waits for user response (goes to Frontend)            │
│        → User approves/rejects                                  │
│        → Frontend sends confirmation back                      │
│        → Backend sends permission response to CLI             │
└──────────────────────┬──────────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────────┐
│ EVENT FORWARDING TASK (async task)                             │
│  Receives InternalEvent from event_tx mpsc channel             │
│                                                                  │
│  8. Match event type and convert to frontend event             │
│                                                                  │
│     InternalEvent::GeminiOutput { session_id, payload }        │
│       → emitter.emit("ai-output-{session_id}", payload.text)  │
│                                                                  │
│     InternalEvent::AcpSessionUpdate { session_id, update }     │
│       → emitter.emit("acp-session-update-{session_id}", update)│
│                                                                  │
│     InternalEvent::AcpPermissionRequest { ... }                │
│       → emitter.emit("acp-permission-request-...", ...)        │
└──────────────────────┬──────────────────────────────────────────┘
                       │
        ┌──────────────┴──────────────┐
        │                             │
┌───────▼─────────────┐    ┌─────────▼──────────────┐
│ TAURI EVENT SYSTEM  │    │ WEBSOCKET BROADCAST    │
│ (Desktop)           │    │ (Web)                  │
│ app_handle.emit()   │    │ ws_manager.broadcast() │
└───────┬─────────────┘    └─────────┬──────────────┘
        │                             │
        │                             │
┌───────▼─────────────────────────────▼──────────────┐
│ FRONTEND EVENT LISTENERS                           │
│ listen("ai-output-{sid}", callback)                │
│ listen("acp-session-update-{sid}", callback)       │
│                                                    │
│ 9. Frontend receives event and updates UI:         │
│    - Append text to message display                │
│    - Show tool call with approval buttons           │
│    - Display thinking/reasoning                    │
└────────────────────────────────────────────────────┘
```

### Request ID Tracking

**Line 303-308 in lib.rs:**
```rust
let request_id = {
    let mut id_guard = self.next_request_id.lock().unwrap();
    let id = *id_guard;
    *id_guard += 1;
    id
};
```

Each JSON-RPC request gets a unique ID for correlation. The response from the CLI will have matching ID, allowing the backend to correlate responses even if they arrive out of order.

---

## 7. Cross-Module Interactions

### Session ↔ Events
- Session I/O handler reads from CLI
- Parses output and creates InternalEvents
- Sends via event_tx to Event Forwarding task
- Event system emits to frontend via EventEmitter

### Backend ↔ Session Manager
- Backend holds SessionManager with all active sessions
- When message received, backend looks up session by conversation_id
- Gets message_sender (mpsc channel) to send JSON-RPC request
- Session I/O handler reads response from stdout

### Session ↔ RPC Logger
- Each session has associated RpcLogger
- Logs all JSON-RPC messages to file in `~/.gemini-cli-desktop/projects/{hash}/`
- FileRpcLogger creates SHA256 hash of working directory for log organization

### Environmental Isolation (Security)
- SessionEnvironment holds Vec<EnvVarGuard>
- Each guard sets and automatically clears an environment variable
- Prevents API key leakage between sessions or to other processes
- Uses RAII pattern (Drop trait) for guaranteed cleanup

---

## 8. Error Handling & Resilience

### JSON-RPC Response Validation
**Location:** session/mod.rs lines 440-448

```rust
if let Some(error) = &response.error {
    anyhow::bail!("CLI Error: {error:?}");
}
```

### Retry Logic (Initialize Phase)
**Location:** session/mod.rs lines 972-1007

```rust
const MAX_RETRIES: u32 = 20;
loop {
    retries += 1;
    if retries == MAX_RETRIES {
        anyhow::bail!("Max number of retries reached");
    }
    // Send initialize request with retry
    // Increased from 5 to 20 retries for slower startups
}
```

### CLI Availability Check
**Location:** session/mod.rs lines 793-863

Pre-flight validation before spawning CLI process:
```rust
let test_result = std::process::Command::new("cmd.exe")  // or "sh"
    .args(["/C", cli_name, "--version"])
    .output()
    .await;

match test_result {
    Ok(output) if output.status.success() => { /* CLI available */ }
    Err(e) => anyhow::bail!("CLI not found or not executable")
}
```

### Session Lifecycle Management
**Location:** session/mod.rs lines 1344-1361

When I/O handler exits (EOF or error), session is marked as INACTIVE:
```rust
if let Some(session) = processes_guard.get_mut(&session_id) {
    session.is_alive = false;
    session.stdin = None;
    session.message_sender = None;
}
```

---

## 9. Multi-Backend Support

### Command Construction by Backend Type

**Gemini CLI** (Primary):
```bash
gemini --model gemini-2.0-flash-exp --experimental-acp [--yolo]
```

**Qwen Code:**
```bash
qwen --experimental-acp [--yolo]
```

**LLxprt Code** (New):
```bash
llxprt --experimental-acp --provider anthropic --model claude-3-5-sonnet --baseurl [optional]
```

### Provider Mapping
LLxprt providers are mapped in session initialization:
- OpenRouter → OpenAI (uses openrouter.ai/api/v1 as base URL)
- Custom → Uses provided base URL with OPENAI_API_KEY

### Environment Variable Setup Per Backend

**Location:** session/mod.rs lines 59-172 (SessionEnvironment methods)

| Provider | Env Var | Set By |
|----------|---------|--------|
| Anthropic | ANTHROPIC_API_KEY | setup_llxprt() |
| OpenAI | OPENAI_API_KEY | setup_llxprt(), setup_qwen() |
| OpenRouter | OPENAI_API_KEY + OPENAI_BASE_URL | setup_llxprt() |
| Gemini | GEMINI_API_KEY | setup_gemini() |
| Qwen | OPENAI_API_KEY + OPENAI_BASE_URL + OPENAI_MODEL | setup_qwen() |
| Groq | GROQ_API_KEY | setup_llxprt() |
| Together | TOGETHER_API_KEY | setup_llxprt() |
| xAI | X_API_KEY | setup_llxprt() |

---

## 10. Security Considerations

### API Key Masking
**Location:** session/mod.rs (masked during logging)

Keys are masked in logs as: `sk-a...xyz` (first 4 + last 4 characters)

### SSRF Protection
URL validation in base_url field:
- HTTPS enforcement (except localhost in dev)
- Private IP blocking (10.x, 172.16.x, 192.168.x)
- Cloud metadata endpoint blocking
- URL length validation (max 500 chars)

### Command Execution Security
**Location:** lib.rs lines 476-551 (`execute_confirmed_command`)

- Security filtering delegated to underlying CLIs (Gemini CLI, Qwen Code, LLxprt)
- User approval workflow through tool call confirmation
- Commands executed via `sh -c` (Unix) or `cmd.exe /C` (Windows)

### Windows-Specific: No Console Window Flash
**Location:** Multiple files (lib.rs, session/mod.rs)

```rust
#[cfg(windows)]
command.creation_flags(0x08000000);  // CREATE_NO_WINDOW
```

Prevents console windows from flashing during command execution.

---

## Summary

The Gemini CLI Desktop backend is a sophisticated, multi-layered system:

1. **GeminiBackend** acts as the facade, coordinating all operations
2. **SessionManager** maintains active CLI processes and their state
3. **ACP Protocol** enables structured, bidirectional communication
4. **Event System** decouples CLI output from frontend delivery
5. **I/O Handler** multiplexes user messages with CLI responses
6. **API Layer** exposes functionality via Tauri (desktop) or Rocket (web)

The architecture supports concurrent sessions, multiple backends (Gemini/Qwen/LLxprt), real-time streaming, tool call confirmation workflows, and comprehensive logging—all while maintaining security through API key isolation and RAII cleanup.
