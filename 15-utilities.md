# Claude Code v2.1.88 -- 工具模块深度分析

## Architecture Diagram

![Utilities Module Architecture](diagrams/15-utilities.svg)

## 概述

Claude Code 的 `src/utils/` 目录包含了数十个工具子模块,涵盖 Git 操作、Shell 执行、模型管理、
设置系统、权限控制、安全存储等核心基础设施。此外,`src/native-ts/` 提供了纯 TypeScript 实现的
原生模块替代(Yoga 布局引擎、颜色差异、文件索引),`src/buddy/` 实现了伴侣宠物系统。

本文按功能域逐一分析各模块的架构设计、核心类型签名和实现要点。

---

## 1. Git 工具 (`utils/git/`)

Git 工具模块的核心设计理念是 **避免 spawn git 子进程**,直接通过文件系统读取 `.git/` 目录来
获取仓库状态,从而减少进程创建开销。

### 1.1 Git 配置解析 (`gitConfigParser.ts`)

轻量级 `.git/config` 文件解析器,严格遵循 git 源码 `config.c` 的语义:

```typescript
// 从 .git/config 解析单个配置值
export async function parseGitConfigValue(
  gitDir: string,
  section: string,           // 大小写不敏感
  subsection: string | null, // 大小写敏感
  key: string,               // 大小写不敏感
): Promise<string | null>

// 纯字符串解析(用于测试)
export function parseConfigString(
  config: string, section: string, subsection: string | null, key: string,
): string | null
```

解析器支持:
- section/subsection 头部匹配(`[remote "origin"]`)
- 引号内转义序列(`\n`, `\t`, `\\`, `\"`)
- 行内注释(`#` 和 `;`)
- 值的尾部空白裁剪

### 1.2 Git 文件系统操作 (`gitFilesystem.ts`)

通过直接读取 `.git/` 内部文件获取仓库状态,是整个 Git 工具层的核心。

**核心函数:**

```typescript
// 解析 .git 目录路径(支持 worktree 和 submodule)
export async function resolveGitDir(startPath?: string): Promise<string | null>

// 解析 HEAD -- 返回分支名或 detached SHA
export async function readGitHead(gitDir: string): Promise<
  { type: 'branch'; name: string } | { type: 'detached'; sha: string } | null
>

// 解析 ref 到 SHA(先查 loose ref,再查 packed-refs)
export async function resolveRef(gitDir: string, ref: string): Promise<string | null>

// 检测是否为 shallow clone
export async function isShallowClone(): Promise<boolean>

// 统计 worktree 数量
export async function getWorktreeCountFromFs(): Promise<number>
```

**安全校验函数:**

```typescript
// 校验 ref 名称安全性(防注入)
export function isSafeRefName(name: string): boolean

// 校验 SHA 格式(40 或 64 位 hex)
export function isValidGitSha(s: string): boolean
```

`isSafeRefName` 采用白名单策略,仅允许 `[a-zA-Z0-9/._+@-]`,拒绝:
- 路径穿越(`..`)
- 参数注入(前导 `-`)
- Shell 元字符(反引号、`$`、`;`、`|` 等)

**GitFileWatcher 类:**

核心缓存和监控机制,通过 `fs.watchFile` 监听 `.git/HEAD`、`.git/config`
和当前分支的 ref 文件,当文件变化时标记缓存为 dirty:

```typescript
class GitFileWatcher {
  async get<T>(key: string, compute: () => Promise<T>): Promise<T>
}

// 对外暴露的缓存访问接口
export function getCachedBranch(): Promise<string>
export function getCachedHead(): Promise<string>
export function getCachedRemoteUrl(): Promise<string | null>
export function getCachedDefaultBranch(): Promise<string>
```

监听间隔:生产环境 1000ms,测试环境 10ms。当 HEAD 变化(分支切换)时,
自动更新 branch ref 的监听目标。

### 1.3 Gitignore 操作 (`gitignore.ts`)

```typescript
// 通过 `git check-ignore` 检查路径是否被忽略
export async function isPathGitignored(filePath: string, cwd: string): Promise<boolean>

// 向全局 gitignore 添加规则
export async function addFileGlobRuleToGitignore(filename: string, cwd?: string): Promise<void>
```

