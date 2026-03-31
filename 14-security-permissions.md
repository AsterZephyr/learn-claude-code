# Claude Code v2.1.88 安全与权限系统

## Architecture Diagram

![Security and Permissions Architecture](diagrams/14-security-permissions.svg)

## 1. 架构概览

Claude Code 的安全模型采用多层防御架构:工作区信任对话 -> 权限模式 -> 权限规则 -> 工具级检查 -> 沙箱隔离。每一层都是 fail-closed 设计,不确定时拒绝或提示用户确认。

```
用户输入
  |
  v
+-------------------+
| Trust Dialog      |  <-- 首次进入工作区时,确认是否信任该目录
+-------------------+
  |
  v
+-------------------+
| Permission Mode   |  <-- default / acceptEdits / plan / auto / bypassPermissions / dontAsk
+-------------------+
  |
  v
+-------------------+
| Permission Rules  |  <-- allow / deny / ask 规则,按来源分层
+-------------------+
  |
  v
+-------------------+
| Tool-level Check  |  <-- 各工具自身的 checkPermissions 逻辑
+-------------------+
  |
  v
+-------------------+
| Auto-mode         |  <-- AI 分类器判定(仅 auto 模式)
| Classifier        |
+-------------------+
  |
  v
+-------------------+
| Sandbox           |  <-- macOS sandbox-exec / Linux bubblewrap
+-------------------+
  |
  v
+-------------------+
| Enterprise Policy |  <-- 组织级策略限制
+-------------------+
```

---

## 2. 权限模式 (Permission Modes)

### 2.1 模式定义

权限模式定义在 `src/types/permissions.ts`:

```typescript
export const EXTERNAL_PERMISSION_MODES = [
  'acceptEdits',
  'bypassPermissions',
  'default',
  'dontAsk',
  'plan',
] as const

export type ExternalPermissionMode = (typeof EXTERNAL_PERMISSION_MODES)[number]
export type InternalPermissionMode = ExternalPermissionMode | 'auto' | 'bubble'
export type PermissionMode = InternalPermissionMode
```

### 2.2 各模式行为

| 模式 | 行为 | 安全级别 |
|------|------|----------|
| `default` | 所有非只读操作都需要用户确认 | 最高 |
| `plan` | 只允许读操作,阻止写操作(Plan Mode) | 高 |
| `acceptEdits` | 自动允许工作目录内的文件编辑,Bash 命令仍需确认 | 中 |
| `auto` | AI 分类器自动判定(Anthropic 内部/实验性功能) | 中低 |
| `bypassPermissions` | 绕过大部分权限检查(需 `--dangerously-skip-permissions` 启动) | 低 |
| `dontAsk` | 将所有 `ask` 决策转为 `deny`,不提示用户 | 特殊 |

### 2.3 模式切换

用户通过 Shift+Tab 循环切换模式。切换逻辑在 `src/utils/permissions/getNextPermissionMode.ts`:

```
外部用户: default -> acceptEdits -> plan -> [bypassPermissions] -> default
Anthropic 内部: default -> [bypassPermissions] -> [auto] -> default
```

模式切换时会执行 `transitionPermissionMode`,特别是进入 `auto` 模式时会剥离危险的权限规则(如 `Bash(python:*)` 等通配符规则),防止分类器被绕过。

---

## 3. 权限规则系统

### 3.1 规则类型

```typescript
// src/types/permissions.ts
export type PermissionBehavior = 'allow' | 'deny' | 'ask'

export type PermissionRuleValue = {
  toolName: string       // 如 "Bash", "Edit", "mcp__server1__tool1"
  ruleContent?: string   // 如 "git *", "domain:example.com", "/path/**"
}

export type PermissionRule = {
  source: PermissionRuleSource
  ruleBehavior: PermissionBehavior
  ruleValue: PermissionRuleValue
}
```

### 3.2 规则来源与优先级

```typescript
export type PermissionRuleSource =
  | 'userSettings'       // ~/.claude/settings.json
  | 'projectSettings'    // .claude/settings.json (项目目录)
  | 'localSettings'      // .claude/settings.local.json
  | 'flagSettings'       // 功能标志设置
  | 'policySettings'     // 企业管理策略
  | 'cliArg'             // 命令行参数
  | 'command'            // 运行时命令
  | 'session'            // 会话内临时设置
```

规则按来源存储在 `ToolPermissionContext` 中:

