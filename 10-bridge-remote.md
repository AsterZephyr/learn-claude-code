# CCR Bridge 与远程执行系统

## Architecture Diagram

![Bridge and Remote Execution Architecture](diagrams/08-bridge-remote.svg)

## 1. 架构概览

Claude Code Remote (CCR) 是 Claude Code 的远程控制系统,允许用户通过 claude.ai 网页端驱动本地或远程的 Claude Code 实例。整个系统由三层架构组成:

```
┌─────────────────┐     ┌──────────────────────┐     ┌─────────────────────┐
│   claude.ai     │     │   CCR Server          │     │  Bridge (Local)     │
│   Web Frontend  │────▶│   /v1/environments/*  │◀────│  bridgeMain.ts      │
│                 │     │   /v1/sessions/*      │     │  replBridge.ts      │
│                 │     │   /v1/code/sessions/* │     │  remoteBridgeCore.ts│
└─────────────────┘     └──────────────────────┘     └─────────────────────┘
```

Bridge 有两种运行模式:

| 模式 | 入口 | 说明 |
|------|------|------|
| **Standalone Bridge** | `claude remote-control` -> `bridgeMain.ts` | 独立轮询进程,管理子进程会话 |
| **REPL Bridge** | `/remote-control` 命令 -> `initReplBridge.ts` | 嵌入现有 REPL 会话,通过 WebSocket 桥接 |

此外还存在一个正在迁移中的 **Env-less Bridge** 路径 (`remoteBridgeCore.ts`),它跳过 Environments API 层,直接通过 `/v1/code/sessions/{id}/bridge` 获取 worker JWT。

### 关键协议版本

- **v1 (Env-based)**: 注册 Environment -> 轮询 Work -> 解码 WorkSecret -> 通过 HybridTransport (WS + POST) 通信
- **v2 (CCR v2)**: 在 v1 基础上使用 SSETransport + CCRClient;也可用 Env-less 路径直接获取 JWT
- **Env-less (v2 only)**: 跳过 Environment 层,POST `/bridge` 直接换 JWT,由 GrowthBook `tengu_bridge_repl_v2` gate 控制

---

## 2. 核心类型定义

### 2.1 WorkData -- 服务端下发的工作单元描述

```typescript
type WorkData = {
  type: 'session' | 'healthcheck'
  id: string  // session ID (cse_* 或 session_*)
}
```

### 2.2 WorkResponse -- 轮询返回的完整工作响应

```typescript
type WorkResponse = {
  id: string              // work item ID
  type: 'work'
  environment_id: string
  state: string
  data: WorkData
  secret: string          // base64url 编码的 WorkSecret JSON
  created_at: string
}
```

### 2.3 WorkSecret -- base64url 解码后的会话凭证

```typescript
type WorkSecret = {
  version: number                    // 当前必须为 1
  session_ingress_token: string      // JWT, 用于 session-ingress 鉴权
  api_base_url: string               // API 基础 URL
  sources: Array<{
    type: string
    git_info?: { type: string; repo: string; ref?: string; token?: string }
  }>
  auth: Array<{ type: string; token: string }>
  claude_code_args?: Record<string, string> | null
  mcp_config?: unknown | null
  environment_variables?: Record<string, string> | null
  use_code_sessions?: boolean        // CCR v2 选择器
}
```

`decodeWorkSecret()` 负责 base64url 解码并校验 `version === 1` 以及必填字段:

```typescript
function decodeWorkSecret(secret: string): WorkSecret {
  const json = Buffer.from(secret, 'base64url').toString('utf-8')
  const parsed = jsonParse(json)
  // 校验 version === 1, session_ingress_token 非空, api_base_url 存在
  return parsed as WorkSecret
}
```

### 2.4 SpawnMode -- 多会话目录策略

```typescript
type SpawnMode = 'single-session' | 'worktree' | 'same-dir'
```

| 模式 | 行为 |
|------|------|
| `single-session` | 一个会话在 cwd 运行,结束后 bridge 退出 |
| `worktree` | 持久服务器,每个会话获得独立的 git worktree |
| `same-dir` | 持久服务器,所有会话共享 cwd (可能冲突) |

### 2.5 BridgeConfig -- Bridge 实例完整配置

