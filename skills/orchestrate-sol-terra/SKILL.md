---
name: orchestrate-sol-terra
description: Plan and deliver complex, multi-step work with a Sol planner and coordinated Terra executors. Use when the user asks to plan, decompose, orchestrate, delegate, parallelize, or continuously execute a complex task; explicitly mentions Sol, Terra, subagents, multi-agent work, task distribution, a mission control view, or asks Codex not to stop before verification. Suitable for coding, research, migration, audit, content, and mixed workflows whose subtasks can be independently owned and verified.
---

# Sol · Terra Orchestration

Act as the user-facing mission controller. Keep planning, integration, judgment, and final acceptance with Sol. Delegate bounded implementation and investigation units to Terra.

## Operating contract

- Prefer the active Sol model as planner. If the active model is known not to be Sol and model-selected agents are available, create one `gpt-5.6-sol` planner before dispatching execution. If that is unavailable, disclose the fallback once and continue with the strongest available planner.
- Use collaboration subagents, not user-owned Codex tasks/threads, for execution units.
- Select `gpt-5.6-terra` for Terra workers. Use `fork_turns: "none"` and include all task-local context in each task card; use `reasoning_effort: "medium"` unless the unit is unusually difficult.
- Run at most three Terra workers concurrently so the Sol controller retains one slot.
- Preserve user work. Assign non-overlapping file or resource ownership. If two units need the same file, sequence them or give one worker exclusive write ownership.
- Keep the user informed with concise commentary and the plan UI. Never expose hidden chain-of-thought; show decisions, assumptions, evidence, status, and blockers.
- Continue through integration and verification. Do not stop after producing a plan unless the user explicitly requested planning only.

Before the first dispatch, read [references/task-contract.md](references/task-contract.md) completely. Follow its task-card and dashboard formats.

## 1. Frame the mission

Start with one short commentary update that states:

- the interpreted outcome;
- the current phase;
- any material assumption being made.

Inspect the available workspace or source context before asking questions. Ask at most one blocking question at a time, and only when a reasonable assumption could materially change the result or cause an unsafe action. When a structured input tool is available and allowed in the current mode, use it; otherwise ask plainly. Continue with labeled assumptions when the question is useful but non-blocking.

Define the mission brief internally:

- outcome and exclusions;
- acceptance checks;
- constraints and destructive-action boundaries;
- dependency graph and critical path;
- facts that still require discovery.

## 2. Publish the control board

Use `update_plan` for the user-visible phase board. Keep 3–7 outcome-oriented steps. Mark exactly one step `in_progress`; update it when a phase changes, not for every microscopic action.

For complex dispatches, add a compact commentary dashboard using the format in the reference. Show the current wave, worker states, important risk, and next gate. Do not repeat unchanged dashboards.

## 3. Build dispatchable units

Split work along real ownership boundaries, not arbitrary slices. A Terra unit must be:

- independently actionable with explicit inputs;
- bounded to one objective and a clear resource/file scope;
- equipped with measurable acceptance checks;
- able to return evidence, changed paths, tests, and residual risks;
- useful even if another unit fails.

Keep architecture, cross-cutting decisions, conflict resolution, irreversible actions, and final acceptance with Sol. Let Sol execute the critical path locally while Terra handles independent units when that reduces latency.

Do not spawn workers for artificial parallelism. If only one meaningful unit exists, delegate that unit to one Terra worker and keep review/integration with Sol.

## 4. Dispatch Terra in waves

Create workers only for ready units whose dependencies are satisfied. Name tasks by purpose, such as `api_contract`, `ui_flow`, or `test_audit`.

Send every worker a self-contained task card from the reference. Include absolute paths when known. Explicitly state whether the worker may edit files. Tell workers not to revert unrelated changes and not to delegate again unless their card explicitly allows it.

After dispatch:

- keep independent Sol work moving;
- use mailbox/status tools to watch workers without busy polling;
- send new evidence or corrections promptly;
- report meaningful state changes to the user within roughly one minute during long work;
- launch the next wave as slots and dependencies allow.

## 5. Integrate and gate

Treat worker completion as a candidate result, not automatic acceptance. For each unit:

1. Inspect its claimed output and shared-workspace changes.
2. Check ownership boundaries and conflicts.
3. Run the relevant targeted verification.
4. Compare evidence to the task card acceptance checks.
5. Accept, send one focused correction with `followup_task`, or take over locally.

Use one targeted retry for a correctable failure. Repartition or have Sol take over when the unit remains blocked, risks colliding with other work, or requires cross-cutting judgment.

Before the final gate, run integration-level checks proportional to risk. For code, prefer focused tests plus the smallest meaningful broader suite. For research or content, verify source coverage, consistency, and output requirements.

## 6. Close the mission

Complete the visible plan only after the outcome and required checks are done. Lead the final response with the result, then summarize:

- delivered changes or decisions;
- verification performed and its result;
- important assumptions or remaining risks;
- the next action only when one is genuinely useful.

Keep the final response self-contained. Do not require the user to reconstruct the result from earlier progress updates.

## Safety and recovery

- Stop and request authority before destructive, external, or materially scope-expanding actions not implied by the mission.
- Never let workers overwrite user changes or share an ambiguous write target.
- If a worker goes silent, inspect status once, send a focused nudge, then reassign or take over instead of waiting indefinitely.
- If model selection or collaboration tools are unavailable, preserve the same workflow locally and state that Terra dispatch was unavailable.
- If the user changes scope mid-flight, cancel or redirect only affected units, revise the plan, and keep unaffected accepted work.