```typescript
export type ToolPermissionContext = DeepImmutable<{
  mode: PermissionMode
  additionalWorkingDirectories: Map<string, AdditionalWorkingDirectory>
  alwaysAllowRules: ToolPermissionRulesBySource   // { userSettings: ["Bash(git *)"], ... }
  alwaysDenyRules: ToolPermissionRulesBySource
  alwaysAskRules: ToolPermissionRulesBySource
  isBypassPermissionsModeAvailable: boolean
  isAutoModeAvailable?: boolean
  strippedDangerousRules?: ToolPermissionRulesBySource  // auto 模式下被剥离的规则
  shouldAvoidPermissionPrompts?: boolean  // 后台 agent 无法显示 UI
  awaitAutomatedChecksBeforeDialog?: boolean
  prePlanMode?: PermissionMode  // 模型主动进入 plan 模式前保存的原始模式
}>
```

### 3.3 规则语法格式

规则以字符串格式存储,由 `permissionRuleParser.ts` 解析:

```
"Bash"                    -> { toolName: "Bash" }                    // 整个工具
"Bash(git *)"             -> { toolName: "Bash", ruleContent: "git *" }  // 命令前缀
"Edit(/src/**)"           -> { toolName: "Edit", ruleContent: "/src/**" }  // 路径模式
"WebFetch(domain:api.com)"-> { toolName: "WebFetch", ruleContent: "domain:api.com" }
"mcp__server1"            -> { toolName: "mcp__server1" }            // MCP 服务器级别
"mcp__server1__*"         -> { toolName: "mcp__server1__*" }         // 通配符
```

### 3.4 settings.json 中的配置

```json
{
  "permissions": {
    "allow": ["Bash(git *)", "Edit(/src/**)"],
    "deny": ["Bash(rm -rf *)"],
    "ask": ["Bash(npm publish:*)"]
  }
}
```

### 3.5 企业管理策略控制

`policySettings` 源可以设置 `allowManagedPermissionRulesOnly: true`,此时:
- 只有来自 `policySettings` 的权限规则生效
- 用户级别的 "Always Allow" 选项被隐藏
- 沙箱域名也受此限制

---

## 4. 权限解析流程

核心逻辑在 `src/utils/permissions/permissions.ts` 的 `hasPermissionsToUseTool` 函数。

### 4.1 流程图

```
hasPermissionsToUseTool(tool, input, context)
  |
  v
hasPermissionsToUseToolInner(tool, input, context)
  |
  |--- Step 1a: 检查 deny 规则 (整个工具)
  |     -> getDenyRuleForTool() 匹配? => { behavior: 'deny' }
  |
  |--- Step 1b: 检查 ask 规则 (整个工具)
  |     -> getAskRuleForTool() 匹配?
  |        -> 如果沙箱可自动允许则跳过,否则 => { behavior: 'ask' }
  |
  |--- Step 1c: 调用工具自身的 checkPermissions()
  |     -> 返回 allow / deny / ask / passthrough
  |
  |--- Step 1d: 工具拒绝? => 直接返回 deny
  |
  |--- Step 1e: 需要用户交互? => 直接返回 ask
  |
  |--- Step 1f: ask 规则(内容级别)? => 即使 bypass 模式也必须确认
  |
  |--- Step 1g: 安全检查(如 .git/, .claude/)? => 绕过免疫,必须确认
  |
  |--- Step 2a: bypassPermissions 模式? => allow
  |
  |--- Step 2b: 工具在 allow 列表? => allow
  |
  |--- Step 3: passthrough 转为 ask
  |
  v (回到 hasPermissionsToUseTool)
  |
  |--- 如果 allow: 重置连续拒绝计数,返回
  |
  |--- 如果 ask:
  |     |--- dontAsk 模式? => deny
  |     |--- auto 模式?
  |     |     |--- 安全检查(非分类器可批准)? => 保持 ask 或 deny
  |     |     |--- acceptEdits 快速路径: 模拟 acceptEdits 模式检查
  |     |     |     -> 通过? => allow (跳过分类器)
  |     |     |--- 安全工具白名单? => allow (跳过分类器)
  |     |     |--- 运行 YOLO 分类器
  |     |     |     -> shouldBlock=false? => allow
  |     |     |     -> shouldBlock=true? 
  |     |     |        -> 拒绝追踪:连续>=3 或总计>=20?
  |     |     |           -> 是: 回退到交互式提示
  |     |     |           -> 否: deny
  |     |--- 后台 agent (shouldAvoidPermissionPrompts)?
  |     |     => deny (无法显示 UI)
  |     |--- 返回 ask (交给 UI 层处理)
```

### 4.2 工具级权限检查

每个工具实现自己的 `checkPermissions`:

```typescript
// Tool 接口中
checkPermissions(
  input: z.infer<Input>,
  context: ToolUseContext,
): Promise<PermissionResult>
```

