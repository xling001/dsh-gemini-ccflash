# dsh-gemini-ccflash

[![Release](https://img.shields.io/github/v/release/xling001/dsh-gemini-ccflash?style=flat-square&color=2563eb)](https://github.com/xling001/dsh-gemini-ccflash/releases)
[![License: MIT](https://img.shields.io/github/license/xling001/dsh-gemini-ccflash?style=flat-square&color=16a34a)](./LICENSE)
[![DSH](https://img.shields.io/badge/DSH-0.3.0--rc.3-5b6cf9?style=flat-square)](https://github.com/deepseek-ai/deepseek-harness)
![Zero-JS](https://img.shields.io/badge/Runtime-Zero%20JS%20%7C%20Pure%20Config-0ea5e9?style=flat-square)
[![GitHub Stars](https://img.shields.io/github/stars/xling001/dsh-gemini-ccflash?style=flat-square&color=eab308)](https://github.com/xling001/dsh-gemini-ccflash/stargazers)

**简体中文** | [English](./README.en.md)

一套为 [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) 打造的**零代码四底板智能体预设**（标准 / PTC / 工程 / 轻量），面向 1M / 128k 上下文 Flash 级与旗舰通用模型调校。

核心定位是做一层**轻薄的校准层（Calibration Layer）**——凡是 DSH 内核默认与模型自身已经做好的，全部放手交还；预设只聚焦**工具面裁剪、沟通气质与审美底线、平台暗坑防护、以及不可逆操作红线**。

- **零 JS 运行时代码**：不注入自定义钩子，不 shadow 工具定义，无内核升级破坏风险
- **完整保留 DSH 原生能力**：`complete: false` + `prefix`/`suffix` 双槽位，完整保住 Plan Mode（`plan:policy`）、PTC 动态 TypeScript SDK（`tools:sdk`）、超量检索 spill 落盘、长期记忆与全局终端插件
- **跨模型窗口兼容**：压缩参数交还内核默认（随内核版本自适应阈值与 `retainRatio`，平滑兼容 DSH `0.3` / `0.4`），32k–1M 上下文窗口均可平稳运行，同时天然错峰兼容分层压缩类插件

> 目标验证环境：DSH `0.3.0-rc.3`（客户端 `2.0.29-next`），并已完成 DSH `0.4.0` 向前兼容（移除废弃 `workflow`、子代理平铺挂载），跨平台（Windows 优先适配 `pwsh`，macOS / Linux 自动切换 `bash`）。`0.2.x` 用户请使用 [`v1.0.4`](https://github.com/xling001/dsh-gemini-ccflash/releases/tag/v1.0.4)。

---

## 一、四套底板一览

| 显示名 | Preset ID | 文件（`.dshpreset`） | 压缩与裁剪 | Persona 正文 | 适用场景 |
|---|---|---|---|---:|---|
| **CC-Flash · 标准** | `gemini-ccflash` | `dist/CC-Flash-标准底板.dshpreset` | 内核默认 + `pruner` | 7,791 字符 | 日常全能开发、DSH 创造模式（含 `cordis_inspect`、`goal`、`document`、`dsh-doc`） |
| **CC-Flash · PTC** | `gemini-ccflash-ptc` | `dist/CC-Flash-PTC底板.dshpreset` | 内核默认 + `pruner` | 9,267 字符 | 程序化工具调用（`run_code` 一步一程序、`Promise.all` 并行批处理） |
| **CC-Flash · 工程** | `gemini-ccflash-dev` | `dist/CC-Flash-工程底板.dshpreset` | 内核默认 + `pruner` | 4,542 字符 | **Codex 风利落工程**：多步代码、后台构建与验证闭环（16 / 18 正交工具面 + 四步轨道 + 探针优先 + 按需零开销 `document`） |
| **CC-Flash · 轻量** | `gemini-ccflash-minimal` | `dist/CC-Flash-极简底板.dshpreset` | 内核默认 + `pruner` | 2,997 字符 | 日常闲聊、一次成稿写作与单发轻任务（纯前台 Shell、无后台构建/Plan/子代理负担、含按需零开销 `document`） |

> `v1.0.12` 内核实测排雷与 DSH `0.3 / 0.4` 双兼容版：移除 `0.4.0` 废弃的 `workflow` 并平铺子代理；为「轻量」关闭 `pwsh/bash` 后台广告（消除无 `tool-jobs` 时的日志异常）；为「工程」「轻量」补挂零常驻开销的 `tool-document`；撤掉技能描述 `120` 字硬截断（回退内核默认 `500`）以恢复完整触发词与边界；修正 `cordis_inspect` / `tools.cordis_inspect` 工具名，并对齐 PTC 的 `inspect()` 输出、`ToolCallError` 捕获与 scoped-REPL 契约。

> 四套底板也可以直接作为母版，按自己的领域需求（写作、运维、游戏模组、移动端开发等）进一步衍生专精预设。

---

## 二、让 DSH / AI 自己帮你安装（推荐）

直接把下面这段提示词复制发给你的 **DSH（标准模式或创造模式）** 或任意本地编程 Agent，它会先检查你的 DSH 环境与 profile，再帮你安全完成安装：

```text
请帮我安装 GitHub 仓库 xling001/dsh-gemini-ccflash 中的四套 DeepSeek Harness 智能体底板预设（gemini-ccflash / gemini-ccflash-ptc / gemini-ccflash-dev / gemini-ccflash-minimal）。

请按以下顺序操作：
1. 先检查本机 DSH 的配置目录（通常在 ~/.dsh/profiles/）和当前使用的 profile（desktop 或 web），以及是否已安装同名包或冲突的 preset id。
2. 说明你打算采用哪种安装方式并先向我确认：
   - 方式一（推荐，纯声明组合包，零 JS 代码）：通过 `dsh plugin --profile <你的profile> add github:xling001/dsh-gemini-ccflash` 安装（若为桌面端且 CLI 提示由桌面端管理，则引导我在桌面端「插件 → 添加插件」中填入 `github:xling001/dsh-gemini-ccflash` 安装，或在确认备份后合入 `cordis.patch.yml`）。
   - 方式二（独立导入）：从仓库 Release 或 `dist/` 下载四份 `.dshpreset` 文件，引导我在 DSH 预设管理界面导入。
3. 不要修改我现有的其他预设，也不要修改 DSH 本体源码；安装完成后用配置检查确认四个 preset id（gemini-ccflash、gemini-ccflash-ptc、gemini-ccflash-dev、gemini-ccflash-minimal）已正确挂载且无重复 id，最后提醒我重启 DSH 生效。
```

---

## 三、手动安装方式

### 方式 1：作为纯声明包一键安装（推荐）

本仓库通过 `package.json` 的 `dsh.bundle.patch` 指向仅含 4 个底板的 [`cordis.patch.yml`](./cordis.patch.yml)（**零 JS 代码**，不侵入运行时）：

- **DSH 桌面端 / Web 界面**：打开 **插件 → + 添加插件**，输入：
  ```text
  github:xling001/dsh-gemini-ccflash
  ```
- **DSH CLI（Web profile 示例）**：
  ```bash
  dsh plugin --profile web add github:xling001/dsh-gemini-ccflash
  ```
- 安装完成后**重启 DSH**，新建会话时即可在预设列表中选择 `CC-Flash · 标准`、`CC-Flash · PTC`、`CC-Flash · 工程` 或 `CC-Flash · 轻量`。

> 若后续更新，建议先 `remove` 再重新 `add`（或使用带版本号的引用，如 `github:xling001/dsh-gemini-ccflash#v1.0.12`）。

### 方式 2：在 DSH 界面直接导入 `.dshpreset`

前往本仓库 [Releases](https://github.com/xling001/dsh-gemini-ccflash/releases) 或 [`dist/`](./dist) 目录下载以下任意一份或多份标准 `.dshpreset` 文件，在 DSH **预设管理 → 导入预设** 中直接导入：

- [`dist/CC-Flash-标准底板.dshpreset`](./dist/CC-Flash-标准底板.dshpreset)
- [`dist/CC-Flash-PTC底板.dshpreset`](./dist/CC-Flash-PTC底板.dshpreset)
- [`dist/CC-Flash-工程底板.dshpreset`](./dist/CC-Flash-工程底板.dshpreset)
- [`dist/CC-Flash-极简底板.dshpreset`](./dist/CC-Flash-极简底板.dshpreset)

每份 `.dshpreset` 均符合 DSH 标准 ZIP 结构（`manifest.json` + `preset/preset.yml` + `preset/agent.cordis.yml`）。

### 方式 3：手动合入 `cordis.patch.yml`

如果想自行微调配置，可直接阅读 [`presets/`](./presets) 下的明文 YAML，或将 [`cordis.patch.yml`](./cordis.patch.yml) 中需要的 `- insert:` 块复制到你的 `~/.dsh/profiles/<profile>/cordis.patch.yml` 中，重启 DSH 生效。

---

## 四、设计要点与实证取舍

1. **为什么不用 `complete: true`？**
   在 DSH `0.3.0` 的 `@deepseek-ai/dsh-system-prompt` 中，`persona.config.complete: true` 会将最终系统提示词截断为仅剩 persona 一段，导致 `plan:policy`（Plan Mode 规则）、PTC 的 `tools:sdk`（`tools.*` TypeScript 签名表）与原生工具提示段全部丢失。
   本仓库全系保持 `complete: false` + `includeRuntimeContext: true`，通过 **`prefix`（顶层价值观与工程品味）+ `suffix`（文末实操纪律）双槽位**，在保留全部内核提示段的前提下实现高信噪比控制。
2. **为什么不做工具描述 Shadow？**
   `@deepseek-ai/dsh-tool-fs-search` 在 `tools/post-execute` 钩子中检查 `ctx.tools.get(exec.name, exec.agent) !== tool`（严格引用相等）。若通过插件浅拷贝 shadow 修改 `glob`/`grep` 描述，会静默跳过超量结果的 `spill` 落盘。保持原生工具对象不动，既能完整保留 spill 机制，也彻底消除内核升级维护成本。
3. **PTC 版针对真实暗坑的专项加固**
   - 对齐官方 `ptc.patch.yml`：挂载 `@deepseek-ai/dsh-tool-registry-ptc`（`0.3.0` 起由 `tool-executor-ptc` 更名，沿用内核默认配额），子代理平铺挂载并移除 `0.4.0` 废弃的 `workflow`；
   - **审批超时与输出契约防护**：PTC 下 `tools.exit_plan_mode` 与 `tools.ask_user_question` 跑在 `run_code` 内，用户阅读时间会计入默认 120s 超时，因此明确要求单独成程序、在外层 `run_code` 传入 `timeoutMs: 600000`，并对返回值调用 `inspect(...)`（且用 `try/catch` 捕获 `ToolCallError` 以读取 Plan 驳回意见）；
   - **scoped-REPL 状态卫生与副作用提醒**：提醒使用块级作用域 `{ ... }` 保持顶层持久副本干净、不假设提权/新进程继承外层变量，并明确已完成的工具副作用不会随后续异常自动回滚。
4. **把默认参数交还给内核**
   - `compaction-basic`、`tool-registry-ptc` 与 `tool-skill`（保留内核默认 500 字摘要以保住技能触发词）均不硬编码多余覆盖，自动适应不同模型窗口与 DSH `0.3` / `0.4` 内核演进；
   - 仅保留真正高价值的显式配置：`applyPatch: false`（统一走 `edit`）、`sampleOverCapGlobResults: false`（不采样截断）、`enableRunInBackground: false`（轻量版纯前台 Shell）、`tool-result-pruner`（`8192/4096/1024`）。
5. **气质与审美直觉**
   - 统一定调为温润、清醒、被充分信任的共创搭档（*working alongside the user with natural warmth, sound judgment, and nimble curiosity. Think from first principles and cut straight to the crux; you are trusted here, free to speak candidly and think boldly without fear of a misstep.*）；
   - 内置简洁的 UI / 文档审美原则与低噪音进度汇报规范（单查直改不废话，重调查才下沉 `subagent`）。

---

## 五、快速冒烟验收建议

导入并重启 DSH 后，可用 3 个小动作确认一切生效：

1. **Plan Mode 核验**：在 `CC-Flash · 标准` 或 `CC-Flash · PTC` 中输入 `/plan` 提一个小需求，确认模型保持只读探索并最终通过 `exit_plan_mode` 提交结构化计划（PTC 版确认带了 `timeoutMs: 600000`）。
2. **PTC 并行核验**：在 `CC-Flash · PTC` 中让模型同时读取两个文件并统计行数，确认在单个 `run_code` 内通过 `Promise.all([tools.read(...), tools.read(...)])` 完成且只打印精简结果。
3. **创造模式核验**：在 `CC-Flash · 标准` 中让模型调用 `cordis_inspect` 工具查看当前挂载的任意服务，确认创造模式内省正常。

---

## 六、目录结构

```text
dsh-gemini-ccflash/
├─ package.json                         # 纯声明 DSH bundle（零 JS 代码）
├─ cordis.patch.yml                     # 仅含 4 个底板的组合补丁
├─ dist/
│   ├─ CC-Flash-标准底板.dshpreset
│   ├─ CC-Flash-PTC底板.dshpreset
│   ├─ CC-Flash-工程底板.dshpreset
│   └─ CC-Flash-极简底板.dshpreset
├─ presets/
│   ├─ gemini-ccflash/                  # 标准底板明文源码
│   ├─ gemini-ccflash-ptc/              # PTC 底板明文源码
│   ├─ gemini-ccflash-dev/              # 工程利落底板明文源码
│   └─ gemini-ccflash-minimal/          # 轻量底板明文源码
├─ README.md                            # 中文文档
├─ README.en.md                         # English documentation
└─ LICENSE
```

---

## 七、致谢与参考

本仓库的设计与实证吸收了以下优秀开源项目的思路与经验（均基于 DSH 生态独立重写，无运行时代码耦合）：

- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 官方 `standard` / `ptc` / `cordis` / `minimal` 预设架构
- [killher1/dsh-claude-preset](https://github.com/killher1/dsh-claude-preset)（MIT）：工程纪律、风险可逆性分级与结构化 Plan Mode 思路
- [LarryE135/dsh-flash-presets](https://github.com/LarryE135/dsh-flash-presets)：Flash 场景下的合步/验证纪律、PTC 600s 审批超时防坑与长会话成本归因洞察
- [lishize20040802-rgb/dsh-deep-ptc-mode](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode)：「语义归用户、事实归工具」边界与后台可打断原则

---

## License

[MIT](./LICENSE) © 2026 xling001
