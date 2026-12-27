---
name: init
description: Create an AGENTS.md contributor guide ("Repository Guidelines", 200-400 words) in the current working directory using the Codex-style /init workflow.
disable-model-invocation: true
---

# Init — generate `AGENTS.md` (Codex `/init` workflow, adapted for Pi)

Adapted from Codex CLI's built-in `/init` prompt and workflow. Like Codex, this is **prompt-driven, not script-driven**: you (the current model) explore the repository yourself with Pi's tools in this session, then author and write `AGENTS.md` under the current session's permissions and approval rules. Nothing pre-scans the repository for you.

Honor any user-provided focus, constraints, language, or explicit update/overwrite instructions passed after `/skill:init` — they take precedence over defaults below.

## Step 1 — Check target and existing file

Target path: `AGENTS.md` in the **current working directory** (`<cwd>/AGENTS.md`), not automatically the git root. Write elsewhere only if the user's arguments explicitly name another path. If `<cwd>` is a subdirectory of a git repository, mention that in the final report.

Check whether `<target>` exists before doing anything else (also note whether `<cwd>/AGENTS.override.md` or `<cwd>/CLAUDE.md` exists — both affect whether Pi will load the new `AGENTS.md`).

If `<target>` already exists:
- If the user's arguments already state what to do (e.g. "overwrite", "rewrite", "improve in place", or "skip if exists"), follow them without asking again.
- Otherwise call `ask_user_question` once with one question and three options:
  1. **Do not modify (exit)** — leave the existing file untouched.
  2. **Improve in place** — preserve verified, useful guidance and reconcile stale or missing sections.
  3. **Overwrite completely** — replace it with a fresh `AGENTS.md` from the template below.
- If the user dismisses (Esc) the question, treat it as **Do not modify (exit)**. If they enter a custom answer, honor its intent.

Completion criterion: you have a resolved action (`skip`, `improve`, or `overwrite`) before writing anything. If the action is `skip`, stop immediately, leave the file untouched, and report its path plus how the user can re-run with an explicit update or overwrite request (e.g. `/skill:init overwrite`). Do not continue to exploration for a skipped file.

## Step 2 — Explore the repository yourself

Explore with Pi's tools (`bash`, `read`, `grep`, `find`). When gathering many files or large outputs, batch read-only calls in `codemode` and return compact facts rather than raw file dumps, per session rules; small follow-up reads with direct tools are fine. Never rely on assumptions or generic boilerplate: every command, path, and convention you write must be backed by a file or git history you actually inspected. Prefer executable sources of truth (manifests, scripts, tool configs, CI workflows) over prose when they conflict.

Investigate enough to cover each applicable section (read actual files, not just filenames):
- **Project Structure & Module Organization**: top-level layout, where source code, tests, and assets live, package/workspace boundaries and real entrypoints (`package.json` workspaces, `Cargo.toml`, `pyproject.toml`, `go.mod`, etc.).
- **Build, Test, and Development Commands**: `package.json` scripts, `Makefile`/`justfile`/`Taskfile`, task runners, build/test/lint/format configs, CI workflows, pre-commit hooks. Note the package manager from lockfiles. Record exact commands and what each does; never guess script names that do not exist in config.
- **Coding Style & Naming Conventions**: `.editorconfig`, formatter and linter configs (Prettier, ESLint, Biome, Ruff, rustfmt, clippy, etc.), indentation rules, and naming patterns observed in a few representative source files. Check how tooling runs (scripts or configs).
- **Testing Guidelines**: test framework from dependencies/config, test file naming conventions and locations, commands for running all tests, a single test, and coverage (only those that actually exist), plus prerequisites for integration suites (services, env vars) if documented or configured.
- **Commit & Pull Request Guidelines**: run `git log -n 30 --pretty=format:'%s'` (plus body samples if useful) to identify actual commit message conventions (e.g. Conventional Commits, prefixes, scopes); read `CONTRIBUTING*`, `.github/pull_request_template.md`, and CI checks for PR expectations (descriptions, linked issues, screenshots, required checks). If there is no git repository or no commit history, omit or adapt this section rather than inventing conventions.
- **Context from other instruction files**: briefly check ancestor `AGENTS.md` files (Pi loads them alongside `<cwd>/AGENTS.md`) and other guidance in scope (`CLAUDE.md`, `.cursor/rules/`, `.cursorrules`, `.github/copilot-instructions.md`) so your document does not contradict them or needlessly repeat what a parent `AGENTS.md` already states. Preserve relevant constraints in section content.