典型返回值:
- `{ behavior: 'allow', updatedInput }` -- 工具判定安全
- `{ behavior: 'deny', message }` -- 工具拒绝
- `{ behavior: 'ask', message, suggestions }` -- 需要用户确认
- `{ behavior: 'passthrough', message }` -- 交由通用权限系统处理

`buildTool` 的默认 `checkPermissions` 返回 `{ behavior: 'allow' }`,即默认允许。安全相关工具(如 Bash, Edit)必须覆写此方法。

### 4.3 规则匹配

工具名匹配逻辑 (`toolMatchesRule`):

```typescript
function toolMatchesRule(tool, rule): boolean {
  // 规则必须没有 ruleContent 才匹配整个工具
  if (rule.ruleValue.ruleContent !== undefined) return false
  
  // 直接名称匹配
  if (rule.ruleValue.toolName === nameForRuleMatch) return true
  
  // MCP 服务器级别匹配: "mcp__server1" 匹配 "mcp__server1__tool1"
  // 通配符匹配: "mcp__server1__*" 匹配所有来自 server1 的工具
  return (ruleInfo !== null && toolInfo !== null &&
    (ruleInfo.toolName === undefined || ruleInfo.toolName === '*') &&
    ruleInfo.serverName === toolInfo.serverName)
}
```

---

## 5. 交互式权限处理

### 5.1 PermissionContext

`src/hooks/toolPermission/PermissionContext.ts` 封装了权限决策的上下文:

```typescript
type PermissionApprovalSource =
  | { type: 'hook'; permanent?: boolean }    // Hook 自动批准
  | { type: 'user'; permanent: boolean }     // 用户交互批准
  | { type: 'classifier' }                   // 分类器批准

type PermissionRejectionSource =
  | { type: 'hook' }                         // Hook 拒绝
  | { type: 'user_abort' }                   // 用户中止
  | { type: 'user_reject'; hasFeedback: boolean }  // 用户拒绝(可能附带反馈)
```

### 5.2 交互式处理流程

`interactiveHandler.ts` 管理主代理的交互式权限流程:

```
权限决策为 ask
  |
  v
推入 ToolUseConfirm 队列 (React 状态)
  |
  +--> 并行: 执行 PermissionRequest hooks
  |         |-> hook 批准? => resolveOnce(allow)
  |         |-> hook 拒绝? => resolveOnce(deny)
  |
  +--> 并行: 执行 Bash 分类器检查 (如果是 Bash 工具)
  |         |-> 分类器批准? => resolveOnce(allow)
  |
  +--> 用户交互 (UI 渲染权限对话框)
  |         |-> 用户允许? => handleUserAllow => resolveOnce(allow)
  |         |-> 用户拒绝? => cancelAndAbort => resolveOnce(deny)
  |
  v
ResolveOnce 保证只有一个源可以最终解析
```

### 5.3 PermissionUpdate 持久化

用户在权限对话框中选择 "Always Allow" 时,产生 `PermissionUpdate`:

```typescript
type PermissionUpdate = {
  type: 'addRules' | 'removeRules'
  rules: PermissionRuleValue[]
  behavior: PermissionBehavior
  destination: PermissionUpdateDestination  // 'localSettings' | 'userSettings' | 'projectSettings' | 'session'
}
```

更新同时作用于内存中的 `ToolPermissionContext` 和磁盘上的 settings.json。

---

## 6. 信任模型与信任对话框

### 6.1 Trust Dialog

`src/components/TrustDialog/TrustDialog.tsx` 在首次进入工作区时显示信任确认对话框。

检查项目:
- MCP 服务器配置
- Hooks 配置
- Bash 权限规则
- API Key Helper
- AWS/GCP 命令配置
- 危险环境变量(不在 SAFE_ENV_VARS 中的)
- Slash commands 中的 Bash 权限
- Skills 中的 Bash 权限

信任状态存储:
- 非 home 目录: 持久化到 `.claude/projects/{hash}/config.json` 中的 `hasTrustDialogAccepted`
- home 目录: 仅存储在会话内存中(`setSessionTrustAccepted`),不持久化

### 6.2 信任检查工具

`src/components/TrustDialog/utils.ts` 提供检测函数:

```typescript
getHooksSources(): string[]           // 检查项目/本地设置中的 hooks
getBashPermissionSources(): string[]  // 检查 Bash allow 规则
getApiKeyHelperSources(): string[]    // 检查 apiKeyHelper 配置
getAwsCommandsSources(): string[]     // 检查 AWS 命令配置
getGcpCommandsSources(): string[]     // 检查 GCP 命令配置
getDangerousEnvVarsSources(): string[] // 检查危险环境变量
getOtelHeadersHelperSources(): string[] // 检查 OTEL headers helper
```

