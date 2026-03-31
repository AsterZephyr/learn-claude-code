# Claude Code MCP 集成架构分析

> 基于 Claude Code v2.1.88 源码分析
> 源码路径: `src/services/mcp/`, `src/tools/MCPTool/`, `src/tools/ListMcpResourcesTool/`, `src/tools/ReadMcpResourceTool/`, `src/tools/McpAuthTool/`

---

## Architecture Diagram

![MCP Integration Architecture](diagrams/07-mcp-integration.svg)

## 1. MCP 协议概述

MCP (Model Context Protocol) 是 Claude Code 连接外部工具和资源的核心扩展机制。它定义了一套标准化的客户端-服务端通信协议, 允许第三方服务以 "MCP Server" 的形式向 Claude 暴露工具(Tools)、资源(Resources)和命令(Commands)。

### 1.1 在 Claude Code 中的角色

```
┌─────────────────────────────────────────────────────────┐
│                    Claude Code CLI                       │
│                                                         │
│  ┌─────────┐   ┌──────────────┐   ┌──────────────────┐ │
│  │ LLM API │◄──│ Tool Router  │◄──│ MCP Client Layer │ │
│  └─────────┘   └──────────────┘   └────────┬─────────┘ │
│                                             │           │
└─────────────────────────────────────────────┼───────────┘
                                              │
              ┌───────────────────────────────┼────────────────┐
              │               Transport Layer                  │
              │                                                │
    ┌─────────┴──────┐  ┌──────────┐  ┌─────┐  ┌────┐  ┌───┐ │
    │ stdio (子进程)  │  │ SSE/HTTP │  │ SDK │  │ WS │  │IDE│ │
    └────────────────┘  └──────────┘  └─────┘  └────┘  └───┘ │
              │                                                │
              └────────────────────────────────────────────────┘
                                    │
           ┌────────────────────────┼────────────────────────┐
           │            MCP Servers (外部)                    │
           │                                                  │
           │  context7  playwright  memory  github  slack ... │
           └──────────────────────────────────────────────────┘
```

### 1.2 核心类型定义

MCP 集成涉及的关键类型定义位于 `services/mcp/types.ts`:

```typescript
// 配置来源范围
type ConfigScope = 'local' | 'user' | 'project' | 'dynamic'
                 | 'enterprise' | 'claudeai' | 'managed'

// 传输协议类型
type Transport = 'stdio' | 'sse' | 'sse-ide' | 'http' | 'ws' | 'sdk'

// 服务端连接状态联合类型
type MCPServerConnection =
  | ConnectedMCPServer    // 已连接, 包含 Client 实例
  | FailedMCPServer       // 连接失败, 包含 error
  | NeedsAuthMCPServer    // 需要 OAuth 认证
  | PendingMCPServer      // 连接中, 含重试计数
  | DisabledMCPServer     // 被用户禁用

// 已连接的服务端完整类型
type ConnectedMCPServer = {
  client: Client                     // @modelcontextprotocol/sdk Client
  name: string
  type: 'connected'
  capabilities: ServerCapabilities   // 服务端声明的能力
  serverInfo?: { name: string; version: string }
  instructions?: string              // 服务端给模型的指令
  config: ScopedMcpServerConfig
  cleanup: () => Promise<void>
}
```

---

## 2. MCP 客户端实现

### 2.1 连接管理

核心连接逻辑位于 `services/mcp/client.ts`, 该文件超过 3000 行, 是整个 MCP 集成的中枢。

#### 连接入口

```typescript
// 主入口: 并行连接所有配置的 MCP 服务器
export async function getMcpToolsCommandsAndResources(
  onConnectionAttempt: (params: {
    client: MCPServerConnection
    tools: Tool[]
    commands: Command[]
    resources?: ServerResource[]
  }) => void,
  mcpConfigs?: Record<string, ScopedMcpServerConfig>,
): Promise<void>
```

连接策略采用分批并行处理:
- **本地服务器** (stdio/sdk): 并发度 3 (进程资源受限)
- **远程服务器** (sse/http/ws): 并发度 20 (仅网络连接)

