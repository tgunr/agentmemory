---
type: Search
title: Grep prompt_builder.py for context-file discovery functions
description: Located AGENTS.md/HERMES.md discovery, git-root walk, and build_context_files_prompt in Hermes agent prompt builder
resource: agentmemory://observation/obs_mtk2ieo3_2ca238bbda05
tags: ["context file discovery", "AGENTS.md precedence chain", "AGENTS.override.md", "HERMES.md / .hermes.md", "git root detection", "prompt injection scanning", "prompt construction", "directory walk caching", "search"]
timestamp: 2026-09-02T12:23:59.423450+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 5
confidence: 1
---
# Summary

A grep over the Hermes agent's prompt_builder.py mapped how project context files are discovered and injected into the prompt. The file implements a two-tier precedence scheme: .hermes.md/HERMES.md discovered by walking up to the git root, then AGENTS.md resolved as a merged directory chain from git root down to cwd, with AGENTS.override.md taking precedence over AGENTS.md/agents.md. Related helpers handle git-root detection, context length limits, injection scanning, and skills-directory walking with caching.

## Facts
- File searched: ~/.hermes/hermes-agent/agent/prompt_builder.py
- Line 49: context file scanning detects prompt injection / promptware in AGENTS.md
- Line 75: context files (SOUL.md, AGENTS.md, ...) are not blocked wholesale; BOM handling noted
- Line 88: _find_git_root(start: Path) -> Optional[Path] finds git root
- Line 101: _HERMES_MD_NAMES = (".hermes.md", "HERMES.md")
- Line 105: discovers nearest .hermes.md or HERMES.md; line 111 stops walk at _find_git_root(cwd)
- Line 114: with no git root, only cwd itself is checked — parents are not walked
- Line 1429: _dynamic_context_file_max_chars(context_length: Optional[int]) -> int; line 1444: _get_context_file_max_chars(context_length=None) -> int
- Line 1500 comment: caching avoids full os.walk manifest rebuild; ~32 entries costs low single-digit MB worst case
- Line 1546: os.walk(skills_dir_str, followlinks=True) for skills scanning
- Line 2126: section header "Context files (SOUL.md, AGENTS.md, .cursorrules)"
- Line 2211: docstring ".hermes.md / HERMES.md — walk to git root"
- Line 2237: directories checked for AGENTS.md — git root first, cwd last; line 2248 uses _find_git_root(current)
- Line 2264: AGENTS.md merged directory chain from git root down to cwd; each dir contributes AGENTS.override.md / AGENTS.md / agents.md
- Line 2269: AGENTS.override.md wins over AGENTS.md so a developer can keep a local override
- Line 2281: precedence loop order ["AGENTS.override.md", "AGENTS.md", "agents.md"]
- Line 2315-2317: merged source label "AGENTS.md (directory chain)", read_path=str(cwd_resolved / "AGENTS.md")
- Line 2373: def build_context_files_prompt(...)
- Line 2383-2384: precedence — 1) .hermes.md / HERMES.md (walk to git root), 2) AGENTS.md / agents.md (merged git root → cwd chain)
- Line 2410: comment about contributor AGENTS.md as authoritative project context (issue #64590)

## Concepts
- context file discovery
- AGENTS.md precedence chain
- AGENTS.override.md
- HERMES.md / .hermes.md
- git root detection
- prompt injection scanning
- prompt construction
- directory walk caching
- context file precedence

## Files
- `~/.hermes/hermes-agent/agent/prompt_builder.py`

_Importance: 5 · Confidence: 1_