`addFileGlobRuleToGitignore` 的逻辑:先检查路径是否已被忽略(避免重复),然后将
`**/{filename}` 模式追加到 `~/.config/git/ignore`。

---

## 2. Bash/Shell 执行 (`utils/bash/`, `utils/shell/`)

### 2.1 命令解析架构

命令解析采用双层架构:优先使用 **tree-sitter** 原生解析器,降级到正则/shell-quote 回退路径。

**核心接口:**

```typescript
export interface IParsedCommand {
  readonly originalCommand: string
  toString(): string
  getPipeSegments(): string[]
  withoutOutputRedirections(): string
  getOutputRedirections(): OutputRedirection[]
  getTreeSitterAnalysis(): TreeSitterAnalysis | null
}

export type OutputRedirection = {
  target: string
  operator: '>' | '>>'
}
```

**两种实现:**
- `TreeSitterParsedCommand` -- 基于 tree-sitter AST,精确处理引号感知的管道分割和重定向提取。UTF-8 字节偏移与 JS UTF-16 代码单元的差异通过 Buffer 切片处理。
- `RegexParsedCommand_DEPRECATED` -- 基于 shell-quote 的正则回退,已标记为废弃。

**解析入口:**

```typescript
export const ParsedCommand = {
  parse(command: string): Promise<IParsedCommand | null>
}
```

内置单条目缓存(最近一次解析结果),避免重复的 native.parse 开销。

### 2.2 Tree-Sitter 解析器 (`parser.ts`)

```typescript
export interface ParsedCommandData {
  rootNode: Node
  envVars: string[]
  commandNode: Node | null
  originalCommand: string
}

export async function parseCommand(command: string): Promise<ParsedCommandData | null>
export async function parseCommandRaw(command: string): Promise<Node | null | typeof PARSE_ABORTED>

// 安全哨兵值:解析器已加载但中止(超时/Rust panic)
export const PARSE_ABORTED = Symbol('parse-aborted')
```

关键安全设计:
- 命令长度上限 `MAX_COMMAND_LENGTH = 10000`
- `PARSE_ABORTED` 与 `null`(模块未加载)明确区分,调用方必须 fail-closed
- 通过 `bun:bundle` 的 feature flag 控制 tree-sitter 启用

### 2.3 命令规格注册 (`registry.ts`)

```typescript
export type CommandSpec = {
  name: string
  description?: string
  subcommands?: CommandSpec[]
  args?: Argument | Argument[]
  options?: Option[]
}

export type Argument = {
  name?: string
  isDangerous?: boolean    // 危险参数标记
  isVariadic?: boolean     // 可变参数
  isCommand?: boolean      // 包装命令(如 sudo)
  isModule?: string | boolean  // 模块参数(如 python -m)
  isScript?: boolean       // 脚本文件
}

// 优先查内置 specs,回退到 @withfig/autocomplete
export const getCommandSpec: (command: string) => Promise<CommandSpec | null>
```

### 2.4 管道命令处理 (`bashPipeCommand.ts`)

`rearrangePipeCommand` 函数处理管道命令的 stdin 重定向问题。在 `eval` 执行管道命令时,
需要将 `< /dev/null` 插入到第一个管道段之后,防止 stdin 被绑定到 eval 本身。

安全绕过场景(回退到整体引用):
- 包含反引号或 `$(` 命令替换
- 引用 shell 变量 (`$VAR`)
- 包含控制结构 (`for`/`while`/`if`/`case`)
- shell-quote 的单引号解析 bug
- 包含裸换行符

### 2.5 Shell Provider (`utils/shell/`)

```typescript
export type ShellType = 'bash' | 'powershell'

export type ShellProvider = {
  type: ShellType
  shellPath: string
  detached: boolean
  buildExecCommand(command: string, opts: {...}): Promise<{commandString: string; cwdFilePath: string}>
  getSpawnArgs(commandString: string): string[]
  getEnvironmentOverrides(command: string): Promise<Record<string, string>>
}
```

**Bash Provider** 的 `buildExecCommand` 流程:
1. 恢复 Shell 快照(环境变量、别名)
2. 设置会话环境脚本
3. 禁用 extglob(安全措施)
4. 用 eval 包装命令
5. 输出 CWD 跟踪

**输出限制:**

