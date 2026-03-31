# 08 - 插件与技能系统

> Claude Code v2.1.88 插件(Plugin)与技能(Skill)系统深度分析

## Architecture Diagram

![Plugin and Skill System Architecture](diagrams/11-plugin-skills.svg)

## 目录

1. [系统架构概览](#1-系统架构概览)
2. [插件架构](#2-插件架构)
3. [插件类型与组件](#3-插件类型与组件)
4. [内置插件](#4-内置插件)
5. [Marketplace 集成](#5-marketplace-集成)
6. [技能系统](#6-技能系统)
7. [内置技能](#7-内置技能)
8. [SkillTool 执行机制](#8-skilltool-执行机制)
9. [插件/技能配置](#9-插件技能配置)

---

## 1. 系统架构概览

```
                    ┌─────────────────────────────────────────────┐
                    │              Claude Code CLI                │
                    │                                             │
                    │  ┌──────────────┐    ┌──────────────────┐   │
                    │  │  /plugin UI  │    │  /skills UI      │   │
                    │  └──────┬───────┘    └────────┬─────────┘   │
                    │         │                     │             │
                    │  ┌──────▼───────────────────────────────┐   │
                    │  │          Plugin Loader                │   │
                    │  │  (pluginLoader.ts - 核心加载器)       │   │
                    │  └──┬───────┬────────┬──────┬──────┬────┘   │
                    │     │       │        │      │      │        │
                    │  ┌──▼──┐ ┌─▼──┐ ┌──▼──┐ ┌▼───┐ ┌▼────┐   │
                    │  │Skill│ │Hook│ │ MCP │ │Agent│ │ LSP │   │
                    │  │Loader│ │Load│ │Integ│ │Load│ │Integ│   │
                    │  └──┬──┘ └─┬──┘ └──┬──┘ └┬───┘ └┬────┘   │
                    │     │      │       │     │      │         │
                    │  ┌──▼──────▼───────▼─────▼──────▼─────┐   │
                    │  │         Runtime Registry             │   │
                    │  │  Commands + Hooks + MCP + Agents     │   │
                    │  └────────────────┬────────────────────┘   │
                    │                   │                         │
                    │  ┌────────────────▼────────────────────┐   │
                    │  │           SkillTool                  │   │
                    │  │  (模型调用技能的统一入口)              │   │
                    │  └─────────────────────────────────────┘   │
                    └─────────────────────────────────────────────┘
```

插件系统和技能系统是两个紧密关联但层次不同的子系统:

- **插件(Plugin)**: 可安装的扩展包,可以提供多种组件(技能、钩子、MCP 服务器、Agent、LSP 服务器、输出样式)
- **技能(Skill)**: 基于 Markdown 的提示词模板,是模型可调用的原子能力单元

---

## 2. 插件架构

### 2.1 插件目录结构

```
my-plugin/
├── plugin.json              # 插件清单(manifest)
├── commands/                # 传统 slash 命令(已废弃,向后兼容)
│   ├── build.md
│   └── deploy.md
├── skills/                  # 技能目录
│   └── my-skill/
│       └── SKILL.md
├── agents/                  # AI Agent 定义
│   └── test-runner.md
├── hooks/                   # 钩子配置
│   └── hooks.json
├── output-styles/           # 输出样式
│   └── compact.md
├── .mcp.json                # MCP 服务器配置
└── .lsp.json                # LSP 服务器配置(可选)
```

### 2.2 核心类型定义

```typescript
// types/plugin.ts

type LoadedPlugin = {
  name: string
  manifest: PluginManifest
  path: string                    // 插件在文件系统上的路径
  source: string                  // 插件标识符 (name@marketplace)
  repository: string              // 仓库标识符
  enabled?: boolean
  isBuiltin?: boolean             // 内置插件标记
  sha?: string                    // Git commit SHA (版本锁定)
  commandsPath?: string           // 命令目录路径
  commandsPaths?: string[]        // 附加命令路径
  commandsMetadata?: Record<string, CommandMetadata>
  agentsPath?: string
  agentsPaths?: string[]
  skillsPath?: string
  skillsPaths?: string[]
  outputStylesPath?: string
  outputStylesPaths?: string[]
  hooksConfig?: HooksSettings     // 钩子配置
  mcpServers?: Record<string, McpServerConfig>
  lspServers?: Record<string, LspServerConfig>
  settings?: Record<string, unknown>
}

type PluginLoadResult = {
  enabled: LoadedPlugin[]    // 已启用的插件
  disabled: LoadedPlugin[]   // 已禁用的插件
  errors: PluginError[]      // 加载错误
}

type PluginComponent =
  | 'commands'
  | 'agents'
  | 'skills'
  | 'hooks'
  | 'output-styles'
```

### 2.3 插件加载生命周期

插件加载流程由 `pluginLoader.ts` 驱动(该文件 ~107KB,是插件系统最核心的模块):

```
启动阶段
   │
   ├─> 1. 加载内置插件 (getBuiltinPlugins)
   │      - 从 BUILTIN_PLUGINS Map 读取
   │      - 检查 isAvailable() 和用户启用/禁用偏好
   │
   ├─> 2. 加载 Marketplace 插件 (loadAllPlugins)
   │      ├─ 读取 settings.json 中的 enabledPlugins
   │      ├─ 解析 pluginId (name@marketplace 格式)
   │      ├─ 检查策略阻断 (blocklist / strictKnownMarketplaces)
   │      ├─ 从缓存或种子目录解析插件路径
   │      │    └─ 版本化路径: ~/.claude/plugins/cache/{marketplace}/{plugin}/{version}/
   │      ├─ 加载并验证 plugin.json (PluginManifestSchema)
   │      ├─ 解析依赖 (verifyAndDemote)
   │      └─ 返回 PluginLoadResult { enabled, disabled, errors }
   │
   ├─> 3. 加载会话级插件 (--plugin-dir / SDK inline)
   │
   └─> 4. 加载各组件
          ├─ loadPluginCommands  → 技能/命令
          ├─ loadPluginAgents    → Agent 定义
          ├─ loadPluginHooks     → 钩子注册
          ├─ MCP 集成            → MCP 服务器启动
          └─ LSP 集成            → LSP 服务器启动
```

### 2.4 插件清单 (plugin.json)

`PluginManifestSchema` 是一个复合 Zod schema,由多个子 schema 合并:

```typescript
// utils/plugins/schemas.ts

const PluginManifestSchema = z.object({
  // 元数据
  name: z.string().min(1),          // 必须,唯一标识符
  version: z.string().optional(),   // 语义化版本号
  description: z.string().optional(),
  author: PluginAuthorSchema().optional(),
  homepage: z.string().url().optional(),
  repository: z.string().optional(),
  license: z.string().optional(),
  keywords: z.array(z.string()).optional(),
  dependencies: z.array(DependencyRefSchema()).optional(),

  // 组件声明 (均可选)
  hooks: HooksSchema | RelativeJSONPath,     // 钩子
  commands: CommandPaths | CommandMapping,    // 命令/技能
  agents: AgentPaths,                        // Agent
  skills: SkillPaths,                        // 技能目录
  outputStyles: OutputStylePaths,            // 输出样式
  mcpServers: McpServerConfigs,              // MCP 服务器
  lspServers: LspServerConfigs,              // LSP 服务器

  // 用户配置
  userConfig: Record<string, PluginUserConfigOption>,
  channels: ChannelDeclaration[],            // 消息通道

  // 设置注入
  settings: Record<string, unknown>,
})
```

### 2.5 插件缓存与版本化

```
~/.claude/plugins/
├── cache/                              # 主缓存目录
│   ├── {marketplace}/
│   │   └── {plugin}/
│   │       └── {version}/              # 版本化缓存
│   │           ├── plugin.json
│   │           └── ...
│   └── {plugin-name}/                  # 旧版非版本化缓存(向后兼容)
├── marketplaces/                       # Marketplace 数据缓存
│   ├── my-marketplace.json
│   └── github-marketplace/
│       └── .claude-plugin/
│           └── marketplace.json
└── known_marketplaces.json             # Marketplace 源配置
```

版本化路径解析策略(`resolvePluginPath`):
1. 优先尝试版本化路径 `cache/{marketplace}/{plugin}/{version}/`
2. 回退到旧版路径 `cache/{plugin-name}/`
3. 新安装使用版本化路径

支持种子目录(seed directories)用于预部署插件(BYOC 场景):通过 `probeSeedCache()` 在多个种子目录中查找已缓存的插件版本。

### 2.6 错误处理

插件错误使用类型安全的判别联合(discriminated union):

```typescript
type PluginError =
  | { type: 'path-not-found'; source: string; path: string; component: PluginComponent }
  | { type: 'git-auth-failed'; source: string; gitUrl: string; authType: 'ssh' | 'https' }
  | { type: 'git-timeout'; source: string; gitUrl: string; operation: 'clone' | 'pull' }
  | { type: 'manifest-parse-error'; source: string; parseError: string }
  | { type: 'manifest-validation-error'; source: string; validationErrors: string[] }
  | { type: 'plugin-not-found'; source: string; pluginId: string; marketplace: string }
  | { type: 'marketplace-blocked-by-policy'; marketplace: string; blockedByBlocklist?: boolean }
  | { type: 'dependency-unsatisfied'; plugin: string; dependency: string; reason: 'not-enabled' | 'not-found' }
  | { type: 'mcp-server-suppressed-duplicate'; serverName: string; duplicateOf: string }
  | { type: 'lsp-config-invalid'; serverName: string; validationError: string }
  | { type: 'mcpb-download-failed'; url: string; reason: string }
  | { type: 'plugin-cache-miss'; plugin: string; installPath: string }
  | { type: 'generic-error'; error: string }
  // ... 共 20+ 种错误类型
```

每种错误类型携带特定上下文数据,`getPluginErrorMessage()` 提供统一的用户友好消息。

---

## 3. 插件类型与组件

一个插件可以提供以下组件的任意组合:

### 3.1 Skills (技能)

通过 `skills/` 目录或 manifest 中的 `skills` 字段声明。每个技能是一个包含 `SKILL.md` 的目录。技能通过 SkillTool 被模型调用。

### 3.2 Commands (命令)

通过 `commands/` 目录或 manifest 中的 `commands` 字段声明。支持三种格式:
- 单路径: `"./README.md"`
- 路径数组: `["./README.md", "./docs/guide.md"]`
- 对象映射: `{ "about": { "source": "./README.md", "description": "..." } }`

命令名自动加上插件前缀: `{plugin}:{command}`。

### 3.3 Hooks (钩子)

通过 `hooks/hooks.json` 或 manifest 中的 `hooks` 字段声明。支持所有钩子事件:

```typescript
// 钩子事件类型
type HookEvent =
  | 'PreToolUse' | 'PostToolUse' | 'PostToolUseFailure'
  | 'PermissionDenied' | 'Notification'
  | 'UserPromptSubmit' | 'SessionStart' | 'SessionEnd'
  | 'Stop' | 'StopFailure'
  | 'SubagentStart' | 'SubagentStop'
  | 'PreCompact' | 'PostCompact'
  | 'Setup' | 'ConfigChange'
  | 'WorktreeCreate' | 'WorktreeRemove'
  | 'InstructionsLoaded' | 'CwdChanged' | 'FileChanged'
  // ...
```

插件钩子转换为 `PluginHookMatcher`,携带插件上下文(pluginRoot, pluginName, pluginId)。热重载订阅确保插件启用/禁用后钩子立即生效。

### 3.4 MCP Servers

通过 `.mcp.json`、manifest 中的 `mcpServers` 字段,或 MCPB/DXT 包声明。支持:
- 内联配置: `{ "server-name": McpServerConfig }`
- JSON 文件路径: `"./mcp-config.json"`
- MCPB/DXT 包: `"./server.mcpb"` 或 URL

重复服务器名检测:相同 command/URL 的 MCP 服务器会被去重,产生 `mcp-server-suppressed-duplicate` 警告。

### 3.5 Agents (Agent)

通过 `agents/` 目录或 manifest 中的 `agents` 字段声明。Agent 定义文件是 Markdown,包含 frontmatter 配置(工具列表、模型、记忆范围等)。

### 3.6 Output Styles (输出样式)

通过 `output-styles/` 目录或 manifest 中的 `outputStyles` 字段声明。

### 3.7 LSP Servers

通过 `.lsp.json` 或 manifest 中的 `lspServers` 字段声明:

```typescript
type LspServerConfig = {
  command: string                              // 可执行文件
  args?: string[]                              // 命令行参数
  extensionToLanguage: Record<string, string>  // 文件扩展名 → 语言 ID
  transport?: 'stdio' | 'socket'
  env?: Record<string, string>
  initializationOptions?: unknown
  settings?: unknown
  restartOnCrash?: boolean
  maxRestarts?: number
}
```

### 3.8 Settings (设置注入)

通过 manifest 中的 `settings` 字段,在插件启用时注入设置到设置级联中。允许列表过滤,当前仅允许 `agent` 键。

---

## 4. 内置插件

### 4.1 内置插件注册机制

```typescript
// plugins/builtinPlugins.ts

type BuiltinPluginDefinition = {
  name: string
  description: string
  version?: string
  skills?: BundledSkillDefinition[]
  hooks?: HooksSettings
  mcpServers?: Record<string, McpServerConfig>
  isAvailable?: () => boolean       // 可用性检查
  defaultEnabled?: boolean          // 默认启用状态
}
```

内置插件与 Marketplace 插件的区别:
- 标识符格式: `{name}@builtin`
- 出现在 `/plugin` UI 的 "Built-in" 分区
- 用户可启用/禁用,偏好持久化到 settings
- 无需网络下载

### 4.2 当前内置插件

截至 v2.1.88,`initBuiltinPlugins()` 函数体为空,内置插件框架已搭建但尚无注册插件。这是为将来迁移可切换的 bundled skill 预留的基础设施。

---

## 5. Marketplace 集成

### 5.1 Marketplace 源类型

```typescript
// MarketplaceSourceSchema - 判别联合
type MarketplaceSource =
  | { source: 'url'; url: string; headers?: Record<string, string> }
  | { source: 'github'; repo: string; ref?: string; path?: string; sparsePaths?: string[] }
  | { source: 'git'; url: string; ref?: string; path?: string; sparsePaths?: string[] }
  | { source: 'npm'; package: string }
  | { source: 'file'; path: string }
  | { source: 'directory'; path: string }
  | { source: 'hostPattern'; hostPattern: string }  // 策略: 按域名匹配
  | { source: 'pathPattern'; pathPattern: string }  // 策略: 按路径匹配
  | { source: 'settings'; name: string; plugins: SettingsMarketplacePlugin[] }  // 内联定义
```

### 5.2 插件源类型

```typescript
// PluginSourceSchema
type PluginSource =
  | string                          // 相对路径 (./path)
  | { source: 'npm'; package: string; version?: string; registry?: string }
  | { source: 'pip'; package: string; version?: string; registry?: string }
  | { source: 'url'; url: string; ref?: string; sha?: string }
  | { source: 'github'; repo: string; ref?: string; sha?: string }
  | { source: 'git-subdir'; url: string; path: string; ref?: string; sha?: string }
```

### 5.3 官方 Marketplace

```typescript
// 官方 Marketplace 保留名称
const ALLOWED_OFFICIAL_MARKETPLACE_NAMES = new Set([
  'claude-code-marketplace',
  'claude-code-plugins',
  'claude-plugins-official',
  'anthropic-marketplace',
  'anthropic-plugins',
  'agent-skills',
  'life-sciences',
  'knowledge-work-plugins',
])
```

安全防护:
- **名称冒充检测**: `BLOCKED_OFFICIAL_NAME_PATTERN` 正则匹配尝试伪装官方名称的模式
- **同形字攻击防护**: `NON_ASCII_PATTERN` 阻止使用 Unicode 相似字符
- **源验证**: 保留名称只允许来自 `anthropics` GitHub 组织
- **策略控制**: `strictKnownMarketplaces` / `blockedMarketplaces` 企业策略

### 5.4 Marketplace 管理器

`marketplaceManager.ts`(~91KB)负责:

```
known_marketplaces.json
        │
        ▼
┌───────────────────┐
│ loadAndCache      │ ─── URL源 → HTTP GET marketplace.json
│ Marketplace()     │ ─── GitHub源 → sparse clone → 读取 marketplace.json
│                   │ ─── NPM源 → npm pack → 提取
│                   │ ─── File源 → 直接读取
│                   │ ─── Settings源 → 生成合成 marketplace.json
└───────┬───────────┘
        │
        ▼
  marketplaces/ 缓存目录
        │
        ▼
┌───────────────────┐
│ getPluginById()   │ ── 从缓存中按 ID 查找插件条目
│ getMarketplace()  │ ── 返回完整 marketplace 数据
└───────────────────┘
```

### 5.5 插件安装流程

```
用户请求安装 plugin@marketplace
        │
        ▼
┌─ pluginOperations.ts ──────────────────────────┐
│                                                 │
│  1. parsePluginIdentifier(pluginId)             │
│  2. getPluginById(name, marketplace)            │
│  3. resolvePluginPath(pluginId, version)        │
│  4. installResolvedPlugin()                     │
│     ├─ Git clone / NPM install / 文件复制       │
│     └─ copyPluginToVersionedCache()             │
│  5. loadPluginManifest() → 验证 plugin.json     │
│  6. updateSettingsForSource() → 写入 settings   │
│                                                 │
└─────────────────────────────────────────────────┘
```

安装作用域(scope): `user` | `project` | `local` | `managed`

---

## 6. 技能系统

### 6.1 技能定义格式

技能是 Markdown 文件,使用 YAML frontmatter 配置元数据:

```markdown
---
description: 提交代码并生成 commit message
allowed-tools:
  - Bash(git *)
  - Read
when_to_use: 当用户请求提交代码时
argument-hint: "[message]"
model: sonnet
context: fork
user-invocable: true
hooks:
  PreToolUse:
    - matcher: Bash
      hooks:
        - command: "echo 'pre-check'"
paths:
  - "src/**"
  - "*.ts"
---

你是一个 Git 提交助手。

分析暂存的更改,生成符合 Conventional Commits 规范的提交消息...
```

### 6.2 技能 Frontmatter 字段

```typescript
// loadSkillsDir.ts - parseSkillFrontmatterFields

type SkillFrontmatter = {
  name?: string                    // 显示名称(覆盖目录名)
  description: string              // 技能描述
  'allowed-tools'?: string[]       // 允许使用的工具列表
  'argument-hint'?: string         // 参数提示
  arguments?: string | string[]    // 命名参数
  when_to_use?: string             // 何时使用(出现在技能列表中)
  version?: string                 // 版本号
  model?: string | 'inherit'       // 模型覆盖
  'disable-model-invocation'?: boolean  // 禁止模型自动调用
  'user-invocable'?: boolean       // 用户可通过 / 命令调用
  hooks?: HooksSettings            // 技能级钩子
  context?: 'inline' | 'fork'     // 执行上下文
  agent?: string                   // 关联的 agent
  effort?: EffortValue             // 推理强度
  paths?: string[]                 // 条件激活的文件路径模式
  shell?: FrontmatterShell         // Shell 配置
}
```

### 6.3 技能加载架构

```
                    ┌─────────────────────────────────────────┐
                    │           getCommands(cwd)               │
                    │                                          │
                    │  ┌─────────────────────────────────────┐ │
                    │  │ 1. 内置命令 (/help, /clear, etc.)   │ │
                    │  ├─────────────────────────────────────┤ │
                    │  │ 2. Bundled Skills (编译时内置)       │ │
                    │  │    getBundledSkills()                │ │
                    │  ├─────────────────────────────────────┤ │
                    │  │ 3. Builtin Plugin Skills (可切换)   │ │
                    │  │    getBuiltinPluginSkillCommands()   │ │
                    │  ├─────────────────────────────────────┤ │
                    │  │ 4. 磁盘技能 (用户/项目/策略)        │ │
                    │  │    getSkillDirCommands(cwd)          │ │
                    │  ├─────────────────────────────────────┤ │
                    │  │ 5. 插件技能                         │ │
                    │  │    getPluginCommands()               │ │
                    │  ├─────────────────────────────────────┤ │
                    │  │ 6. 动态发现的技能                   │ │
                    │  │    getDynamicSkills()                │ │
                    │  ├─────────────────────────────────────┤ │
                    │  │ 7. MCP 技能                         │ │
                    │  │    AppState.mcp.commands             │ │
                    │  └─────────────────────────────────────┘ │
                    └─────────────────────────────────────────┘
```

### 6.4 磁盘技能加载

```typescript
// loadSkillsDir.ts - getSkillDirCommands (memoized)

async function getSkillDirCommands(cwd: string): Promise<Command[]> {
  // 并行加载所有来源:
  const [managedSkills, userSkills, projectSkills, additionalSkills, legacyCommands] =
    await Promise.all([
      loadSkillsFromSkillsDir(managedSkillsDir, 'policySettings'),  // 策略管理
      loadSkillsFromSkillsDir(userSkillsDir, 'userSettings'),       // 用户级
      projectSkillsDirs.map(dir => loadSkillsFromSkillsDir(dir, 'projectSettings')),
      additionalDirs.map(dir => loadSkillsFromSkillsDir(...)),      // --add-dir
      loadSkillsFromCommandsDir(cwd),                               // 旧版 commands/
    ])

  // 基于 realpath 的去重(处理符号链接和重叠目录)
  // 条件技能分离(有 paths frontmatter 的技能延迟激活)
  // 返回无条件技能,条件技能存入 conditionalSkills Map
}
```

技能搜索路径优先级:
1. `{managed-path}/.claude/skills/` — 策略管理的技能
2. `~/.claude/skills/` — 用户级技能
3. `.claude/skills/` — 项目级技能(向上遍历到 HOME)
4. `--add-dir` 指定目录的 `.claude/skills/`
5. `.claude/commands/` — 旧版命令(向后兼容)

### 6.5 条件技能 (Conditional Skills)

带有 `paths` frontmatter 的技能不会立即加载,而是在匹配文件被操作时按需激活:

```typescript
// 使用 ignore 库(gitignore 风格匹配)
function activateConditionalSkillsForPaths(
  filePaths: string[],
  cwd: string,
): string[] {
  for (const [name, skill] of conditionalSkills) {
    const skillIgnore = ignore().add(skill.paths)
    for (const filePath of filePaths) {
      const relativePath = relative(cwd, filePath)
      if (skillIgnore.ignores(relativePath)) {
        dynamicSkills.set(name, skill)
        conditionalSkills.delete(name)
        activatedConditionalSkillNames.add(name)
        // 触发 skillsLoaded 信号,通知缓存清除
      }
    }
  }
}
```

### 6.6 动态技能发现

文件操作(Read/Write/Edit)时自动发现嵌套目录中的技能:

```typescript
// 从文件路径向上遍历到 cwd,查找 .claude/skills/ 目录
async function discoverSkillDirsForPaths(
  filePaths: string[],
  cwd: string,
): Promise<string[]> {
  // 跳过 gitignored 目录(防止 node_modules 等污染)
  // 按路径深度排序(最深优先,覆盖浅层同名技能)
}
```

### 6.7 MCP 技能

MCP 服务器可以通过 `prompts/list` 暴露技能。这些技能通过 `mcpSkillBuilders.ts` 桥接到技能系统:

```typescript
// mcpSkillBuilders.ts - 无循环依赖的注册模式

type MCPSkillBuilders = {
  createSkillCommand: typeof createSkillCommand
  parseSkillFrontmatterFields: typeof parseSkillFrontmatterFields
}

// loadSkillsDir.ts 在模块初始化时注册
registerMCPSkillBuilders({ createSkillCommand, parseSkillFrontmatterFields })

// mcpSkills.ts 使用时获取
const { createSkillCommand } = getMCPSkillBuilders()
```

MCP 技能的安全限制:不执行 shell 命令(`!command` 语法被跳过),`${CLAUDE_SKILL_DIR}` 替换无效。

---

## 7. 内置技能

### 7.1 Bundled Skill 定义

```typescript
// skills/bundledSkills.ts

type BundledSkillDefinition = {
  name: string
  description: string
  aliases?: string[]
  whenToUse?: string
  argumentHint?: string
  allowedTools?: string[]
  model?: string
  disableModelInvocation?: boolean
  userInvocable?: boolean
  isEnabled?: () => boolean
  hooks?: HooksSettings
  context?: 'inline' | 'fork'
  agent?: string
  files?: Record<string, string>    // 附带的参考文件(首次调用时提取到磁盘)
  getPromptForCommand: (
    args: string,
    context: ToolUseContext,
  ) => Promise<ContentBlockParam[]>
}
```

### 7.2 当前 Bundled Skills 列表

| 技能名 | 功能 | 条件注册 |
|--------|------|----------|
| `update-config` | 配置 settings.json | 始终 |
| `keybindings` | 快捷键配置 | 始终 |
| `verify` | 代码验证 | 始终 |
| `debug` | 调试辅助 | 始终 |
| `lorem-ipsum` | 测试数据生成 | 始终 |
| `skillify` | 将工作流转换为技能 | 始终 |
| `remember` | 记忆管理 | 始终 |
| `simplify` | 代码简化审查 | 始终 |
| `batch` | 批量操作 | 始终 |
| `stuck` | 解决卡顿问题 | 始终 |
| `dream` | 实验性功能 | `KAIROS` / `KAIROS_DREAM` 特性开关 |
| `hunter` | Review artifact | `REVIEW_ARTIFACT` 特性开关 |
| `loop` | 定时循环执行 | `AGENT_TRIGGERS` 特性开关 |
| `schedule` | 远程 Agent 调度 | `AGENT_TRIGGERS_REMOTE` 特性开关 |
| `claude-api` | Claude API 辅助 | `BUILDING_CLAUDE_APPS` 特性开关 |
| `claude-in-chrome` | Chrome 集成 | `shouldAutoEnableClaudeInChrome()` |
| `run-skill-generator` | 技能生成器 | `RUN_SKILL_GENERATOR` 特性开关 |

### 7.3 Bundled Skill 文件提取

带有 `files` 字段的 bundled skill 在首次调用时将文件提取到磁盘:

```typescript
// 提取路径: getBundledSkillsRoot() / skillName /
// 安全措施:
// - 每进程随机 nonce 防止符号链接攻击
// - 目录权限 0o700, 文件权限 0o600
// - O_NOFOLLOW | O_EXCL 标志防止 TOCTOU
// - 路径遍历检测 (.. 和绝对路径被拒绝)
// - EEXIST 不重试(防止 unlink 追踪中间符号链接)

async function extractBundledSkillFiles(
  skillName: string,
  files: Record<string, string>,
): Promise<string | null>
```

---

## 8. SkillTool 执行机制

### 8.1 SkillTool 定义

```typescript
// tools/SkillTool/SkillTool.ts

const SkillTool = buildTool({
  name: 'Skill',
  searchHint: 'invoke a slash-command skill',
  maxResultSizeChars: 100_000,

  inputSchema: z.object({
    skill: z.string().describe('The skill name. E.g., "commit", "review-pr", or "pdf"'),
    args: z.string().optional().describe('Optional arguments for the skill'),
  }),

  outputSchema: z.union([
    // inline 模式
    z.object({
      success: z.boolean(),
      commandName: z.string(),
      allowedTools: z.array(z.string()).optional(),
      model: z.string().optional(),
      status: z.literal('inline').optional(),
    }),
    // fork 模式
    z.object({
      success: z.boolean(),
      commandName: z.string(),
      status: z.literal('forked'),
      agentId: z.string(),
      result: z.string(),
    }),
  ]),
})
```

### 8.2 执行流程

```
模型调用 Skill tool
       │
       ▼
┌─ validateInput ──────────────────────────┐
│  1. 标准化名称(去除前导 /)               │
│  2. 远程规范技能检查(实验性)              │
│  3. getAllCommands() 查找命令              │
│  4. 检查 disableModelInvocation           │
│  5. 检查 type === 'prompt'                │
└──────────────┬───────────────────────────┘
               │
       ┌───────▼───────┐
       │ checkPermissions│
       │                │
       │ 1. 检查 deny 规则
       │ 2. 远程技能自动允许
       │ 3. 检查 allow 规则
       │ 4. 安全属性检查
       │    (skillHasOnlySafeProperties)
       │ 5. 默认: 请求用户许可
       └───────┬───────┘
               │
       ┌───────▼───────┐
       │    call()      │
       │                │
       │  context === 'fork'?
       │  ├─ YES → executeForkedSkill()
       │  │        └─ runAgent() 在隔离子代理中执行
       │  │           └─ 收集消息 → extractResultText()
       │  │
       │  └─ NO → processPromptSlashCommand()
       │           └─ 展开 Markdown 为消息
       │              └─ 返回 newMessages + contextModifier
       └───────────────┘
```

### 8.3 Inline vs Fork 执行

**Inline 模式** (默认):
- 技能 prompt 展开为用户消息,注入当前对话
- 返回 `newMessages` 和 `contextModifier`
- contextModifier 可修改: allowedTools、model、effort
- 技能在主对话上下文中执行

**Fork 模式** (`context: fork`):
- 创建独立子代理,拥有独立的 token 预算
- 通过 `runAgent()` 执行,收集所有消息
- 完成后提取结果文本返回主对话
- 适用于需要大量工具调用的复杂技能

### 8.4 技能列表与 Prompt 生成

```typescript
// tools/SkillTool/prompt.ts

// 技能列表占上下文窗口的 1%
const SKILL_BUDGET_CONTEXT_PERCENT = 0.01
const MAX_LISTING_DESC_CHARS = 250   // 每条目描述最大字符数
const DEFAULT_CHAR_BUDGET = 8_000    // 默认: 200K 窗口的 1%

// 预算分配策略:
// 1. bundled 技能永远获得完整描述
// 2. 非 bundled 技能按均分预算截断描述
// 3. 极端情况: 非 bundled 仅显示名称
function formatCommandsWithinBudget(
  commands: Command[],
  contextWindowTokens?: number,
): string
```

### 8.5 权限模型

SkillTool 的权限检查遵循分层策略:

1. **Deny 规则**: 匹配 `toolName: Skill, ruleContent: "skill-name"` 则阻断
2. **Allow 规则**: 匹配则自动允许
3. **安全属性白名单**: 仅包含安全属性的技能自动允许(无 hooks、allowedTools 等)
4. **用户询问**: 默认行为,提供 exact 和 prefix(`skill:*`) 两种建议规则

```typescript
// 安全属性白名单 (不需要权限的属性)
const SAFE_SKILL_PROPERTIES = new Set([
  'type', 'progressMessage', 'contentLength', 'argNames',
  'model', 'effort', 'source', 'pluginInfo',
  'name', 'description', 'hasUserSpecifiedDescription',
  'isEnabled', 'isHidden', 'aliases', 'argumentHint',
  'whenToUse', 'paths', 'version', 'loadedFrom',
  // ...
])
```

### 8.6 远程技能 (实验性)

在 `EXPERIMENTAL_SKILL_SEARCH` 特性开关下:

```typescript
// 远程规范技能: _canonical_<slug> 前缀
// 1. DiscoverSkills 工具搜索远程技能目录
// 2. 结果存入会话状态
// 3. SkillTool 识别 _canonical_ 前缀
// 4. loadRemoteSkill() 从 AKI/GCS 下载 SKILL.md
// 5. 本地缓存,注入对话
```

---

## 9. 插件/技能配置

### 9.1 设置层级

```json
// settings.json 中的插件相关配置
{
  "enabledPlugins": {
    "my-plugin@my-marketplace": true,
    "another@builtin": false
  },
  "extraKnownMarketplaces": {
    "my-marketplace": {
      "source": "github",
      "repo": "owner/marketplace-repo"
    }
  },
  "strictKnownMarketplaces": {},      // 企业策略: 仅允许列出的 marketplace
  "blockedMarketplaces": {},           // 企业策略: 阻断特定 marketplace
  "pluginConfigs": {
    "my-plugin@my-marketplace": {
      "options": {
        "API_KEY": "...",
        "REGION": "us-east-1"
      }
    }
  }
}
```

### 9.2 用户配置 (userConfig)

插件可在 manifest 中声明用户可配置项:

```typescript
type PluginUserConfigOption = {
  type: 'string' | 'number' | 'boolean' | 'directory' | 'file'
  title: string               // 配置对话框中的标签
  description: string         // 帮助文本
  required?: boolean
  default?: string | number | boolean | string[]
  multiple?: boolean          // 允许字符串数组
  sensitive?: boolean         // 敏感值存入安全存储(keychain)
  min?: number               // 数值最小值
  max?: number               // 数值最大值
}
```

配置值的使用方式:
- MCP/LSP 服务器配置中: `${user_config.KEY}`
- Hook 命令中: 环境变量 `CLAUDE_PLUGIN_OPTION_<KEY>`
- 技能/Agent 内容中: `${user_config.KEY}`(仅非敏感值)

### 9.3 插件作用域

| 作用域 | 来源 | 生效范围 |
|--------|------|----------|
| `managed` | managed-settings.json | 组织策略强制 |
| `user` | ~/.claude/settings.json | 所有项目 |
| `project` | .claude/settings.json | 当前项目 |
| `local` | .claude/settings.local.json | 当前机器 |

### 9.4 策略控制

企业可通过 managed settings 控制插件系统:

- `strictKnownMarketplaces`: 白名单模式,仅允许列出的 marketplace
- `blockedMarketplaces`: 黑名单模式,阻断特定 marketplace
- `pluginBlocklist`: 阻断特定插件
- `restrictedToPluginOnly.skills`: 仅允许来自插件的技能(禁止用户/项目级技能)

### 9.5 插件自动更新

```typescript
// 官方 marketplace 默认启用自动更新
// 第三方 marketplace 默认关闭
function isMarketplaceAutoUpdate(
  marketplaceName: string,
  entry: { autoUpdate?: boolean },
): boolean {
  return entry.autoUpdate ??
    (ALLOWED_OFFICIAL_MARKETPLACE_NAMES.has(name) &&
     !NO_AUTO_UPDATE_OFFICIAL_MARKETPLACES.has(name))
}
```

### 9.6 插件依赖解析

```typescript
// dependencyResolver.ts
// 插件可声明对其他插件的依赖
// dependencies: ["other-plugin"]
// 无 @marketplace 的裸名称从声明插件的 marketplace 解析

// verifyAndDemote: 检查依赖是否满足
// 不满足的依赖导致插件降级到 disabled 列表
// 产生 'dependency-unsatisfied' 错误
```

---

## 关键源文件索引

| 文件路径 | 大小 | 职责 |
|----------|------|------|
| `types/plugin.ts` | ~10KB | 插件核心类型定义 |
| `utils/plugins/pluginLoader.ts` | ~108KB | 插件发现、加载、缓存 |
| `utils/plugins/schemas.ts` | ~58KB | Zod schema 定义 |
| `utils/plugins/marketplaceManager.ts` | ~91KB | Marketplace 管理 |
| `utils/plugins/installedPluginsManager.ts` | ~40KB | 已安装插件管理 |
| `utils/plugins/loadPluginCommands.ts` | ~30KB | 插件命令/技能加载 |
| `utils/plugins/mcpPluginIntegration.ts` | ~20KB | MCP 服务器集成 |
| `utils/plugins/loadPluginHooks.ts` | ~10KB | 插件钩子加载 |
| `utils/plugins/loadPluginAgents.ts` | ~12KB | 插件 Agent 加载 |
| `skills/loadSkillsDir.ts` | ~34KB | 磁盘技能加载器 |
| `skills/bundledSkills.ts` | ~7KB | Bundled skill 注册框架 |
| `skills/bundled/index.ts` | ~3KB | Bundled skill 初始化 |
| `tools/SkillTool/SkillTool.ts` | ~37KB | SkillTool 实现 |
| `tools/SkillTool/prompt.ts` | ~8KB | 技能列表 prompt 生成 |
| `plugins/builtinPlugins.ts` | ~5KB | 内置插件注册 |
| `services/plugins/pluginOperations.ts` | ~35KB | 插件安装/卸载操作 |
| `commands/plugin/ManagePlugins.tsx` | ~314KB | 插件管理 UI |