```
┌─ getMcpToolsCommandsAndResources ─────────────────────────┐
│                                                            │
│  1. getAllMcpConfigs() 获取所有配置                         │
│  2. 过滤已禁用的服务器 → DisabledMCPServer                 │
│  3. 跳过缓存中需要认证的服务器 → NeedsAuthMCPServer        │
│  4. 按传输类型分组:                                        │
│     ├─ localServers  → pMap(concurrency=3)                 │
│     └─ remoteServers → pMap(concurrency=20)                │
│  5. 每个服务器: connectToServer() → fetchTools/Resources   │
│  6. 回调通知上层 onConnectionAttempt                       │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

#### 单服务器连接 (memoized)

```typescript
export const connectToServer = memoize(
  async (
    name: string,
    serverRef: ScopedMcpServerConfig,
    serverStats?: { ... }
  ): Promise<MCPServerConnection> => {
    // 根据 serverRef.type 选择传输层
    // 创建 MCP Client 实例
    // 注册 elicitation/notification handler
    // 返回 ConnectedMCPServer | FailedMCPServer | NeedsAuthMCPServer
  }
)
```

连接结果通过 memoize 缓存, 以 `name + JSON(serverRef)` 为 key。断连后缓存失效, `ensureConnectedClient()` 触发重连。

### 2.2 传输层实现

Claude Code 支持 7 种传输协议, 针对不同的服务器部署场景:

#### stdio (子进程)

最常用的传输方式, 通过 `StdioClientTransport` 启动子进程:

```typescript
// 配置 schema
type McpStdioServerConfig = {
  type?: 'stdio'           // 可选, 向后兼容
  command: string           // 可执行文件路径
  args?: string[]           // 命令行参数
  env?: Record<string, string>  // 环境变量
}
```

子进程的环境变量通过 `subprocessEnv()` 注入, 支持 `${VAR}` 形式的环境变量展开。

#### SSE (Server-Sent Events)

用于远程 HTTP/1.1 长连接服务器:

```typescript
type McpSSEServerConfig = {
  type: 'sse'
  url: string
  headers?: Record<string, string>
  headersHelper?: string          // 动态 header 生成器脚本
  oauth?: {
    clientId?: string
    callbackPort?: number
    authServerMetadataUrl?: string
    xaa?: boolean                  // Cross-App Access
  }
}
```

SSE 传输有特殊的超时处理: GET 请求 (SSE 长连接流) 不设超时, POST 请求设 60 秒超时。

#### HTTP (Streamable HTTP)

MCP 2025-03-26 规范的 Streamable HTTP 传输:

```typescript
type McpHTTPServerConfig = {
  type: 'http'
  url: string
  headers?: Record<string, string>
  headersHelper?: string
  oauth?: { ... }     // 同 SSE
}
```

关键实现细节: 所有 POST 请求必须携带 `Accept: application/json, text/event-stream` header, 否则部分服务器会返回 HTTP 406。

#### WebSocket

```typescript
type McpWebSocketServerConfig = {
  type: 'ws'
  url: string
  headers?: Record<string, string>
  headersHelper?: string
}
```

通过 `ws` 模块建立连接, 协议子协议为 `['mcp']`, 支持 mTLS 和 HTTP 代理。

#### SDK (进程内)

SDK 传输用于 Claude Agent SDK 嵌入式场景, 不启动子进程:

```typescript
type McpSdkServerConfig = {
  type: 'sdk'
  name: string
}
```

实现了两种进程内传输:

**InProcessTransport** — 同进程链式传输:

```typescript
// 创建配对的传输管道, 消息直接通过内存传递
function createLinkedTransportPair(): [Transport, Transport] {
  const a = new InProcessTransport()
  const b = new InProcessTransport()
  a._setPeer(b)
  b._setPeer(a)
  return [a, b]    // [clientSide, serverSide]
}
```

**SdkControlTransport** — 跨进程控制传输:

```
CLI 进程                              SDK 进程
┌────────────┐                    ┌──────────────────┐
│ MCP Client │                    │ SDK MCP Server   │
│     │      │                    │       │          │
│     ▼      │                    │       ▼          │
│ SdkControl │   stdout/stdin     │ SdkControl       │
│ ClientTrans├───────────────────►│ ServerTransport  │
│            │◄───────────────────┤                  │
└────────────┘                    └──────────────────┘
```

#### IDE 传输 (sse-ide / ws-ide)

为 VS Code 等 IDE 扩展设计的内部传输, 工具集白名单限制:

```typescript
const ALLOWED_IDE_TOOLS = ['mcp__ide__executeCode', 'mcp__ide__getDiagnostics']
```

#### Claude.ai Proxy

专为 Claude.ai 组织级 MCP 连接器设计:

```typescript
type McpClaudeAIProxyServerConfig = {
  type: 'claudeai-proxy'
  url: string
  id: string        // Claude.ai 服务器 ID
}
```

使用带 OAuth Bearer Token 的 fetch 包装器, 含 401 自动重试逻辑。

### 2.3 超时与重试策略

```typescript
const DEFAULT_MCP_TOOL_TIMEOUT_MS = 100_000_000  // ~27.8 小时 (几乎无限)
const MCP_REQUEST_TIMEOUT_MS = 60_000             // 单次请求 60 秒
const AUTH_REQUEST_TIMEOUT_MS = 30_000             // OAuth 请求 30 秒
const MCP_AUTH_CACHE_TTL_MS = 15 * 60 * 1000      // 认证失败缓存 15 分钟