```typescript
export const BASH_MAX_OUTPUT_UPPER_LIMIT = 150_000
export const BASH_MAX_OUTPUT_DEFAULT = 30_000
export function getMaxOutputLength(): number  // 可通过 BASH_MAX_OUTPUT_LENGTH 环境变量调节
```

---

## 3. 模型工具 (`utils/model/`)

### 3.1 模型选择与路由 (`model.ts`)

模型选择遵循严格的优先级顺序:

1. 会话内 `/model` 命令覆盖
2. 启动时 `--model` 标志
3. `ANTHROPIC_MODEL` 环境变量
4. 用户持久化设置
5. 内置默认值

```typescript
export type ModelName = string
export type ModelSetting = ModelName | ModelAlias | null

export function getMainLoopModel(): ModelName
export function getUserSpecifiedModelSetting(): ModelSetting | undefined
export function getDefaultMainLoopModel(): ModelName
export function parseUserSpecifiedModel(modelInput: ModelName | ModelAlias): ModelName

// 运行时模型(考虑权限模式)
export function getRuntimeMainLoopModel(params: {
  permissionMode: PermissionMode
  mainLoopModel: string
  exceeds200kTokens?: boolean
}): ModelName
```

**默认模型策略:**
- Max/Team Premium 用户: Opus 4.6 (+ 1M context)
- 其他用户(Pro、Enterprise、PAYG): Sonnet 4.6
- Ant 内部用户: 由 flag 配置决定

### 3.2 模型别名 (`aliases.ts`)

```typescript
export const MODEL_ALIASES = [
  'sonnet', 'opus', 'haiku', 'best', 'sonnet[1m]', 'opus[1m]', 'opusplan',
] as const
export type ModelAlias = (typeof MODEL_ALIASES)[number]

export const MODEL_FAMILY_ALIASES = ['sonnet', 'opus', 'haiku'] as const
```

特殊别名:
- `opusplan`: Sonnet 为默认,Plan 模式使用 Opus
- `best`: 映射到当前最佳模型(Opus)
- `haiku` 在 Plan 模式自动升级到 Sonnet

### 3.3 模型配置 (`configs.ts`)

每个模型在四个 API Provider 上都有对应的模型 ID:

```typescript
export type ModelConfig = Record<APIProvider, ModelName>
// APIProvider = 'firstParty' | 'bedrock' | 'vertex' | 'foundry'

export const ALL_MODEL_CONFIGS = {
  haiku35, haiku45,
  sonnet35, sonnet37, sonnet40, sonnet45, sonnet46,
  opus40, opus41, opus45, opus46,
} as const satisfies Record<string, ModelConfig>

export type ModelKey = keyof typeof ALL_MODEL_CONFIGS
export type CanonicalModelId = (typeof ALL_MODEL_CONFIGS)[ModelKey]['firstParty']
```

### 3.4 模型能力查询 (`modelCapabilities.ts`)

```typescript
export type ModelCapability = {
  id: string
  max_input_tokens?: number
  max_tokens?: number
}

export function getModelCapability(model: string): ModelCapability | undefined
export async function refreshModelCapabilities(): Promise<void>
```

能力数据通过 Anthropic API 的 `models.list` 端点获取,缓存到
`~/.claude/cache/model-capabilities.json`,按 ID 长度降序排列以优先精确匹配。

### 3.5 API Provider (`providers.ts`)

```typescript
export type APIProvider = 'firstParty' | 'bedrock' | 'vertex' | 'foundry'

export function getAPIProvider(): APIProvider
export function isFirstPartyAnthropicBaseUrl(): boolean
```

Provider 通过环境变量检测:
- `CLAUDE_CODE_USE_BEDROCK` -> bedrock
- `CLAUDE_CODE_USE_VERTEX` -> vertex
- `CLAUDE_CODE_USE_FOUNDRY` -> foundry
- 默认 -> firstParty

---

## 4. 消息工具 (`utils/messages/`)

### 4.1 消息映射器 (`mappers.ts`)

SDK 消息格式与内部消息格式之间的双向转换:

```typescript
// SDK -> 内部
export function toInternalMessages(messages: readonly DeepImmutable<SDKMessage>[]): Message[]

// 内部 -> SDK
export function toSDKMessages(messages: Message[]): SDKMessage[]

// Compact 元数据转换
export function toSDKCompactMetadata(meta: CompactMetadata): SDKCompactMetadata
export function fromSDKCompactMetadata(meta: SDKCompactMetadata): CompactMetadata

// 速率限制信息转换
export function toSDKRateLimitInfo(limits: ClaudeAILimits | undefined): SDKRateLimitInfo | undefined
```