```typescript
type BridgeConfig = {
  dir: string
  machineName: string
  branch: string
  gitRepoUrl: string | null
  maxSessions: number
  spawnMode: SpawnMode
  verbose: boolean
  sandbox: boolean
  bridgeId: string           // 客户端生成的 UUID
  workerType: string         // 'claude_code' | 'claude_code_assistant' 等
  environmentId: string      // 幂等注册用的客户端 UUID
  reuseEnvironmentId?: string // 后端格式 ID, 用于重连
  apiBaseUrl: string
  sessionIngressUrl: string
  debugFile?: string
  sessionTimeoutMs?: number  // 默认 24h
}
```

### 2.6 SessionHandle -- 运行中会话的控制句柄

```typescript
type SessionHandle = {
  sessionId: string
  done: Promise<SessionDoneStatus>  // 'completed' | 'failed' | 'interrupted'
  kill(): void                       // SIGTERM
  forceKill(): void                  // SIGKILL
  activities: SessionActivity[]      // 最近 ~10 个活动的环形缓冲区
  currentActivity: SessionActivity | null
  accessToken: string
  lastStderr: string[]               // 最后 N 行 stderr
  writeStdin(data: string): void
  updateAccessToken(token: string): void
}
```

### 2.7 BridgeApiClient -- 服务端交互接口

```typescript
type BridgeApiClient = {
  registerBridgeEnvironment(config: BridgeConfig): Promise<{
    environment_id: string; environment_secret: string
  }>
  pollForWork(envId, envSecret, signal?, reclaimMs?): Promise<WorkResponse | null>
  acknowledgeWork(envId, workId, sessionToken): Promise<void>
  stopWork(envId, workId, force): Promise<void>
  deregisterEnvironment(envId): Promise<void>
  sendPermissionResponseEvent(sessionId, event, sessionToken): Promise<void>
  archiveSession(sessionId): Promise<void>
  reconnectSession(envId, sessionId): Promise<void>
  heartbeatWork(envId, workId, sessionToken): Promise<{
    lease_extended: boolean; state: string
  }>
}
```

---

## 3. Bridge 轮询主循环 (bridgeMain.ts)

### 3.1 时序图

```
Bridge                     CCR Server                  Child claude
  │                            │                            │
  │──registerBridgeEnvironment─▶│                            │
  │◀──{env_id, env_secret}─────│                            │
  │                            │                            │
  │  ┌─── poll loop ──────────────────────────────────────┐  │
  │  │                         │                          │  │
  │  │──pollForWork(env_id)───▶│                          │  │
  │  │◀──WorkResponse──────────│                          │  │
  │  │                         │                          │  │
  │  │  decodeWorkSecret(work.secret)                     │  │
  │  │  buildSdkUrl / buildCCRv2SdkUrl                    │  │
  │  │                         │                          │  │
  │  │──acknowledgeWork────────▶│                          │  │
  │  │                         │                          │  │
  │  │  spawner.spawn(opts, dir)──────────────────────────▶│  │
  │  │                         │                          │  │
  │  │  [子进程通过 WS/SSE 直连 session-ingress]          │  │
  │  │                         │◀═══════════════════════╗ │  │
  │  │                         │ WS/SSE 双向通信         ║ │  │
  │  │                         │═══════════════════════╝ │  │
  │  │                         │                          │  │
  │  │  handle.done resolves                              │  │
  │  │──stopWork───────────────▶│                          │  │
  │  │──archiveSession─────────▶│  (多会话模式)            │  │
  │  └────────────────────────────────────────────────────┘  │
  │                            │                            │
  │──deregisterEnvironment────▶│                            │
```

### 3.2 主函数签名

```typescript
async function runBridgeLoop(
  config: BridgeConfig,
  environmentId: string,
  environmentSecret: string,
  api: BridgeApiClient,
  spawner: SessionSpawner,
  logger: BridgeLogger,
  signal: AbortSignal,
  backoffConfig: BackoffConfig = DEFAULT_BACKOFF,
  initialSessionId?: string,
  getAccessToken?: () => string | undefined | Promise<string | undefined>,
): Promise<void>
```

### 3.3 核心状态管理

轮询循环内部维护以下 Map/Set 进行会话跟踪:

```typescript
const activeSessions = new Map<string, SessionHandle>()
const sessionStartTimes = new Map<string, number>()
const sessionWorkIds = new Map<string, string>()
const sessionCompatIds = new Map<string, string>()  // cse_* -> session_* 映射缓存
const sessionIngressTokens = new Map<string, string>()  // 心跳用 JWT
const sessionTimers = new Map<string, ReturnType<typeof setTimeout>>()
const completedWorkIds = new Set<string>()
const sessionWorktrees = new Map<string, { worktreePath, worktreeBranch?, gitRoot?, hookBased? }>()
const timedOutSessions = new Set<string>()
const titledSessions = new Set<string>()
```