这些函数只检查 `projectSettings` 和 `localSettings` 这两个来源,因为用户级别设置被认为是用户自己配置的,无需确认。

---

## 7. 沙箱实现

### 7.1 架构

沙箱系统由 `@anthropic-ai/sandbox-runtime` 包提供核心能力,`src/utils/sandbox/sandbox-adapter.ts` 作为适配层集成到 Claude Code 中。

```typescript
export interface ISandboxManager {
  initialize(sandboxAskCallback?: SandboxAskCallback): Promise<void>
  isSupportedPlatform(): boolean
  isSandboxingEnabled(): boolean
  isSandboxRequired(): boolean
  isAutoAllowBashIfSandboxedEnabled(): boolean
  areUnsandboxedCommandsAllowed(): boolean
  
  // 限制配置
  getFsReadConfig(): FsReadRestrictionConfig
  getFsWriteConfig(): FsWriteRestrictionConfig
  getNetworkRestrictionConfig(): NetworkRestrictionConfig
  
  // 命令包装
  wrapWithSandbox(command: string, binShell?: string, 
    customConfig?: Partial<SandboxRuntimeConfig>,
    abortSignal?: AbortSignal): Promise<string>
    
  // 清理
  cleanupAfterCommand(): void  // 包括 scrubBareGitRepoFiles
}
```

### 7.2 文件系统限制

沙箱配置从 settings 转换为 `SandboxRuntimeConfig`:

```typescript
function convertToSandboxRuntimeConfig(settings): SandboxRuntimeConfig {
  // 始终允许写入:
  //   - 当前工作目录 (".")
  //   - Claude 临时目录
  //   - git worktree 主仓库路径(如果在 worktree 中)
  //   - --add-dir 添加的额外目录
  //   - permissions.allow 中的 Edit 路径
  
  // 始终拒绝写入:
  //   - 所有 settings.json 文件路径(防止沙箱逃逸)
  //   - 托管设置目录 (managed settings drop-in dir)
  //   - .claude/skills 目录(防止注入恶意 skills)
  //   - 裸 git 仓库文件 (HEAD, objects, refs, hooks, config) -- 防止 core.fsmonitor 攻击
  //   - permissions.deny 中的 Edit 路径
  
  // 拒绝读取:
  //   - permissions.deny 中的 Read 路径
  //   - sandbox.filesystem.denyRead 中的路径
  
  return { network, filesystem, ignoreViolations, ripgrep, ... }
}
```

### 7.3 网络限制

```typescript
// 从 WebFetch 规则和 sandbox.network 配置中提取域名
network: {
  allowedDomains: string[]        // 允许访问的域名
  deniedDomains: string[]         // 禁止访问的域名  
  allowUnixSockets?: string[]     // 允许的 Unix socket 路径
  allowLocalBinding?: boolean     // 是否允许本地端口绑定
  httpProxyPort?: number          // HTTP 代理端口
  socksProxyPort?: number         // SOCKS 代理端口
}
```

企业策略可强制只使用托管域名:

```typescript
function shouldAllowManagedSandboxDomainsOnly(): boolean {
  return getSettingsForSource('policySettings')
    ?.sandbox?.network?.allowManagedDomainsOnly === true
}
```

### 7.4 安全防护: 裸 Git 仓库攻击

沙箱适配层包含针对 Git `core.fsmonitor` 攻击的防护:

```typescript
// 攻击向量: 恶意仓库在 cwd 放置 HEAD + objects/ + refs/ + config(含 core.fsmonitor)
// 非沙箱的 git 命令会将 cwd 视为裸仓库并执行 fsmonitor 脚本

// 防护策略:
// 1. 已存在的文件: denyWrite (只读绑定,防止修改)
// 2. 不存在的文件: 命令执行后通过 scrubBareGitRepoFiles() 清理
```

### 7.5 沙箱设置

```json
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true,     // 沙箱内命令自动允许
    "allowUnsandboxedCommands": true,      // 是否允许非沙箱命令
    "failIfUnavailable": false,            // 沙箱不可用时是否失败
    "excludedCommands": ["docker"],        // 排除的命令(不走沙箱)
    "enabledPlatforms": ["macos"],         // 限制平台
    "enableWeakerNestedSandbox": false,    // 嵌套沙箱(Docker 内)
    "enableWeakerNetworkIsolation": false  // 弱网络隔离
  }
}
```

### 7.6 平台支持

```typescript
// 支持: macOS (sandbox-exec), Linux (bubblewrap), WSL2+ (bubblewrap)
// 不支持: WSL1, Windows 原生

function isSandboxingEnabled(): boolean {
  if (!isSupportedPlatform()) return false
  if (checkDependencies().errors.length > 0) return false
  if (!isPlatformInEnabledList()) return false
  return getSandboxEnabledSetting()
}
```

