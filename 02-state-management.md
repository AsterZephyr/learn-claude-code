# Claude Code 状态管理系统

> 源码版本: v2.1.88 | 路径: `src/state/`, `src/bootstrap/state.ts`, `src/context/`, `src/context.ts`

---

## Architecture Diagram

![State Management](diagrams/04-state-management.svg)

## 目录

1. [架构总览](#1-架构总览)
2. [Store\<T\> 泛型模式](#2-storet-泛型模式)
3. [AppState 类型全解](#3-appstate-类型全解)
4. [Bootstrap State vs AppState](#4-bootstrap-state-vs-appstate)
5. [onChange 副作用处理器](#5-onchange-副作用处理器)
6. [React Context 提供者](#6-react-context-提供者)
7. [Memoized Context (context.ts)](#7-memoized-context-contextts)
8. [状态流转图](#8-状态流转图)

---

## 1. 架构总览

Claude Code 的状态管理采用 **双层架构**:

```
+------------------------------------------------------------------+
|                        React UI 层                                |
|  +----------------------------------------------------------+    |
|  | AppStateProvider (React Context)                          |    |
|  |   Store<AppState>  ---- useSyncExternalStore -----> UI   |    |
|  |   |                                                       |    |
|  |   +-- onChange --> onChangeAppState (副作用)               |    |
|  +----------------------------------------------------------+    |
|                                                                   |
|  +----------------------------------------------------------+    |
|  | 辅助 Context 层                                           |    |
|  |   VoiceProvider    (Store<VoiceState>)                    |    |
|  |   MailboxProvider  (Mailbox 实例)                         |    |
|  |   StatsProvider    (StatsStore)                           |    |
|  |   ModalContext     (行列尺寸)                              |    |
|  |   PromptOverlay    (浮动建议)                              |    |
|  |   OverlayContext   (Escape 键协调)                        |    |
|  |   FpsMetrics       (渲染性能)                              |    |
|  |   QueuedMessage    (排队消息布局)                          |    |
|  +----------------------------------------------------------+    |
+------------------------------------------------------------------+
|                     非 React 层                                    |
|  +----------------------------------------------------------+    |
|  | bootstrap/state.ts (全局可变单例)                          |    |
|  |   - sessionId, cwd, cost, tokens                          |    |
|  |   - telemetry counters                                    |    |
|  |   - model usage, API request cache                        |    |
|  |   - getter/setter 函数 (~200 个导出)                       |    |
|  +----------------------------------------------------------+    |
|                                                                   |
|  +----------------------------------------------------------+    |
|  | context.ts (Memoized 上下文)                               |    |
|  |   - getGitStatus()     -- 会话级缓存                       |    |
|  |   - getSystemContext()  -- 会话级缓存                       |    |
|  |   - getUserContext()    -- CLAUDE.md + 日期                 |    |
|  +----------------------------------------------------------+    |
+------------------------------------------------------------------+
```

核心设计原则:
- **AppState**: 响应式, 驱动 UI 渲染, 通过不可变更新确保正确性
- **Bootstrap State**: 命令式, 服务于非 React 代码 (工具执行、API 调用、遥测), 直接可变
- **Memoized Context**: 会话级一次性计算, 注入 system prompt

---

## 2. Store\<T\> 泛型模式

文件: `src/state/store.ts` (34 行, 整个状态管理的基石)

### 类型签名

```typescript
type Listener = () => void
type OnChange<T> = (args: { newState: T; oldState: T }) => void

export type Store<T> = {
  getState: () => T
  setState: (updater: (prev: T) => T) => void
  subscribe: (listener: Listener) => () => void
}

export function createStore<T>(
  initialState: T,
  onChange?: OnChange<T>,
): Store<T>
```

### 实现细节

```
createStore(initialState, onChange?)
  |
  +-- 闭包捕获:
  |     let state = initialState
  |     const listeners = new Set<Listener>()
  |
  +-- getState(): 返回当前 state 引用 (O(1))
  |
  +-- setState(updater):
  |     1. const prev = state
  |     2. const next = updater(prev)
  |     3. Object.is(next, prev) ? return : 跳过 (短路优化)
  |     4. state = next
  |     5. onChange?.({ newState: next, oldState: prev })
  |     6. for (listener of listeners) listener()
  |
  +-- subscribe(listener):
        1. listeners.add(listener)
        2. return () => listeners.delete(listener)  // 清理函数
```

### 关键设计决策

**不可变更新 + Object.is 短路**: `setState` 接受 updater 函数而非新值, 强制调用者
通过展开运算符 (`...prev`) 创建新对象。如果 updater 返回同一引用 (`Object.is`),
则完全跳过更新 -- 零通知, 零副作用。

**无中间件, 无 reducer**: 与 Redux 不同, Store 没有 action 类型、没有 middleware
管道。所有"副作用逻辑"集中在单个 `onChange` 回调中 (见第 5 节)。这是有意为之 --
Claude Code 的状态变更路径相对集中, 不需要可组合的中间件链。

**同步通知**: `setState` 是同步的。调用后, 所有 listener 立即执行。这在 VoiceState
场景中被显式依赖 (文档注释: "callers can read getVoiceState() immediately after")。

**Set 去重订阅**: 使用 `Set<Listener>` 天然防止重复订阅, 且删除操作 O(1)。

### React 集成: useSyncExternalStore

Store 通过 React 18 的 `useSyncExternalStore` 桥接到组件树:

```typescript
// src/state/AppState.tsx
export function useAppState<T>(selector: (state: AppState) => T): T {
  const store = useAppStore()
  const get = () => selector(store.getState())
  return useSyncExternalStore(store.subscribe, get, get)
}
```

`useAppState` 的使用约束:
- selector 必须返回 **已存在的子对象引用**, 不能构造新对象
- 用 `Object.is` 比较, 新对象每次都被认为是变化
- 多个独立字段应多次调用 hook, 而非合并为一个对象

```typescript
// 正确 -- 直接返回已有引用
const verbose = useAppState(s => s.verbose)
const { text, promptId } = useAppState(s => s.promptSuggestion)

// 错误 -- 构造新对象, 每次都触发重渲染
const data = useAppState(s => ({ v: s.verbose, m: s.mainLoopModel }))
```

---

## 3. AppState 类型全解

文件: `src/state/AppStateStore.ts`

`AppState` 是一个巨型联合类型, 外层包裹 `DeepImmutable<>` (递归只读), 部分字段
由于包含函数类型而排除在外。以下按领域分组:

### 3.1 Settings 与 UI

| 字段 | 类型 | 用途 |
|------|------|------|
| `settings` | `SettingsJson` | 合并后的用户/项目/本地/远程设置 |
| `verbose` | `boolean` | 详细输出模式 |
| `isBriefOnly` | `boolean` | 精简显示模式 |
| `expandedView` | `'none' \| 'tasks' \| 'teammates'` | 展开视图选择 |
| `statusLineText` | `string \| undefined` | 底部状态栏文本 |
| `footerSelection` | `FooterItem \| null` | 底栏 pill 焦点 |
| `activeOverlays` | `ReadonlySet<string>` | 活跃浮层 (Escape 键协调) |
| `spinnerTip` | `string \| undefined` | 加载提示文本 |

### 3.2 Model 与 Thinking

| 字段 | 类型 | 用途 |
|------|------|------|
| `mainLoopModel` | `ModelSetting` | 用户选定模型 (别名或全名) |
| `mainLoopModelForSession` | `ModelSetting` | 会话级模型覆盖 |
| `thinkingEnabled` | `boolean \| undefined` | 是否启用扩展思考 |
| `fastMode` | `boolean` | 快速模式 |
| `effortValue` | `EffortValue \| undefined` | 推理努力等级 |
| `advisorModel` | `string \| undefined` | 服务端 advisor 工具模型 |

### 3.3 Tool 与 Permission

| 字段 | 类型 | 用途 |
|------|------|------|
| `toolPermissionContext` | `ToolPermissionContext` | 权限模式 + 规则 + 会话状态 |
| `denialTracking` | `DenialTrackingState` | 分类器模式下的拒绝追踪 |
| `pendingWorkerRequest` | `{toolName, toolUseId, description} \| null` | Worker 侧待批准请求 |
| `workerSandboxPermissions` | `{queue, selectedIndex}` | Leader 侧沙盒权限请求队列 |

`toolPermissionContext.mode` 是系统中最重要的状态之一, 支持的模式:
`'default' | 'plan' | 'auto' | 'bubble' | 'ungated_auto'` 等。

### 3.4 MCP (Model Context Protocol)

```typescript
mcp: {
  clients: MCPServerConnection[]   // 活跃的 MCP 服务器连接
  tools: Tool[]                    // MCP 提供的工具列表
  commands: Command[]              // MCP 提供的斜杠命令
  resources: Record<string, ServerResource[]>  // 按服务器分组的资源
  pluginReconnectKey: number       // /reload-plugins 触发器
}
```

MCP 状态排除在 `DeepImmutable` 之外 (含函数类型), 由 `useManageMCPConnections`
hook 管理生命周期。

### 3.5 Plugins

```typescript
plugins: {
  enabled: LoadedPlugin[]          // 已激活插件
  disabled: LoadedPlugin[]         // 已禁用插件
  commands: Command[]              // 插件提供的命令
  errors: PluginError[]            // 加载错误
  installationStatus: {            // 后台安装状态
    marketplaces: Array<{name, status, error?}>
    plugins: Array<{id, name, status, error?}>
  }
  needsRefresh: boolean            // 磁盘状态已变, 需要刷新
}
```

### 3.6 Tasks 与 Agents

```typescript
tasks: { [taskId: string]: TaskState }       // 统一任务状态 (Agent 子任务)
agentNameRegistry: Map<string, AgentId>      // 名称 -> ID 注册表
foregroundedTaskId?: string                  // 前台任务 ID
viewingAgentTaskId?: string                  // 正在查看的 teammate 转录
agentDefinitions: AgentDefinitionsResult     // 可用 agent 定义
```

`tasks` 排除在 `DeepImmutable` 之外, 因为 `TaskState` 包含函数类型。

### 3.7 Remote / Bridge (CCR)

远程会话和桥接状态占据了 AppState 中最大的字段块:

| 字段前缀 | 数量 | 用途 |
|----------|------|------|
| `replBridge*` | 14 个字段 | 常驻桥接连接 (CLI <-> claude.ai) |
| `remote*` | 4 个字段 | 远程会话 (--remote 模式) |
| `ultraplan*` | 5 个字段 | Ultraplan CCR 会话 |

### 3.8 Speculation (推测执行)

```typescript
type SpeculationState =
  | { status: 'idle' }
  | {
      status: 'active'
      id: string
      abort: () => void
      startTime: number
      messagesRef: { current: Message[] }        // 可变引用, 避免每消息展开
      writtenPathsRef: { current: Set<string> }   // overlay 写入路径
      boundary: CompletionBoundary | null
      suggestionLength: number
      toolUseCount: number
      isPipelined: boolean
      // ...
    }

speculationSessionTimeSavedMs: number  // 本会话推测节省的总时间
```

推测执行使用 **可变 ref** (`messagesRef`, `writtenPathsRef`) 以避免在高频消息
流中对数组做展开操作。这是对不可变原则的刻意妥协, 用注释标注了原因。

### 3.9 其他领域

| 字段 | 用途 |
|------|------|
| `notifications` | 通知队列 (`current` + `queue`) |
| `elicitation` | MCP elicitation 请求队列 |
| `inbox` | teammate 消息收件箱 |
| `teamContext` | 团队/群体上下文 (leader/worker) |
| `todos` | 按 agentId 分组的 TodoList |
| `fileHistory` | 文件快照历史 (用于 diff/rollback) |
| `attribution` | commit 归属追踪 |
| `sessionHooks` | 会话级 hook 状态 |
| `tungstenActiveSession` | tmux 会话状态 |
| `bagelActive/bagelUrl` | WebBrowser 工具状态 |
| `computerUseMcpState` | Chicago MCP (计算机使用) 状态 |
| `replContext` | REPL 工具 VM 上下文 (跨调用持久) |
| `promptSuggestion` | 提示建议 (TAB 补全) |
| `skillImprovement` | 技能改进建议 |
| `initialMessage` | 初始消息 (CLI 参数 / Plan mode 退出) |
| `authVersion` | 认证版本 (登录/登出触发重新获取) |

### 3.10 getDefaultAppState()

`getDefaultAppState()` 构建完整初始状态, 包含:
- `getInitialSettings()` 读取合并后的设置
- `shouldEnableThinkingByDefault()` 决定是否启用思考
- `shouldEnablePromptSuggestion()` 决定是否启用提示建议
- teammate 检测: 如果是 teammate 且要求 plan mode, 初始模式为 `'plan'`

---

## 4. Bootstrap State vs AppState

### 为什么需要两个 Store?

```
                 Bootstrap State                    AppState
                 ===============                    ========
位置:            src/bootstrap/state.ts             src/state/AppStateStore.ts
类型:            模块级可变单例 (let STATE)          Store<AppState> (React Context)
更新方式:        直接赋值 (setter 函数)             setState(prev => ({...prev, ...}))
通知机制:        无                                  listener 订阅 + React 重渲染
生命周期:        进程启动到退出                      React 组件树挂载到卸载
不可变:          否                                  是 (DeepImmutable + 展开)
线程安全:        N/A (单线程)                        N/A (单线程)
```

### 分界原则

**Bootstrap State 管理的** (进程级, 工具/API 代码直接读取):
- 会话身份: `sessionId`, `parentSessionId`, `originalCwd`, `projectRoot`
- 成本/用量: `totalCostUSD`, `modelUsage`, `totalLinesAdded/Removed`
- 遥测: `meter`, `sessionCounter`, `loggerProvider`, `eventLogger`
- API 缓存: `lastAPIRequest`, `lastAPIRequestMessages`, `lastClassifierRequests`
- 模型配置: `mainLoopModelOverride`, `modelStrings`
- 认证: `sessionIngressToken`, `oauthTokenFromFd`, `apiKeyFromFd`
- 会话标志: `isInteractive`, `kairosActive`, `hasExitedPlanMode`
- 缓存控制: `promptCache1hEligible`, `afkModeHeaderLatched`, `thinkingClearLatched`
- 插件配置: `inlinePlugins`, `chromeFlagOverride`, `useCoworkPlugins`

**AppState 管理的** (驱动 UI + 需要响应式更新):
- 所有影响 UI 渲染的状态
- 需要 onChange 副作用的状态 (如 permission mode -> CCR 通知)
- MCP 连接状态 (由 React Effect 管理生命周期)
- 任务/Agent 状态 (UI 面板展示)
- 通知队列 (toast 渲染)

### 交叉引用

两个 store 之间存在有限的交叉引用:

```
AppState.mainLoopModel 变更
  --> onChangeAppState()
    --> setMainLoopModelOverride(newModel)   // 写入 bootstrap state
    --> updateSettingsForSource(...)          // 持久化到设置文件

Bootstrap.cachedClaudeMdContent
  <-- context.ts getUserContext()
    --> setCachedClaudeMdContent(content)     // 写入 bootstrap state
  --> yoloClassifier.ts 读取                  // 打破循环依赖
```

### 注释警告

Bootstrap state 文件中有强烈的警告注释:

```typescript
// DO NOT ADD MORE STATE HERE - BE JUDICIOUS WITH GLOBAL STATE
// ALSO HERE - THINK THRICE BEFORE MODIFYING
// AND ESPECIALLY HERE
```

这反映了团队对全局可变状态膨胀的警惕。约 200 个 getter/setter 函数表明该模块
已经相当庞大, 但由于它是 import DAG 的叶节点 (不依赖其他应用模块), 迁移成本
高于维护成本。

---

## 5. onChange 副作用处理器

文件: `src/state/onChangeAppState.ts`

`onChangeAppState` 在每次 `setState` 产生新引用时同步执行。它是 AppState 变更
产生外部副作用的 **唯一收口点**。

### 5.1 Permission Mode 同步 (最重要的副作用)

```
setState(...toolPermissionContext.mode 变更...)
  |
  onChangeAppState()
  |
  +-- prevMode !== newMode?
  |     |
  |     +-- toExternalPermissionMode(prevMode) vs toExternalPermissionMode(newMode)
  |     |     过滤内部模式 (bubble, ungated auto -> 'default')
  |     |     避免 CCR 看到仅限内部的模式名
  |     |
  |     +-- 如果外部模式确实变化:
  |     |     notifySessionMetadataChanged({
  |     |       permission_mode: newExternal,
  |     |       is_ultraplan_mode: isUltraplan ? true : null
  |     |     })
  |     |     --> ccrClient.reportMetadata  (通知 CCR web UI)
  |     |
  |     +-- 无论外部模式是否变化:
  |           notifyPermissionModeChanged(newMode)
  |           --> SDK status stream (print.ts 中注册的 listener)
```

源码注释详细解释了为什么要在这里集中处理: 之前有 8+ 个变更路径 (Shift+Tab 切换、
ExitPlanMode 对话框、/plan 命令、rewind、REPL bridge 等) 各自通知 CCR, 导致
遗漏和不一致。现在 **任何** `setAppState` 触发的 mode 变更都会自动同步。

### 5.2 Model 变更持久化

```typescript
// mainLoopModel 变为 null -> 从设置中移除
if (newState.mainLoopModel !== oldState.mainLoopModel && newState.mainLoopModel === null) {
  updateSettingsForSource('userSettings', { model: undefined })
  setMainLoopModelOverride(null)  // 同步到 bootstrap state
}

// mainLoopModel 变为非 null -> 保存到设置
if (newState.mainLoopModel !== oldState.mainLoopModel && newState.mainLoopModel !== null) {
  updateSettingsForSource('userSettings', { model: newState.mainLoopModel })
  setMainLoopModelOverride(newState.mainLoopModel)
}
```

### 5.3 视图/配置持久化

```typescript
// expandedView -> 持久化到 globalConfig (向后兼容两个字段)
if (newState.expandedView !== oldState.expandedView) {
  saveGlobalConfig(current => ({
    ...current,
    showExpandedTodos: newState.expandedView === 'tasks',
    showSpinnerTree: newState.expandedView === 'teammates',
  }))
}

// verbose -> 持久化到 globalConfig
if (newState.verbose !== oldState.verbose) {
  saveGlobalConfig(current => ({ ...current, verbose: newState.verbose }))
}
```

### 5.4 Settings 变更 -> 清除认证缓存

```typescript
if (newState.settings !== oldState.settings) {
  clearApiKeyHelperCache()
  clearAwsCredentialsCache()
  clearGcpCredentialsCache()

  // env 变更 -> 重新应用环境变量 (仅增量, 不删除)
  if (newState.settings.env !== oldState.settings.env) {
    applyConfigEnvironmentVariables()
  }
}
```

### 5.5 反向同步: 外部元数据 -> AppState

`externalMetadataToAppState` 函数将 CCR 的 `SessionExternalMetadata` 转换为
AppState 更新器, 用于 worker 重启后恢复状态:

```typescript
export function externalMetadataToAppState(
  metadata: SessionExternalMetadata,
): (prev: AppState) => AppState {
  return prev => ({
    ...prev,
    ...(typeof metadata.permission_mode === 'string'
      ? { toolPermissionContext: { ...prev.toolPermissionContext,
            mode: permissionModeFromString(metadata.permission_mode) } }
      : {}),
    ...(typeof metadata.is_ultraplan_mode === 'boolean'
      ? { isUltraplanMode: metadata.is_ultraplan_mode }
      : {}),
  })
}
```

---

## 6. React Context 提供者

### 6.1 提供者层次结构

```
<HasAppStateContext.Provider value={true}>
  <AppStoreContext.Provider value={store}>      // Store<AppState>
    <MailboxProvider>                            // Mailbox 实例
      <VoiceProvider>                           // Store<VoiceState> (ant-only)
        <PromptOverlayProvider>                 // 浮动建议 (FullscreenLayout)
          <FpsMetricsProvider>                  // 渲染性能指标
            <StatsProvider>                     // StatsStore
              {children}
            </StatsProvider>
          </FpsMetricsProvider>
        </PromptOverlayProvider>
      </VoiceProvider>
    </MailboxProvider>
  </AppStoreContext.Provider>
</HasAppStateContext.Provider>
```

注意: `ModalContext` 和 `QueuedMessageContext` 不是全局提供者, 而是在特定组件
子树中按需嵌套。

### 6.2 各 Context 详解

#### AppStoreContext (`state/AppState.tsx`)

```typescript
export const AppStoreContext = React.createContext<AppStateStore | null>(null)
```

核心 store context。通过 `HasAppStateContext` 防止嵌套 (抛出 Error)。
Store 创建一次, 永不变更 -- Context value 稳定, 不触发消费者重渲染。
消费者通过 `useSyncExternalStore` 订阅 slice。

提供的 hooks:
- `useAppState<T>(selector)` -- 订阅 slice, selector 变化时重渲染
- `useSetAppState()` -- 获取 setState, 稳定引用, 永不重渲染
- `useAppStateStore()` -- 获取完整 store (传给非 React 代码)
- `useAppStateMaybeOutsideOfProvider<T>(selector)` -- 安全版, 返回 `T | undefined`

#### MailboxProvider (`context/mailbox.tsx`)

```typescript
const MailboxContext = createContext<Mailbox | undefined>(undefined)
```

封装 `Mailbox` 实例 (消息传递通道), 用于组件间异步通信。
`useMemo(() => new Mailbox(), [])` 确保单例。

#### VoiceProvider (`context/voice.tsx`)

```typescript
type VoiceState = {
  voiceState: 'idle' | 'recording' | 'processing'
  voiceError: string | null
  voiceInterimTranscript: string
  voiceAudioLevels: number[]
  voiceWarmingUp: boolean
}
```

独立的 `Store<VoiceState>`, 采用与 AppState 相同的 `createStore` + 
`useSyncExternalStore` 模式。通过 `feature('VOICE_MODE')` 条件加载 -- 
外部构建中被替换为直通组件 (`children => children`)。

hooks:
- `useVoiceState(selector)` -- 订阅 voice state slice
- `useSetVoiceState()` -- 获取 setState

#### NotificationsContext (`context/notifications.tsx`)

不是独立 Context -- 直接操作 `AppState.notifications`。

```typescript
notifications: {
  current: Notification | null   // 当前显示的通知
  queue: Notification[]          // 排队等待的通知
}
```

通知类型: `TextNotification | JSXNotification`, 支持优先级 (`low | medium | 
high | immediate`)、超时 (默认 8s)、折叠 (`fold` 合并同 key 通知)、失效 
(`invalidates` 移除指定 key)。

`immediate` 优先级通知会清除当前 timeout, 立即替换。

#### StatsProvider (`context/stats.tsx`)

```typescript
export type StatsStore = {
  increment(name: string, value?: number): void
  set(name: string, value: number): void
  observe(name: string, value: number): void    // 水库采样直方图
  add(name: string, value: string): void        // Set<string> 去重
  getAll(): Record<string, number>
}
```

会话级指标收集器, 使用水库采样 (Algorithm R, 容量 1024) 记录直方图数据。
支持 P50/P90/P99 百分位计算。通过 `createStatsStore()` 工厂创建, 
非 Store\<T\> 模式。

#### OverlayContext (`context/overlayContext.tsx`)

解决 Escape 键冲突: 当浮层 (Select/MultiSelect) 打开时, Escape 应该关闭
浮层而不是取消请求。

```typescript
useRegisterOverlay(id: string, enabled?: boolean)
```

自动在 mount 时注册, unmount 时注销。操作 `AppState.activeOverlays` Set。
`NON_MODAL_OVERLAYS` (如 'autocomplete') 不阻止 TextInput 聚焦。

#### PromptOverlayProvider (`context/promptOverlayContext.tsx`)

```typescript
type PromptOverlayData = {
  suggestions: SuggestionItem[]
  selectedSuggestion: number
  maxColumnWidth?: number
}
```

解决 FullscreenLayout 的 `overflowY:hidden` 裁剪问题。浮层内容 (斜杠命令建议)
通过 portal 机制渲染到裁剪区域外。

分为 data/setter 双 context, 避免写入者因自己的写入而重渲染。

#### ModalContext (`context/modalContext.tsx`)

```typescript
type ModalCtx = {
  rows: number
  columns: number
  scrollRef: RefObject<ScrollBoxHandle | null> | null
}
```

由 FullscreenLayout 在 modal slot 中设置。用于:
- 抑制 Pane 的全宽 Divider
- 约束 Select 分页行数
- 切换 tab 时重置 scroll

#### FpsMetricsProvider (`context/fpsMetrics.tsx`)

```typescript
type FpsMetricsGetter = () => FpsMetrics | undefined
```

注入获取 FPS 指标的函数引用, 用于开发模式下的渲染性能监控。

#### QueuedMessageContext (`context/QueuedMessageContext.tsx`)

```typescript
type QueuedMessageContextValue = {
  isQueued: boolean
  isFirst: boolean
  paddingWidth: number
}
```

在排队消息列表中提供布局上下文 (是否是队列中的消息、是否是第一条、
内边距宽度)。Brief 模式下 padding 为 0 避免双重缩进。

---

## 7. Memoized Context (context.ts)

文件: `src/context.ts`

这组函数使用 lodash `memoize` 实现 **会话级一次性缓存** -- 整个会话期间只
计算一次, 结果注入到 system prompt 中。

### 7.1 getGitStatus

```typescript
export const getGitStatus = memoize(async (): Promise<string | null> => { ... })
```

并行执行 5 个 git 命令:

```
Promise.all([
  getBranch(),                    // 当前分支
  getDefaultBranch(),             // 主分支 (用于 PR)
  git status --short              // 工作区状态
  git log --oneline -n 5          // 最近 5 次提交
  git config user.name            // Git 用户名
])
```

处理逻辑:
- 非 git 目录: 返回 null
- `status` 超过 2000 字符: 截断并附加提示
- 测试环境: 直接返回 null (避免循环)

输出格式示例:
```
This is the git status at the start of the conversation. Note that...
Current branch: feat/state-mgmt
Main branch: main
Git user: Frank
Status: M src/state/store.ts
Recent commits: abc1234 feat: add Store<T> pattern
```

### 7.2 getSystemContext

```typescript
export const getSystemContext = memoize(
  async (): Promise<{ [k: string]: string }> => { ... }
)
```

组合:
- `gitStatus` -- 来自 `getGitStatus()` (CCR 模式下跳过)
- `cacheBreaker` -- 仅 ant-only 调试功能, 通过 `setSystemPromptInjection` 设置

`setSystemPromptInjection` 会同时清除 `getUserContext` 和 `getSystemContext` 的
memoize 缓存 (`cache.clear?.()`), 实现 cache busting。

### 7.3 getUserContext

```typescript
export const getUserContext = memoize(
  async (): Promise<{ [k: string]: string }> => { ... }
)
```

组合:
- `claudeMd` -- CLAUDE.md 文件内容 (目录遍历 + 合并)
- `currentDate` -- 当前日期字符串

CLAUDE.md 加载逻辑:
- `CLAUDE_CODE_DISABLE_CLAUDE_MDS` 环境变量: 完全禁用
- `--bare` 模式: 跳过自动发现, 但保留 `--add-dir` 指定的目录
- 正常模式: `getClaudeMds(filterInjectedMemoryFiles(await getMemoryFiles()))`
- 加载后通过 `setCachedClaudeMdContent()` 写入 bootstrap state, 
  供 yoloClassifier 读取 (打破循环依赖)

### 7.4 缓存策略对比

```
+-------------------+------------------+------------------+------------------+
| 缓存层            | getGitStatus     | getSystemContext  | getUserContext   |
+-------------------+------------------+------------------+------------------+
| 缓存机制          | lodash memoize   | lodash memoize   | lodash memoize   |
| 缓存粒度          | 会话级           | 会话级            | 会话级           |
| 失效条件          | 不失效           | setSystemPrompt-  | setSystemPrompt- |
|                   |                  | Injection 清除    | Injection 清除   |
| 异步              | 是               | 是                | 是               |
| 跳过条件          | 非 git / test    | CCR 模式          | DISABLE / bare   |
+-------------------+------------------+------------------+------------------+
```

注意: 这些缓存是 **会话级** 的, 意味着会话开始时的 git status 不会在会话中更新。
system prompt 中明确标注: "this status is a snapshot in time, and will not update
during the conversation"。

---

## 8. 状态流转图

### 8.1 完整数据流

```
CLI 参数 / 环境变量
  |
  v
+-------------------+
| bootstrap/state.ts|---> 非 React 代码直接读取
| (进程级可变单例)   |     (工具执行、API 调用、遥测、认证)
+-------------------+
  |
  | getDefaultAppState() 读取初始设置
  v
+-------------------+       setState(updater)
| Store<AppState>   |<----- 组件 / 工具 / 命令
| (React Context)   |
+-------------------+
  |           |
  |           v
  |    onChangeAppState()
  |      |    |    |    |
  |      |    |    |    +-- saveGlobalConfig() [持久化]
  |      |    |    +------- setMainLoopModelOverride() [同步到 bootstrap]
  |      |    +------------ notifySessionMetadataChanged() [CCR 通知]
  |      +----------------- notifyPermissionModeChanged() [SDK 流]
  |
  | useSyncExternalStore(store.subscribe, selector)
  v
+-------------------+
| React 组件树       |
|   useAppState()   |---> 精确 slice 订阅, 最小化重渲染
|   useSetAppState()|---> 稳定引用, 零重渲染
+-------------------+
```

### 8.2 Settings 变更流

```
文件变更 (settings.json / .claude.json / .claude/settings.local.json)
  |
  v
FileWatcher
  |
  v
useSettingsChange(onSettingsChange)
  |
  v
applySettingsChange(source, store.setState)
  |
  v
store.setState(prev => ({ ...prev, settings: mergedSettings }))
  |
  v
onChangeAppState() --> clearApiKeyHelperCache()
                   --> clearAwsCredentialsCache()
                   --> clearGcpCredentialsCache()
                   --> applyConfigEnvironmentVariables()
```

### 8.3 Permission Mode 变更的 8 条路径

```
                           store.setState(...)
                                  |
路径1: Shift+Tab 循环 ----------->|
路径2: ExitPlanMode 对话框 ------>|
路径3: /plan 斜杠命令 ----------->|
路径4: rewind 操作 ------------->|
路径5: REPL Bridge 设置 -------->|
路径6: set_permission_mode ------>|  所有路径汇聚到 onChangeAppState
路径7: headless/SDK 模式 -------->|  统一通知 CCR + SDK
路径8: autoMode 触发 ----------->|
                                  |
                                  v
                        onChangeAppState()
                         |            |
                         v            v
                 notifySession   notifyPermission
                 MetadataChanged ModeChanged
                    (CCR)         (SDK)
```

### 8.4 Store\<T\> 内部状态机

```
          setState(updater)
               |
               v
        +------+------+
        |  prev = state |
        |  next = updater(prev)  |
        +------+------+
               |
        Object.is(next, prev)?
        /                \
      YES                NO
       |                  |
       v                  v
    NOOP          state = next
   (返回)          |
                   v
              onChange?.(old, new)
                   |
                   v
              for listener:
                listener()
                   |
                   v
              useSyncExternalStore
              检测 selector 结果变化
              /            \
            变化          不变
             |              |
             v              v
          re-render       NOOP
```

---

## 附录: 关键文件索引

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/state/store.ts` | 34 | Store\<T\> 泛型实现 |
| `src/state/AppStateStore.ts` | ~570 | AppState 类型定义 + getDefaultAppState |
| `src/state/AppState.tsx` | ~200 | React 桥接 (Provider + hooks) |
| `src/state/onChangeAppState.ts` | ~170 | 状态变更副作用 |
| `src/state/selectors.ts` | - | 公共 selector 函数 |
| `src/bootstrap/state.ts` | ~1750 | 全局可变单例 (~200 getter/setter) |
| `src/context.ts` | ~190 | Memoized git/CLAUDE.md 上下文 |
| `src/context/mailbox.tsx` | ~38 | Mailbox 消息通道 Context |
| `src/context/voice.tsx` | ~80 | 语音状态 Store Context (ant-only) |
| `src/context/notifications.tsx` | ~800 | 通知系统 (操作 AppState) |
| `src/context/stats.tsx` | ~600 | 会话指标收集器 (水库采样) |
| `src/context/overlayContext.tsx` | ~350 | Escape 键浮层协调 |
| `src/context/promptOverlayContext.tsx` | ~300 | 提示建议浮层 portal |
| `src/context/modalContext.tsx` | ~60 | Modal 尺寸 Context |
| `src/context/fpsMetrics.tsx` | ~30 | FPS 渲染指标 Context |
| `src/context/QueuedMessageContext.tsx` | ~65 | 排队消息布局 Context |
