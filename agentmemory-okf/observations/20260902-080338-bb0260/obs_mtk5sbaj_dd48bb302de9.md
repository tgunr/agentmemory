---
type: CommandRun
title: Hermes chat CLI help options
description: Terminal command ran `hermes chat --help` and returned truncated CLI usage text.
resource: agentmemory://observation/obs_mtk5sbaj_dd48bb302de9
tags: ["Hermes Agent CLI", "CLI session management", "programmatic chat mode", "git worktree parallel agents", "reasoning effort levels", "filesystem checkpoints and rollback", "commandrun"]
timestamp: 2026-09-02T13:55:40.453966+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 2
confidence: 1
---
# Summary

The command inspected the `hermes chat` CLI help, revealing many session, model, toolset, checkpoint, and execution-budget options. This is useful for scripting non-interactive queries, resuming sessions, and running parallel isolated-worktree agents. The help text was truncated before the full remaining options were visible.

## Facts
- `hermes chat` starts an interactive chat session with Hermes Agent; usage includes `-q/--query` or `--query-file`, `--oneshot`, `-Q/--quiet`, `-m/--model`, `-t/--toolsets`, `--provider`, `-v/--verbose`, `--resume/-r`, `--continue/-c`, `--create-if-missing`, `--worktree/-w`, `--accept-hooks`, `--checkpoints`, `--max-turns`, `--run-budget`, `--yolo`, `--pass-session-id`, `--ignore-user-config`, `--ignore-rules`, `--safe-mode`, `--source`, `--tui`, `--cli`, and `--dev`.
- `-q/--query QUERY` seeds an interactive session on a real TTY as first turn; with `--oneshot` or `-Q`, or on non-TTY, it answers and exits. `--query-file PATH` reads the query from a file or stdin with `-`; content is not shell-interpreted, preserving quotes, `$(...)`, and backticks, and it is mutually exclusive with `-q`.
- `--oneshot` answers the query and exits (legacy single-query behavior) and is implied on non-TTY stdio and by `-Q/--quiet`; `-Q` suppresses banner, spinner, and tool previews and outputs only the final response and session info.
- `-m/--model MODEL` selects a model such as `anthropic/claude-sonnet-4`; `--provider PROVIDER` defaults to auto and can be built-in or a user-defined name from `providers:` in config.yaml. `--reasoning LEVEL` accepts none, minimal, low, medium, high, xhigh, max, or ultra and overrides agent.reasoning_effort for the run only.
- `-t/--toolsets TOOLSETS` enables comma-separated toolsets; `-s/--skills SKILLS` preloads one or more skills using repeat flags or comma separation; `--image IMAGE` attaches a local image to a single query.
- Session resume options: `--resume/-r SESSION_ID` resumes by session ID or `latest`; `--continue/-c [SESSION_NAME]` resumes by name or most recent; `--create-if-missing` creates a named session when continuing a missing name; `--no-restore-cwd` skips restoring a recorded working directory; `--in DIR` changes into DIR before start/resume and scopes `--resume latest` or `-c` lookups to that workspace.
- `--worktree/-w` runs in an isolated git worktree for parallel agents on the same repo; `--checkpoints` enables filesystem checkpoints before destructive file operations and `/rollback` restores them; `--accept-hooks` auto-approves unseen shell hooks declared in config.yaml without a TTY prompt, with equivalents `HERMES_ACCEPT_HOOKS` and `hooks_auto_accept`.
- `--max-turns N` limits tool-calling iterations per conversation turn, default 500 or agent.max_turns in config; `--run-budget SECONDS` sets an optional wall-clock budget per conversation run, with a one-time wrap-up notice at 80 percent elapsed (details truncated).
- The terminal output was truncated after the beginning of the `--run-budget` description, so any options or details appearing after that point were not shown.

## Concepts
- Hermes Agent CLI
- CLI session management
- programmatic chat mode
- git worktree parallel agents
- reasoning effort levels
- filesystem checkpoints and rollback

_Importance: 2 · Confidence: 1_
