---
type: FileRead
title: Project-context discovery logic in prompt_builder.py
description: Read lines 2380-2448: priority-ordered context file loading for the system prompt
resource: agentmemory://observation/obs_mtk2iucs_d915aace599b
tags: ["system prompt construction", "project context file discovery", "context window scaling / dynamic char cap", "AGENTS.md / CLAUDE.md / .cursorrules precedence", "install-tree fallback guard", "SOUL.md identity slot", "fileread"]
timestamp: 2026-09-02T12:24:19.750979+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 7
confidence: 1
---
# Summary

This read reveals the project-context loading function in the Hermes agent's prompt builder, which resolves a single winning context file type by priority and optionally appends SOUL.md. It includes an install-tree fallback guard addressing issue #64590 so that a fallback cwd inside the Hermes source tree does not inject contributor AGENTS.md into the system prompt, while explicit cwd configuration and CLI surfaces bypass the guard.

## Facts
- Priority (first match wins, only ONE project context type loaded): 1) .hermes.md / HERMES.md (walk to git root), 2) AGENTS.md / agents.md (merged chain: git root to cwd), 3) CLAUDE.md / claude.md (cwd only), 4) .cursorrules / .cursor/rules/*.mdc (cwd only)
- SOUL.md from HERMES_HOME is independent and always included when present, unless skip_soul=True (it was already loaded via load_soul_md() for the identity slot)
- Each context source is capped before injection; cap defaults to model's context window scaled via _dynamic_context_file_max_chars when context_length is provided, otherwise 20,000 chars; explicit context_file_max_chars in config.yaml always wins
- If cwd is None it falls back to os.getcwd() and sets cwd_is_fallback=True
- Safeguard: when cwd_is_fallback and not allow_install_tree_fallback and agent.runtime_cwd._is_install_tree(cwd_path) is true, project-context discovery is skipped with a warning telling the user to set terminal.cwd to their project directory
- The guard prevents a self-spawning backend (desktop app default) from loading Hermes's own contributor AGENTS.md as authoritative project context (issue #64590)
- Explicitly configured cwd is honored verbatim; CLI-style surfaces pass allow_install_tree_fallback=True since their launch dir is the user's shell cwd (developing Hermes in-tree)
- Loader functions used: _load_hermes_md, _load_agents_md, _load_claude_md, _load_cursorrules, load_soul_md(context_length, home_override=home_override)
- Returns empty string if no sections; otherwise prefixes with "# Project Context\n\nThe following project context files have been loaded and should be followed:\n\n" joined by newlines
- File is 2448 lines, 121104 bytes, not truncated

## Concepts
- system prompt construction
- project context file discovery
- context window scaling / dynamic char cap
- AGENTS.md / CLAUDE.md / .cursorrules precedence
- install-tree fallback guard
- SOUL.md identity slot

## Files
- `/Users/davec/.hermes/hermes-agent/agent/prompt_builder.py`
- `/Users/davec/.hermes/hermes-agent/agent/runtime_cwd.py`

_Importance: 7 · Confidence: 1_