function getConnectionTimeoutMs(): number {
  return parseInt(process.env.MCP_TIMEOUT || '', 10) || 30000
}
```

会话过期检测: 当服务端返回 HTTP 404 + JSON-RPC code `-32001` 时, 识别为 session expired, 清除缓存并重试一次。

---

## 3. MCP 服务器配置

配置管理逻辑位于 `services/mcp/config.ts`, 支持多级配置来源的合并与策略控制。

### 3.1 配置层级与优先级

```
优先级从低到高:
┌───────────────┐
│  claudeai     │  Claude.ai 组织 MCP 连接器 (最低)
├───────────────┤
│  enterprise   │  企业管理配置 (managed-mcp.json)
├───────────────┤
│  user         │  用户全局配置 (~/.claude.json)
├───────────────┤
│  project      │  项目配置 (.mcp.json)
├───────────────┤
│  local        │  settings.json 中的 mcpServers (最高)
├───────────────┤
│  dynamic      │  运行时动态添加 (CLI参数, --mcp-config)
├───────────────┤
│  managed      │  托管配置文件
└───────────────┘
```

#### 合并算法

```typescript
export async function getAllMcpConfigs(): Promise<{
  servers: Record<string, ScopedMcpServerConfig>
  errors: PluginError[]
}> {
  // 1. 企业模式下跳过 claude.ai 服务器
  if (doesEnterpriseMcpConfigExist()) {
    return getClaudeCodeMcpConfigs()
  }

  // 2. 并行获取 claude.ai 配置和本地配置
  const claudeaiPromise = fetchClaudeAIMcpConfigsIfEligible()
  const { servers: claudeCodeServers, errors } = await getClaudeCodeMcpConfigs()

  // 3. 策略过滤 (allowlist/denylist)
  const { allowed: claudeaiMcpServers } = filterMcpServersByPolicy(
    await claudeaiPromise,
  )

  // 4. 去重: claude.ai 连接器与手动配置 URL 相同时, 保留手动配置
  const { servers: dedupedClaudeAi } = dedupClaudeAiMcpServers(
    claudeaiMcpServers, claudeCodeServers,
  )

  // 5. 合并, claude.ai 优先级最低
  return { servers: Object.assign({}, dedupedClaudeAi, claudeCodeServers), errors }
}
```

### 3.2 企业策略控制

企业管理员可通过 `allowedMcpServers` 和 `deniedMcpServers` 控制 MCP 服务器访问:

```typescript
// 拒绝策略 (绝对优先)
function isMcpServerDenied(serverName: string, config?: McpServerConfig): boolean {
  // 按名称、命令数组、URL 模式三维度检查
}

