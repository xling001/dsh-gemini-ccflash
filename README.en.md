# dsh-gemini-ccflash

[![Release](https://img.shields.io/github/v/release/xling001/dsh-gemini-ccflash?style=flat-square&color=2563eb)](https://github.com/xling001/dsh-gemini-ccflash/releases)
[![License: MIT](https://img.shields.io/github/license/xling001/dsh-gemini-ccflash?style=flat-square&color=16a34a)](./LICENSE)
[![DSH](https://img.shields.io/badge/DSH-0.3.0--rc.3-5b6cf9?style=flat-square)](https://github.com/deepseek-ai/deepseek-harness)
![Zero-JS](https://img.shields.io/badge/Runtime-Zero%20JS%20%7C%20Pure%20Config-0ea5e9?style=flat-square)
[![GitHub Stars](https://img.shields.io/github/stars/xling001/dsh-gemini-ccflash?style=flat-square&color=eab308)](https://github.com/xling001/dsh-gemini-ccflash/stargazers)

[简体中文](./README.md) | **English**

A **zero-code, four-base agent preset bundle** (Standard / PTC / Engineering / Minimal) for [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness), tuned for 1M / 128k-context Flash-class and flagship general-purpose models.

Designed as a **thin Calibration Layer** — everything already handled well by the DSH kernel and the model itself is left untouched. The presets focus strictly on **tool-surface hygiene, communication tone and aesthetic baseline, platform footgun guards, and red lines for irreversible actions**.

- **Zero JS Runtime Code**: Pure declarative configuration — no custom runtime hooks, no tool shadowing, and zero breakage risk on kernel upgrades.
- **Full Native DSH Capability Preservation**: Uses `complete: false` + dual `prefix`/`suffix` slots so Plan Mode (`plan:policy`), PTC's dynamic TypeScript SDK (`tools:sdk`), overflow search spill files, long-term memory, and global terminal plugins stay completely intact.
- **Cross-Context-Window Compatibility**: Defers compaction settings to DSH kernel defaults (adaptive threshold & `retainRatio` across DSH `0.3` / `0.4`), running smoothly across 32k–1M context windows while naturally coexisting with layered compaction plugins.

> Verified target: DSH `0.3.0-rc.3` (client `2.0.29-next`) with forward compatibility for DSH `0.4.0` (removed deprecated `workflow` plugins and flattened subagent entries), cross-platform (prefers `pwsh` on Windows, automatically switches to `bash` on macOS / Linux). For `0.2.x`, use [`v1.0.4`](https://github.com/xling001/dsh-gemini-ccflash/releases/tag/v1.0.4).

---

## 1. Four Base Presets

| Display Name | Preset ID | File (`.dshpreset`) | Compaction & Pruning | Persona Length | Best For |
|---|---|---|---|---:|---|
| **CC-Flash · 标准** | `gemini-ccflash` | `dist/CC-Flash-标准底板.dshpreset` | Kernel default + `pruner` | 7,791 chars | Everyday full-capability dev & DSH Creative Mode (`cordis_inspect`, `goal`, `document`, `dsh-doc`) |
| **CC-Flash · PTC** | `gemini-ccflash-ptc` | `dist/CC-Flash-PTC底板.dshpreset` | Kernel default + `pruner` | 9,267 chars | Programmatic Tool Calling (`run_code` one-program-per-step, `Promise.all` parallel batching) |
| **CC-Flash · 工程** | `gemini-ccflash-dev` | `dist/CC-Flash-工程底板.dshpreset` | Kernel default + `pruner` | 4,542 chars | **Codex-style crisp engineering**: multi-step code, background builds & verification loops (16 / 18 orthogonal tools + four-step loop + probe-over-pondering + zero-overhead on-demand `document`) |
| **CC-Flash · 轻量** | `gemini-ccflash-minimal` | `dist/CC-Flash-极简底板.dshpreset` | Kernel default + `pruner` | 2,997 chars | Everyday chat, single-pass writing & one-shot light tasks (pure foreground shell, no background-job / Plan / subagent overhead, zero-overhead on-demand `document`) |

> `v1.0.12` kernel-verified bug fixes & DSH `0.3 / 0.4` dual-compatibility pass: removed `workflow` plugins dropped in `0.4.0` and flattened subagent entries; set `enableRunInBackground: false` on `pwsh`/`bash` in Minimal to eliminate background-controller warnings; added zero-overhead `tool-document` to Engineering and Minimal; removed the `120`-char skill-catalog truncation (restoring full trigger & exclusion cues); fixed `cordis_inspect` / `tools.cordis_inspect` naming; and aligned PTC with `inspect(...)`, `ToolCallError` handling, and scoped-REPL semantics.

> These four presets also serve cleanly as parent templates for deriving domain-specific presets (writing, ops, game modding, mobile dev, etc.).

---

## 2. Let DSH / AI Install It for You (Recommended)

Copy and paste the prompt below directly into **DSH (Standard or Creative Mode)** or any local coding agent. It will inspect your DSH environment and profile first, then guide you through a safe installation:

```text
Please install the four DeepSeek Harness base agent presets (gemini-ccflash / gemini-ccflash-ptc / gemini-ccflash-dev / gemini-ccflash-minimal) from the GitHub repository xling001/dsh-gemini-ccflash.

Follow these steps in order:
1. First inspect my local DSH config directory (typically ~/.dsh/profiles/) and active profile (desktop or web), and check whether this package or any conflicting preset IDs are already installed.
2. Explain which installation method you plan to use and confirm with me before making changes:
   - Option A (Recommended, pure declarative bundle, zero JS code): Install via `dsh plugin --profile <my-profile> add github:xling001/dsh-gemini-ccflash` (if I'm on Desktop and the CLI reports it is managed by the desktop app, guide me to open "Plugins → Add Plugin" in the Desktop UI and enter `github:xling001/dsh-gemini-ccflash`, or merge `cordis.patch.yml` only after backing up first).
   - Option B (Standalone import): Download the four `.dshpreset` files from the repo's Releases or `dist/` directory and guide me to import them in DSH's Preset Manager.
3. Do not modify any of my existing presets or DSH's own source files. After installation, run a config check to verify all four preset IDs (gemini-ccflash, gemini-ccflash-ptc, gemini-ccflash-dev, gemini-ccflash-minimal) are mounted cleanly with no duplicates, then remind me to restart DSH.
```

---

## 3. Manual Installation

### Method 1: One-Click Declarative Bundle (Recommended)

This repository exposes a pure declarative patch ([`cordis.patch.yml`](./cordis.patch.yml)) via `dsh.bundle.patch` in `package.json` (**zero JS code**, non-intrusive):

- **DSH Desktop / Web UI**: Open **Plugins → + Add Plugin**, and enter:
  ```text
  github:xling001/dsh-gemini-ccflash
  ```
- **DSH CLI (Web profile example)**:
  ```bash
  dsh plugin --profile web add github:xling001/dsh-gemini-ccflash
  ```
- **Restart DSH** after installation. You can then select `CC-Flash · 标准`, `CC-Flash · PTC`, `CC-Flash · 工程`, or `CC-Flash · 轻量` when starting a new session.

> For future updates, `remove` and `add` again (or pin a specific release tag such as `github:xling001/dsh-gemini-ccflash#v1.0.12`).

### Method 2: Import `.dshpreset` Files in DSH UI

Download any or all of the standard `.dshpreset` packages from [Releases](https://github.com/xling001/dsh-gemini-ccflash/releases) or [`dist/`](./dist), then import them via **Presets → Import Preset** in DSH:

- [`dist/CC-Flash-标准底板.dshpreset`](./dist/CC-Flash-标准底板.dshpreset)
- [`dist/CC-Flash-PTC底板.dshpreset`](./dist/CC-Flash-PTC底板.dshpreset)
- [`dist/CC-Flash-工程底板.dshpreset`](./dist/CC-Flash-工程底板.dshpreset)
- [`dist/CC-Flash-极简底板.dshpreset`](./dist/CC-Flash-极简底板.dshpreset)

Each `.dshpreset` archive follows the standard DSH ZIP layout (`manifest.json` + `preset/preset.yml` + `preset/agent.cordis.yml`).

### Method 3: Merge `cordis.patch.yml` Manually

To customize before installing, read the plain YAML sources under [`presets/`](./presets), or copy the `- insert:` blocks you want from [`cordis.patch.yml`](./cordis.patch.yml) into `~/.dsh/profiles/<profile>/cordis.patch.yml` and restart DSH.

---

## 4. Design Rationale & Kernel Findings

1. **Why not `complete: true`?**
   In `@deepseek-ai/dsh-system-prompt` (DSH `0.3.0`), setting `persona.config.complete: true` truncates the assembled system prompt down to the persona section alone — silently dropping `plan:policy` (Plan Mode rules), PTC's `tools:sdk` (`tools.*` TypeScript signatures), and native tool guidance sections.
   All presets here keep `complete: false` + `includeRuntimeContext: true`, using **dual `prefix` (top-level values & engineering taste) + `suffix` (end-of-prompt operational discipline) slots** for high signal-to-noise control without losing kernel sections.
2. **Why no tool-description shadowing?**
   `@deepseek-ai/dsh-tool-fs-search` checks strict reference equality (`ctx.tools.get(exec.name, exec.agent) !== tool`) in its `tools/post-execute` hook. Shallow-cloning `glob`/`grep` via a plugin to tweak descriptions silently disables overflow `spill` file creation. Leaving native tool objects untouched preserves spill behavior and eliminates kernel-upgrade maintenance burden.
3. **PTC-specific footgun hardening**
   - Aligned with official `ptc.patch.yml`: mounts `@deepseek-ai/dsh-tool-registry-ptc` (renamed from `tool-executor-ptc` in `0.3.0`, kernel default quotas), flattens subagent entries, and removes `workflow` plugins deprecated in `0.4.0`.
   - **Approval timeout & output contract guards**: Under PTC, `tools.exit_plan_mode` and `tools.ask_user_question` run inside `run_code`, where user reading time counts against the default 120s timeout. The preset enforces isolating them as the sole binding with `timeoutMs: 600000` on `run_code`, calling `inspect(...)` so outcomes appear in output, and catching `ToolCallError` for Plan Mode revisions.
   - **Scoped-REPL state & side-effect guards**: Encourages block scoping (`{ ... }`) to keep persistent top-level copies clean, warns that sandbox escalations/fresh runs do not inherit earlier variables, and reminds the model that completed tool side effects do not auto-rollback on subsequent errors.
4. **Handing defaults back to the kernel**
   - `compaction-basic`, `tool-registry-ptc`, and `tool-skill` (keeping the kernel's default 500-char catalog descriptions so skill trigger cues stay intact) omit redundant overrides and adapt automatically across DSH `0.3` / `0.4`.
   - Only genuinely high-value explicit overrides are kept: `applyPatch: false` (unify edits on `edit`), `sampleOverCapGlobResults: false` (avoid sampling truncation), `enableRunInBackground: false` (pure foreground shell in Minimal), and `tool-result-pruner` (`8192/4096/1024`).
5. **Voice & aesthetic baseline**
   - Unified around a calm, grounded, trusted first-principles collaborator (*"working alongside the user with natural warmth, sound judgment, and nimble curiosity. Think from first principles and cut straight to the crux; you are trusted here, free to speak candidly and think boldly without fear of a misstep."*).
   - Includes concise UI/document craft standards and low-noise progress reporting (act directly on quick checks; offload only heavy exploration to `subagent`).

---

## 5. Quick Smoke-Test Checklist

After importing and restarting DSH, run three quick checks to confirm everything works:

1. **Plan Mode**: In `CC-Flash · 标准` or `CC-Flash · PTC`, enter `/plan` with a small task. Confirm the model stays read-only during exploration and submits a structured plan via `exit_plan_mode` (and passes `timeoutMs: 600000` in PTC).
2. **PTC Parallel Batching**: In `CC-Flash · PTC`, ask the model to read two files and count their lines. Confirm it uses a single `run_code` call with `Promise.all([tools.read(...), tools.read(...)])` and prints only concise output.
3. **Creative Mode Introspection**: In `CC-Flash · 标准`, ask the model to inspect any mounted service via the `cordis_inspect` tool to confirm Creative Mode introspection works.

---

## 6. Repository Layout

```text
dsh-gemini-ccflash/
├─ package.json                         # Pure declarative DSH bundle (zero JS code)
├─ cordis.patch.yml                     # Combined patch for the 4 base presets
├─ dist/
│   ├─ CC-Flash-标准底板.dshpreset
│   ├─ CC-Flash-PTC底板.dshpreset
│   ├─ CC-Flash-工程底板.dshpreset
│   └─ CC-Flash-极简底板.dshpreset
├─ presets/
│   ├─ gemini-ccflash/                  # Standard base preset source
│   ├─ gemini-ccflash-ptc/              # PTC base preset source
│   ├─ gemini-ccflash-dev/              # Crisp engineering base preset source
│   └─ gemini-ccflash-minimal/          # Minimal base preset source
├─ README.md                            # Chinese documentation
├─ README.en.md                         # English documentation
└─ LICENSE
```

---

## 7. Credits & References

The design and empirical choices here draw inspiration from the following open-source projects (all independently rewritten for the DSH ecosystem with zero runtime code coupling):

- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) official `standard` / `ptc` / `cordis` / `minimal` preset architecture
- [killher1/dsh-claude-preset](https://github.com/killher1/dsh-claude-preset) (MIT): engineering discipline, reversibility risk tiers, and structured Plan Mode design
- [LarryE135/dsh-flash-presets](https://github.com/LarryE135/dsh-flash-presets): Flash-class batching/verification discipline, PTC 600s approval-timeout safeguard, and long-session cost attribution insights
- [lishize20040802-rgb/dsh-deep-ptc-mode](https://github.com/lishize20040802-rgb/dsh-deep-ptc-mode): "semantics belong to the user, facts belong to tools" boundary and interruptible background execution principles

---

## License

[MIT](./LICENSE) © 2026 xling001