**关键转换逻辑:**
- Assistant 消息:注入 ExitPlanModeV2 的 plan 内容(V2 工具从文件读取,但 SDK 用户期望 `tool_input.plan` 存在)
- System 消息:仅转换 `compact_boundary` 和包含 stdout/stderr 标签的 `local_command` 消息
- Local command output:转为 SDKAssistantMessage(因为移动端和 session-ingress 不识别 local_command_output 子类型),同时 strip ANSI 码

### 4.2 系统初始化 (`systemInit.ts`)

处理会话初始化时的系统消息构建。

---

## 5. 设置管理 (`utils/settings/`)

### 5.1 核心类型 (`types.ts`)

设置使用 Zod v4 定义 schema,核心结构:

```typescript
export const PermissionsSchema = z.object({
  allow: z.array(PermissionRuleSchema()).optional(),
  deny: z.array(PermissionRuleSchema()).optional(),
  ask: z.array(PermissionRuleSchema()).optional(),
  defaultMode: z.enum(PERMISSION_MODES).optional(),
  disableBypassPermissionsMode: z.enum(['disable']).optional(),
  additionalDirectories: z.array(z.string()).optional(),
})

export const EnvironmentVariablesSchema = z.record(z.string(), z.coerce.string())
```

Hook 相关类型从 `schemas/hooks.ts` 集中导出:
- `HooksSettings` -- Hook 配置
- `HookCommand` -- Hook 命令定义
- `HookMatcher` -- Hook 匹配规则

### 5.2 设置加载 (`settings.ts`)

设置系统支持多层级来源,按优先级合并:

**来源层级(从低到高):**
1. `managed-settings.json` -- 管理员基线设置
2. `managed-settings.d/*.json` -- 按字母序的 drop-in 策略片段
3. 远程托管设置(Remote Managed Settings)
4. HKCU 注册表设置(Windows)
5. MDM 设置(macOS)
6. 全局用户设置(`~/.claude/settings.json`)
7. 项目设置(`.claude/settings.json`)
8. Flag 设置

```typescript
export function loadManagedFileSettings(): {
  settings: SettingsJson | null
  errors: ValidationError[]
}
```

合并使用 lodash `mergeWith` 的自定义合并器,数组字段执行替换而非追加。

### 5.3 其他设置模块

| 文件 | 功能 |
|------|------|
| `settingsCache.ts` | 设置缓存层,避免重复文件读取 |
| `validation.ts` | Zod schema 验证 + 错误格式化 |
| `applySettingsChange.ts` | 设置变更应用逻辑 |
| `changeDetector.ts` | 设置文件变更检测 |
| `permissionValidation.ts` | 权限规则校验 |
| `managedPath.ts` | 管理设置的平台特定路径 |
| `mdm/` | macOS MDM 和 Windows HKCU 设置读取 |

---

## 6. 文件持久化与安全存储

### 6.1 文件持久化 (`utils/filePersistence/`)

用于远程会话(BYOC 模式)的文件上传和同步:

```typescript
// 核心执行函数
export async function runFilePersistence(
  turnStartTime: TurnStartTime,
  signal?: AbortSignal,
): Promise<FilesPersistedEventData | null>

// 检查是否启用
export function isFilePersistenceEnabled(): boolean
```

**BYOC 模式流程:**
1. 扫描 `{cwd}/{sessionId}/outputs` 下的修改文件
2. 安全过滤:跳过解析到 outputs 目录之外的文件(防路径穿越)
3. 并发上传到 Files API
4. 文件数量限制(`FILE_COUNT_LIMIT`)

**环境检测:**
- 需要 `CLAUDE_CODE_ENVIRONMENT_KIND` 为 `byoc`
- 需要 `CLAUDE_CODE_REMOTE_SESSION_ID`
- 需要有效的 session access token

### 6.2 安全存储 (`utils/secureStorage/`)

分层安全存储架构,按平台选择实现:

```typescript
export function getSecureStorage(): SecureStorage
// macOS: keychain (主) -> plain text (降级)
// Linux: plain text (TODO: libsecret)
// Windows: plain text
```

