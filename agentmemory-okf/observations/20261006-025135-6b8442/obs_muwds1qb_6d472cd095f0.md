---
type: CommandRun
title: Discovered SOUL.md files and inspected load_soul_md loader
description: Hermes agent identity files and prompt builder context loader
resource: agentmemory://observation/obs_muwds1qb_6d472cd095f0
tags: ["SOUL.md loader", "HERMES_HOME", "ContextVar", "profile home override", "prompt builder", "commandrun"]
timestamp: 2026-10-06T07:52:21.440033+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

Listed SOUL.md identity files across the Hermes home and profile directories, then inspected the load_soul_md function which reads SOUL.md from HERMES_HOME. The loader supports an explicit home_override to avoid ambient resolution falling back to the wrong profile when the HERMES_HOME ContextVar is lost, a bug class previously seen in #50233 and #86313.

## Facts
- /Users/davec/.hermes/SOUL.md exists (1628 bytes, Oct 2 02:45)
- Profile SOUL.md files exist under ai, cc, default, designer, ollama, systems, and worker directories
- default and worker SOUL.md files have restrictive permissions (-rw-------)
- load_soul_md is defined at line 1601 in /Users/davec/.hermes/hermes-agent/agent/prompt_builder.py
- Function signature: def load_soul_md(context_length: Optional[int] = None, home_override: "Path | None" = None) -> Optional[str]
- Reads SOUL.md from HERMES_HOME identity slot #1; callers must pass skip_soul=True to build_context_files_prompt to avoid double injection
- home_override pins profile home to prevent reading wrong profile's SOUL.md when HERMES_HOME ContextVar is lost on a thread
- References related bugs #50233 and #86313 (same class as skills-index leak)

## Concepts
- SOUL.md loader
- HERMES_HOME
- ContextVar
- profile home override
- prompt builder

## Files
- `/Users/davec/.hermes/SOUL.md`
- `/Users/davec/.hermes/hermes-agent/agent/prompt_builder.py`

_Importance: 5 · Confidence: 1_