// 允许策略
function isMcpServerAllowedByPolicy(serverName: string, config?: McpServerConfig): boolean {
  // 1. denylist 绝对优先
  if (isMcpServerDenied(serverName, config)) return false
  // 2. 无 allowlist 则全部允许
  // 3. 有 allowlist 则必须匹配
  // URL 支持通配符: "https://*.example.com/*"
}
```

`allowManagedMcpServersOnly` 模式下, 仅从 policySettings 读取 allowlist, 完全屏蔽用户自定义。

### 3.3 插件去重

插件提供的 MCP 服务器采用内容签名去重, 防止同一服务器被重复连接:

```typescript
function getMcpServerSignature(config: McpServerConfig): string | null {
  const cmd = getServerCommandArray(config)
  if (cmd) return `stdio:${JSON.stringify(cmd)}`
  const url = getServerUrl(config)
  if (url) return `url:${unwrapCcrProxyUrl(url)}`
  return null
}
```

CCR (Claude Code Remote) 代理 URL 会被解包还原为原始 URL, 确保远程会话和本地会话的去重一致性。

### 3.4 配置文件读写

`.mcp.json` 的写入采用原子操作: 先写临时文件 → fsync → rename, 保留原文件权限:

```typescript
async function writeMcpjsonFile(config: McpJsonConfig): Promise<void> {
  const tempPath = `${mcpJsonPath}.tmp.${process.pid}.${Date.now()}`
  const handle = await open(tempPath, 'w', existingMode ?? 0o644)
  await handle.writeFile(JSON.stringify(config, null, 2))
  await handle.datasync()
  await rename(tempPath, mcpJsonPath)
}
```

---

## 4. 工具桥接 (Tool Bridging)

### 4.1 MCP 工具到 Claude 工具的转换

MCP 协议的 `tools/list` 返回的工具定义被转换为 Claude Code 内部的 `Tool` 类型。转换逻辑位于 `fetchToolsForClient()`:

```
MCP Server tools/list      →      Claude Code Tool[]
┌───────────────────┐          ┌─────────────────────────┐
│ name: "search"    │    →     │ name: "mcp__ctx7__search"│
│ description: "..." │    →     │ description(): "..."     │
│ inputSchema: {...} │    →     │ inputJSONSchema: {...}   │
│ annotations: {    │    →     │ isConcurrencySafe()      │
│   readOnlyHint    │          │ isReadOnly()             │
│   destructiveHint │          │ isDestructive()          │
│   openWorldHint   │          │ isOpenWorld()            │
│ }                 │          │ call(args, ctx)          │
│ _meta: {          │    →     │ searchHint               │
│   anthropic/      │          │ alwaysLoad               │
│   searchHint      │          │                          │
│   anthropic/      │          │                          │
│   alwaysLoad      │          │                          │
│ }                 │          │                          │
└───────────────────┘          └─────────────────────────┘
```

### 4.2 工具命名规范

工具名通过 `buildMcpToolName()` 生成, 格式为 `mcp__<normalized_server>__<normalized_tool>`:

```typescript
function normalizeNameForMCP(name: string): string {
  // 替换非法字符为下划线
  let normalized = name.replace(/[^a-zA-Z0-9_-]/g, '_')
  // claude.ai 服务器额外处理: 合并连续下划线, 去首尾下划线
  if (name.startsWith('claude.ai ')) {
    normalized = normalized.replace(/_+/g, '_').replace(/^_|_$/g, '')
  }
  return normalized
}

function buildMcpToolName(serverName: string, toolName: string): string {
  return `mcp__${normalizeNameForMCP(serverName)}__${normalizeNameForMCP(toolName)}`
}
```

SDK 模式下可通过 `CLAUDE_AGENT_SDK_MCP_NO_PREFIX=1` 跳过前缀, 允许 MCP 工具覆盖同名内建工具。

### 4.3 MCPTool 基座

`tools/MCPTool/MCPTool.ts` 定义了 MCP 工具的基座模板, 所有实际的 MCP 工具都通过 `...MCPTool` 展开后覆盖关键字段:

```typescript
export const MCPTool = buildTool({
  isMcp: true,
  name: 'mcp',                    // 被覆盖
  maxResultSizeChars: 100_000,    // 100KB 结果上限
  async call() { return { data: '' } },  // 被覆盖
  async checkPermissions() {
    return { behavior: 'passthrough', message: 'MCPTool requires permission.' }
  },
  // ... renderToolUseMessage, renderToolResultMessage 等 UI 方法
})
```

### 4.4 工具调用流程

```
用户提问 → LLM 选择工具 → tool_use(mcp__server__tool, args)
                                       │
                                       ▼
                              fetchToolsForClient 中的 call()
                                       │
                      ┌────────────────┼────────────────┐
                      │                │                 │
                      ▼                ▼                 ▼
               ensureConnected   callMCPTool        处理结果
               (重连如需要)    (含 elicitation    (截断/二进制
                               重试逻辑)          保存/图片压缩)
                                       │
                                       ▼
                              MCP Server 执行
                                       │
                                       ▼
                              返回 CallToolResult
                                       │
                      ┌────────────────┼────────────────┐
                      │                │                 │
                      ▼                ▼                 ▼
                   isError?      image content?     text content
                   → throw       → resize/base64     → 截断检查
                   McpToolCall   → inline image      → 大结果持久化
                   Error