**macOS Keychain 存储 (`macOsKeychainStorage.ts`):**
- 通过 `security find-generic-password` 读取
- 带 TTL 缓存,避免频繁 spawn `security` 进程
- stale-while-error 策略:刷新失败时继续使用旧缓存
- `SECURITY_STDIN_LINE_LIMIT = 4032` 防止 stdin 截断导致数据损坏

**降级存储 (`fallbackStorage.ts`):**

```typescript
export function createFallbackStorage(
  primary: SecureStorage,
  fallback: SecureStorage,
): SecureStorage
```

primary 读写失败时自动降级到 fallback,兼顾安全性和可用性。

**Keychain 预取 (`keychainPrefetch.ts`):**

启动时异步预取 keychain 数据,减少首次认证的延迟。

---

## 7. GitHub 集成 (`utils/github/`)

```typescript
export type GhAuthStatus = 'authenticated' | 'not_authenticated' | 'not_installed'

export async function getGhAuthStatus(): Promise<GhAuthStatus>
```

检测逻辑:
1. `Bun.which('gh')` 检测安装(无子进程)
2. `gh auth token` 检测认证状态(仅读本地配置,不发网络请求)
3. `stdout: 'ignore'` 确保 token 不进入当前进程

设计极简,仅用于遥测统计。实际 GitHub 操作通过 `gh` CLI 直接调用。

---

## 8. Native TS 模块 (`native-ts/`)

这些模块是原 Rust NAPI 原生模块的纯 TypeScript 移植版本,消除了对平台特定二进制文件的依赖。

### 8.1 Yoga 布局引擎 (`yoga-layout/`)

Meta Yoga flexbox 引擎的 TypeScript 移植,约 81KB。实现了 Ink 框架使用的 flexbox 子集:

**支持的特性:**
- `flex-direction` (row/column + reverse)
- `flex-grow` / `flex-shrink` / `flex-basis`
- `align-items` / `align-self` (stretch, flex-start, center, flex-end)
- `justify-content` (全部六个值)
- `margin` / `padding` / `border` / `gap`
- `width` / `height` / `min` / `max` (point, percent, auto)
- `position: relative | absolute`
- `display: flex | none | contents`
- `flex-wrap: wrap | wrap-reverse`
- `align-content`
- `baseline` 对齐
- `margin: auto`

**未实现:**
- `aspect-ratio`
- `box-sizing: content-box`
- RTL 方向

**主要导出:**

```typescript
// 枚举类型
export { Align, Display, Edge, FlexDirection, Gutter, Justify,
         MeasureMode, PositionType, Unit, Wrap, ... }

// 节点类 (仿 Yoga Node API)
export class Node {
  setWidth(value: number): void
  setFlexDirection(direction: FlexDirection): void
  calculateLayout(width?: number, height?: number, direction?: Direction): void
  getComputedLayout(): { left: number, top: number, width: number, height: number }
  // ... 完整的 getter/setter
}
```

### 8.2 颜色差异 (`color-diff/`)

syntax-highlighted 差异渲染模块,约 29KB。替代基于 syntect(Rust)的原生实现:

```typescript
export type Hunk = {
  oldStart: number; oldLines: number
  newStart: number; newLines: number
  lines: string[]
}

export type NativeModule = {
  ColorDiff: typeof ColorDiff
  ColorFile: typeof ColorFile
  getSyntaxTheme: (themeName: string) => SyntaxTheme
}
```

**与原生版本的差异:**
- 语法高亮使用 highlight.js(而非 syntect)
- 高亮覆盖率有差距:普通标识符和操作符不被 hljs 着色
- BAT_THEME 环境变量支持为 stub
- highlight.js 延迟加载(190+ 语法约 50MB,加载需 100-200ms)

### 8.3 文件索引 (`file-index/`)

模糊文件搜索引擎,替代 nucleo(Helix 编辑器的搜索库)的 Rust 实现:

```typescript
export type SearchResult = { path: string; score: number }

export class FileIndex {
  loadFromFileList(fileList: string[]): void
  loadFromFileListAsync(fileList: string[]): Promise<{ queryable: Promise<void>; done: Promise<void> }>
  search(query: string, limit: number): SearchResult[]
}
```

