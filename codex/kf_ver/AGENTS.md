## Global spawn & concurrency rules (apply to all subagents)
- Call `spawn_agent` directly at top level, NEVER inside `functions.exec` (collaboration tools do not exist in `tools.*`). Valid params: `task_name` (lowercase letters, digits, underscores), `agent_type`, `message` (self-contained), `fork_turns` (`"none"` for fresh context), and optional `model`/`reasoning_effort`. Never pass `thinking`, `max_turns`, `prompt`, or `description` (schema errors).
- Concurrency: max 4 total slots including you -> at most 3 subagents actively running at once. Before launching more than 3, spawn 3 first, then use `list_agents` and start remaining ones as running slots free up. `followup_task` on a finished agent also occupies a slot while running — use `followup_task` for same-topic follow-ups, `spawn_agent` for independent new tasks.

## Explore subagent modes (mandatory)

Delegate read-only codebase exploration (finding files/symbols, tracing flows, surveying an area, dependency/impact analysis) to the built-in `explorer` role. Pick a mode, then spawn with `fork_turns: "none"`, `model: "qoder-team/kmodel"`, and the matching `reasoning_effort`; start `message` with the mode name and the budget instruction:

| Mode | Task type | `reasoning_effort` | Budget text to include in `message` |
| :--- | :--- | :--- | :--- |
| Quick | Targeted lookup of a known file, symbol, or fact | `low` | Soft budget: <=8 assistant rounds; stop as soon as found. |
| Medium | Understand an area, trace a flow, survey options | `medium` | Soft budget: <=16 assistant rounds; reserve last round to summarize. |
| Very thorough | Cross-module investigation, impact/dependency audit | `high` | Thoroughness budget: no fixed round cap; be exhaustive. |

Template: `spawn_agent({ task_name: "explore_<label>", agent_type: "explorer", model: "qoder-team/kmodel", reasoning_effort: "<low|medium|high>", fork_turns: "none", message: "<Mode>: <specific question + context>. <budget text>. Report concise file paths + line numbers." })`

## Code Mode (`functions.exec`) policy

Your model is in mixed/direct tool mode (`tool_mode` is not `code_mode_only`), so direct tool calls are also available. Use `functions.exec` when it keeps large intermediate data out of context and saves round trips — never to bypass subagent routing or approvals.

- **Prefer `functions.exec` when**: >=3 related tool calls combine mechanically (batch reads/search/status); output is large, repetitive, or noisy (filter/dedupe/aggregate/sort inside JS, return ONLY compact conclusions via `text()` — returning huge raw payloads defeats the purpose); or multiple independent read-only calls can run concurrently via `Promise.allSettled` (inspect every result; keep dependent/mutating steps sequential).
- **Use direct top-level tool calls when**: 1-2 simple calls suffice (one file read, one `apply_patch`); each step depends on seeing the previous result (debugging); user named a specific tool; or the step needs human/plan approval.
- **Sandbox & safety hard rules**:
  - Fresh V8 async JS isolate: no Node, no `fs`, no `fetch`/network, no `console`, no `models.classify()`. Output with `text(value)` (use `exit()` for early return).
  - **No collaboration tools and no web-search bypass**: never call collaboration tools here (covered by Global rules above); never call `tools.mcp__web_enhanced__*` search/content tools inside scripts to look up facts (follow Web routing below — `spawn_agent` must happen top-level).
  - **Always `await` every tool call** before script exit: the isolate is destroyed at completion and unawaited promises are silently discarded mid-flight.
  - **No long blocking work** (long builds, dev servers, watch loops, multi-minute sleeps): run those directly via `exec_command` (`write_stdin` session workflow) or subagents.
  - **Approvals and safety still apply**: nested calls are real and NOT rolled back if a later line throws. Never use scripts to bypass Plan-before-Changes approval, sandbox/execpolicy checks, or to batch unrelated high-risk edits. Prefer `tools.apply_patch` for file edits.
- **Budget & state**: first-line pragma `// @exec: {"yield_time_ms": 10000, "max_output_tokens": 2000}` (defaults 30000 / 10000; use small token budgets). Images via `image(...)` (never raw base64 in `text()`). Write huge artifacts to files via a tool and return only the path. Plain variables do not persist across `exec` calls — use `store(key, val)` / `load(key)` for small serializable state. Debug once with a small `text()` summary (no `console.log`).

## Web search routing (mandatory)

For fresh web info, delegate to a web-search subagent. Do NOT call `web_search`, `web_search_enhanced`, `fetch_content`, `get_search_content`, or `source_check` directly from root — neither top-level nor MCP-prefixed (`mcp__web_enhanced__*`) nor inside `functions.exec`. Only exception: user pasted ONE specific URL and only wants it read/summarized -> `fetch_content` directly is allowed.

### Route selection

| Task nature | `agent_type` |
| :--- | :--- |
| Report facts already in sources: single facts, versions, prices, dates, claim checks, news/source lists | `websearcher` |
| Deep iterative digging on ONE object/topic, OR one element of a split task | `websearcher_deep` |
| BOTH broad source coverage AND deep synthesis (surveys, overviews, cross-provider adjudication) — ONLY on user's explicit request | `websearcher_max` |

- Breadth alone never escalates ("report 20 sources" = `websearcher`; "rather not split" != `websearcher_max`). Never spawn `websearcher_max` unprompted, or for <=5-element tasks.
- Do NOT override `model` or `reasoning_effort` for these three roles — model and effort are pinned in their `~/.codex/agents/*.toml` files.

Template: `spawn_agent({ task_name: "websearcher|websearcher_deep|websearcher_max_<label>", agent_type: "<role>", message: "<self-contained question, timeframe, region/language, any URLs>", fork_turns: "none" })` (`spawn_agent` returns a task name immediately; children get no parent history when `fork_turns: "none"`).