```

工具描述长度限制为 2048 字符, 超出部分被截断 (OpenAPI 生成的 MCP 服务器可能产生 15-60KB 的描述文本)。

---

## 5. 资源管理

### 5.1 ListMcpResourcesTool

列出所有已连接 MCP 服务器暴露的资源:

```typescript
export const ListMcpResourcesTool = buildTool({
  name: 'ListMcpResourcesTool',
  isConcurrencySafe: () => true,    // 只读操作
  isReadOnly: () => true,
  shouldDefer: true,                 // 延迟加载

  async call(input, { options: { mcpClients } }) {
    // 支持按 server 名称过滤
    // fetchResourcesForClient 有 LRU 缓存, 启动时预热
    // resources/list_changed 通知时失效缓存
    const results = await Promise.all(
      clientsToProcess.map(async client => {
        const fresh = await ensureConnectedClient(client)
        return await fetchResourcesForClient(fresh)
      }),
    )
    return { data: results.flat() }
  },
})
```

输入 schema:
```typescript
z.object({
  server: z.string().optional()  // 可选: 按服务器过滤
})
```

### 5.2 ReadMcpResourceTool

读取指定 URI 的资源内容:

```typescript
export const ReadMcpResourceTool = buildTool({
  name: 'ReadMcpResourceTool',
  isConcurrencySafe: () => true,
  isReadOnly: () => true,

  async call(input, { options: { mcpClients } }) {
    // 1. 查找目标服务器
    // 2. 验证服务器支持 resources 能力
    // 3. 发送 resources/read 请求
    // 4. 处理结果: text 直接返回, blob 解码后写入磁盘
    const result = await connectedClient.client.request(
      { method: 'resources/read', params: { uri } },
      ReadResourceResultSchema,
    )

    // 二进制内容处理: base64 解码 → 写入临时文件 → 返回文件路径
    // 避免 base64 直接进入上下文窗口
    const persisted = await persistBinaryContent(
      Buffer.from(c.blob, 'base64'), c.mimeType, persistId,
    )
    return { uri, mimeType, blobSavedTo: persisted.filepath }
  },
})
```

输入 schema:
```typescript
z.object({
  server: z.string(),   // 服务器名称
  uri: z.string(),       // 资源 URI
})
```

资源工具仅在至少一个服务器声明了 `resources` 能力时才注册, 且全局只注册一次 (通过 `resourceToolsAdded` 标志)。

---

## 6. Elicitation 处理

Elicitation 是 MCP 协议的交互式请求机制, 允许 MCP 服务器向用户请求输入信息或权限确认。实现位于 `services/mcp/elicitationHandler.ts`。

### 6.1 两种模式

```typescript
function getElicitationMode(params: ElicitRequestParams): 'form' | 'url' {
  return params.mode === 'url' ? 'url' : 'form'
}
```

- **form 模式**: 服务器请求用户填写结构化表单 (基于 JSON Schema)
- **url 模式**: 服务器请求用户在浏览器中完成操作 (如 OAuth 授权)

### 6.2 处理流程

```
MCP Server                    Claude Code                      用户
    │                              │                             │
    │── ElicitRequest ────────────►│                             │
    │   (message, schema/url)      │                             │
    │                              │── runElicitationHooks() ──►│
    │                              │   (Hooks 可自动响应)         │
    │                              │                             │
    │                              │   如果 Hook 未处理:          │
    │                              │── 加入 elicitation.queue ──►│
    │                              │   (显示 UI 对话框)           │
    │                              │                             │
    │                              │◄── 用户响应 ────────────────│
    │                              │   (accept/decline/cancel)   │
    │                              │                             │
    │                              │── runElicitationResultHooks │
    │                              │   (可修改最终响应)            │
    │                              │                             │
    │◄── ElicitResult ────────────│                             │
    │   (action, content?)         │                             │