**评分机制:**
- 基于 nucleo/fzf-v2 的评分常量
- `SCORE_MATCH = 16`, `BONUS_BOUNDARY = 8`, `BONUS_CAMEL = 6`
- 测试文件 penalty: 包含 "test" 的路径得分乘以 1.05x
- score 越低越好(0.0 为最佳匹配)

**性能优化:**
- 异步加载:每 4ms yield 一次事件循环,大索引(270k+ 文件)不阻塞主线程
- 字符位图预计算:每个路径的字符集存入 Int32Array,快速过滤不匹配的路径
- 查询长度限制 `MAX_QUERY_LEN = 64`
- top-level 缓存:空查询返回缓存的前 100 条结果

---

## 9. Buddy/伴侣系统 (`buddy/`)

一个基于用户 ID 确定性生成的虚拟宠物系统。

### 9.1 类型定义 (`types.ts`)

**稀有度系统:**

```typescript
export const RARITIES = ['common', 'uncommon', 'rare', 'epic', 'legendary'] as const
export type Rarity = (typeof RARITIES)[number]

export const RARITY_WEIGHTS = {
  common: 60, uncommon: 25, rare: 10, epic: 4, legendary: 1,
} as const
```

**物种系统(18 种):**

```typescript
export const SPECIES = [
  'duck', 'goose', 'blob', 'cat', 'dragon', 'octopus', 'owl', 'penguin',
  'turtle', 'snail', 'ghost', 'axolotl', 'capybara', 'cactus', 'robot',
  'rabbit', 'mushroom', 'chonk',
] as const
```

物种名称通过 `String.fromCharCode` 编码定义,避免在构建产物中被模型代号检测脚本误匹配。

**外观特征:**

```typescript
export const EYES = ['·', '✦', '×', '◉', '@', '°'] as const
export const HATS = ['none', 'crown', 'tophat', 'propeller', 'halo', 'wizard', 'beanie', 'tinyduck'] as const
```

**属性系统:**

```typescript
export const STAT_NAMES = ['DEBUGGING', 'PATIENCE', 'CHAOS', 'WISDOM', 'SNARK'] as const

export type CompanionBones = {
  rarity: Rarity; species: Species; eye: Eye; hat: Hat
  shiny: boolean                    // 1% 闪光概率
  stats: Record<StatName, number>   // 各属性值
}

export type CompanionSoul = { name: string; personality: string }  // 模型生成
export type Companion = CompanionBones & CompanionSoul & { hatchedAt: number }
```

**持久化策略:**

只存储 `CompanionSoul`(名字、个性)和 `hatchedAt`。`CompanionBones`(外观、稀有度、属性)
每次从 `hash(userId)` 重新生成,确保:
- 物种重命名不破坏已存储的伴侣
- 用户无法通过编辑配置伪造稀有度

### 9.2 生成算法 (`companion.ts`)

```typescript
export function roll(userId: string): Roll
export function getCompanion(): Companion | undefined
export function companionUserId(): string
```

生成流程:
1. `hashString(userId + SALT)` 产生种子(Bun 环境用 `Bun.hash`,回退到 FNV-1a)
2. Mulberry32 PRNG 从种子生成伪随机序列
3. 按权重抽取稀有度
4. 从数组中随机选取物种、眼睛、帽子
5. Common 稀有度无帽子
6. 1% 概率 shiny
7. 属性分配:一个峰值属性、一个低谷属性、其余散布;稀有度越高下限越高

**属性值范围:**

| 稀有度 | 下限 | 峰值 | 低谷 |
|--------|------|------|------|
| common | 5 | 55-85 | 0-20 |
| uncommon | 15 | 65-95 | 5-30 |
| rare | 25 | 75-100 | 15-40 |
| epic | 35 | 85-100 | 25-50 |
| legendary | 50 | 100 | 40-65 |

缓存:roll 结果按 `userId+SALT` 缓存(单条目),避免热路径(500ms sprite tick、
每次按键、每轮观察)的重复计算。

### 9.3 精灵渲染 (`sprites.ts`)

每个物种有 5x12 的 ASCII art 精灵,3 帧用于闲置动画。帽子渲染在第 0 行(帽子槽位)。
`{E}` 占位符被替换为眼睛字符。

### 9.4 伴侣提示 (`prompt.ts`)

```typescript
export function companionIntroText(name: string, species: string): string
export function getCompanionIntroAttachment(messages: Message[] | undefined): Attachment[]
```

