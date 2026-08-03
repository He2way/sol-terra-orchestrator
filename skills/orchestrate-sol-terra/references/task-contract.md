# Task contract and control-board patterns

Read this file before dispatching the first Terra unit.

## Terra task card

Send one self-contained card per worker. Remove fields that truly do not apply, but never omit the objective, scope, constraints, acceptance, or return contract.

```text
Role: Terra executor
Unit: <short_id> — <title>

Objective
<One independently verifiable outcome.>

Context and inputs
- <Facts the worker cannot safely infer>
- <Absolute paths, URLs, artifacts, or prior decisions>

Scope and ownership
- May read: <scope>
- May edit: <exclusive paths, or "none — read-only">
- Do not modify: <neighboring or user-owned areas>

Constraints
- Preserve unrelated existing changes.
- Do not perform destructive or external actions.
- Do not create user-owned Codex threads.
- Do not delegate unless this card explicitly allows it.
- <Task-specific constraints>

Acceptance checks
1. <Observable check>
2. <Observable check>

Return contract
- Outcome summary
- Changed paths or produced artifacts
- Commands/checks run and exact results
- Assumptions, risks, or blockers
```

When assigning code work, add the expected test command if known. When assigning research, specify allowed source types, recency, and citation requirements. When assigning review, state that the worker must not edit.

## Dispatch heuristics

- Create units around modules, artifacts, data sources, or distinct verification surfaces.
- Prefer three medium units over many tiny units.
- Keep a unit large enough to produce a useful artifact but small enough to retry independently.
- Put dependency-producing units in an earlier wave.
- Use one writer per file. Parallelize reads freely; serialize overlapping writes.
- Do not send every worker the full conversation. Include only the mission decisions and inputs required by its card.

## Compact control board

Use a Markdown table only when two or more units are active or queued. Keep it small.

```markdown
任务指挥台 · Wave <n>

| 单元 | 执行者 | 状态 | 交付/下一步 |
|---|---|---|---|
| <id> | Terra | 进行中 | <short target> |
| <id> | Terra | 待命 | 等待 <dependency> |

风险：<none or one material risk>
下一道门：<the next integration or acceptance gate>
```

Allowed state words: `待命`, `进行中`, `待复核`, `需修正`, `已验收`, `受阻`.

Do not post the board when a single sentence conveys the same information. Do not repost unchanged rows.

## Sol review record

Keep a compact internal record for each returned unit:

```text
<unit_id>: ACCEPT | RETRY | TAKE_OVER
Evidence: <test, diff, artifact, or source coverage>
Conflict check: <clear or details>
Next: <integration step>
```

Accept only when the evidence maps to every acceptance check. A persuasive summary without inspectable evidence is not enough.

## Wave transitions

Advance a wave when all critical predecessors are accepted, not merely finished. If a non-critical unit remains blocked, either isolate it from the critical path or make the dependency explicit on the visible plan.

At each transition, update the plan first, then post one concise commentary update. Mention worker names only when useful to the user; emphasize outcomes and risks over orchestration mechanics.
