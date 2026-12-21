---
type: FileRead
title: Read coding_context.py: workspace coding-posture resolver
description: /Users/davec/.hermes/hermes-agent/agent/coding_context.py
resource: agentmemory://observation/obs_mto5q9im_8ab7571b148b
tags: ["coding posture detection", "ContextProfile", "RuntimeMode", "workspace snapshot immutability", "edit format guidance per model family", "fileread"]
timestamp: 2026-09-05T09:05:09.545963+00:00
source: agentmemory
session_id: 20260905_040150_d90bfb
importance: 5
confidence: 1
---
# Summary

Read the coding context awareness module that determines whether Hermes adopts a coding posture in a workspace. It scans for project markers, code extensions, and lockfiles to detect code workspaces, then resolves an immutable coding mode once per session. The toolset only narrows under explicit focus mode, never stripping user-enabled tools.

## Facts
- Module decides "are we coding?" via a frozen RuntimeMode built from a ContextProfile (pure data)
- Coding modes: auto (default, prompt-only), focus, on, off; resolved once, immutable, workspace snapshot never re-probed per turn
- CODING_TOOLSET = "coding"; INTERACTIVE_CODING_PLATFORMS = {"cli", "tui", "acp", "desktop", ""}
- Project markers include pyproject.toml, package.json, Cargo.toml, go.mod, AGENTS.md, CLAUDE.md, .cursorrules, Dockerfile, Makefile, etc.
- _CODE_EXTENSIONS covers 40+ language extensions; _CODE_SCAN_SKIP_DIRS excludes .git, node_modules, venv, dist, build, target, etc.
- _CODE_SCAN_MAX_ENTRIES = 500; _MAX_FACT_FILE_BYTES = 256 KiB; _GIT_TIMEOUT = 2.5s
- Lockfile-to-manager mappings for Python (uv.lock, poetry.lock, Pipfile.lock) and JS (pnpm, bun, yarn, npm)
- _VERIFY_TARGETS = test, tests, lint, typecheck, check, build, fmt, format; _MAX_VERIFY_COMMANDS = 8
- _EDIT_FORMAT_GUIDance steers models: GPT/Codex get patch/V4A; Anthropic and open-weight coders get str_replace
- Toolset collapses ONLY under opt-in focus (never strips a user-enabled toolset); system prompt reads system_prompt_parts()

## Concepts
- coding posture detection
- ContextProfile
- RuntimeMode
- workspace snapshot immutability
- edit format guidance per model family

## Files
- `/Users/davec/.hermes/hermes-agent/agent/coding_context.py`

_Importance: 5 · Confidence: 1_