Completion criterion: for every section you plan to include, you can point to concrete repository evidence for its claims, and you have a short list of verified facts and examples for each. If an important convention cannot be verified from the repository, leave it out rather than guessing.

## Step 3 — Compose the document

Follow Codex's template requirements:

- Title the document exactly `# Repository Guidelines`.
- Use Markdown headings (`#`, `##`, etc.) for structure.
- Keep the document concise: **200–400 words is optimal** (a soft target — quality over padding).
- Keep explanations short, direct, and specific to this repository.
- Provide concrete examples where helpful (real commands, directory paths, naming patterns).
- Maintain a professional, instructional tone.
- Default to English (matching the Codex template), unless the user's arguments request another language.

Use the outline below, adapting as needed — add sections if relevant, and omit those that do not apply to this project (never write empty placeholder sections):

### Project Structure & Module Organization
- Outline the project structure, including where the source code, tests, and assets are located.

### Build, Test, and Development Commands
- List key commands for building, testing, and running locally (e.g., `npm test`, `make build`).
- Briefly explain what each command does.

### Coding Style & Naming Conventions
- Specify indentation rules, language-specific style preferences, and naming patterns.
- Include any formatting or linting tools used.

### Testing Guidelines
- Identify testing frameworks and coverage requirements.
- State test naming conventions and how to run tests.

### Commit & Pull Request Guidelines
- Summarize commit message conventions found in the project's Git history.
- Outline pull request requirements (descriptions, linked issues, screenshots, etc.).

Optional sections, when relevant and grounded in evidence: **Security & Configuration Tips**, **Architecture Overview**, **Agent-Specific Instructions** (e.g., Pi-specific workflow notes not already covered above).

## Step 4 — Write and report (Pi rules)

Write `<target>` using Pi's `write` tool (create or overwrite), or `edit`/`write` when improving in place — never modify unrelated files. Writes run under Pi's normal tool permissions, permission-system rules, and hooks; Codex's sandbox/`approval_policy` flags do not apply.

Respect session-level plan and approval requirements: if active rules (such as a global `APPEND_SYSTEM.md` plan-before-changes policy) require a written plan and explicit approval before modifying files, first present the target path, the resolved action, and a concise plan of the sections/changes (or draft summary) and wait for explicit approval before calling `write` or `edit`. When no such rule applies, write directly after Step 3.

Completion criterion: `<target>` on disk matches the content you intended (or, for `skip`, remains untouched).

In your final message, report:
- Target path, action taken (created / improved in place / overwritten / left unchanged), and approximate word count (note if outside 200–400).
- How Pi loads it (facts verified against Pi's context-file loader):
  - New Pi sessions load it automatically; in the current session, run `/reload` to reload context files immediately.
  - Per directory, Pi loads **only the first match** of `AGENTS.override.md` → `AGENTS.md` → `AGENTS.MD` → `CLAUDE.md` → `CLAUDE.MD`. If `AGENTS.override.md` exists in `<cwd>`, it shadows the new `AGENTS.md` — explicitly warn the user. In `<cwd>`, `AGENTS.md` likewise shadows a sibling `CLAUDE.md`.
  - Pi loads context files from all ancestors between the filesystem root and `<cwd>` (plus `<agent-dir>`) and concatenates them, rather than replacing parent `AGENTS.md` files. There is no Codex-style `project_doc_max_bytes` truncation in Pi.