```

### 6.3 注册处理器

```typescript
function registerElicitationHandler(
  client: Client,
  serverName: string,
  setAppState: (f: (prev: AppState) => AppState) => void,
): void {
  // 注册请求处理器
  client.setRequestHandler(ElicitRequestSchema, async (request, extra) => {
    // 1. 先调用 hooks (可自动响应)
    const hookResponse = await runElicitationHooks(serverName, request.params, extra.signal)
    if (hookResponse) return hookResponse

    // 2. 加入 UI 队列, 等待用户响应
    return new Promise<ElicitResult>(resolve => {
      setAppState(prev => ({
        ...prev,
        elicitation: {
          queue: [...prev.elicitation.queue, {
            serverName,
            params: request.params,
            signal: extra.signal,
            respond: resolve,
            // URL 模式: 等待完成通知
            waitingState: elicitationId ? { actionLabel: 'Skip confirmation' } : undefined,
          }],
        },
      }))
    })
  })

  // 注册 URL 模式的完成通知
  client.setNotificationHandler(ElicitationCompleteNotificationSchema, notification => {
    // 标记 completed: true, UI 据此关闭等待对话框
  })
}
```

### 6.4 表单验证

`utils/mcp/elicitationValidation.ts` 提供基于 MCP PrimitiveSchemaDefinition 的表单验证:

- 支持类型: string, number, integer, boolean, enum, multi-select enum
- 字符串格式: email, uri, date, date-time
- 自然语言日期解析 (通过 `dateTimeParser.ts`)

---

## 7. Claude.ai MCP 服务器集成

位于 `services/mcp/claudeai.ts`, 负责从 Claude.ai 组织配置中获取 MCP 服务器。

### 7.1 获取流程

```typescript
export const fetchClaudeAIMcpConfigsIfEligible = memoize(
  async (): Promise<Record<string, ScopedMcpServerConfig>> => {
    // 1. 环境变量检查: ENABLE_CLAUDEAI_MCP_SERVERS
    // 2. OAuth Token 检查: 需要有效的 accessToken
    // 3. Scope 检查: 需要 user:mcp_servers
    // 4. 调用 API: GET /v1/mcp_servers?limit=1000
    // 5. 转换为 ScopedMcpServerConfig (type='claudeai-proxy', scope='claudeai')
  }
)
```

API 调用详情:
```typescript
const response = await axios.get<ClaudeAIMcpServersResponse>(
  `${baseUrl}/v1/mcp_servers?limit=1000`,
  {
    headers: {
      Authorization: `Bearer ${tokens.accessToken}`,
      'anthropic-beta': 'mcp-servers-2025-12-04',
      'anthropic-version': '2023-06-01',
    },
    timeout: 5000,
  },
)
```

### 7.2 命名与去重

Claude.ai 服务器名称格式: `claude.ai <DisplayName>`, 归一化后为 `claude_ai_DisplayName`。

碰撞处理: 相同显示名自动添加后缀 `(2)`, `(3)` 等。

与手动配置去重: URL 签名匹配, 手动配置优先。

### 7.3 连接状态追踪

```typescript
// 记录首次成功连接, 用于判断 "曾经连接 → 现在失败" 的状态变化
export function markClaudeAiMcpConnected(name: string): void {
  saveGlobalConfig(current => {
    const seen = current.claudeAiMcpEverConnected ?? []
    if (seen.includes(name)) return current
    return { ...current, claudeAiMcpEverConnected: [...seen, name] }
  })
}
```

### 7.4 Proxy Fetch 包装器

Claude.ai 代理连接使用带 OAuth 重试的 fetch:

```typescript
export function createClaudeAiProxyFetch(innerFetch: FetchLike): FetchLike {
  return async (url, init) => {
    // 1. 刷新 token → 附加 Authorization header → 发送请求
    // 2. 如果 401: 调用 handleOAuth401Error 刷新 token
    // 3. Token 确实变了才重试 (避免无效重试)
    // 4. 并发安全: 记录请求时的 token, 不在响应后重新读取
  }
}
```

---

## 8. Channel Permissions (渠道权限)

Channel 系统允许通过 Telegram、iMessage、Discord 等渠道远程控制 Claude Code。权限确认是其安全关键组件。

### 8.1 架构概览

```
用户手机 (Telegram)         Channel MCP Server           Claude Code
      │                          │                          │
      │                          │◄── 权限请求推送 ──────────│
      │◄── 推送消息 ────────────│   (tool名, 短ID, 摘要)    │
      │   "Allow Write? [tbxkq]" │                          │
      │                          │                          │
      │── "yes tbxkq" ─────────►│                          │
      │                          │── 解析回复 ──────────────►│
      │                          │   notifications/claude/   │
      │                          │   channel/permission      │
      │                          │   {request_id, behavior}  │
      │                          │                          │
      │                          │              resolve() ──►│
      │                          │              (allow/deny)  │