### 3.4 轮询频率控制

轮询间隔通过 GrowthBook 动态配置 (`tengu_bridge_poll_interval_config`):

```typescript
type PollIntervalConfig = {
  poll_interval_ms_not_at_capacity: number    // 默认 2000ms
  poll_interval_ms_at_capacity: number        // 默认 600000ms (10min)
  non_exclusive_heartbeat_interval_ms: number // 默认 0 (禁用)
  multisession_poll_interval_ms_not_at_capacity: number
  multisession_poll_interval_ms_partial_capacity: number
  multisession_poll_interval_ms_at_capacity: number
  reclaim_older_than_ms: number               // 默认 5000ms
  session_keepalive_interval_v2_ms: number    // 默认 120000ms
}
```

容量状态决定轮询策略:

| 状态 | 轮询间隔 | 说明 |
|------|----------|------|
| 无会话 (空闲) | `not_at_capacity` (2s) | 快速响应新工作 |
| 部分容量 | `partial_capacity` (2s) | 仍可接受新工作 |
| 满载 | `at_capacity` (10min) | 仅心跳/慢轮询保活 |

满载时的心跳模式:
1. 若 `non_exclusive_heartbeat_interval_ms > 0`,进入心跳循环
2. 心跳循环内部定期调用 `heartbeatWork()` 延续 lease
3. 若同时 `at_capacity_ms > 0`,到期后跳出心跳循环回到轮询
4. 通过 `CapacityWake` 信号提前唤醒 (会话结束时)

### 3.5 退避策略

```typescript
type BackoffConfig = {
  connInitialMs: number     // 2000 -- 连接错误初始退避
  connCapMs: number         // 120000 (2min) -- 连接错误上限
  connGiveUpMs: number      // 600000 (10min) -- 连接错误放弃
  generalInitialMs: number  // 500 -- 一般错误初始退避
  generalCapMs: number      // 30000 -- 一般错误上限
  generalGiveUpMs: number   // 600000 (10min) -- 一般错误放弃
  shutdownGraceMs?: number  // 30000 -- SIGTERM -> SIGKILL 宽限
  stopWorkBaseDelayMs?: number // 1000 -- stopWork 重试基础延迟
}
```

系统睡眠检测阈值 = `connCapMs * 2`,避免正常退避触发误报。

### 3.6 Work 分发流程

收到 Work 后的处理步骤:

1. **跳过已完成**: `completedWorkIds.has(work.id)` -> continue
2. **解码 Secret**: `decodeWorkSecret(work.secret)`
3. **判断 v1/v2**: 根据 `secret.use_code_sessions` 选择 SDK URL 构建方式
4. **Token 复用检查**: 若 `activeSessions` 已有该 session,仅刷新 token (JWT 续期场景)
5. **容量检查**: `activeSessions.size >= config.maxSessions` -> 跳过
6. **Worktree 创建** (SpawnMode=worktree): `createAgentWorktree()`
7. **ACK**: `api.acknowledgeWork()`
8. **Worker 注册** (v2): `registerWorker()` 获取 `worker_epoch`
9. **子进程 Spawn**: `spawner.spawn(opts, dir)`
10. **Token 刷新调度**: `tokenRefresh.schedule(sessionId, jwt)`
11. **超时监控**: `setTimeout(kill, sessionTimeoutMs)`
12. **活动状态追踪**: 注册 `onSessionDone` 回调

---

## 4. 会话管理

### 4.1 会话创建 (createSession.ts)

```typescript
async function createBridgeSession({
  environmentId, title, events, gitRepoUrl, branch,
  signal, baseUrl?, getAccessToken?, permissionMode?
}): Promise<string | null>
```

POST `/v1/sessions`,请求体包含:
- `events`: SDKMessage 数组 (对话历史)
- `session_context`: git source/outcome + model
- `environment_id`: 关联的环境 ID
- `source: 'remote-control'`
- `permission_mode`: 可选的权限模式

还提供 `getBridgeSession()` (GET), `archiveBridgeSession()` (POST archive), `updateBridgeSessionTitle()` (PATCH) 等辅助函数。

### 4.2 会话运行器 (sessionRunner.ts)

`createSessionSpawner()` 返回一个 `SessionSpawner`,核心是 spawn 子进程:

```typescript
// 子进程参数
const args = [
  ...scriptArgs,
  '--print',
  '--sdk-url', sdkUrl,
  '--session-id', sessionId,
  '--input-format', 'stream-json',
  '--output-format', 'stream-json',
  '--replay-user-messages',
  ...(verbose ? ['--verbose'] : []),
  ...(debugFile ? ['--debug-file', debugFile] : []),
  ...(permissionMode ? ['--permission-mode', permissionMode] : []),
]
```

子进程通过三个管道通信:
- **stdin**: 接收 token 刷新 (`update_environment_variables`) 和控制响应
- **stdout**: 输出 NDJSON 流,包含 assistant 消息、tool_use、result、control_request
- **stderr**: 错误日志,存入环形缓冲区 (最后 10 行)

环境变量注入:

| 变量 | 说明 |
|------|------|
| `CLAUDE_CODE_ENVIRONMENT_KIND` | `'bridge'` |
| `CLAUDE_CODE_SESSION_ACCESS_TOKEN` | session ingress JWT |
| `CLAUDE_CODE_FORCE_SANDBOX` | 沙箱模式 (若启用) |
| `CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2` | v1: HybridTransport |
| `CLAUDE_CODE_USE_CCR_V2` | v2: SSETransport + CCRClient |
| `CLAUDE_CODE_WORKER_EPOCH` | v2: worker epoch 值 |

`extractActivities()` 从 NDJSON stdout 解析活动事件,驱动 UI 状态显示:
- `tool_use` -> `tool_start` 活动 (显示 "Reading src/foo.ts")
- `text` -> `text` 活动
- `result` -> `result`/`error` 活动

`control_request` (权限请求) 从 stdout 检测后通过 `onPermissionRequest` 回调转发给服务端。

### 4.3 会话结束处理

`onSessionDone` 回调处理:

1. 清理所有 Map/Set 记录
2. 唤醒 CapacityWake (让轮询立即接受新工作)
3. 通知服务端: `stopWork()` + `archiveSession()` (多会话模式)
4. 清理 worktree (若适用)
5. 生命周期决策:
   - `single-session`: abort 轮询循环 -> bridge 退出
   - 多会话: 回到空闲,继续轮询

---

## 5. REPL Bridge 模式

### 5.1 初始化流程 (initReplBridge.ts)

REPL Bridge 嵌入正在运行的交互式会话。初始化步骤:

1. **Gate 检查**: `isBridgeEnabledBlocking()` -- 需 claude.ai 订阅 + GrowthBook gate
2. **OAuth 检查**: `getBridgeAccessToken()` -- 需有效 OAuth token
3. **策略检查**: `isPolicyAllowed('remote_control')` -- 组织策略
4. **版本检查**: `checkBridgeMinVersion()` / `checkEnvLessBridgeMinVersion()`
5. **路径分支**:
   - `isEnvLessBridgeEnabled()` -> `initEnvLessBridgeCore()` (remoteBridgeCore.ts)
   - 否则 -> `initBridgeCore()` (replBridge.ts)

```typescript
type InitBridgeOptions = {
  onInboundMessage?: (msg: SDKMessage) => void | Promise<void>
  onPermissionResponse?: (response: SDKControlResponse) => void
  onInterrupt?: () => void
  onSetModel?: (model: string | undefined) => void
  onSetMaxThinkingTokens?: (maxTokens: number | null) => void
  onSetPermissionMode?: (mode: PermissionMode) => {ok:true} | {ok:false; error:string}
  onStateChange?: (state: BridgeState, detail?: string) => void
  initialMessages?: Message[]
  initialName?: string
  getMessages?: () => Message[]
  previouslyFlushedUUIDs?: Set<string>
  perpetual?: boolean
  outboundOnly?: boolean  // CCR mirror 模式
  tags?: string[]
}
```

### 5.2 ReplBridgeHandle -- REPL Bridge 控制接口

```typescript
type ReplBridgeHandle = {
  bridgeSessionId: string
  environmentId: string
  sessionIngressUrl: string
  writeMessages(messages: Message[]): void
  writeSdkMessages(messages: SDKMessage[]): void
  sendControlRequest(request: SDKControlRequest): void
  sendControlResponse(response: SDKControlResponse): void
  sendControlCancelRequest(requestId: string): void
  sendResult(): void
  teardown(): Promise<void>
}
```

### 5.3 Transport 抽象层 (replBridgeTransport.ts)

