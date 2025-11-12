# FastAPI 遷移規劃指南

**版本**: 1.0.0
**日期**: 2025-11-12
**目標**: 將 Gemini CLI Desktop Web 伺服器從 Rocket 遷移至 FastAPI

---

## 目錄

1. [執行摘要](#執行摘要)
2. [遷移動機](#遷移動機)
3. [技術架構對比](#技術架構對比)
4. [ACP 協議實現詳解](#acp-協議實現詳解)
5. [WebSocket 整合方案](#websocket-整合方案)
6. [API 路由映射](#api-路由映射)
7. [事件發射器系統](#事件發射器系統)
8. [實作步驟](#實作步驟)
9. [測試策略](#測試策略)
10. [部署計劃](#部署計劃)
11. [風險評估與緩解](#風險評估與緩解)
12. [效能考量](#效能考量)
13. [向後相容性](#向後相容性)
14. [附錄](#附錄)

---

## 執行摘要

本文件詳細說明將 Gemini CLI Desktop 的 Web 伺服器從 Rust Rocket 框架遷移至 Python FastAPI 框架的完整計劃。遷移的核心重點包括:

- **ACP 協議** (Agent Communication Protocol) 的完整移植
- **WebSocket 即時通訊**系統的重建
- **統一 API 介面**的維護
- **事件發射器**架構的重新實現
- **效能與可維護性**的平衡

### 預期成果

- ✅ **更快的開發迭代**: Python 生態系的靈活性
- ✅ **更好的整合性**: 與 Python AI 工具鏈無縫整合
- ✅ **降低維護成本**: 統一技術堆疊
- ✅ **保持向後相容**: 所有現有功能保持不變
- ✅ **效能持平或提升**: 通過適當的最佳化

---

## 遷移動機

### 當前挑戰

1. **技術堆疊分裂**
   - 後端: Rust (Rocket)
   - CLI 整合: 需要處理 Python/Node.js 工具
   - 前端: TypeScript/React
   - 維護需要多語言專業知識

2. **開發速度**
   - Rust 編譯時間較長
   - 型別系統雖嚴格但影響迭代速度
   - FastAPI 提供自動文檔生成

3. **生態系整合**
   - AI/ML 工具主要使用 Python
   - FastAPI 與 LangChain、OpenAI SDK 等無縫整合
   - 更豐富的 Python 套件生態系

### FastAPI 優勢

| 特性 | Rocket | FastAPI |
|------|--------|---------|
| **效能** | 極高 | 高 (略低於 Rocket) |
| **開發速度** | 中等 | 極快 |
| **自動文檔** | 手動 | 自動 (OpenAPI) |
| **非同步支援** | ✅ | ✅ |
| **型別檢查** | 編譯時 | 執行時 + 靜態檢查 |
| **WebSocket** | rocket-ws | 原生支援 |
| **生態系整合** | 中等 | 極佳 (Python) |
| **學習曲線** | 陡峭 | 平緩 |

---

## 技術架構對比

### 當前架構 (Rocket)

```
┌─────────────────────────────────────────────────┐
│                  Rocket Server                  │
│                   (Port 1858)                   │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌─────────────────┐     ┌──────────────────┐ │
│  │  REST API       │     │  WebSocket       │ │
│  │  Routes         │     │  Handler         │ │
│  │  (30+ 端點)     │     │  (/api/ws)       │ │
│  └────────┬────────┘     └────────┬─────────┘ │
│           │                       │            │
│           └───────┬───────────────┘            │
│                   │                            │
│         ┌─────────▼──────────┐                 │
│         │  WebSocketManager  │                 │
│         │  - 連線管理        │                 │
│         │  - 事件廣播        │                 │
│         │  - 訊息序列化      │                 │
│         └─────────┬──────────┘                 │
│                   │                            │
│         ┌─────────▼──────────┐                 │
│         │ WebSocketsEvent    │                 │
│         │ Emitter            │                 │
│         │ (實現EventEmitter) │                 │
│         └─────────┬──────────┘                 │
│                   │                            │
│         ┌─────────▼──────────┐                 │
│         │  GeminiBackend     │                 │
│         │  - SessionManager  │                 │
│         │  - ACP 協議        │                 │
│         │  - CLI 整合        │                 │
│         └────────────────────┘                 │
│                                                 │
└─────────────────────────────────────────────────┘
```

### 目標架構 (FastAPI)

```
┌─────────────────────────────────────────────────┐
│                FastAPI Server                   │
│                  (Port 1858)                    │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌─────────────────┐     ┌──────────────────┐ │
│  │  REST API       │     │  WebSocket       │ │
│  │  Routers        │     │  Endpoint        │ │
│  │  (使用 APIRouter)│     │  (原生支援)      │ │
│  └────────┬────────┘     └────────┬─────────┘ │
│           │                       │            │
│           └───────┬───────────────┘            │
│                   │                            │
│         ┌─────────▼──────────┐                 │
│         │ ConnectionManager  │                 │
│         │ - asyncio 管理     │                 │
│         │ - 廣播隊列         │                 │
│         │ - 連線追蹤         │                 │
│         └─────────┬──────────┘                 │
│                   │                            │
│         ┌─────────▼──────────┐                 │
│         │  EventEmitter      │                 │
│         │  (Python 實現)     │                 │
│         └─────────┬──────────┘                 │
│                   │                            │
│         ┌─────────▼──────────┐                 │
│         │  GeminiBackend     │                 │
│         │  - SessionManager  │                 │
│         │  - ACP Protocol    │                 │
│         │  - CLI Integration │                 │
│         └────────────────────┘                 │
│                                                 │
└─────────────────────────────────────────────────┘
```

---

## ACP 協議實現詳解

Agent Communication Protocol (ACP) 是本專案的核心通訊協議,基於 JSON-RPC 2.0 標準。

### 協議概述

ACP 協議定義了以下核心流程:

```
客戶端                           伺服器
  │                                │
  │──────► initialize ────────────►│
  │                                │
  │◄─────── InitializeResult ─────│
  │                                │
  │──────► authenticate ──────────►│
  │                                │
  │◄─────── AuthResult ────────────│
  │                                │
  │──────► session/new ───────────►│
  │                                │
  │◄─────── SessionNewResult ─────│
  │                                │
  │──────► session/prompt ────────►│
  │                                │
  │◄─────── session/update ───────│ (串流)
  │◄─────── session/update ───────│ (串流)
  │◄─────── request_permission ───│
  │                                │
  │──────► permission_response ───►│
  │                                │
  │◄─────── SessionPromptResult ──│
  │                                │
```

### 核心資料結構

#### 1. 初始化請求

**Rust 實現** (`crates/backend/src/acp/mod.rs:7-28`):
```rust
#[derive(Debug, Serialize, Deserialize)]
pub struct InitializeParams {
    #[serde(rename = "protocolVersion")]
    pub protocol_version: u32,
    #[serde(rename = "clientCapabilities")]
    pub client_capabilities: ClientCapabilities,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct ClientCapabilities {
    pub fs: FileSystemCapabilities,
}

#[derive(Debug, Serialize, Deserialize)]
pub struct FileSystemCapabilities {
    #[serde(rename = "readTextFile")]
    pub read_text_file: bool,
    #[serde(rename = "writeTextFile")]
    pub write_text_file: bool,
}
```

**FastAPI 實現** (目標):
```python
from pydantic import BaseModel, Field
from typing import Optional

class FileSystemCapabilities(BaseModel):
    read_text_file: bool = Field(..., alias="readTextFile")
    write_text_file: bool = Field(..., alias="writeTextFile")

    class Config:
        populate_by_name = True  # 允許使用別名

class ClientCapabilities(BaseModel):
    fs: FileSystemCapabilities

class InitializeParams(BaseModel):
    protocol_version: int = Field(..., alias="protocolVersion")
    client_capabilities: ClientCapabilities = Field(..., alias="clientCapabilities")

    class Config:
        populate_by_name = True
```

#### 2. 會話更新

**Rust 實現** (`crates/backend/src/acp/mod.rs:121-153`):
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "sessionUpdate", rename_all = "snake_case")]
pub enum SessionUpdate {
    #[serde(rename = "agent_message_chunk")]
    AgentMessageChunk { content: ContentBlock },

    #[serde(rename = "agent_thought_chunk")]
    AgentThoughtChunk { content: ContentBlock },

    #[serde(rename = "tool_call")]
    ToolCall {
        #[serde(rename = "toolCallId")]
        tool_call_id: String,
        status: ToolCallStatus,
        title: String,
        content: Vec<ToolCallContentItem>,
        locations: Vec<Location>,
        kind: ToolCallKind,
        #[serde(rename = "serverName", skip_serializing_if = "Option::is_none")]
        server_name: Option<String>,
        #[serde(rename = "toolName", skip_serializing_if = "Option::is_none")]
        tool_name: Option<String>,
    },

    #[serde(rename = "tool_call_update")]
    ToolCallUpdate { /* ... */ },
}
```

**FastAPI 實現** (目標):
```python
from enum import Enum
from typing import List, Optional, Union
from pydantic import BaseModel, Field

class ToolCallStatus(str, Enum):
    PENDING = "pending"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"
    FAILED = "failed"

class ToolCallKind(str, Enum):
    READ = "read"
    EDIT = "edit"
    EXECUTE = "execute"
    SEARCH = "search"
    FETCH = "fetch"
    OTHER = "other"

class ContentBlock(BaseModel):
    # 使用 Union 來表示不同類型的內容
    type: str
    text: Optional[str] = None
    data: Optional[str] = None
    mime_type: Optional[str] = Field(None, alias="mimeType")
    uri: Optional[str] = None
    name: Optional[str] = None

    class Config:
        populate_by_name = True

class Location(BaseModel):
    path: str
    line: Optional[int] = None
    column: Optional[int] = None

class ToolCallContentItem(BaseModel):
    type: str
    content: Optional[ContentBlock] = None
    path: Optional[str] = None
    old_text: Optional[str] = Field(None, alias="oldText")
    new_text: Optional[str] = Field(None, alias="newText")

    class Config:
        populate_by_name = True

class AgentMessageChunkUpdate(BaseModel):
    session_update: str = Field("agent_message_chunk", alias="sessionUpdate")
    content: ContentBlock

    class Config:
        populate_by_name = True

class AgentThoughtChunkUpdate(BaseModel):
    session_update: str = Field("agent_thought_chunk", alias="sessionUpdate")
    content: ContentBlock

    class Config:
        populate_by_name = True

class ToolCallUpdate(BaseModel):
    session_update: str = Field("tool_call", alias="sessionUpdate")
    tool_call_id: str = Field(..., alias="toolCallId")
    status: ToolCallStatus
    title: str
    content: List[ToolCallContentItem]
    locations: List[Location]
    kind: ToolCallKind
    server_name: Optional[str] = Field(None, alias="serverName")
    tool_name: Optional[str] = Field(None, alias="toolName")

    class Config:
        populate_by_name = True

# 使用 Union 來表示不同類型的更新
SessionUpdate = Union[
    AgentMessageChunkUpdate,
    AgentThoughtChunkUpdate,
    ToolCallUpdate,
    # ... 其他類型
]
```

#### 3. 權限請求

**Rust 實現** (`crates/backend/src/acp/mod.rs:220-262`):
```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SessionRequestPermissionParams {
    #[serde(rename = "sessionId")]
    pub session_id: String,
    pub options: Vec<PermissionOption>,
    #[serde(rename = "toolCall")]
    pub tool_call: PermissionToolCall,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct PermissionOption {
    #[serde(rename = "optionId")]
    pub option_id: String,
    pub name: String,
    pub kind: PermissionOptionKind,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum PermissionOptionKind {
    AllowOnce,
    AllowAlways,
    RejectOnce,
    RejectAlways,
}
```

**FastAPI 實現** (目標):
```python
class PermissionOptionKind(str, Enum):
    ALLOW_ONCE = "allow_once"
    ALLOW_ALWAYS = "allow_always"
    REJECT_ONCE = "reject_once"
    REJECT_ALWAYS = "reject_always"

class PermissionOption(BaseModel):
    option_id: str = Field(..., alias="optionId")
    name: str
    kind: PermissionOptionKind

    class Config:
        populate_by_name = True

class PermissionToolCall(BaseModel):
    tool_call_id: str = Field(..., alias="toolCallId")
    status: ToolCallStatus
    title: str
    content: List[ToolCallContentItem]
    locations: List[Location]
    kind: ToolCallKind
    server_name: Optional[str] = Field(None, alias="serverName")
    tool_name: Optional[str] = Field(None, alias="toolName")

    class Config:
        populate_by_name = True

class SessionRequestPermissionParams(BaseModel):
    session_id: str = Field(..., alias="sessionId")
    options: List[PermissionOption]
    tool_call: PermissionToolCall = Field(..., alias="toolCall")

    class Config:
        populate_by_name = True
```

### JSON-RPC 2.0 包裝器

**FastAPI 實現**:
```python
from typing import Any, Optional, Union
from pydantic import BaseModel

class JsonRpcRequest(BaseModel):
    jsonrpc: str = "2.0"
    id: Union[int, str]
    method: str
    params: Any

class JsonRpcError(BaseModel):
    code: int
    message: str
    data: Optional[Any] = None

class JsonRpcResponse(BaseModel):
    jsonrpc: str = "2.0"
    id: Union[int, str]
    result: Optional[Any] = None
    error: Optional[JsonRpcError] = None

# 錯誤代碼常量
class JsonRpcErrorCodes:
    PARSE_ERROR = -32700
    INVALID_REQUEST = -32600
    METHOD_NOT_FOUND = -32601
    INVALID_PARAMS = -32602
    INTERNAL_ERROR = -32603

    # ACP 特定錯誤代碼
    SESSION_NOT_FOUND = -32001
    AUTHENTICATION_FAILED = -32002
    PERMISSION_DENIED = -32003
    TOOL_EXECUTION_FAILED = -32004
```

---

## WebSocket 整合方案

### 當前實現分析

**Rocket WebSocket 實現** (`crates/server/src/main.rs:30-126`):

```rust
#[derive(Clone)]
pub struct WebSocketManager {
    connections: Arc<Mutex<Vec<tokio_mpsc::UnboundedSender<String>>>>,
    connection_counter: Arc<AtomicU64>,
}

impl WebSocketManager {
    pub async fn add_connection(&self, sender: tokio_mpsc::UnboundedSender<String>) -> u64 {
        let connection_id = self.connection_counter.fetch_add(1, Ordering::SeqCst);
        let mut connections = self.connections.lock().await;
        connections.push(sender);
        println!("📡 WebSocket connection added (ID: {})", connection_id);
        connection_id
    }

    pub async fn broadcast(&self, message: String) -> anyhow::Result<()> {
        let mut connections = self.connections.lock().await;
        let mut failed_indices = Vec::new();

        for (i, sender) in connections.iter().enumerate() {
            if sender.send(message.clone()).is_err() {
                failed_indices.push(i);
            }
        }

        for &i in failed_indices.iter().rev() {
            connections.remove(i);
        }

        Ok(())
    }
}
```

### FastAPI WebSocket 實現

#### 1. 連線管理器

```python
from fastapi import WebSocket, WebSocketDisconnect
from typing import List, Dict
import asyncio
import json
from datetime import datetime

class ConnectionManager:
    """管理 WebSocket 連線的中央管理器"""

    def __init__(self):
        # 使用字典存儲連線,以連線 ID 為鍵
        self.active_connections: Dict[str, WebSocket] = {}
        self.connection_counter: int = 0
        self.lock = asyncio.Lock()
        # 廣播隊列
        self.broadcast_queue: asyncio.Queue = asyncio.Queue()
        # 啟動廣播處理器
        asyncio.create_task(self._broadcast_worker())

    async def connect(self, websocket: WebSocket) -> str:
        """接受新的 WebSocket 連線"""
        await websocket.accept()

        async with self.lock:
            connection_id = f"ws_{self.connection_counter}"
            self.connection_counter += 1
            self.active_connections[connection_id] = websocket

        print(f"📡 WebSocket connection added (ID: {connection_id}). "
              f"Total connections: {len(self.active_connections)}")

        return connection_id

    async def disconnect(self, connection_id: str):
        """移除 WebSocket 連線"""
        async with self.lock:
            if connection_id in self.active_connections:
                del self.active_connections[connection_id]
                print(f"📡 WebSocket connection removed (ID: {connection_id}). "
                      f"Total connections: {len(self.active_connections)}")

    async def broadcast(self, message: dict):
        """廣播訊息到所有連線的客戶端"""
        await self.broadcast_queue.put(message)

    async def _broadcast_worker(self):
        """後台工作器處理廣播隊列"""
        while True:
            try:
                message = await self.broadcast_queue.get()
                await self._do_broadcast(message)
            except Exception as e:
                print(f"❌ Broadcast worker error: {e}")

    async def _do_broadcast(self, message: dict):
        """實際執行廣播"""
        # 序列化訊息
        message_json = json.dumps(message)

        # 追蹤失敗的連線
        disconnected = []

        # 複製連線列表以避免迭代時修改
        async with self.lock:
            connections = list(self.active_connections.items())

        # 向所有連線發送訊息
        for conn_id, websocket in connections:
            try:
                await websocket.send_text(message_json)
            except Exception as e:
                print(f"⚠️  Failed to send to {conn_id}: {e}")
                disconnected.append(conn_id)

        # 移除失敗的連線
        if disconnected:
            async with self.lock:
                for conn_id in disconnected:
                    if conn_id in self.active_connections:
                        del self.active_connections[conn_id]
            print(f"📡 Removed {len(disconnected)} dead connections. "
                  f"Active: {len(self.active_connections)}")

    async def send_personal_message(self, message: dict, connection_id: str):
        """向特定連線發送訊息"""
        async with self.lock:
            websocket = self.active_connections.get(connection_id)

        if websocket:
            try:
                await websocket.send_json(message)
            except Exception as e:
                print(f"⚠️  Failed to send personal message to {connection_id}: {e}")
                await self.disconnect(connection_id)

    def get_connection_count(self) -> int:
        """取得活躍連線數"""
        return len(self.active_connections)

    async def close_all(self):
        """關閉所有連線"""
        print(f"📡 Closing {len(self.active_connections)} WebSocket connections")

        async with self.lock:
            for conn_id, websocket in list(self.active_connections.items()):
                try:
                    await websocket.close()
                except Exception as e:
                    print(f"⚠️  Error closing {conn_id}: {e}")

            self.active_connections.clear()

# 全域連線管理器實例
manager = ConnectionManager()
```

#### 2. WebSocket 端點

```python
from fastapi import APIRouter, WebSocket, WebSocketDisconnect
from typing import Optional

router = APIRouter()

@router.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    """WebSocket 連線端點"""
    connection_id: Optional[str] = None

    try:
        # 接受連線
        connection_id = await manager.connect(websocket)

        # 發送歡迎訊息
        await manager.send_personal_message(
            {
                "event": "connected",
                "payload": {
                    "connectionId": connection_id,
                    "timestamp": datetime.now().isoformat()
                },
                "sequence": 0
            },
            connection_id
        )

        # 保持連線活躍
        while True:
            try:
                # 接收來自客戶端的訊息 (心跳檢測)
                data = await websocket.receive_text()

                # 處理心跳或其他客戶端訊息
                if data == "ping":
                    await manager.send_personal_message(
                        {"event": "pong", "payload": {}, "sequence": 0},
                        connection_id
                    )

            except WebSocketDisconnect:
                print(f"📡 WebSocket disconnected: {connection_id}")
                break
            except Exception as e:
                print(f"❌ Error in WebSocket loop: {e}")
                break

    except Exception as e:
        print(f"❌ WebSocket connection error: {e}")

    finally:
        # 清理連線
        if connection_id:
            await manager.disconnect(connection_id)
```

#### 3. 事件發射器整合

```python
from typing import Any, Protocol
import json

class EventEmitter(Protocol):
    """事件發射器協議"""

    async def emit(self, event: str, payload: Any) -> None:
        """發射事件到所有訂閱者"""
        ...

class WebSocketEventEmitter:
    """基於 WebSocket 的事件發射器"""

    def __init__(self, connection_manager: ConnectionManager):
        self.manager = connection_manager
        self.sequence_counter = 0
        self.lock = asyncio.Lock()

    async def emit(self, event: str, payload: Any) -> None:
        """
        發射事件到所有連接的 WebSocket 客戶端

        Args:
            event: 事件名稱 (例如: "cli-io-session123")
            payload: 事件資料 (將被序列化為 JSON)
        """
        try:
            # 取得序列號
            async with self.lock:
                sequence = self.sequence_counter
                self.sequence_counter += 1

            # 構建 WebSocket 事件訊息
            message = {
                "event": event,
                "payload": payload,
                "sequence": sequence
            }

            # 廣播到所有連線
            await self.manager.broadcast(message)

        except Exception as e:
            print(f"❌ Failed to emit event '{event}': {e}")
            raise

# 全域事件發射器
event_emitter = WebSocketEventEmitter(manager)
```

### WebSocket 訊息格式

所有 WebSocket 訊息遵循以下格式:

```json
{
  "event": "事件名稱",
  "payload": {
    // 事件特定的資料
  },
  "sequence": 序列號
}
```

**事件類型範例**:

1. **CLI I/O 事件**:
```json
{
  "event": "cli-io-session123",
  "payload": {
    "ioType": "stdout",
    "data": "命令輸出內容"
  },
  "sequence": 42
}
```

2. **Gemini 輸出事件**:
```json
{
  "event": "gemini-output-session123",
  "payload": {
    "text": "AI 回應內容"
  },
  "sequence": 43
}
```

3. **工具呼叫事件**:
```json
{
  "event": "gemini-tool-call-session123",
  "payload": {
    "toolCallId": "call_123",
    "status": "pending",
    "title": "讀取檔案: config.json",
    "content": [/* ... */],
    "locations": [/* ... */],
    "kind": "read"
  },
  "sequence": 44
}
```

---

## API 路由映射

### 完整路由對照表

| Rocket 路由 | HTTP 方法 | FastAPI 路由 | 狀態 |
|------------|----------|-------------|------|
| `/projects` | GET | `/api/projects` | ✅ 直接映射 |
| `/projects-enriched` | GET | `/api/projects-enriched` | ✅ 直接映射 |
| `/project` | GET | `/api/project` | ✅ 直接映射 |
| `/projects/<id>/discussions` | GET | `/api/projects/{id}/discussions` | ⚠️ 路徑參數語法變更 |
| `/recent-chats` | GET | `/api/recent-chats` | ✅ 直接映射 |
| `/search-chats` | POST | `/api/search-chats` | ✅ 直接映射 |
| `/conversations/<id>` | GET | `/api/conversations/{id}` | ⚠️ 路徑參數語法變更 |
| `/conversations/<id>/export` | POST | `/api/conversations/{id}/export` | ⚠️ 路徑參數語法變更 |
| `/check-cli-installed` | GET | `/api/check-cli-installed` | ✅ 直接映射 |
| `/start-session` | POST | `/api/start-session` | ✅ 直接映射 |
| `/send-message` | POST | `/api/send-message` | ✅ 直接映射 |
| `/process-statuses` | GET | `/api/process-statuses` | ✅ 直接映射 |
| `/kill-process` | POST | `/api/kill-process` | ✅ 直接映射 |
| `/tool-confirmation` | POST | `/api/tool-confirmation` | ✅ 直接映射 |
| `/execute-command` | POST | `/api/execute-command` | ✅ 直接映射 |
| `/generate-title` | POST | `/api/generate-title` | ✅ 直接映射 |
| `/validate-directory` | POST | `/api/validate-directory` | ✅ 直接映射 |
| `/is-home-directory` | POST | `/api/is-home-directory` | ✅ 直接映射 |
| `/get-home-directory` | GET | `/api/get-home-directory` | ✅ 直接映射 |
| `/get-parent-directory` | POST | `/api/get-parent-directory` | ✅ 直接映射 |
| `/list-directory` | POST | `/api/list-directory` | ✅ 直接映射 |
| `/list-files-recursive` | POST | `/api/list-files-recursive` | ✅ 直接映射 |
| `/list-volumes` | GET | `/api/list-volumes` | ✅ 直接映射 |
| `/get-git-info` | POST | `/api/get-git-info` | ✅ 直接映射 |
| `/read-file-content` | POST | `/api/read-file-content` | ✅ 直接映射 |
| `/read-binary-file-as-base64` | POST | `/api/read-binary-file-as-base64` | ✅ 直接映射 |
| `/get-canonical-path` | POST | `/api/get-canonical-path` | ✅ 直接映射 |
| `/read-file-content-with-options` | POST | `/api/read-file-content-with-options` | ✅ 直接映射 |
| `/write-file-content` | POST | `/api/write-file-content` | ✅ 直接映射 |
| `/ws` | WebSocket | `/api/ws` | ⚠️ 使用 FastAPI 原生 WebSocket |

### FastAPI 路由實現範例

#### 1. 專案管理路由

```python
from fastapi import APIRouter, Query, HTTPException
from typing import Optional
from pydantic import BaseModel

router = APIRouter(prefix="/api", tags=["projects"])

class ProjectsResponse(BaseModel):
    items: List[dict]
    total: int
    limit: int
    offset: int

@router.get("/projects", response_model=ProjectsResponse)
async def list_projects(
    limit: Optional[int] = Query(25, ge=1, le=100),
    offset: Optional[int] = Query(0, ge=0)
):
    """
    列出所有專案

    - **limit**: 每頁項目數 (1-100)
    - **offset**: 分頁偏移量
    """
    try:
        # 呼叫後端邏輯
        result = await backend.list_projects(limit, offset)
        return result
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@router.get("/projects-enriched", response_model=List[EnrichedProject])
async def list_enriched_projects():
    """列出所有專案的詳細資訊"""
    try:
        projects = await backend.list_enriched_projects()
        return projects
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@router.get("/projects/{project_id}/discussions")
async def get_project_discussions(project_id: str):
    """取得特定專案的討論列表"""
    try:
        discussions = await backend.get_project_discussions(project_id)
        return discussions
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

#### 2. 會話管理路由

```python
from pydantic import BaseModel, Field
from typing import Optional, Dict, Any

class StartSessionRequest(BaseModel):
    session_id: str = Field(..., alias="sessionId")
    working_directory: Optional[str] = Field(None, alias="workingDirectory")
    model: Optional[str] = None
    backend_config: Optional[Dict[str, Any]] = Field(None, alias="backendConfig")
    gemini_auth: Optional[Dict[str, Any]] = Field(None, alias="geminiAuth")
    llxprt_config: Optional[Dict[str, Any]] = Field(None, alias="llxprtConfig")

    class Config:
        populate_by_name = True

class SendMessageRequest(BaseModel):
    session_id: str = Field(..., alias="sessionId")
    message: str
    conversation_history: str = Field(..., alias="conversationHistory")
    model: Optional[str] = None
    backend_config: Optional[Dict[str, Any]] = Field(None, alias="backendConfig")
    gemini_auth: Optional[Dict[str, Any]] = Field(None, alias="geminiAuth")

    class Config:
        populate_by_name = True

@router.post("/start-session")
async def start_session(request: StartSessionRequest):
    """啟動新的 CLI 會話"""
    try:
        await backend.start_session(
            session_id=request.session_id,
            working_directory=request.working_directory,
            model=request.model,
            backend_config=request.backend_config,
            gemini_auth=request.gemini_auth,
            llxprt_config=request.llxprt_config
        )
        return {"status": "success"}
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@router.post("/send-message")
async def send_message(request: SendMessageRequest):
    """向現有會話發送訊息"""
    try:
        await backend.send_message(
            session_id=request.session_id,
            message=request.message,
            conversation_history=request.conversation_history,
            model=request.model,
            backend_config=request.backend_config,
            gemini_auth=request.gemini_auth
        )
        return {"status": "success"}
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@router.get("/process-statuses")
async def get_process_statuses():
    """取得所有進程狀態"""
    try:
        statuses = await backend.get_process_statuses()
        return statuses
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@router.post("/kill-process")
async def kill_process(request: dict):
    """終止特定會話進程"""
    try:
        conversation_id = request.get("conversationId")
        if not conversation_id:
            raise HTTPException(status_code=400, detail="conversationId is required")

        await backend.kill_process(conversation_id)
        return {"status": "success"}
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

#### 3. 工具確認路由

```python
class ToolConfirmationRequest(BaseModel):
    session_id: str = Field(..., alias="sessionId")
    request_id: int = Field(..., alias="requestId")
    tool_call_id: str = Field(..., alias="toolCallId")
    outcome: str

    class Config:
        populate_by_name = True

@router.post("/tool-confirmation")
async def send_tool_call_confirmation(request: ToolConfirmationRequest):
    """發送工具呼叫確認回應"""
    try:
        await backend.handle_tool_confirmation(
            acp_session_id=request.session_id,
            request_id=request.request_id,
            tool_call_id=request.tool_call_id,
            outcome=request.outcome
        )
        return {"status": "success"}
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@router.post("/execute-command")
async def execute_confirmed_command(request: dict):
    """執行已確認的命令"""
    try:
        command = request.get("command")
        if not command:
            raise HTTPException(status_code=400, detail="command is required")

        result = await backend.execute_confirmed_command(command)
        return {"output": result}
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

---

## 事件發射器系統

### 架構設計

```
┌─────────────────────────────────────────────────────┐
│              GeminiBackend                          │
│  ┌────────────────────────────────────────────┐    │
│  │  事件方法                                   │    │
│  │  - emit_cli_io()                           │    │
│  │  - emit_gemini_output()                    │    │
│  │  - emit_tool_call()                        │    │
│  │  - emit_error()                            │    │
│  └────────────┬───────────────────────────────┘    │
│               │                                      │
│               ▼                                      │
│  ┌────────────────────────────────────────────┐    │
│  │  EventEmitter (介面)                       │    │
│  │  - emit(event: str, payload: Any)          │    │
│  └────────────┬───────────────────────────────┘    │
└───────────────┼──────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────┐
│       WebSocketEventEmitter (實現)                  │
│  ┌────────────────────────────────────────────┐    │
│  │  - 序列號管理                               │    │
│  │  - 訊息序列化                               │    │
│  │  - 事件廣播                                 │    │
│  └────────────┬───────────────────────────────┘    │
│               │                                      │
│               ▼                                      │
│  ┌────────────────────────────────────────────┐    │
│  │  ConnectionManager                         │    │
│  │  - WebSocket 連線池                        │    │
│  │  - 廣播隊列                                 │    │
│  │  - 失敗連線清理                             │    │
│  └────────────┬───────────────────────────────┘    │
└───────────────┼──────────────────────────────────────┘
                │
                ▼
       所有連接的 WebSocket 客戶端
```

### Python 實現

#### 1. 事件發射器協議

```python
from typing import Protocol, Any
from abc import abstractmethod

class EventEmitter(Protocol):
    """
    事件發射器協議

    定義了事件發射的標準介面,允許不同的實現方式
    """

    @abstractmethod
    async def emit(self, event: str, payload: Any) -> None:
        """
        發射事件

        Args:
            event: 事件名稱
            payload: 事件資料 (可以是任何可序列化的 Python 物件)
        """
        pass
```

#### 2. WebSocket 事件發射器實現

```python
import asyncio
import json
from typing import Any, Dict
from datetime import datetime

class WebSocketEventEmitter:
    """基於 WebSocket 的事件發射器實現"""

    def __init__(self, connection_manager: ConnectionManager):
        """
        初始化事件發射器

        Args:
            connection_manager: WebSocket 連線管理器
        """
        self.manager = connection_manager
        self.sequence_counter = 0
        self.lock = asyncio.Lock()

        # 事件統計
        self.stats = {
            "total_events": 0,
            "failed_events": 0,
            "events_by_type": {}
        }

    async def emit(self, event: str, payload: Any) -> None:
        """
        發射事件到所有連接的客戶端

        Args:
            event: 事件名稱 (例如: "cli-io-session123")
            payload: 事件資料

        Raises:
            Exception: 如果事件發射失敗
        """
        try:
            # 取得下一個序列號
            async with self.lock:
                sequence = self.sequence_counter
                self.sequence_counter += 1

            # 將 payload 轉換為可序列化的格式
            serializable_payload = self._make_serializable(payload)

            # 構建 WebSocket 事件訊息
            message = {
                "event": event,
                "payload": serializable_payload,
                "sequence": sequence,
                "timestamp": datetime.utcnow().isoformat()
            }

            # 廣播到所有連線
            await self.manager.broadcast(message)

            # 更新統計
            async with self.lock:
                self.stats["total_events"] += 1
                event_type = event.split("-")[0]
                self.stats["events_by_type"][event_type] = \
                    self.stats["events_by_type"].get(event_type, 0) + 1

            print(f"📡 Event emitted: {event} (sequence: {sequence})")

        except Exception as e:
            async with self.lock:
                self.stats["failed_events"] += 1

            print(f"❌ Failed to emit event '{event}': {e}")
            raise

    def _make_serializable(self, obj: Any) -> Any:
        """
        將物件轉換為 JSON 可序列化的格式

        Args:
            obj: 要轉換的物件

        Returns:
            可序列化的物件
        """
        # 如果是 Pydantic 模型
        if hasattr(obj, "model_dump"):
            return obj.model_dump(by_alias=True)

        # 如果是字典
        if isinstance(obj, dict):
            return {k: self._make_serializable(v) for k, v in obj.items()}

        # 如果是列表
        if isinstance(obj, (list, tuple)):
            return [self._make_serializable(item) for item in obj]

        # 基本類型直接返回
        if isinstance(obj, (str, int, float, bool, type(None))):
            return obj

        # 其他類型嘗試轉換為字串
        return str(obj)

    async def get_stats(self) -> Dict[str, Any]:
        """取得事件統計資訊"""
        async with self.lock:
            return self.stats.copy()
```

#### 3. 事件類型定義

```python
from typing import TypedDict, Literal, Optional
from enum import Enum

class CliIoType(str, Enum):
    """CLI I/O 類型"""
    STDOUT = "stdout"
    STDERR = "stderr"
    STDIN = "stdin"

class CliIoPayload(TypedDict):
    """CLI I/O 事件資料"""
    io_type: CliIoType
    data: str

class GeminiOutputPayload(TypedDict):
    """Gemini 輸出事件資料"""
    text: str

class GeminiThoughtPayload(TypedDict):
    """Gemini 思考事件資料"""
    thought: str

class ErrorPayload(TypedDict):
    """錯誤事件資料"""
    error: str

class ToolCallEvent(TypedDict):
    """工具呼叫事件"""
    tool_call_id: str
    status: str
    title: str
    content: list
    locations: list
    kind: str
    server_name: Optional[str]
    tool_name: Optional[str]

class ToolCallUpdate(TypedDict):
    """工具呼叫更新事件"""
    tool_call_id: str
    status: str
    content: list
    server_name: Optional[str]
    tool_name: Optional[str]
```

#### 4. 後端整合

```python
class GeminiBackend:
    """主要後端介面"""

    def __init__(self, emitter: EventEmitter):
        """
        初始化後端

        Args:
            emitter: 事件發射器實例
        """
        self.emitter = emitter
        self.session_manager = SessionManager()
        self.next_request_id = 1000
        self.touch_throttle = TouchThrottle(60)  # 60 秒節流

    async def emit_cli_io(
        self,
        session_id: str,
        io_type: CliIoType,
        data: str
    ) -> None:
        """發射 CLI I/O 事件"""
        payload: CliIoPayload = {
            "io_type": io_type,
            "data": data
        }
        await self.emitter.emit(f"cli-io-{session_id}", payload)

    async def emit_gemini_output(self, session_id: str, text: str) -> None:
        """發射 Gemini 輸出事件"""
        payload: GeminiOutputPayload = {"text": text}
        await self.emitter.emit(f"gemini-output-{session_id}", payload)

    async def emit_gemini_thought(self, session_id: str, thought: str) -> None:
        """發射 Gemini 思考事件"""
        payload: GeminiThoughtPayload = {"thought": thought}
        await self.emitter.emit(f"gemini-thought-{session_id}", payload)

    async def emit_tool_call(
        self,
        session_id: str,
        tool_call: ToolCallEvent
    ) -> None:
        """發射工具呼叫事件"""
        await self.emitter.emit(f"gemini-tool-call-{session_id}", tool_call)

    async def emit_tool_call_update(
        self,
        session_id: str,
        update: ToolCallUpdate
    ) -> None:
        """發射工具呼叫更新事件"""
        await self.emitter.emit(f"gemini-tool-call-update-{session_id}", update)

    async def emit_error(self, session_id: str, error: str) -> None:
        """發射錯誤事件"""
        payload: ErrorPayload = {"error": error}
        await self.emitter.emit(f"gemini-error-{session_id}", payload)
```

---

## 實作步驟

### 階段 1: 基礎設施準備 (第 1-2 週)

#### 1.1 專案結構建立

```
crates/server-fastapi/
├── pyproject.toml          # 專案配置
├── requirements.txt        # 依賴項
├── requirements-dev.txt    # 開發依賴項
├── .python-version        # Python 版本指定
├── src/
│   └── server_fastapi/
│       ├── __init__.py
│       ├── main.py        # FastAPI 應用入口
│       ├── config.py      # 配置管理
│       ├── models/        # Pydantic 模型
│       │   ├── __init__.py
│       │   ├── acp.py     # ACP 協議模型
│       │   ├── api.py     # API 請求/回應模型
│       │   └── events.py  # 事件模型
│       ├── routers/       # API 路由
│       │   ├── __init__.py
│       │   ├── projects.py
│       │   ├── sessions.py
│       │   ├── files.py
│       │   └── websocket.py
│       ├── services/      # 業務邏輯
│       │   ├── __init__.py
│       │   ├── backend.py
│       │   ├── session_manager.py
│       │   └── cli_integration.py
│       ├── websocket/     # WebSocket 管理
│       │   ├── __init__.py
│       │   ├── manager.py
│       │   └── emitter.py
│       └── utils/         # 工具函數
│           ├── __init__.py
│           └── serialization.py
└── tests/
    ├── __init__.py
    ├── test_acp.py
    ├── test_websocket.py
    └── test_api.py
```

#### 1.2 依賴項配置

**pyproject.toml**:
```toml
[project]
name = "gemini-cli-desktop-server-fastapi"
version = "0.1.0"
description = "FastAPI server for Gemini CLI Desktop"
requires-python = ">=3.11"

dependencies = [
    "fastapi>=0.109.0",
    "uvicorn[standard]>=0.27.0",
    "pydantic>=2.5.0",
    "pydantic-settings>=2.1.0",
    "python-multipart>=0.0.6",
    "websockets>=12.0",
    "aiofiles>=23.2.1",
    "orjson>=3.9.10",  # 更快的 JSON 序列化
]

[project.optional-dependencies]
dev = [
    "pytest>=7.4.0",
    "pytest-asyncio>=0.21.0",
    "pytest-cov>=4.1.0",
    "httpx>=0.26.0",
    "black>=23.12.0",
    "ruff>=0.1.0",
    "mypy>=1.7.0",
]

[tool.black]
line-length = 100
target-version = ['py311']

[tool.ruff]
line-length = 100
select = ["E", "F", "I", "N", "W"]

[tool.mypy]
python_version = "3.11"
strict = true
```

#### 1.3 核心配置

**config.py**:
```python
from pydantic_settings import BaseSettings
from typing import Optional

class Settings(BaseSettings):
    """應用程式設定"""

    # 伺服器配置
    host: str = "0.0.0.0"
    port: int = 1858
    reload: bool = False

    # CORS 配置
    allow_origins: list[str] = ["http://localhost:1420"]
    allow_credentials: bool = True
    allow_methods: list[str] = ["*"]
    allow_headers: list[str] = ["*"]

    # WebSocket 配置
    websocket_heartbeat_interval: int = 30
    websocket_timeout: int = 60

    # 日誌配置
    log_level: str = "INFO"

    class Config:
        env_prefix = "GEMINI_CLI_"
        env_file = ".env"

settings = Settings()
```

### 階段 2: ACP 協議實現 (第 3-4 週)

#### 2.1 ACP 模型定義

在 `src/server_fastapi/models/acp.py` 中實現所有 ACP 協議類型 (參考前面的詳細定義)。

#### 2.2 JSON-RPC 處理器

```python
from typing import Any, Optional, Union
from pydantic import BaseModel, Field
import logging

logger = logging.getLogger(__name__)

class JsonRpcHandler:
    """JSON-RPC 請求處理器"""

    def __init__(self):
        self.methods = {}

    def register_method(self, name: str, handler):
        """註冊 RPC 方法"""
        self.methods[name] = handler
        logger.info(f"Registered RPC method: {name}")

    async def handle_request(
        self,
        request: JsonRpcRequest
    ) -> JsonRpcResponse:
        """
        處理 JSON-RPC 請求

        Args:
            request: JSON-RPC 請求物件

        Returns:
            JSON-RPC 回應物件
        """
        try:
            # 檢查方法是否存在
            if request.method not in self.methods:
                return JsonRpcResponse(
                    jsonrpc="2.0",
                    id=request.id,
                    error=JsonRpcError(
                        code=JsonRpcErrorCodes.METHOD_NOT_FOUND,
                        message=f"Method not found: {request.method}"
                    )
                )

            # 執行方法
            handler = self.methods[request.method]
            result = await handler(request.params)

            # 返回成功回應
            return JsonRpcResponse(
                jsonrpc="2.0",
                id=request.id,
                result=result
            )

        except Exception as e:
            logger.error(f"Error handling RPC request: {e}", exc_info=True)

            return JsonRpcResponse(
                jsonrpc="2.0",
                id=request.id,
                error=JsonRpcError(
                    code=JsonRpcErrorCodes.INTERNAL_ERROR,
                    message=str(e)
                )
            )
```

### 階段 3: WebSocket 系統 (第 5-6 週)

實現完整的 WebSocket 管理系統 (參考前面的詳細實現)。

### 階段 4: API 路由實現 (第 7-10 週)

逐一實現所有 30+ API 端點,確保與 Rocket 版本的行為一致。

### 階段 5: 整合測試 (第 11-12 週)

#### 5.1 單元測試

```python
import pytest
from httpx import AsyncClient
from server_fastapi.main import app

@pytest.mark.asyncio
async def test_check_cli_installed():
    """測試 CLI 安裝檢查"""
    async with AsyncClient(app=app, base_url="http://test") as ac:
        response = await ac.get("/api/check-cli-installed")

    assert response.status_code == 200
    assert isinstance(response.json(), bool)

@pytest.mark.asyncio
async def test_websocket_connection():
    """測試 WebSocket 連線"""
    async with AsyncClient(app=app, base_url="http://test") as ac:
        async with ac.websocket_connect("/api/ws") as ws:
            # 接收歡迎訊息
            data = await ws.receive_json()
            assert data["event"] == "connected"

            # 發送心跳
            await ws.send_text("ping")

            # 接收心跳回應
            data = await ws.receive_json()
            assert data["event"] == "pong"
```

#### 5.2 整合測試

```python
@pytest.mark.asyncio
async def test_full_session_workflow():
    """測試完整的會話工作流程"""
    async with AsyncClient(app=app, base_url="http://test") as ac:
        # 1. 啟動會話
        response = await ac.post("/api/start-session", json={
            "sessionId": "test-session-123",
            "workingDirectory": "/tmp/test",
            "model": "gemini-2.0-flash-exp"
        })
        assert response.status_code == 200

        # 2. 發送訊息
        response = await ac.post("/api/send-message", json={
            "sessionId": "test-session-123",
            "message": "Hello, Gemini!",
            "conversationHistory": ""
        })
        assert response.status_code == 200

        # 3. 檢查進程狀態
        response = await ac.get("/api/process-statuses")
        assert response.status_code == 200
        statuses = response.json()
        assert any(s["conversation_id"] == "test-session-123" for s in statuses)

        # 4. 終止會話
        response = await ac.post("/api/kill-process", json={
            "conversationId": "test-session-123"
        })
        assert response.status_code == 200
```

### 階段 6: 效能最佳化 (第 13-14 週)

#### 6.1 效能測試

```python
import asyncio
import time
from typing import List

async def benchmark_websocket_broadcast():
    """測試 WebSocket 廣播效能"""
    # 建立多個連線
    num_connections = 100
    connections = []

    async with AsyncClient(app=app, base_url="http://test") as ac:
        # 建立連線
        for i in range(num_connections):
            ws = await ac.websocket_connect("/api/ws")
            connections.append(ws)

        # 測試廣播
        start_time = time.time()

        # 發送 1000 條訊息
        for i in range(1000):
            await manager.broadcast({
                "event": "test",
                "payload": {"index": i},
                "sequence": i
            })

        elapsed = time.time() - start_time

        print(f"Broadcast 1000 messages to {num_connections} connections: {elapsed:.2f}s")
        print(f"Messages per second: {1000 / elapsed:.2f}")

        # 清理
        for ws in connections:
            await ws.close()

if __name__ == "__main__":
    asyncio.run(benchmark_websocket_broadcast())
```

#### 6.2 最佳化策略

1. **使用 orjson 替代標準 json**:
```python
import orjson

# 在 WebSocket 管理器中
async def _do_broadcast(self, message: dict):
    # 使用 orjson 加速序列化
    message_json = orjson.dumps(message).decode('utf-8')
    # ...
```

2. **連線池管理**:
```python
# 使用更高效的資料結構
from collections import deque

class ConnectionManager:
    def __init__(self):
        self.active_connections: Dict[str, WebSocket] = {}
        self.broadcast_queue: asyncio.Queue = asyncio.Queue(maxsize=10000)
        # 使用 deque 作為快速緩衝區
        self.fast_buffer: deque = deque(maxlen=100)
```

3. **批次處理**:
```python
async def _broadcast_worker(self):
    """批次處理廣播訊息"""
    while True:
        # 收集一批訊息
        batch = []
        try:
            # 等待第一條訊息
            first = await asyncio.wait_for(
                self.broadcast_queue.get(),
                timeout=0.1
            )
            batch.append(first)

            # 收集更多訊息 (非阻塞)
            while len(batch) < 10:
                try:
                    msg = self.broadcast_queue.get_nowait()
                    batch.append(msg)
                except asyncio.QueueEmpty:
                    break

            # 批次廣播
            for message in batch:
                await self._do_broadcast(message)

        except asyncio.TimeoutError:
            continue
```

### 階段 7: 文檔與部署 (第 15-16 週)

#### 7.1 API 文檔

FastAPI 自動生成 OpenAPI 文檔,可在 `http://localhost:1858/docs` 訪問。

#### 7.2 部署配置

**Dockerfile**:
```dockerfile
FROM python:3.11-slim

WORKDIR /app

# 安裝依賴
COPY pyproject.toml requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

# 複製應用程式
COPY src/ ./src/
COPY frontend/dist/ ./frontend/dist/

# 暴露端口
EXPOSE 1858

# 啟動應用
CMD ["uvicorn", "src.server_fastapi.main:app", "--host", "0.0.0.0", "--port", "1858"]
```

**docker-compose.yml**:
```yaml
version: '3.8'

services:
  fastapi-server:
    build: .
    ports:
      - "1858:1858"
    environment:
      - GEMINI_CLI_HOST=0.0.0.0
      - GEMINI_CLI_PORT=1858
      - GEMINI_CLI_LOG_LEVEL=INFO
    volumes:
      - ./data:/app/data
    restart: unless-stopped
```

---

## 測試策略

### 測試金字塔

```
        ┌─────────────┐
        │  E2E 測試   │  (10%)
        │  整合測試   │
        └─────────────┘
       ┌───────────────┐
       │  整合測試      │  (30%)
       │  API 測試      │
       └───────────────┘
      ┌─────────────────┐
      │   單元測試       │  (60%)
      │   模型測試       │
      └─────────────────┘
```

### 測試檢查清單

#### 1. ACP 協議測試
- [ ] 初始化流程
- [ ] 認證流程
- [ ] 會話建立
- [ ] 訊息發送
- [ ] 權限請求
- [ ] 錯誤處理

#### 2. WebSocket 測試
- [ ] 連線建立
- [ ] 訊息廣播
- [ ] 連線斷開
- [ ] 重新連線
- [ ] 心跳機制
- [ ] 壓力測試 (1000+ 連線)

#### 3. API 端點測試
- [ ] 所有 30+ 端點的功能測試
- [ ] 參數驗證
- [ ] 錯誤處理
- [ ] 回應格式
- [ ] 效能測試

#### 4. 整合測試
- [ ] 完整會話工作流程
- [ ] 多會話並發
- [ ] 文件操作
- [ ] Git 整合
- [ ] 專案管理

---

## 部署計劃

### 部署階段

#### 階段 1: 開發環境驗證
- 在開發機器上完整測試
- 所有測試通過
- 效能達標

#### 階段 2: 測試環境部署
- Docker 容器化部署
- 自動化測試執行
- 效能基準測試

#### 階段 3: 灰度發布
- 部分使用者使用 FastAPI 版本
- 監控錯誤率和效能
- 收集使用者回饋

#### 階段 4: 全量發布
- 所有使用者遷移到 FastAPI 版本
- 保留 Rocket 版本作為備份
- 持續監控

### 回滾計劃

如果發現嚴重問題,可以快速回滾到 Rocket 版本:

1. 修改前端 `__WEB__` 環境變數
2. 重啟伺服器使用 Rocket 二進位檔
3. 通知使用者清除快取

---

## 風險評估與緩解

### 高風險項目

#### 1. WebSocket 效能降低
**風險**: FastAPI 的 WebSocket 效能可能低於 Rocket
**緩解**:
- 使用 `uvloop` 替代標準事件循環
- 實現訊息批次處理
- 使用 `orjson` 加速序列化
- 連線池最佳化

#### 2. ACP 協議相容性問題
**風險**: Python 實現可能與 Rust 實現行為不一致
**緩解**:
- 完整的單元測試覆蓋
- 使用相同的測試案例
- 協議驗證工具
- 詳細的錯誤日誌

#### 3. 記憶體使用增加
**風險**: Python 的記憶體佔用高於 Rust
**緩解**:
- 使用 `asyncio` 而非線程
- 實現連線數限制
- 定期清理無效連線
- 記憶體監控

### 中風險項目

#### 4. 開發週期延長
**風險**: 遷移可能需要比預期更長的時間
**緩解**:
- 詳細的時程規劃
- 階段性交付
- 保持 Rocket 版本可用
- 增加開發資源

#### 5. 依賴項管理
**風險**: Python 依賴項可能引入安全問題
**緩解**:
- 使用 `pip-audit` 檢查漏洞
- 定期更新依賴項
- 固定版本號
- 安全掃描

---

## 效能考量

### 效能目標

| 指標 | Rocket (當前) | FastAPI (目標) | 備註 |
|------|-------------|---------------|------|
| API 回應時間 (p50) | < 10ms | < 15ms | 可接受降低 50% |
| API 回應時間 (p99) | < 50ms | < 75ms | |
| WebSocket 延遲 | < 5ms | < 10ms | |
| 併發連線數 | 10,000+ | 5,000+ | Web 應用足夠 |
| 記憶體使用 | ~50MB | ~150MB | Python 特性 |
| 啟動時間 | < 1s | < 3s | |

### 最佳化技巧

1. **使用 uvloop**:
```python
import uvloop
uvloop.install()
```

2. **使用高效的 JSON 庫**:
```python
from fastapi.responses import ORJSONResponse

app = FastAPI(default_response_class=ORJSONResponse)
```

3. **連線池**:
```python
# 限制 WebSocket 連線數
MAX_CONNECTIONS = 5000
```

4. **非同步 I/O**:
```python
# 所有 I/O 操作使用 async/await
async def read_file(path: str) -> str:
    async with aiofiles.open(path, 'r') as f:
        return await f.read()
```

---

## 向後相容性

### 確保相容性

#### 1. API 介面
- 所有端點保持相同的路徑
- 請求/回應格式不變
- 錯誤代碼保持一致

#### 2. WebSocket 協議
- 訊息格式完全相同
- 事件名稱不變
- 序列號機制保持

#### 3. 配置檔案
- 環境變數名稱不變
- 配置選項保持相容

### 遷移檢查清單

- [ ] 所有 API 端點測試通過
- [ ] WebSocket 連線正常
- [ ] 前端整合測試通過
- [ ] 效能測試達標
- [ ] 安全性掃描通過
- [ ] 文檔更新完成

---

## 附錄

### A. 參考資料

1. **FastAPI 文檔**: https://fastapi.tiangolo.com/
2. **Pydantic 文檔**: https://docs.pydantic.dev/
3. **WebSocket 協議**: https://datatracker.ietf.org/doc/html/rfc6455
4. **JSON-RPC 2.0**: https://www.jsonrpc.org/specification
5. **ACP 協議規範**: (專案內部文檔)

### B. 開發工具

1. **VS Code 擴充套件**:
   - Python
   - Pylance
   - Ruff
   - Black Formatter

2. **命令列工具**:
   - `httpie`: HTTP 請求測試
   - `wscat`: WebSocket 測試
   - `k6`: 負載測試

### C. 常見問題

#### Q1: 為什麼選擇 FastAPI 而不是 Flask 或 Django?
A: FastAPI 提供:
- 原生 async/await 支援
- 自動 OpenAPI 文檔
- Pydantic 資料驗證
- 現代化的開發體驗
- 優秀的效能

#### Q2: 遷移後是否會影響桌面版?
A: 不會。桌面版使用 Tauri,不依賴 Web 伺服器。

#### Q3: 如果遷移失敗怎麼辦?
A: 我們保留 Rocket 版本作為備份,可以快速回滾。

#### Q4: 遷移需要多長時間?
A: 預計 16 週完成,包括測試和最佳化。

### D. 聯絡資訊

- **專案負責人**: [姓名]
- **技術支援**: [Email]
- **問題回報**: GitHub Issues

---

**文件版本**: 1.0.0
**最後更新**: 2025-11-12
**作者**: Claude (Anthropic)
**審核**: [待填寫]