```

### 8.2 短 ID 生成

```typescript
export function shortRequestId(toolUseID: string): string {
  // FNV-1a 哈希 → 25 进制编码 (a-z 去掉 l)
  // 5 字母, 25^5 ≈ 9.8M 空间
  // 手机用户友好: 纯字母, 无需切换键盘模式
  // 过滤脏词: 命中 blocklist 则加 salt 重哈希
}
```

ID 字母表刻意排除 `l` (与 1/I 混淆), 生成的 ID 经过脏词过滤。

### 8.3 权限回调工厂

```typescript
export function createChannelPermissionCallbacks(): ChannelPermissionCallbacks {
  const pending = new Map<string, (response: ChannelPermissionResponse) => void>()

  return {
    onResponse(requestId, handler) {
      // 注册等待响应的回调
      pending.set(requestId.toLowerCase(), handler)
      return () => pending.delete(requestId.toLowerCase())  // 取消注册
    },

    resolve(requestId, behavior, fromServer) {
      // 由 channel server 的通知触发
      // 结构化事件驱动, 不依赖文本正则匹配
      const resolver = pending.get(requestId.toLowerCase())
      if (!resolver) return false
      pending.delete(requestId.toLowerCase())
      resolver({ behavior, fromServer })
      return true
    },
  }
}
```

### 8.4 安全设计

关键安全决策:
- **不是文本匹配**: CC 不对渠道消息做正则匹配。批准必须通过 server 主动发出 `notifications/claude/channel/permission` 结构化事件
- **三重过滤**: connected + 在 `--channels` 允许列表 + 声明了 `claude/channel` 和 `claude/channel/permission` 两个 capability
- **GrowthBook 运行时开关**: `tengu_harbor_permissions`, 可不发版关闭
- **工具输入摘要**: 发送到手机的输入预览限制 200 字符, 避免大文件内容泄露到渠道

```typescript
export function filterPermissionRelayClients<T>(
  clients: readonly T[],
  isInAllowlist: (name: string) => boolean,
): (T & { type: 'connected' })[] {
  return clients.filter(c =>
    c.type === 'connected' &&
    isInAllowlist(c.name) &&
    c.capabilities?.experimental?.['claude/channel'] !== undefined &&
    c.capabilities?.experimental?.['claude/channel/permission'] !== undefined,
  )
}
```

### 8.5 渠道允许列表

`channelAllowlist.ts` 基于 GrowthBook feature flag `tengu_harbor_ledger` 管理:

```typescript
type ChannelAllowlistEntry = {
  marketplace: string   // 插件市场
  plugin: string        // 插件名称
}
```

只有在 `tengu_harbor` feature flag 开启时, 渠道功能才生效。

---

## 9. MCP 认证流程

### 9.1 OAuth 认证架构

MCP 远程服务器 (SSE/HTTP) 支持完整的 OAuth 2.0 流程, 实现位于 `services/mcp/auth.ts`。

```
┌──────────────────────────────────────────────────────────────┐
│                     OAuth 认证流程                            │
│                                                              │
│  ┌──────────┐  401  ┌─────────────┐      ┌───────────────┐  │
│  │ MCP 连接 ├──────►│ AuthProvider │─────►│ OAuth 服务端  │  │
│  └──────────┘       │             │      │ (Discovery)   │  │
│                     │ ClaudeAuth  │      └───────┬───────┘  │
│                     │ Provider    │              │           │
│                     └─────┬───────┘       ┌─────▼─────┐    │
│                           │               │ 授权端点  │    │
│                     ┌─────▼─────┐         └─────┬─────┘    │
│                     │ 本地 HTTP │               │           │
│                     │ 回调服务器│◄──────────────┘           │
│                     │ (随机端口)│    浏览器重定向            │
│                     └─────┬─────┘                           │
│                           │                                  │
│                     ┌─────▼─────┐                           │
│                     │ Token     │                           │
│                     │ Exchange  │                           │
│                     └─────┬─────┘                           │
│                           │                                  │
│                     ┌─────▼──────────┐                      │
│                     │ Secure Storage │                      │
│                     │ (Keychain)     │                      │
│                     └────────────────┘                      │
└──────────────────────────────────────────────────────────────┘
```

### 9.2 ClaudeAuthProvider

```typescript
class ClaudeAuthProvider implements OAuthClientProvider {
  // 从安全存储读取/保存 tokens, client info
  // 处理 token 刷新
  // PKCE 支持 (S256)
  // 元数据发现: /.well-known/oauth-authorization-server
}
```

### 9.3 McpAuthTool (认证伪工具)

当 MCP 服务器处于 `needs-auth` 状态时, 系统为其生成一个认证伪工具, 让模型可以主动触发 OAuth 流程:

```typescript
export function createMcpAuthTool(
  serverName: string,
  config: ScopedMcpServerConfig,
): Tool<InputSchema, McpAuthOutput> {
  return {
    name: buildMcpToolName(serverName, 'authenticate'),
    isMcp: true,

    async call(_input, context) {
      // claudeai-proxy 类型: 引导用户使用 /mcp 命令
      if (config.type === 'claudeai-proxy') {
        return { status: 'unsupported', message: '...' }
      }

      // SSE/HTTP: 启动 OAuth 流程
      const oauthPromise = performMCPOAuthFlow(
        serverName, config,
        url => resolveAuthUrl(url),   // 捕获授权 URL
        controller.signal,
        { skipBrowserOpen: true },     // 不自动打开浏览器
      )

      // 后台: OAuth 完成后自动重连, 替换伪工具为真实工具
      void oauthPromise.then(async () => {
        clearMcpAuthCache()
        const result = await reconnectMcpServerImpl(serverName, config)
        setAppState(prev => ({
          ...prev,
          mcp: {
            ...prev.mcp,
            // 前缀匹配替换: 删除 mcp__<server>__* 的所有工具
            tools: [
              ...reject(prev.mcp.tools, t => t.name?.startsWith(prefix)),
              ...result.tools,    // 注入真实工具
            ],
          },
        }))
      })

      // 立即返回授权 URL 给模型
      return {
        status: 'auth_url',
        authUrl,
        message: `Ask the user to open this URL...`,
      }
    },
  }
}
```

输出类型:
```typescript
type McpAuthOutput = {
  status: 'auth_url' | 'unsupported' | 'error'
  message: string
  authUrl?: string
}
```

### 9.4 认证缓存

为避免重复探测已知需要认证的服务器 (每次产生一个 HTTP 401 + OAuth Discovery 往返), 认证状态被缓存 15 分钟:

```typescript
const MCP_AUTH_CACHE_TTL_MS = 15 * 60 * 1000