---

## 8. Auto 模式分类器

### 8.1 概述

Auto 模式使用 AI 分类器(YOLO Classifier)替代用户交互来判断工具调用是否安全。这是 Anthropic 内部/实验性功能,通过 `TRANSCRIPT_CLASSIFIER` feature flag 控制。

### 8.2 分类器决策流程

```
工具调用需要 ask 权限
  |
  v
[安全检查豁免] -- 非分类器可批准的安全检查 -> 保持 ask
  |
  v
[acceptEdits 快速路径] -- 模拟 acceptEdits 检查
  |  通过 -> allow (跳过分类器,零开销)
  |
  v
[安全工具白名单] -- isAutoModeAllowlistedTool()
  |  匹配 -> allow (跳过分类器)
  |
  v
[YOLO 分类器 API 调用] -- classifyYoloAction()
  |  shouldBlock=false -> allow
  |  shouldBlock=true  -> 检查拒绝追踪
  |  unavailable       -> fail closed (iron_gate) 或 fall through
  |
  v
[拒绝追踪] -- shouldFallbackToPrompting()
  连续拒绝>=3 或总拒绝>=20 -> 回退到交互式提示
  否则 -> deny
```

### 8.3 安全工具白名单

在 `classifierDecision.ts` 中定义:

```typescript
const SAFE_YOLO_ALLOWLISTED_TOOLS = new Set([
  FILE_READ_TOOL_NAME,    // 只读
  GREP_TOOL_NAME,         // 搜索
  GLOB_TOOL_NAME,         // 文件搜索
  TODO_WRITE_TOOL_NAME,   // 内部状态
  ASK_USER_QUESTION_TOOL_NAME,
  ENTER_PLAN_MODE_TOOL_NAME,
  EXIT_PLAN_MODE_TOOL_NAME,
  TOOL_SEARCH_TOOL_NAME,
  LSP_TOOL_NAME,
  LIST_MCP_RESOURCES_TOOL_NAME,
  SLEEP_TOOL_NAME,
  SEND_MESSAGE_TOOL_NAME,
  // Task/Team 管理工具
  TASK_CREATE_TOOL_NAME,
  TASK_GET_TOOL_NAME,
  TASK_LIST_TOOL_NAME,
  TASK_OUTPUT_TOOL_NAME,
  TASK_STOP_TOOL_NAME,
  TASK_UPDATE_TOOL_NAME,
  TEAM_CREATE_TOOL_NAME,
  TEAM_DELETE_TOOL_NAME,
  // ...
])
```

### 8.4 分类器返回值

```typescript
export type YoloClassifierResult = {
  thinking?: string
  shouldBlock: boolean
  reason: string
  unavailable?: boolean
  transcriptTooLong?: boolean   // 上下文窗口溢出
  model?: string
  usage?: ClassifierUsage
  durationMs?: number
  promptLengths?: {
    systemPrompt: number
    toolCalls: number
    userPrompts: number
  }
  stage1Usage?: ClassifierUsage    // 两阶段分类器
  stage2Usage?: ClassifierUsage
  errorDumpPath?: string           // 错误时的调试信息路径
}
```

### 8.5 危险模式检测

进入 auto 模式时,`dangerousPatterns.ts` 定义的模式会被剥离:

```typescript
export const DANGEROUS_BASH_PATTERNS: readonly string[] = [
  // 解释器
  'python', 'python3', 'node', 'deno', 'tsx', 'ruby', 'perl', 'php', 'lua',
  // 包运行器
  'npx', 'bunx', 'npm run', 'yarn run', 'pnpm run', 'bun run',
  // Shell
  'bash', 'sh', 'zsh', 'fish',
  // 危险命令
  'eval', 'exec', 'env', 'xargs', 'sudo',
  // 远程执行
  'ssh',
]
```

这些模式作为 allow 规则的前缀(如 `Bash(python:*)`)会被自动剥离,因为它们实际上允许任意代码执行,绕过分类器的安全检查。

### 8.6 Fail-Closed 行为

当分类器不可用时:

```typescript
// tengu_iron_gate_closed 开关控制
if (getFeatureValue_CACHED_WITH_REFRESH('tengu_iron_gate_closed', true)) {
  // fail closed: 拒绝并给出重试指导
  return { behavior: 'deny', message: buildClassifierUnavailableMessage(...) }
}
// fail open: 回退到交互式提示(如果可以显示 UI)
```

---

## 9. 拒绝追踪 (Denial Tracking)

### 9.1 状态定义