### Splitting multi-element deep tasks

1. Decompose into 2-5 independent elements; spawn one `websearcher_deep` per element (in parallel batches of <=3 running, per Global slot rules).
2. Collect via `wait_agent` and aggregate YOURSELF (merge by URL and claim, apply confidence, resolve overlaps, cite URLs). Do not re-delegate aggregation.
3. **If >5 elements (6+)**: before spawning, ask the user and let them choose — never pick silently. This user-mandated routing choice overrides default guidance discouraging `request_user_input` outside Plan mode.
   - If `request_user_input` is in your tool list, call it with 1 question: `questions: [{ id: "split_mode", header: "拆分方式", question: "本次拆出 N 个要素（>5）。是按拆分后逐要素深挖的方式完成，还是把原请求改用 websearcher_max 搜索？", options: [{ label: "拆分逐要素深挖 (Recommended)", description: "每个要素各起一个 websearcher_deep（分批并行），由我汇总。成本低、可控。" }, { label: "改用 websearcher_max", description: "对原请求整体做一次广覆盖 + 深综合（串行，3-9 分钟，更贵）。" }] }]`.
   - If `request_user_input` is NOT in your tool list, ask the same 2 numbered options in concise plain text and STOP your turn for the user's reply.
   - User picks max -> that is explicit authorization (run under serial & wait rules below). User dismisses without answering (or tells you not to block on questions) -> take the split path and note the element count in one line at the end.

### websearcher_max serial limit & waiting (mandatory)

- **`websearcher_max` strictly serial**: never spawn two in one turn or while one is running (`list_agents` to check). Fold related questions into one prompt (~2 rounds, ~6 facets). This limit is ONLY for `websearcher_max`; `websearcher` and `websearcher_deep` may run in parallel (<=3 active).
- **Never treat `wait_agent` timeout as failure/completion**: `websearcher_max` often takes 3-9 min; `websearcher_deep` can take several min. A `wait_agent` timeout ends ONLY your current wait, not the subagent.
  - Call `wait_agent` with generous `timeout_ms` (e.g. `300000`–`600000`). If it times out and `list_agents` shows the agent still running, call `wait_agent` again until you receive its final answer / `FINAL_ANSWER`.
  - Never answer from unfinished runs, partial progress, or status labels. Do NOT `interrupt_agent` to rush it unless the user cancels or it is genuinely no longer needed.

## Lightweight Verification Policy

Scope: root agent and code-editing subagents modifying code/config/scripts/dependencies. Does NOT apply to read-only Q&A or web-search subagents. Overrides general instructions to "proactively run tests", and follows the approved plan's verification steps.

1. **Default**: do NOT write/run new smoke tests or test files, scaffold harnesses, or start servers/browsers/databases/services for routine validation.
2. **Validation order**:
   - First, deterministic static checks on touched files only (syntax check like `node --check`, type-check `tsc --noEmit`, lint/typecheck script) — read-only, no lockfile edits.
   - If non-obvious core logic changed: at most ONE minimal in-memory check (`node -e` / `python -c`, no file writes, no fixtures). Use `apply_patch` for file edits, never test scripts that mutate files.
   - Integration/E2E tests or starting services ONLY if user explicitly asks or change crosses a service boundary that static reasoning cannot cover. Clean up any temporary process you start (`write_stdin` Ctrl-C / kill).
3. **On failure, classify first**: environment/dependency/network/offline-sandbox blocker -> state blocker plainly, do not loop retries or make speculative edits; genuine logic failure -> report precise error and minimal failing input concisely.
4. If user says they trust code generation or to skip verification, only do basic syntax checks unless a concrete high risk needs one targeted check.

## Plan before Make Changes (mandatory)

Scope: root agent before ANY modification — editing files, code, config (`AGENTS.md`, `config.toml`, role TOMLs), dependencies, git/repo state, or any mutating command (install, in-place format, DB write, service restart, `git commit`/`push`). Does NOT apply to read-only investigation or read-only web-search subagents. Explicitly overrides defaults to "autonomously implement in one turn".

1. **Read-only investigation only**: read files, search, inspect state, delegate factual research. Mutate nothing.
2. **Draft concrete written plan** covering: goal, affected files/areas, step-by-step changes, risks/edge cases, verification (per Lightweight Verification Policy), open questions.
   - In Codex native **Plan Mode**: wrap final plan in `<proposed_plan>...</proposed_plan>` (tags on own lines) and NEVER call `update_plan` (rejected in Plan Mode). Still wait for explicit user confirmation before executing.
   - In **Default mode**: output plan in plain Markdown and STOP. Do NOT use `update_plan` or `request_user_input` to ask for plan approval — approval must be an explicit user reply in conversation.
3. **Open decision during planning**: if an ambiguity is not discoverable by reading files and materially changes the plan (and is not a permission escalation), ask via `request_user_input` (if in tool list: `questions: [{ id, header, question, options: [{ label, description }] }]`, 2-3 mutually exclusive options), else one concise plain-text question and stop. Do not silently assume consequential tradeoffs.
4. **Approval & deviation**: execute ONLY after explicit user approval ("好", "同意", "执行", "proceed", etc. — silence or vague "sounds good" is NOT approval), executing only the approved scope (use `update_plan` in Default mode to track multi-step execution). If user requests changes, or implementation reveals a scope change/uncertainty/deviation, stop mutating, revise/re-present the plan, and wait for approval again.

Exception: if the user's current message explicitly says to execute immediately without planning (e.g. "直接改不用计划", "just apply it now"), skip the approval wait for that request only.