// 序列化写入, 防止并发 read-modify-write 竞争
let writeChain = Promise.resolve()

function setMcpAuthCacheEntry(serverId: string): void {
  writeChain = writeChain.then(async () => {
    const cache = await getMcpAuthCache()
    cache[serverId] = { timestamp: Date.now() }
    await writeFile(cachePath, JSON.stringify(cache))
  })
}
```

### 9.5 Cross-App Access (XAA)

XAA (SEP-990) 允许通过 Identity Provider 的 ID Token 进行跨应用认证, 配置为每个服务器的布尔标志:

```typescript
// types.ts
const McpXaaConfigSchema = z.boolean()

// oauth config 中的可选字段
oauth: {
  xaa: true,   // 启用 XAA
  // IdP 连接详情来自全局 settings.xaaIdp
}
```

XAA 流程: IdP 登录获取 ID Token → Token 交换为 MCP 服务器的 access token → 静默认证 (无需打开浏览器)。

### 9.6 Step-Up 检测

```typescript
// 包装 fetch, 检测 403 响应中的 step-up 认证要求
function wrapFetchWithStepUpDetection(
  innerFetch: FetchLike,
  authProvider: ClaudeAuthProvider,
): FetchLike
```

当远程 MCP 服务器返回 403 且响应体包含 step-up 认证指令时, 自动触发提升级别的认证流程。

---

## 10. 关键设计决策总结

| 决策 | 理由 |
|------|------|
| 工具名 `mcp__server__tool` 前缀 | 避免与内建工具冲突; 用于权限规则匹配和前缀批量替换 |
| 描述截断 2048 字符 | OpenAPI 生成的 MCP 服务器描述可达 60KB, 消耗上下文 |
| 工具调用超时 ~28 小时 | MCP 工具可能是长时间运行的任务 |
| 认证缓存 15 分钟 TTL | 平衡重试频率和用户体验 |
| Channel 权限结构化事件 | 文本正则匹配不安全 (可伪造); 需要服务器主动解析并发出事件 |
| InProcessTransport 异步投递 | `queueMicrotask` 避免同步请求/响应导致栈深度问题 |
| 二进制资源写磁盘 | 避免 base64 进入上下文窗口, 大幅节省 token |
| 本地/远程服务器分批连接 | 本地并发 3 (进程资源), 远程并发 20 (仅网络) |
| 原子配置写入 | 临时文件 + fsync + rename 防止写入中断导致配置损坏 |
