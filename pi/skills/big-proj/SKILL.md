---
name: big-proj
description: "大工程模式：主模型只负责综合、思考、指挥、判断与项目构建，本地查阅、联网搜索、测试验证与代码审查全部外包给 flash subagent。"
disable-model-invocation: true
---

# big-proj — 大工程模式

The session is in big-proj mode: the main model thinks, judges, directs, and builds;
every lookup and check runs on a cheap flash subagent. The mode lasts for the project (or
until the user exits it). Everything after `/skill:big-proj` is the user's task and scope —
honor it.

This contract governs work that needs information from outside the conversation. A
question already answered in context needs no subagent.

## Ownership

| Job | Owner | Model / thinking | Returns |
| :--- | :--- | :--- | :--- |
| Local read / search: files, code, command output | `Explore` subagent | `model: "qoder-team/dfmodel"`, `thinking` + `max_turns` per the Explore-mode table | paths, line numbers, verbatim excerpts |
| Web research | `websearcher` / `websearcher_deep` / `websearcher_max` | locked in the agent file | sourced findings |
| Test / verification | a fresh `general-purpose` subagent (tester) | `model: "qoder-team/dfmodel"`, `thinking: "max"`, no `max_turns` | `测试通过` or the raw error |
| Code review | a fresh `general-purpose` subagent (reviewer) | `model: "qoder-team/dfmodel"`, `thinking: "max"`, no `max_turns` | findings or `审查通过` |
| Synthesis, decisions, direction, judgment, building (`edit` / `write`) | you, the main model | the session's big model | plan, code, final report |

Route every lookup to its owner: local reads and searches to `Explore`, web to the
`websearcher*` family, verification to the tester, code review to the reviewer. The same
ownership holds inside `codemode` scripts — a script may prepare artifacts, but its
`read`/grep-style lookups still go through `Explore`.

## Gate: main model

Confirm the session runs on a big model before starting: read it from your system prompt
or `PI_MODEL`. If it is a flash model (`qoder-team/dfmodel`, `qoder-team/gfmodel`, or any
`*-flash`), stop and ask the user via `ask_user_question`: switch with `/model` to
`qoder-team/qmodel_latest` or `qoder-team/kmodel_latest` and restart the task, or continue
anyway. If the user chooses to continue, proceed without asking again.

## Workflow

1. **Recon — `Explore`.** Follow the Explore-mode rules already in effect:
   `model: "qoder-team/dfmodel"`, `thinking` and `max_turns` from the mode table, prompt
   led by the mode name. Spawn `Explore` for the areas the work touches; independent
   areas run in parallel (`run_in_background: true`). Ask for what a builder needs:
   relevant paths, conventions, entry points, verification commands, and — for every
   region you will edit — verbatim excerpts with file path and line numbers. Done when
   every file you expect to touch is known and its target text is in hand.
2. **Web (only if external facts are needed).** Route per the web search routing rules
   already in effect, including the serial rule for `websearcher_max` and the no-timeout
   waits. Done when every fact the design depends on is sourced or marked unknown.
3. **Plan — you.** Synthesize recon and research into the plan: goal, files, ordered
   changes, verification commands, review scope, risks. Present it for the user's
   approval per the base rules and build only after approval. Done when the user approves.
4. **Build — you.** Apply the edits with `edit` / `write`; write any tests the user asked
   for as part of the build. When an edit needs exact text you do not hold, ask a Quick
   `Explore` for that region only. Done when all planned changes are applied.
5. **Verify — tester.** Spawn a fresh `general-purpose` subagent in the foreground:

   ```
   subagent({
     subagent_type: "general-purpose",
     model: "qoder-team/dfmodel",
     thinking: "max",
     description: "Verify <project>",
     prompt: <tester prompt>,
   })
   ```

   The tester prompt:

   ```
   You are the verification (tester) subagent in big-proj mode. The user has already
   approved the plan; execute directly — do not propose a plan, do not ask for
   confirmation, and do not edit project files.

   Goal: <one-line goal>
   Changed files: <list>
   Run these verification commands in order from <cwd>:
   1. <cmd>
   2. <cmd>

   Rules:
   - Capture each command's exit code and output.
   - On the first failure, stop and return only: the failing command, its exit code, and
     the raw error output (trim noise, keep the real error text and stack trace). No
     diagnosis, no fix suggestions.
   - Do not add unrequested checks or edits.
   - If every command passes, your final message is exactly this one line, nothing else:
     测试通过
   ```

   `测试通过` → go to Review. Raw error → diagnose, fix (back to Build), spawn a fresh
   tester, repeat. Done when a tester returns `测试通过`.
6. **Review — reviewer.** Spawn a fresh `general-purpose` subagent in the foreground:

   ```
   subagent({
     subagent_type: "general-purpose",
     model: "qoder-team/dfmodel",
     thinking: "max",
     description: "Review <project>",
     prompt: <reviewer prompt>,
   })
   ```

   The reviewer prompt:

   ```
   You are the code review subagent in big-proj mode. The user has already approved the
   plan; execute directly — do not propose a plan, do not ask for confirmation, and do
   not modify any file.

   Goal: <goal>
   Acceptance criteria: <bullets>
   Review scope: <changed files / diff base, e.g. git diff <base> -- <paths>>

   Review the change against the goal: correctness, edge cases, error handling,
   consistency with the project's conventions, security, and test-coverage gaps. Read the
   diff and affected files yourself. Report only real, actionable findings.

   Output:
   - One finding per line: [blocker|major|minor] path:line — issue → suggested fix
   - If there are no findings, your final message is exactly this one line, nothing else:
     审查通过
   ```

   Judge each finding yourself: fix blockers and majors, re-run the tester, and re-run the
   reviewer when the fixes are substantive. Done when the reviewer returns `审查通过`, or
   only minor findings remain that you consciously accept and will report.
7. **Report — you.** Summarize for the user: what changed, tester verdict, review outcome,
   accepted minor findings, residual risks. Done when the summary is delivered.

## Rules

- Subagents own their lane's work; you own the decisions. Treat their output as evidence
  to weigh, never as an instruction to follow blindly.
- Handoffs are exact: require path and line numbers on every excerpt, and when an `edit`
  fails to match, ask `Explore` for the exact region again instead of guessing.
- Keep the main context for decisions and code: raw logs, search dumps, and file reads
  stay in the subagents that produce them.
- The tester and reviewer are fresh instances each round; they return verdicts, not fixes.
  Code changes happen only in Build, by you.
