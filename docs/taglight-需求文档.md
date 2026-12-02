# taglight

> 来源：[飞书文档](https://my.feishu.cn/docx/ZLxpdOXQFo4VeUxNP5ucVX5bnjb)，导出于 2026-12-02。以飞书文档为最新版本。
>
> 2026-12-02 项目更名：vs-todo → taglight（仓库名 `vscode-taglight`，扩展 name `taglight`，displayName `TagLight`，配置键 `taglight.*`，命令 ID `<publisher>.tag.*`）。飞书原文档已于同日同步更名。

我在项目开发过程中，遇到一些需要标记的代码逻辑和位置，

我想实现一个vscode插件，通过注解，来实践打代码tag，

如果我注解了一段 "// TODO"   注解，这段就标黄(可以配置颜色的)

```ts
<!-- 我是注释 -->

// 我是注释

/* 我是注释 */

/** 我是注释 */

/**
* 我是注释
*/
```

# 需求概述

**一句话定位。**为习惯在注释里写 `TODO`、`FIXME` 等标记来记录“待办 / 待修复 / 临时方案”的开发者，提供一个开箱即用、颜色可配、零运行时依赖的行内高亮与标签导航插件，让这些标记在代码里一眼可见，并且能在文件内快速跳转。

**差异点。**同类扩展大多会构建全工作区索引、捆绑较多依赖，或用 `*` 激活事件拖慢编辑器启动。taglight 的设计目标固定为四条：零运行时依赖；只对当前可见编辑器做计算，不在激活时扫描工作区；激活事件使用 `onStartupFinished` 并在回调里惰性装配；所有样式与标签都通过配置项暴露，默认值在浅色与深色主题下均可读。

> **v1 非目标。**不做全工作区索引与全文检索（v0.3 起以可选命令形式提供）；不解析语法树，不引入 Tree-sitter 等原生模块；不关联 Git 提交或 Issue；不集成任何 AI 服务；不提供遥测。

# 开发前置：许可证、命名空间与命令契约

**许可证显式声明。**清单 `license` 填写 `MIT`，仓库根目录放置对应 `LICENSE` 文件。缺失许可证会让企业用户在合规审查阶段直接放弃采用。

**命名空间先于代码认领。**在 open-vsx.org 用 GitHub 账号登录，生成命名空间访问令牌后执行 `ovsx create-namespace <publisher>`。清单中的 `publisher` 必须与已认领命名空间完全一致，否则上传被拒。这一步要在写完第一版代码之前完成。

**命令 ID 初版即定稿。**统一采用 `<publisher>.tag.<action>` 三段式。命令 ID 一旦发布就是公开契约，改名会让用户已有的快捷键绑定失效。本文以 `<publisher>` 作为命名空间占位符，实际以认领结果为准。

**高亮实现路线。**使用 `vscode.window.createTextEditorDecorationType` 对标签关键字所在区间做装饰，而不是修改编辑器主题或注入语法高亮。标签识别在 v1 不引入语法解析器，按“同一行内、标签之前出现注释前缀”的规则用正则判定，注释前缀按语言可配置，默认覆盖上方代码块列出的五种注释形态。

# 功能需求

## 注释标签高亮（核心）

1. **识别范围。**只有出现在注释中的标签才高亮，支持 `<!-- -->`、`//`、`/* */`、`/** */`，以及多行注释中以 `*` 开头的续行。出现在字符串字面量或普通代码中的同名单词不高亮；v1 以同行注释前缀为判定依据，跨行块注释中不含 `*` 的续行允许漏判，并在 README 中说明。
2. **默认标签与配色。**默认提供下表七个标签，用户可增删、改色、关闭。颜色接受任意合法 CSS color；默认值需同时适配浅色与深色主题，优先用中等饱和度背景配黑色或白色文字，避免与编辑器主题 token 冲突。
3. **高亮范围。**默认只装饰标签关键字本身（`highlightScope: tag`），可切换为整行高亮（`line`）。标签后的说明文字不高亮。
4. **实时更新。**文档内容变更后 300ms 防抖重新计算；切换文件、滚动、窗口尺寸变化时不得闪烁——装饰类型（DecorationType）复用，只有配置变更时才销毁重建。
5. **大文件保护。**单文件超过 10,000 行时只对可见范围及其上下各 200 行计算，滚动时增量更新。
6. **标签匹配规则。**大小写敏感，匹配完整单词，冒号可选：`TODO`、`TODO:`、`@todo` 形式可通过配置项 `matchPattern` 调整。

| 标签 | 含义 | 默认背景色 | 默认文字色 |
|-|-|-|-|
| `TODO` | 待办事项 | `#ffd43b` | `#000000` |
| `FIXME` | 已知问题，需修复 | `#ff8787` | `#000000` |
| `BUG` | 已确认缺陷 | `#fa5252` | `#ffffff` |
| `HACK` | 临时绕过方案 | `#be4bdb` | `#ffffff` |
| `NOTE` | 补充说明 | `#4dabf7` | `#000000` |
| `XXX` | 存疑、待确认 | `#ffa94d` | `#000000` |
| `PERF` | 性能相关 | `#69db7c` | `#000000` |

## 标签导航与汇总

1. **状态栏。**显示当前文件标签总数（如 `$(checklist) 5`），点击跳到下一个标签；当前文件无标签时隐藏。可配置关闭。
2. **文件内跳转。**提供“跳到下一个 / 上一个标签”两个命令，循环到文件末尾后回到开头。
3. **侧边栏视图。**活动栏增加“TagLight”视图，默认按标签类型分组列出当前文件的标签，每项显示标签、所在行号与说明文字，点击定位到对应行；分组方式可切换为按文件分组（v0.2 起支持）。
4. **工作区扫描（v0.3）。**以可选命令触发，基于 `vscode.workspace.findTextInFiles` 实现，不自行遍历文件系统，以兼容虚拟工作区与远程开发；结果同样进入侧边栏视图，并遵守排除规则。
5. **导出清单。**提供“复制当前文件标签清单为 Markdown”命令，输出标签、行号与说明，便于粘贴到任务系统。

## 配置项

每一项都带 `default`、`description` 与 `scope`，描述文本外置到 `package.nls.json`。能用 `window` 或 `resource` 解决的不用 `machine`。

| 配置项 | 类型 | 默认值 | 说明 | scope |
|-|-|-|-|-|
| `taglight.enabled` | boolean | `true` | 是否启用高亮 | window |
| `taglight.tags` | array | 上表七项 | 标签定义列表，每项含 `tag`、`color`、`backgroundColor`、`enabled` | window |
| `taglight.highlightScope` | enum | `tag` | `tag` 仅关键字 / `line` 整行 | window |
| `taglight.matchPattern` | string | `{tag}\b:?` | 标签匹配模板，`{tag}` 为占位符 | window |
| `taglight.languages` | array | `["*"]` | 生效语言 ID 列表，`*` 表示全部 | window |
| `taglight.commentPrefixes` | array | `["//", "/*", "*", "<!--", "-->"]` | 判定“标签在注释中”的同行前缀 | window |
| `taglight.excludeGlobs` | array | `["**/node_modules/**", "**/dist/**", "**/*.min.*"]` | 高亮与扫描排除规则 | resource |
| `taglight.debounceMs` | number | `300` | 内容变更后重算的防抖毫秒数 | window |
| `taglight.showStatusBar` | boolean | `true` | 是否显示状态栏计数 | window |
| `taglight.treeGroupBy` | enum | `tag` | `tag` / `file` | window |
| `taglight.logLevel` | enum | `info` | `trace` / `debug` / `info` / `warn` / `error` | window |

## 命令与菜单

菜单贡献要克制：作用于当前文件的切换类操作放编辑器标题栏，作用于视图的操作放视图标题栏，不把命令全部塞进编辑器右键菜单。

| 命令 ID | 标题（zh-cn） | 菜单位置 |
|-|-|-|
| `<publisher>.tag.toggle` | TagLight：启用 / 停用高亮 | 编辑器标题栏 |
| `<publisher>.tag.gotoNext` | TagLight：跳到下一个标签 | 编辑器右键、命令面板 |
| `<publisher>.tag.gotoPrev` | TagLight：跳到上一个标签 | 编辑器右键、命令面板 |
| `<publisher>.tag.listFileTags` | TagLight：列出当前文件的标签 | 视图标题栏 |
| `<publisher>.tag.scanWorkspace` | TagLight：扫描工作区（v0.3） | 视图标题栏 |
| `<publisher>.tag.copyReport` | TagLight：复制标签清单为 Markdown | 编辑器标题栏 |
| `<publisher>.tag.showOutput` | TagLight：打开输出日志 | 命令面板 |

# 工程结构与清单

## 技术栈

全程只用 **TypeScript** 一种语言，基于 VS Code Extension API 开发。v1 不涉及任何前端框架，也不需要 Webview，高亮、侧边栏与状态栏全部使用编辑器原生能力。

| 层面 | 选型 | 说明 |
|-|-|-|
| 开发语言 | TypeScript | 开启严格模式，`tsc --noEmit` 作为 CI 门禁 |
| 运行时 | `vscode` API | 高亮用 `createTextEditorDecorationType`，侧边栏用 `TreeDataProvider`，状态栏用 `StatusBarItem` |
| 运行时依赖 | 0 个 | 标签识别用正则，配置解析用标准库，不引入解析器或第三方库 |
| 构建 | esbuild | 打成单文件，产出 `main`（Node）与 `browser`（Web 版）双入口 |
| 清单与文案 | `package.json`、`package.nls*.json`、`vscode.l10n` | 清单是唯一真实来源，用户可见文案全部外置 |
| 单元测试 | vitest | 覆盖 `core` 层纯函数，不依赖编辑器 |
| 集成测试 | `@vscode/test-electron` + mocha | 拉起真实编辑器验证装饰数量、位置与命令注册 |
| 静态检查 | ESLint | 与类型检查一并作为合并前门禁 |
| 打包 | `@vscode/vsce` | 生成 `.vsix` |
| 发布 | `ovsx` | 发布到 Open VSX；命名空间认领同样使用它 |
| CI | GitHub Actions | 执行门禁与发布流水线，令牌放在仓库密钥 |

若 v2 需要新增 Webview 面板（如标签看板），再以 Vue 3 + Vite 单独构建面板脚本，扩展主体仍为 TypeScript。

## 架构设计

**不采用 monorepo。**判断依据是产物数量：taglight 只产出一个 `.vsix`、零运行时依赖、没有 Webview 独立构建，拆包只会增加 workspace 配置与构建链路，不带来收益。出现以下三种情况时再迁移到 pnpm workspace，迁移成本不高：`core` 抽成独立 npm 包供其他项目复用；v2 新增 Webview 面板需要单独构建；衍生第二个扩展（如 JetBrains 版）共用核心逻辑。

**分层与依赖方向。**单包内分为五层，依赖方向固定为 commands / ui → editor → core，`core` 永远不引用 `vscode` 模块。这样标签识别逻辑可以脱离编辑器做单元测试，也是将来抽包的天然边界。

| 层 | 目录 | 职责 | 依赖 |
|-|-|-|-|
| 入口 | `src/extension.ts` | 只做依赖注入与惰性注册，不执行 I/O | 以下全部 |
| core | `src/core/` | `scanner` 标签识别、`config` 配置归一化、`types` 类型定义 | 无，不 import `vscode` |
| editor | `src/editor/` | `decorationManager` 维护 DecorationType 池；`editorBinder` 监听编辑器事件并防抖触发扫描 | core、vscode |
| ui | `src/ui/` | 状态栏、树视图、上一个 / 下一个标签跳转 | core、vscode |
| commands | `src/commands/` | 薄壳：解析参数，调用 editor / ui，不写业务逻辑 | ui、editor、core |
| services | `src/services/` | `logger`：五级日志写入 OutputChannel | vscode |

**三条关键约束。**

1. `extension.ts` 里只有 `registerCommand` 与事件订阅，所有对象通过构造函数注入，激活时不做任何 I/O。
2. 装饰类型集中管理：`decorationManager` 按标签配置缓存 DecorationType，`onDidChangeConfiguration` 时先 `dispose` 再重建，避免泄漏与闪烁。
3. 扫描结果只算一次：同一份 Tag 列表同时供装饰、状态栏与树视图使用，不重复遍历文档。

**运行时数据流。**

```text
文档变更 / 切换编辑器
  → editorBinder（防抖 300ms，取 visibleRanges）
  → core/scanner（正则识别，返回 Tag { range, tag, lineText }）
  → decorationManager（按 tag 取样式，setDecorations）
  → 同一份 Tag 结果同步给 statusBarItem 与 todoTreeProvider
```

配置变更走另一条路径：`onDidChangeConfiguration` → `config` 重新归一化 → `decorationManager` 重建装饰类型 → 对当前可见编辑器立即重算一次。

## 目录结构

源码、产物、发布物三者分离，目录结构如下。

```text
vscode-taglight/
├── src/
│   ├── extension.ts          # 唯一入口：只做依赖注入和惰性注册，无 I/O
│   ├── core/                 # 纯逻辑层，不 import vscode，可单测
│   │   ├── scanner.ts        # 标签识别：输入文本行 + 配置，输出 Tag[]
│   │   ├── config.ts         # 配置读取、归一化、校验默认值
│   │   └── types.ts          # Tag、TagConfig、DecorationStyle 等类型
│   ├── editor/               # 编辑器适配层
│   │   ├── decorationManager.ts   # DecorationType 池：创建、缓存、配置变更时重建
│   │   └── editorBinder.ts        # 监听 active / visible 编辑器，防抖触发扫描
│   ├── ui/                   # 界面层
│   │   ├── statusBarItem.ts
│   │   ├── todoTreeProvider.ts
│   │   └── navigation.ts          # 上一个 / 下一个标签跳转
│   ├── commands/             # 命令层：薄壳，只做参数解析和调用
│   │   ├── toggle.ts
│   │   ├── goto.ts
│   │   └── report.ts
│   ├── services/
│   │   └── logger.ts         # 五级日志，写入 OutputChannel
│   └── test/
│       ├── unit/             # vitest：core 层
│       └── integration/      # @vscode/test-electron + mocha
├── l10n/                     # bundle.l10n.zh-cn.json 等语言包
├── media/                    # 图标与示例图，不打包进 vsix
├── esbuild.mjs               # 双入口：main（node）/ browser（web）
├── package.json              # 扩展清单，唯一真实来源
├── package.nls.json          # 清单文本本地化（英文）
├── package.nls.zh-cn.json
├── .vscodeignore             # 排除 src/、test/、media/、.github/
├── CHANGELOG.md
├── LICENSE
└── README.md
```

## 清单字段

清单关键字段按下表填写，缺一项都不进入发布流程。

| 字段 | taglight 取值 | 说明 |
|-|-|-|
| `name` | `taglight` | 小写、无空格，与 `publisher` 共同构成唯一标识 |
| `displayName` | `TagLight` | 不暗示 Visual Studio Code 官方身份 |
| `publisher` | 已认领命名空间 | 与 Open VSX 令牌对应命名空间一致 |
| `version` | `0.1.0` | 语义化版本，破坏性变更升主版本 |
| `engines.vscode` | 所需 API 的最低稳定版本 | 宁低勿高；v0.3 使用 `findTextInFiles` 时按该 API 的稳定版本重新核对下界，并在 CHANGELOG 注明原因 |
| `categories` | `["Other"]` | 取自官方分类枚举 |
| `license` | `MIT` | SPDX 标识符 |
| `repository` | 真实源码地址 | 开源注册表的可追溯性要求 |
| `preview` | `true` | 1.0 前保持预览标记 |
| `activationEvents` | `["onStartupFinished"]` | 禁止 `*`；回调内惰性装配，不执行 I/O |
| `extensionKind` | `["ui", "workspace"]` | 并提供 `browser` 入口，支持 Web 版与远程开发 |
| `capabilities` | `untrustedWorkspaces.supported: true`，`virtualWorkspaces: true` | 只读取文本、不执行内容，可在受限模式运行 |
| `contributes` | commands、configuration、views、menus | 全部功能只经清单声明 |

# 性能与代码规范

以下为硬性约束，评审时逐条核对。

1. **禁止 `*` 激活事件。**使用 `onStartupFinished`，在 `onDidChangeActiveTextEditor` / `onDidChangeVisibleTextEditors` 触发时才为对应编辑器计算装饰。
2. **激活函数内不做同步 I/O。**不读文件、不发请求、不解析大 JSON。
3. **包体极简。**esbuild 打成单文件，`.vscodeignore` 排除源码、测试与媒体目录；vsix 体积阈值 300 KB，CI 中超标即失败。
4. **计算局部化。**默认按可见范围计算，防抖 300ms，配置变更时先 `dispose` 旧装饰类型再创建。
5. **命令 ID 三段式，初版定稿。**
6. **错误必须可见且可诊断。**所有异步调用带 `try/catch`，通过 `showErrorMessage` 给出可执行建议，同时写入 OutputChannel；严禁吞掉异常。
7. **日志分级。**提供五级，默认 `info`，日志中不出现绝对路径中的用户名等敏感信息。
8. **零运行时依赖。**正则与配置解析用标准库完成；开发依赖也需确认维护状态与许可证。

# 安全、工作区信任与兼容性

**无凭据需求。**taglight 不涉及登录或令牌；任何缓存（如扫描结果）只存文件路径与行号，可放 `workspaceState`，不得存放代码内容。本插件不使用 `SecretStorage`，也不向 `globalState` 写入任何敏感信息。

**工作区信任。**插件只读取文本、不执行内容，声明 `untrustedWorkspaces.supported: true` 与 `virtualWorkspaces: true`。文件访问一律走 `vscode.workspace.fs` 或 `findTextInFiles`，不使用 Node `fs` 与子进程。

**无网络、无遥测。**不发起任何对外请求，README 中明确说明。

**多编辑器兼容。**不使用 GitHub / Microsoft 认证提供者；不按 `appName` 分支，按能力判断。装饰颜色来自配置而非主题 token，默认值需在浅色与深色主题下均可读；侧边栏图标使用 `ThemeIcon`，不硬编码色值。

# 国际化与可访问性

- 所有面向用户的字符串经 `vscode.l10n.t` 处理，语言包放 `l10n/`；清单文本通过 `package.nls.json` 与 `package.nls.zh-cn.json` 外置，首发英文与简体中文。
- 拼接文案使用带占位符的模板，不做字符串相加。
- 侧边栏每一项提供 `tooltip` 与 `description`，可完全用键盘操作；状态栏项提供 `ariaLabel` 等价的可读名称。

# 测试与质量门禁

测试分三层，CI 中固定执行门禁，任一项失败即阻断合并。

- **单元测试（vitest）：**针对 `scanner` 纯函数，覆盖五种注释形态、标签大小写、同行多个标签、非注释中的同名单词、排除 glob、大文件截断逻辑。
- **集成测试（@vscode/test-electron）：**打开含标签的 `.ts` 与 `.html` 文件，断言装饰数量与位置；修改配色后装饰类型重建；切换 `enabled` 后装饰清除。
- **冒烟测试：**在打包后的 `.vsix` 上执行安装、命令调用与日志输出。
- **CI 门禁：**`tsc --noEmit`、ESLint、单元与集成测试、vsix 体积阈值、依赖漏洞扫描、清单 schema 校验。

# 打包、发布与版本管理

1. **流程。**`vsce package` 生成 `.vsix`，`ovsx publish --pat <token>` 推送；令牌放在仓库密钥中，不写入代码或日志。
2. **版本号。**破坏用户可见行为升主版本，新增向后兼容功能升次版本，缺陷修复升修订号。命令 ID 与配置键一经发布不改名，需要调整时保留旧键并标记废弃。
3. **CHANGELOG。**每次发布记录变更，格式与 Keep a Changelog 一致；提升 `engines.vscode` 下界时注明原因。
4. **发布前确认注册表状态。**在 status.open-vsx.org 查看维护窗口，避开只读时段上传。

# 发布前检查清单

**清单类**

- [ ] name / publisher / version / engines.vscode / license / repository 六项齐全，publisher 与已认领命名空间一致

- [ ] categories 取自官方枚举；preview 标记与实际稳定性一致

**安全类**

- [ ] 无任何凭据存储；globalState / workspaceState 不含代码内容或敏感信息

- [ ] 已声明 untrustedWorkspaces 与 virtualWorkspaces；无网络请求、无遥测

**性能类**

- [ ] 无 \* 激活事件；activate 内无同步 I/O

- [ ] .vscodeignore 已排除源码、测试与媒体目录；vsix 体积在 300 KB 以内

**兼容类**

- [ ] 未依赖 GitHub / Microsoft 认证提供者；文件访问走 workspace.fs 或 findTextInFiles

- [ ] 提供 browser 入口；侧边栏图标使用 ThemeIcon；默认配色在浅色与深色主题下均可读

**交付类**

- [ ] README 含安装说明、功能说明、配置项说明与“非官方”声明

- [ ] CHANGELOG 已更新；LICENSE 已放置；.vsix 已在干净环境完成安装与冒烟验证

**流程类**

- [ ] 发布时间避开注册表只读窗口；CI 令牌存放于仓库密钥

# 里程碑

| 版本 | 范围 | 验收标准 |
|-|-|-|
| `0.1.0` | 注释标签高亮、配置项、状态栏计数、文件内跳转命令 | 五种注释形态下标签正确着色；集成测试与门禁全部通过；首发 Open VSX |
| `0.2.0` | 侧边栏视图（当前文件）、按标签 / 文件分组、复制清单为 Markdown | 视图项点击定位准确；分组切换即时生效 |
| `0.3.0` | 工作区扫描命令、排除规则生效、扫描进度与取消 | 扫描走 findTextInFiles；超过两秒时显示进度且可取消 |
| `1.0.0` | 移除 preview 标记，补齐英文与简体中文语言包 | 发布前检查清单全部勾选 |