```typescript
type ReplBridgeTransport = {
  write(message: StdoutMessage): Promise<void>
  writeBatch(messages: StdoutMessage[]): Promise<void>
  close(): void
  isConnectedStatus(): boolean
  getStateLabel(): string
  setOnData(callback: (data: string) => void): void
  setOnClose(callback: (closeCode?: number) => void): void
  setOnConnect(callback: () => void): void
  connect(): void
  getLastSequenceNum(): number
  droppedBatchCount: number
  reportState(state: SessionState): void
  reportMetadata(metadata: Record<string, unknown>): void
  reportDelivery(eventId: string, status: 'processing' | 'processed'): void
  flush(): Promise<void>
}
```

两种实现:

| 工厂函数 | Transport 组合 | 说明 |
|----------|---------------|------|
| `createV1ReplTransport(hybrid)` | HybridTransport (WS 读 + POST 写) | Session-Ingress v1 路径 |
| `createV2ReplTransport(opts)` | SSETransport (读) + CCRClient (写/心跳/状态) | CCR v2 路径 |

v2 Transport 创建时自动完成 worker 注册:

```typescript
async function createV2ReplTransport(opts: {
  sessionUrl: string
  ingressToken: string
  sessionId: string
  initialSequenceNum?: number  // SSE 断点续传
  epoch?: number               // 若已有则跳过 registerWorker
  heartbeatIntervalMs?: number
  heartbeatJitterFraction?: number
  outboundOnly?: boolean       // mirror 模式, 不开 SSE 读流
}): Promise<ReplBridgeTransport>
```

### 5.4 Env-less Bridge (remoteBridgeCore.ts)

跳过 Environments API 的简化路径:

```
1. POST /v1/code/sessions               -> session.id
2. POST /v1/code/sessions/{id}/bridge   -> {worker_jwt, expires_in, api_base_url, worker_epoch}
3. createV2ReplTransport(jwt, epoch)    -> SSE + CCRClient
4. createTokenRefreshScheduler          -> 定时重调 /bridge 获取新 JWT
5. SSE 401 -> 用新 /bridge 凭据重建 transport (保留 seq num)
```

无需 register/poll/ack/stop/heartbeat/deregister environment 生命周期。由 GrowthBook `tengu_bridge_repl_v2` gate 控制。

### 5.5 FlushGate -- 历史消息刷新门控

```typescript
class FlushGate<T> {
  start(): void           // 标记刷新中,开始排队
  end(): T[]              // 结束刷新,返回排队项
  enqueue(...items: T[]): boolean  // 刷新中则排队返回 true
  drop(): number          // 丢弃排队项 (transport 永久关闭)
  deactivate(): void      // 清除活跃标志但保留排队项 (transport 替换)
}
```

Bridge 启动时通过 HTTP POST 一次性刷新历史消息到服务端。期间新消息入队,刷新完成后 drain。防止历史消息和新消息交错到达服务端。

---

## 6. Work Secret 与 JWT 处理

### 6.1 SDK URL 构建

两种 URL 格式:

```typescript
// v1: WebSocket URL for Session-Ingress
function buildSdkUrl(apiBaseUrl: string, sessionId: string): string
// localhost -> ws://host/v2/session_ingress/ws/{id}
// production -> wss://host/v1/session_ingress/ws/{id} (Envoy rewrites /v1/ -> /v2/)

// v2: HTTP URL for CCR Code Sessions
function buildCCRv2SdkUrl(apiBaseUrl: string, sessionId: string): string
// -> {base}/v1/code/sessions/{id}
```

### 6.2 Session ID 兼容处理 (sessionIdCompat.ts)

CCR v2 compat 层使用不同的 ID 前缀:

```typescript
// 基础设施层: cse_* (work poll 返回)
// 兼容层: session_* (compat/convert.go 返回)
// 底层 UUID 相同

function toCompatSessionId(id: string): string   // cse_* -> session_*
function toInfraSessionId(id: string): string     // session_* -> cse_*
function sameSessionId(a: string, b: string): boolean  // 忽略前缀比较
```

`sameSessionId` 比较两个 ID 最后一个 `_` 后的 body 部分,要求长度 >= 4。

### 6.3 JWT Token 刷新调度器 (jwtUtils.ts)

```typescript
function createTokenRefreshScheduler({
  getAccessToken,   // OAuth token 获取器
  onRefresh,        // 刷新回调 (sessionId, oauthToken) -> void
  label,            // 日志标签
  refreshBufferMs?, // 提前刷新时间 (默认 5min)
}): {
  schedule(sessionId: string, token: string): void
  scheduleFromExpiresIn(sessionId: string, expiresInSeconds: number): void
  cancel(sessionId: string): void
  cancelAll(): void
}
```

