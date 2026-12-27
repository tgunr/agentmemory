---
type: FileRead
title: Read Hermes config audit SKILL.md lines 155-179
description: Skill guidance on safe quick_commands YAML edits and Python interpreter pinning
resource: agentmemory://observation/obs_muur0xda_2a7c6159a296
tags: ["YAML editing safety", "quick_commands configuration", "Python interpreter pinning", "PyYAML import issues", "Hermes CLI config edit", "dry-run diff backup workflow", "fileread"]
timestamp: 2026-10-05T04:27:38.348955+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 7
confidence: 1
---
# Summary

Reading the Hermes config audit skill revealed operational rules for safely editing quick_commands YAML and avoiding Python interpreter ambiguity. These details matter because misconfigured commands can silently fail or pick the wrong interpreter, so the guidance on dry-run diffs, backups, and explicit argv[0] pinning is critical for reliable config changes.

## Facts
- File: /Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/SKILL.md, lines 155-179 of 198 (file size 18212 bytes, truncated at offset 155).
- To edit quick_commands in config.yaml, scope the edit: find the `^quick_commands:` line, take lines until the first non-blank line indented less than 2 spaces, and insert only among entries inside that span.
- Editing procedure: (a) dry-run on `cp config.yaml /tmp/x.yaml`, (b) `diff` dry-run vs original to confirm exactly one hunk, (c) keep a timestamped backup so `cp` restores instantly.
- Never leave a `quick_commands.*.command` on bare `python3`; PATH resolves to three interpreters: login zsh → `/usr/bin/python3` 3.9.6, login bash → pyenv 3.13.2, desktop/gateway → Hermes tools 3.14.7.
- Pin argv[0]: `/usr/bin/python3` for stdlib/system-PyYAML scripts; `~/.hermes/hermes-agent/.venv/bin/python3` for `optimize`/`apply`/`apply-show` (needs `yaml` + `hermes_cli`).
- Do not pin to `~/.hermes/tools/python-3.14.7+*` (date-stamped, no stable alias) or a pyenv shim. After a root pin, also pin every `profiles/*/config.yaml` since profiles are standalone copies.
- Use line-oriented replacement only; never `yaml.safe_dump`. Backups under `~/.hermes/backups/`.
- `import yaml` may fail under plain `python3` on PATH (Hermes managed interpreter and pyenv lack it), and a script that dies on import leaves `hermes config edit` looking like it succeeded but doing nothing.
- Run validation scripts with `~/.hermes/hermes-agent/.venv/bin/python3` (has yaml); `venv/` without the dot is the old path, live tree is `.venv/`.
- Guard `args_hint` quoting: `[count]` is a YAML flow sequence; write it as `'[count]'` when meant to be the literal string shown in help.
- Cross-references: model/auth review → `autonomous-ai-agents/hermes-agent`; AgentMemory memory-provider review → `agentmemory-hermes-integration`.

## Concepts
- YAML editing safety
- quick_commands configuration
- Python interpreter pinning
- PyYAML import issues
- Hermes CLI config edit
- dry-run diff backup workflow

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/SKILL.md`

_Importance: 7 · Confidence: 1_