```typescript
// src/utils/permissions/denialTracking.ts
export type DenialTrackingState = {
  consecutiveDenials: number   // 连续拒绝次数
  totalDenials: number         // 总拒绝次数
}

export const DENIAL_LIMITS = {
  maxConsecutive: 3,    // 连续拒绝上限
  maxTotal: 20,         // 总拒绝上限
} as const
```

### 9.2 回退策略

```typescript
export function shouldFallbackToPrompting(state: DenialTrackingState): boolean {
  return (
    state.consecutiveDenials >= DENIAL_LIMITS.maxConsecutive ||
    state.totalDenials >= DENIAL_LIMITS.maxTotal
  )
}
```

当分类器连续拒绝 3 次或总计拒绝 20 次时,自动回退到交互式提示,避免 agent 陷入拒绝循环。

### 9.3 不可变更新

```typescript
export function recordDenial(state: DenialTrackingState): DenialTrackingState {
  return {
    ...state,
    consecutiveDenials: state.consecutiveDenials + 1,
    totalDenials: state.totalDenials + 1,
  }
}

export function recordSuccess(state: DenialTrackingState): DenialTrackingState {
  if (state.consecutiveDenials === 0) return state
  return { ...state, consecutiveDenials: 0 }
}
```

### 9.4 子代理的本地追踪

异步子代理的 `setAppState` 是空操作,因此使用 `localDenialTracking` 进行本地追踪:

```typescript
// ToolUseContext 中
localDenialTracking?: DenialTrackingState
```

---

## 10. 企业策略限制 (Enterprise Policy Limits)

### 10.1 架构

`src/services/policyLimits/` 实现组织级别的策略限制服务。

```typescript
// API 响应格式
export type PolicyLimitsResponse = {
  restrictions: Record<string, { allowed: boolean }>
}
```

### 10.2 加载策略

```
启动时
  |
  v
isPolicyLimitsEligible() -- 检查认证类型和订阅
  |
  v
fetchAndLoadPolicyLimits() -- 从 API 获取,ETag 缓存
  |
  v
saveCachedRestrictions() -- 本地文件缓存 (policy-limits.json)
  |
  v
startBackgroundPolling() -- 每小时轮询更新
```

### 10.3 资格检查

```typescript
export function isPolicyLimitsEligible(): boolean {
  // 仅第一方 API 提供者
  if (getAPIProvider() !== 'firstParty') return false
  // 仅第一方 base URL
  if (!isFirstPartyAnthropicBaseUrl()) return false
  // Console 用户(API key)都有资格
  // OAuth 用户: 仅 Team 和 Enterprise 订阅
  if (tokens.subscriptionType !== 'enterprise' && 
      tokens.subscriptionType !== 'team') return false
  return true
}
```

### 10.4 Fail-Open 设计

```typescript
export function isPolicyAllowed(policy: string): boolean {
  const restrictions = getRestrictionsFromCache()
  if (!restrictions) {
    // 特殊处理: essential-traffic-only 模式下某些策略 fail-closed
    if (isEssentialTrafficOnly() && ESSENTIAL_TRAFFIC_DENY_ON_MISS.has(policy)) {
      return false
    }
    return true  // 默认 fail open
  }
  const restriction = restrictions[policy]
  if (!restriction) return true  // 未知策略 = 允许
  return restriction.allowed
}
```

### 10.5 策略锁定

企业管理员可以锁定沙箱设置:

```typescript
function areSandboxSettingsLockedByPolicy(): boolean {
  // flagSettings 和 policySettings 的优先级高于 localSettings
  for (const source of ['flagSettings', 'policySettings']) {
    const settings = getSettingsForSource(source)
    if (settings?.sandbox?.enabled !== undefined ||
        settings?.sandbox?.autoAllowBashIfSandboxed !== undefined ||
        settings?.sandbox?.allowUnsandboxedCommands !== undefined) {
      return true
    }
  }
  return false
}
```

---

## 11. 权限 UI 组件

### 11.1 组件层次

```
PermissionPrompt
  |
  +-- PermissionRequest
  |     +-- BashPermissionRequest        // Bash 命令确认
  |     +-- FileEditPermissionRequest    // 文件编辑确认
  |     +-- FileWritePermissionRequest   // 文件写入确认
  |     +-- WebFetchPermissionRequest    // 网络请求确认
  |     +-- NotebookEditPermissionRequest
  |     +-- SkillPermissionRequest
  |     +-- ComputerUseApproval
  |     +-- EnterPlanModePermissionRequest
  |     +-- ExitPlanModePermissionRequest
  |     +-- SandboxPermissionRequest     // 沙箱外执行确认
  |     +-- FallbackPermissionRequest    // 通用回退
  |     +-- PowerShellPermissionRequest
  |
  +-- PermissionDialog                   // 对话框容器
  |
  +-- PermissionExplanation             // 规则解释
  +-- PermissionRuleExplanation         // 规则来源说明
  +-- PermissionDecisionDebugInfo       // 调试信息
```