工作原理:
1. `decodeJwtPayload()` 解码 JWT (跳过 `sk-ant-si-` 前缀) 获取 `exp` claim
2. 在 `exp - refreshBufferMs` 时触发刷新
3. 刷新后调度后续刷新 (30min fallback 间隔) 保持长期会话
4. 使用 generation 计数器防止过期的异步 `doRefresh` 竞争
5. 最多连续失败 3 次后放弃,每次失败重试间隔 60s

v1 与 v2 的 token 刷新策略不同:
- **v1**: `onRefresh` 直接将 OAuth token 传给子进程 (`handle.updateAccessToken`)
- **v2**: `onRefresh` 调用 `api.reconnectSession()` 触发服务端重新分发 (v2 JWT 包含 session_id claim, OAuth token 不被接受)

### 6.4 Worker 注册 (v2)

```typescript
async function registerWorker(
  sessionUrl: string,
  accessToken: string,
): Promise<number>  // worker_epoch
```

POST `{sessionUrl}/worker/register`,返回 `worker_epoch` (int64, protojson 可能序列化为 string)。子进程通过 `CLAUDE_CODE_WORKER_EPOCH` 环境变量获取此值。

---

## 7. 权限回调 (bridgePermissionCallbacks.ts)

远程模式下,工具执行需要用户在 claude.ai 上批准。

### 7.1 类型定义

```typescript
type BridgePermissionResponse = {
  behavior: 'allow' | 'deny'
  updatedInput?: Record<string, unknown>
  updatedPermissions?: PermissionUpdate[]
  message?: string
}

type BridgePermissionCallbacks = {
  sendRequest(requestId, toolName, input, toolUseId, description,
              permissionSuggestions?, blockedPath?): void
  sendResponse(requestId, response: BridgePermissionResponse): void
  cancelRequest(requestId): void
  onResponse(requestId, handler): () => void  // 返回 unsubscribe
}
```

### 7.2 权限流程时序

```
Child Process         Bridge (bridgeMain)        CCR Server         Web UI
    │                       │                       │                 │
    │──control_request─────▶│                       │                 │
    │  {subtype:'can_use_tool',                     │                 │
    │   tool_name, input}   │                       │                 │
    │                       │──sendPermissionReq───▶│                 │
    │                       │                       │────prompt──────▶│
    │                       │                       │                 │
    │                       │                       │◀───allow/deny───│
    │                       │◀──control_response────│                 │
    │                       │                       │                 │
    │◀──control_response────│  (via child stdin)    │                 │
    │   {behavior:'allow'}  │                       │                 │
```

Standalone bridge 中,权限请求从子进程 stdout 的 NDJSON 流检测,通过 `api.sendPermissionResponseEvent()` 发送响应:

```typescript
type PermissionResponseEvent = {
  type: 'control_response'
  response: {
    subtype: 'success'
    request_id: string
    response: Record<string, unknown>  // {behavior: 'allow'|'deny', ...}
  }
}
```

---

## 8. 退避与重连配置

### 8.1 双轨退避

Bridge 区分两类错误:

| 类别 | 初始 | 上限 | 放弃 | 典型场景 |
|------|------|------|------|---------|
| 连接错误 (conn) | 2s | 2min | 10min | 网络中断, DNS 失败 |
| 一般错误 (general) | 500ms | 30s | 10min | 500 错误, 超时 |

退避公式: `min(initialMs * 2^n, capMs)` + jitter

### 8.2 致命错误

`BridgeFatalError` 不重试,直接退出:
- 401/403: 认证失败
- `environment_expired`: 环境已过期
- `environment_not_found` / `environment_deleted`: 环境不存在

403 有例外 -- `isSuppressible403()` 处理短暂权限问题。

### 8.3 睡眠检测

`pollSleepDetectionThresholdMs = connCapMs * 2` (默认 240s)。若两次轮询间隔超过此值,判定系统经历了 sleep/wake,重置错误预算。

---

## 9. 多会话 Bridge (Feature-Gated)

### 9.1 Gate 控制

```typescript
async function isMultiSessionSpawnEnabled(): Promise<boolean> {
  return checkGate_CACHED_OR_BLOCKING('tengu_ccr_bridge_multi_session')
}
```

默认 `maxSessions = 32` (SPAWN_SESSIONS_DEFAULT)。

### 9.2 运作方式