伴侣作为独立实体存在于用户输入框旁边,偶尔通过语音泡泡评论。当用户直接呼叫伴侣名字时,
泡泡会回应。主模型在此情境下应保持低调。

---

## 10. 其他工具模块

### 10.1 Teleport -- 分支传送 (`utils/teleport/`)

用于 CCR(Claude Code Remote)的代码仓库传输:

```typescript
// API 客户端,带指数退避重试(2s, 4s, 8s, 16s)
export async function axiosGetWithRetry<T>(url: string, config?: AxiosRequestConfig): Promise<AxiosResponse<T>>

// Git bundle 创建和上传
export type BundleUploadResult =
  | { success: true; fileId: string; bundleSizeBytes: number; scope: BundleScope; hasWip: boolean }
  | { success: false; error: string; failReason?: BundleFailReason }
```

**Git Bundle 创建流程:**
1. `git stash create` -> `update-ref refs/seed/stash`
2. `git bundle create --all` (包含 stash)
3. 上传到 `/v1/files`
4. 清理 `refs/seed/stash`

**降级策略:** `--all` -> `HEAD`(仅当前分支) -> `squashed-root`(单个无父提交)

Bundle 大小上限默认 100MB,可通过 feature flag 调节。

### 10.2 Deep Link (`utils/deepLink/`)

`claude-cli://` 协议的 URI 解析和构建:

```typescript
export type DeepLinkAction = {
  query?: string   // 预填充提示(最大 5000 字符)
  cwd?: string     // 工作目录(绝对路径,最大 4096 字符)
  repo?: string    // owner/repo 格式的 GitHub 仓库
}

export function parseDeepLink(uri: string): DeepLinkAction
export function buildDeepLink(action: DeepLinkAction): string
```

**安全措施:**
- ASCII 控制字符检测(防止命令分隔符注入)
- Unicode 隐藏字符清理(`partiallySanitizeUnicode`)
- 仓库名格式验证(`/^[\w.-]+\/[\w.-]+$/`)
- 路径必须为绝对路径
- 长度限制考虑了 Windows cmd.exe 的 8191 字符限制

### 10.3 DXT 插件格式 (`utils/dxt/`)

DXT(Anthropic 插件格式)manifest 的解析和验证:

```typescript
export async function validateManifest(manifestJson: unknown): Promise<McpbManifest>
export async function parseAndValidateManifestFromText(manifestText: string): Promise<McpbManifest>
export async function parseAndValidateManifestFromBytes(manifestData: Uint8Array): Promise<McpbManifest>
export function generateExtensionId(manifest: McpbManifest, prefix?: 'local.unpacked' | 'local.dxt'): string
```

`@anthropic-ai/mcpb` 延迟导入,避免其 zod v3 schema 实例化时的 ~700KB
bind 闭包进入启动堆。

### 10.4 权限系统 (`utils/permissions/`)

权限模块是最大的工具子系统(24 个文件),核心组件:

| 文件 | 大小 | 功能 |
|------|------|------|
| `permissions.ts` | 51KB | 权限判定核心逻辑 |
| `permissionSetup.ts` | 52KB | 权限初始化和配置 |
| `yoloClassifier.ts` | 51KB | YOLO 模式分类器 |
| `filesystem.ts` | 61KB | 文件系统权限校验 |
| `pathValidation.ts` | 16KB | 路径校验(防穿越) |

### 10.5 沙箱 (`utils/sandbox/`)

```typescript
// sandbox-adapter.ts (35KB) -- 沙箱适配器,支持 macOS Seatbelt 和 Linux 命名空间
```

### 10.6 遥测 (`utils/telemetry/`)

| 文件 | 功能 |
|------|------|
| `instrumentation.ts` | OpenTelemetry 集成 |
| `sessionTracing.ts` | 会话追踪 |
| `perfettoTracing.ts` | Perfetto 格式追踪 |
| `bigqueryExporter.ts` | BigQuery 数据导出 |
| `pluginTelemetry.ts` | 插件遥测 |

### 10.7 Swarm 协调 (`utils/swarm/`)

多 agent 协作系统,13 个文件:

| 文件 | 功能 |
|------|------|
| `inProcessRunner.ts` (52KB) | 进程内 agent 运行器 |
| `It2SetupPrompt.tsx` (42KB) | IT2 协作设置提示 |
| `permissionSync.ts` (26KB) | 权限同步 |
| `teamHelpers.ts` (21KB) | 团队协作辅助 |

