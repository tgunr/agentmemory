---
type: file_write
title: Documented AGENTS.md and context resolution mechanics
description: Technical breakdown of prompt builder context file priority and directory walking
resource: agentmemory://observation/obs_mtk2uzzx_de89b199b310
tags: ["context file resolution", "directory walking", "file precedence", "git root discovery", "prompt engineering context", "file_write"]
timestamp: 2026-09-02T12:33:46.939318+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 7
confidence: 1
---
# Summary

Created a reference document detailing the source-verified mechanics of how the agent resolves context files like AGENTS.md. This explains the directory walking logic, file precedence, and why context might be skipped when working within the Hermes install tree.

## Facts
- Context files priority: .hermes.md/HERMES.md > AGENTS.md/agents.md > CLAUDE.md/claude.md > .cursorrules
- AGENTS.md resolution uses a directory chain from git root to CWD; nested subdirs can provide specific guidance that takes precedence via merging.
- AGENTS.override.md acts as a high-priority personal escape hatch that wins over tracked AGENTS.md files.
- Context discovery is skipped if the session falls back to the Hermes install tree (~/.hermes/hermes-agent) unless explicitly allowed.
- CWD precedence for sessions: config.yaml terminal.cwd > TERMINAL_CWD env var > os.getcwd().

## Concepts
- context file resolution
- directory walking
- file precedence
- git root discovery
- prompt engineering context

## Files
- `references/agents-md-resolution-source.md`

_Importance: 7 · Confidence: 1_