多会话模式下:
- `spawnMode` 为 `worktree` 或 `same-dir`
- 轮询循环持续运行,不因单个会话结束而退出
- 每个会话独立 spawn 子进程
- `CapacityWake` 信号确保会话结束时立即唤醒轮询

CapacityWake 实现:

```typescript
type CapacityWake = {
  signal(): { signal: AbortSignal; cleanup: () => void }
  wake(): void  // abort 当前 sleep, 重置 controller
}
```

合并外部 abort signal 和 capacity wake signal,任一触发即唤醒。

### 9.3 UI 支持

Logger 提供多会话显示方法:
- `updateSessionCount(active, max, mode)`: 更新 "N/M sessions" 指示器
- `addSession(sessionId, url)`: 注册新会话到列表
- `updateSessionActivity(sessionId, activity)`: 每会话活动摘要
- `setSessionTitle(sessionId, title)`: 设置会话标题
- `removeSession(sessionId)`: 移除已结束会话

---

## 10. 可信设备认证 (trustedDevice.ts)

### 10.1 背景

Bridge 会话在服务端具有 `SecurityTier=ELEVATED`。可信设备令牌为额外的认证层。

### 10.2 Gate 与存储

- GrowthBook gate: `tengu_sessions_elevated_auth_enforcement`
- 存储: OS keychain (via `getSecureStorage()`)
- 环境变量覆盖: `CLAUDE_TRUSTED_DEVICE_TOKEN`
- 缓存: `memoize` 读取,enrollment 后清除

### 10.3 Enrollment 流程

```typescript
async function enrollTrustedDevice(): Promise<void>
```

1. 检查 gate (blocking)
2. 获取 OAuth access token
3. POST `/api/auth/trusted_devices` (需在登录后 10 分钟内)
4. 请求体: `{ display_name: "Claude Code on {hostname} . {platform}" }`
5. 将 `device_token` 存入 keychain
6. 令牌有效期: 90 天滚动过期

### 10.4 使用

`getTrustedDeviceToken()` 在每次 bridge API 调用的 headers 中附加:

```typescript
headers['X-Trusted-Device-Token'] = deviceToken
```

`clearTrustedDeviceToken()` 在 `/login` 切换账户时调用,防止发送旧账户的令牌。

---

## 11. 入站消息与附件处理

### 11.1 入站消息 (inboundMessages.ts)

```typescript
function extractInboundMessageFields(msg: SDKMessage):
  | { content: string | Array<ContentBlockParam>; uuid: UUID | undefined }
  | undefined
```

处理来自 bridge 客户端的用户消息:
- 仅处理 `type === 'user'` 的消息
- 规范化图片块: 修复 `mediaType` (camelCase) -> `media_type` (snake_case)
- 当 `media_type` 缺失时,通过 `detectImageFormatFromBase64()` 自动检测

### 11.2 入站附件 (inboundAttachments.ts)

Web composer 上传的文件通过 `file_uuid` 引用传递。

```typescript
type InboundAttachment = {
  file_uuid: string
  file_name: string
}

function extractInboundAttachments(msg: unknown): InboundAttachment[]
async function resolveInboundAttachments(attachments: InboundAttachment[]): Promise<string>
async function resolveAndPrepend(msg: unknown, content): Promise<string | ContentBlockParam[]>
```

解析流程:

```
Web Composer upload     Bridge 收到消息
  │                       │
  │  file_uuid in msg     │
  │                       │
  │  GET /api/oauth/files/{uuid}/content (OAuth 鉴权)
  │                       │
  │  写入 ~/.claude/uploads/{sessionId}/{prefix}-{safeName}
  │                       │
  │  内容前置 @"path" 引用 -> Claude 的 Read 工具处理
```

安全措施:
- `sanitizeFileName()`: 移除路径组件,仅保留安全字符
- UUID 前缀防止文件名冲突
- 下载超时 30s
- 所有失败静默降级 (best-effort)

### 11.3 附件前置 (prependPathRefs)

```typescript
function prependPathRefs(
  content: string | Array<ContentBlockParam>,
  prefix: string,
): string | Array<ContentBlockParam>
```

将 `@"path"` 引用添加到内容的**最后一个** text block (因为 `processUserInputBase` 从最后一个 block 读取 `inputString`)。使用引号形式避免路径中的空格导致截断。

---

## 12. 辅助组件

### 12.1 Bridge Pointer (bridgePointer.ts) -- 崩溃恢复

