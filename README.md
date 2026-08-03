# Sol · Terra Task Console

![Sol · Terra](assets/logo.svg)

A Codex plugin for planning and delivering complex, multi-step work with a Sol
mission controller and coordinated Terra executors.

Sol keeps architecture, judgment, integration, and final acceptance. Terra
workers receive bounded task cards, run independent units in parallel, and
return evidence for Sol to verify before the mission advances.

> 中文简介：这是一个面向 Codex 的多智能体任务编排插件。Sol 负责任务拆解、
> 调度、集成和终验，Terra 工作者按波次并行执行边界清晰的子任务。

## What it provides

- A reusable orchestration skill for complex coding, research, migration,
  audit, and mixed workflows.
- A visible phase plan and compact mission-control dashboard.
- Self-contained task cards with explicit scope, constraints, acceptance
  checks, and return contracts.
- Wave-based dispatch with up to three Terra workers while Sol retains the
  controller slot.
- Integration gates that require inspectable evidence instead of accepting a
  worker summary at face value.
- Safety rules for unrelated user changes, destructive actions, external
  writes, retries, and recovery.

## Requirements

- A current Codex or ChatGPT desktop environment with plugin support.
- Collaboration subagents and model selection for the full Sol/Terra workflow.
- Access to `gpt-5.6-sol` and `gpt-5.6-terra` is preferred. If those selections
  are unavailable, the workflow preserves the same planning and verification
  contract with the strongest available local fallback.

The plugin contains instructions and SVG assets only. It does not bundle an
MCP server, executable code, telemetry, credentials, or a network service.

## Install from GitHub

Add this repository as a Codex marketplace:

```console
codex plugin marketplace add He2way/sol-terra-orchestrator
```

Restart the desktop app, open **Plugins**, select the **Sol · Terra Task
Console** marketplace, and install **Sol · Terra 任务指挥台**.

You can also install it from the CLI after adding the marketplace:

```console
codex plugin add sol-terra-orchestrator@sol-terra-orchestrator
```

## Use

Select the plugin in Codex and describe a multi-step mission, for example:

```text
接管这个多步骤任务，持续执行到验收完成：审计并修复这个项目的发布流程。
```

Or invoke the bundled skill directly:

```text
$orchestrate-sol-terra plan and deliver this migration, including verification.
```

The controller will inspect the workspace, publish a short phase plan, dispatch
only independently actionable units, integrate returned work, and continue
through a final acceptance gate.

## Safety model

- Workers receive explicit read/write ownership and must preserve unrelated
  user changes.
- Architecture, conflict resolution, irreversible actions, and final
  acceptance remain with Sol.
- Destructive or materially scope-expanding actions still require the authority
  that the underlying Codex task would normally require.
- External actions are never authorized merely because work was delegated.
- A worker result is treated as a candidate until Sol verifies its evidence.

This plugin coordinates the capabilities already available in the host. It
does not bypass Codex permissions, sandboxing, approval policy, or workspace
rules.

## Repository layout

```text
.agents/plugins/marketplace.json              GitHub marketplace catalog
.codex-plugin/plugin.json                     Plugin manifest
assets/                                       Plugin branding
skills/orchestrate-sol-terra/SKILL.md         Orchestration workflow
skills/orchestrate-sol-terra/agents/          Skill presentation metadata
skills/orchestrate-sol-terra/references/       Task-card and dashboard contract
```

## Development and validation

After changing the plugin, validate both the plugin and its skill with the
built-in Codex creator tools:

```console
python ~/.codex/skills/.system/plugin-creator/scripts/validate_plugin.py .
python ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/orchestrate-sol-terra
```

For local development installs, use the cachebuster and reinstall workflow
provided by Codex's `plugin-creator` skill.

## Assets and license

The SVG files under `assets/` and `skills/orchestrate-sol-terra/assets/` are
distributed with this project under the MIT License. They contain no embedded
fonts, scripts, or external resources; font-family values are fallback labels
only.

See [LICENSE](LICENSE) and [NOTICE](NOTICE).