### 11.2 规则管理 UI

```
rules/
  +-- AddPermissionRules.tsx      // 添加权限规则
  +-- PermissionRuleList.tsx      // 规则列表
  +-- PermissionRuleInput.tsx     // 规则输入
  +-- PermissionRuleDescription.tsx // 规则描述
  +-- RecentDenialsTab.tsx        // 最近拒绝记录
  +-- AddWorkspaceDirectory.tsx   // 添加工作目录
  +-- RemoveWorkspaceDirectory.tsx
  +-- WorkspaceTab.tsx            // 工作区标签
```

### 11.3 FilePermissionDialog

文件权限对话框提供特殊的 diff 视图和选项:

```typescript
// useFilePermissionDialog.ts
// 提供: 查看 diff, 修改输入, 选择持久化级别
// permissionOptions.tsx
// 提供: "Allow once", "Always allow for this project", "Always allow"
```

### 11.4 BashPermissionRequest

Bash 权限请求提供命令预览和详细选项:

```typescript
// bashToolUseOptions.tsx
// 选项包括:
// - "Yes" (单次允许)
// - "Always allow this command" (永久允许,写入 settings)
// - "Run without sandbox" (如果沙箱启用)
// - "No" (拒绝)
```

---

## 12. 安全边界总结

### 12.1 受信任的 (无需确认)

| 操作 | 条件 |
|------|------|
| 文件读取 (Read/Glob/Grep) | 始终(默认只读) |
| TodoWrite | 内部状态工具 |
| AskUserQuestion | 本身就是交互 |
| Plan Mode 工具 | 模式切换 |
| 工作目录内编辑 | `acceptEdits` 模式 |
| 沙箱内 Bash 命令 | `autoAllowBashIfSandboxed` 启用 |
| allow 规则匹配的操作 | 用户/管理员显式配置 |

### 12.2 需要确认的 (安全边界)

| 操作 | 说明 |
|------|------|
| Bash 命令执行 | 默认模式下始终需要确认 |
| 工作目录外的文件编辑 | 路径安全检查 |
| .git/, .claude/ 等敏感目录 | safetyCheck,即使 bypass 模式也需确认 |
| MCP 工具调用 | 首次需要确认 |
| 网络请求(新域名) | 沙箱域名白名单外 |
| ask 规则匹配的操作 | 即使 bypass 模式也需确认 |

### 12.3 始终拒绝的

| 操作 | 说明 |
|------|------|
| deny 规则匹配的操作 | 任何模式下都拒绝 |
| 被禁用的工具 | `isEnabled()` 返回 false |
| settings.json 写入 | 沙箱硬编码拒绝(防止逃逸) |
| .claude/skills 写入 | 沙箱硬编码拒绝(防止注入) |

### 12.4 Hooks 集成

权限系统与 Hooks 集成,支持外部决策:

```typescript
// PermissionRequest hooks: 可在用户交互前自动批准或拒绝
async function runHooks(
  permissionMode, suggestions, updatedInput
): Promise<PermissionDecision | null> {
  for await (const hookResult of executePermissionRequestHooks(...)) {
    if (hookResult.permissionRequestResult) {
      // hook 可以 allow 或 deny
    }
  }
  return null  // 无 hook 干预,继续正常流程
}
```

---

## 13. Bash 分类器 (Bash Classifier)

独立于 auto 模式分类器,Bash 分类器用于语义化的 Bash 命令匹配。在外部构建中为 stub:

```typescript
// src/utils/permissions/bashClassifier.ts (外部构建 stub)
export function isClassifierPermissionsEnabled(): boolean {
  return false  // 仅 Anthropic 内部可用
}

export async function classifyBashCommand(
  command, cwd, descriptions, behavior, signal, isNonInteractiveSession
): Promise<ClassifierResult> {
  return { matches: false, confidence: 'high', reason: 'This feature is disabled' }
}
```

在内部构建中,支持基于自然语言描述的 `prompt:` 前缀规则:

```
permissions.allow: ["Bash(prompt: Run unit tests)"]
permissions.deny: ["Bash(prompt: Delete production data)"]
```

---

## 14. 关键安全机制汇总

### 14.1 Bypass 模式的 Kill Switch

`src/utils/permissions/bypassPermissionsKillswitch.ts` 实现了远程禁用 bypass 模式的能力:

```typescript
// 通过 Statsig/GrowthBook 远程门控
const shouldDisable = await shouldDisableBypassPermissions()
if (shouldDisable) {
  // 将 context 转为禁用 bypass 状态
  setAppState(prev => ({
    ...prev,
    toolPermissionContext: createDisabledBypassPermissionsContext(prev.toolPermissionContext)
  }))
}
```

### 14.2 Auto 模式的 Kill Switch

同样支持远程禁用:

```typescript
const { updateContext, notification } = await verifyAutoModeGateAccess(
  toolPermissionContext, fastMode
)
// 如果远程门控关闭,通知用户并切换到 default 模式
```

### 14.3 DeepImmutable 约束

`ToolPermissionContext` 使用 `DeepImmutable<>` 类型包装,确保整个权限上下文不可变。所有更新都通过 `applyPermissionUpdates` 创建新对象。

### 14.4 ResolveOnce 竞态保护

```typescript
function createResolveOnce<T>(resolve: (value: T) => void): ResolveOnce<T> {
  let claimed = false
  let delivered = false
  return {
    resolve(value: T) {
      if (delivered) return
      delivered = true; claimed = true
      resolve(value)
    },
    claim() {
      if (claimed) return false
      claimed = true
      return true
    },
  }
}
```

多个异步源(hook, classifier, user)竞争解析同一个权限决策时,`ResolveOnce` 确保只有第一个到达的源生效。

---

## 15. 源文件索引

| 文件路径 | 职责 |
|----------|------|
| `src/Tool.ts` | `ToolPermissionContext` 定义,`Tool` 接口(含 `checkPermissions`) |
| `src/types/permissions.ts` | 核心权限类型定义(PermissionMode, PermissionDecision, 等) |
| `src/utils/permissions/permissions.ts` | 权限解析主逻辑 (`hasPermissionsToUseTool`) |
| `src/utils/permissions/PermissionMode.ts` | 权限模式配置和工具函数 |
| `src/utils/permissions/PermissionRule.ts` | 规则类型和 schema |
| `src/utils/permissions/PermissionResult.ts` | 决策结果类型 |
| `src/utils/permissions/PermissionUpdate.ts` | 规则更新与持久化 |
| `src/utils/permissions/permissionRuleParser.ts` | 规则字符串解析 |
| `src/utils/permissions/permissionsLoader.ts` | 从 settings 加载规则 |
| `src/utils/permissions/yoloClassifier.ts` | Auto 模式 AI 分类器 |
| `src/utils/permissions/bashClassifier.ts` | Bash 语义分类器 |
| `src/utils/permissions/classifierDecision.ts` | 分类器决策逻辑,安全工具白名单 |
| `src/utils/permissions/classifierShared.ts` | 分类器共享工具函数 |
| `src/utils/permissions/denialTracking.ts` | 拒绝追踪与回退 |
| `src/utils/permissions/dangerousPatterns.ts` | 危险命令模式列表 |
| `src/utils/permissions/getNextPermissionMode.ts` | 模式切换逻辑 |
| `src/utils/permissions/bypassPermissionsKillswitch.ts` | Bypass/Auto 远程 kill switch |
| `src/utils/permissions/permissionSetup.ts` | 权限初始化与模式转换 |
| `src/utils/permissions/pathValidation.ts` | 路径安全校验 |
| `src/utils/permissions/filesystem.ts` | 文件系统权限工具 |
| `src/utils/permissions/shadowedRuleDetection.ts` | 被遮蔽规则检测 |
| `src/utils/permissions/shellRuleMatching.ts` | Shell 命令规则匹配 |
| `src/utils/permissions/autoModeState.ts` | Auto 模式状态管理 |
| `src/utils/sandbox/sandbox-adapter.ts` | 沙箱适配层 |
| `src/services/policyLimits/index.ts` | 企业策略限制服务 |
| `src/services/policyLimits/types.ts` | 策略类型定义 |
| `src/hooks/toolPermission/PermissionContext.ts` | 权限上下文封装 |
| `src/hooks/toolPermission/handlers/interactiveHandler.ts` | 交互式权限处理 |
| `src/hooks/toolPermission/handlers/coordinatorHandler.ts` | 协调器权限处理 |
| `src/hooks/toolPermission/handlers/swarmWorkerHandler.ts` | Swarm worker 权限处理 |
| `src/components/TrustDialog/TrustDialog.tsx` | 信任对话框 |
| `src/components/TrustDialog/utils.ts` | 信任检查工具 |
| `src/components/permissions/PermissionPrompt.tsx` | 权限提示入口 |
| `src/components/permissions/PermissionRequest.tsx` | 权限请求路由 |
| `src/components/permissions/PermissionDialog.tsx` | 权限对话框容器 |