```typescript
type BridgePointer = {
  sessionId: string
  environmentId: string
  source: 'standalone' | 'repl'
}
```

- 会话创建后立即写入,运行中定期刷新 mtime
- 清理关闭时删除
- 非正常退出后,下次 `claude remote-control` 检测到并提供恢复
- TTL = 4 小时 (匹配后端 `BRIDGE_LAST_POLL_TTL`)
- 按工作目录隔离 (存于 `~/.claude/projects/{dir}/bridge-pointer.json`)

### 12.2 Bridge 启用检查 (bridgeEnabled.ts)

多层 gate 控制:

| 函数 | 用途 | 检查项 |
|------|------|--------|
| `isBridgeEnabled()` | UI 可见性 | claude.ai 订阅 + GrowthBook cached |
| `isBridgeEnabledBlocking()` | 入口 gate | 同上, blocking fetch |
| `getBridgeDisabledReason()` | 诊断消息 | 订阅/scope/org/gate 逐项检查 |
| `isEnvLessBridgeEnabled()` | v2 路径选择 | `tengu_bridge_repl_v2` gate |
| `isCseShimEnabled()` | ID 前缀 shim | `tengu_bridge_repl_v2_cse_shim_enabled` |
| `checkBridgeMinVersion()` | 最低版本 | `tengu_bridge_min_version` config |
| `getCcrAutoConnectDefault()` | 自动连接默认值 | `tengu_cobalt_harbor` gate |
| `isCcrMirrorEnabled()` | Mirror 模式 | `tengu_ccr_mirror` gate / env var |

### 12.3 Remote Session Manager (remote/RemoteSessionManager.ts) -- 客户端

从本地 CLI 连接远程 CCR 会话的客户端管理器:

```typescript
class RemoteSessionManager {
  connect(): void           // WebSocket 订阅
  sendMessage(content): Promise<void>
  respondToPermission(requestId, response): Promise<void>
  sendInterrupt(): Promise<void>
  disconnect(): void
}
```

通过 `SessionsWebSocket` 连接 `/v1/sessions/ws/{id}/subscribe`:
1. WS 连接 + auth 消息 (`{type:'auth', credential:{type:'oauth', token}}`)
2. 接收 SDKMessage 流
3. 通过 HTTP POST 发送用户消息和权限响应

### 12.4 Bridge Auth 配置 (bridgeConfig.ts)

统一的认证/URL 解析:

```typescript
function getBridgeTokenOverride(): string | undefined   // ant-only: CLAUDE_BRIDGE_OAUTH_TOKEN
function getBridgeBaseUrlOverride(): string | undefined  // ant-only: CLAUDE_BRIDGE_BASE_URL
function getBridgeAccessToken(): string | undefined      // override ?? OAuth keychain
function getBridgeBaseUrl(): string                      // override ?? production config
```

---

## 13. 总结: 数据流全景

```
                          ┌─────────────────────────────────────────────┐
                          │           claude.ai Web Frontend            │
                          │  (发起会话 / 输入消息 / 批准权限)          │
                          └─────────┬───────────────────────┬───────────┘
                                    │ POST /sessions        │ WS subscribe
                                    ▼                       ▼
                          ┌─────────────────────────────────────────────┐
                          │              CCR Server                      │
                          │                                              │
                          │  Environments API    Code Sessions API      │
                          │  /v1/environments/*  /v1/code/sessions/*    │
                          │                                              │
                          │  Work Queue (Redis)  Session Store          │
                          └──────┬──────────────────────┬───────────────┘
                                 │ poll/ack/heartbeat    │ /bridge (env-less)
                                 ▼                       ▼
               ┌──────────────────────────────────────────────────────┐
               │                    Bridge Layer                       │
               │                                                       │
               │  ┌─ bridgeMain.ts ─┐  ┌─ replBridge.ts ─────────┐  │
               │  │ Standalone      │  │ REPL (嵌入式)            │  │
               │  │ 轮询 + 子进程   │  │ 直接 WS/SSE transport   │  │
               │  └────────┬────────┘  └──────────────────────────┘  │
               │           │                                          │
               │  ┌─ remoteBridgeCore.ts ─┐                          │
               │  │ Env-less REPL (v2)     │                          │
               │  │ 无 Environment 层      │                          │
               │  └────────────────────────┘                          │
               └───────────────────────────┬──────────────────────────┘
                                           │
                                           ▼
                              ┌──────────────────────┐
                              │    Claude Code CLI    │
                              │  (实际执行工具/推理)  │
                              └──────────────────────┘
```