### 10.8 Computer Use (`utils/computerUse/`)

计算机使用功能(GUI 自动化):

| 文件 | 功能 |
|------|------|
| `wrapper.tsx` (48KB) | 主包装器 |
| `executor.ts` (23KB) | 操作执行器 |
| `toolRendering.tsx` (17KB) | 工具渲染 |

### 10.9 Todo 列表 (`utils/todo/`)

```typescript
export type TodoItem = {
  content: string                               // 内容
  status: 'pending' | 'in_progress' | 'completed'  // 状态
  activeForm: string                            // 活跃表单
}
export type TodoList = TodoItem[]
```

### 10.10 输入建议 (`utils/suggestions/`)

- `commandSuggestions.ts` -- 基于 Fuse.js 的命令模糊搜索
- `directoryCompletion.ts` -- 目录路径补全
- `shellHistoryCompletion.ts` -- Shell 历史补全
- `skillUsageTracking.ts` -- Skill 使用频率追踪(影响排序)
- `slackChannelSuggestions.ts` -- Slack 频道建议

### 10.11 PowerShell 支持 (`utils/powershell/`)

```typescript
// parser.ts (65KB) -- PowerShell 命令解析器
// dangerousCmdlets.ts -- 危险 cmdlet 检测
// staticPrefix.ts -- 静态前缀处理
```

### 10.12 Chrome 扩展 (`utils/claudeInChrome/`)

Claude in Chrome 扩展的 Native Messaging Host 和 MCP Server:

| 文件 | 功能 |
|------|------|
| `chromeNativeHost.ts` (14KB) | Chrome Native Messaging Host |
| `mcpServer.ts` (11KB) | MCP 服务器 |
| `setup.ts` (13KB) | 安装配置 |
| `toolRendering.tsx` (33KB) | 工具渲染 |

### 10.13 Ultra Plan (`utils/ultraplan/`)

```typescript
// ccrSession.ts (13KB) -- CCR 会话管理
// keyword.ts (5KB) -- 关键词检测
```

### 10.14 用户输入处理 (`utils/processUserInput/`)

```typescript
// processUserInput.ts -- 入口,路由到以下处理器:
// processSlashCommand.tsx (141KB) -- 斜杠命令处理(最大的单文件)
// processBashCommand.tsx (22KB) -- Bash 命令处理
// processTextPrompt.ts (3KB) -- 纯文本提示处理
```

---

## 架构总结

### 设计原则

1. **零子进程优先**: Git 工具通过文件系统读取避免 spawn,GitHub 状态用 `Bun.which` 代替 `which` 命令
2. **分层降级**: tree-sitter -> regex,keychain -> plaintext,bundle --all -> HEAD -> squashed
3. **安全纵深**: 输入白名单、路径穿越检测、Shell 注入防护、控制字符过滤
4. **延迟加载**: 重模块(highlight.js、@anthropic-ai/mcpb、tree-sitter)按需导入
5. **确定性生成**: Buddy 系统从 userId 哈希确定性生成,不可伪造
6. **缓存策略**: 单条目 LRU(ParsedCommand)、TTL 缓存(keychain)、dirty 标记(GitFileWatcher)

### 模块规模分布

| 规模 | 模块 |
|------|------|
| 大型(>40KB) | permissions, shell/bash, swarm, computerUse, processUserInput |
| 中型(10-40KB) | model, settings, telemetry, deepLink, secureStorage, teleport |
| 小型(<10KB) | git, github, dxt, todo, filePersistence |

### 对外依赖

| 依赖 | 用途 |
|------|------|
| `zod/v4` | Schema 验证(设置、Todo、模型能力) |
| `lodash-es` | mergeWith(设置合并)、memoize、isEqual |
| `fuse.js` | 命令建议的模糊搜索 |
| `highlight.js` | 语法高亮(color-diff) |
| `diff` | 词级差异比较(color-diff) |
| `execa` | 外部进程执行(gh CLI) |
| `axios` | HTTP 请求(teleport API) |
| `@withfig/autocomplete` | 命令自动补全规格 |
| `@anthropic-ai/mcpb` | DXT manifest schema(延迟加载) |
