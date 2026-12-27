---
type: CommandRun
title: Search for imgtagplus across Hermes profile databases
description: Terminal command querying SQLite FTS tables in six Hermes profiles
resource: agentmemory://observation/obs_muxu8bcc_fa2b33b4d7cc
tags: ["SQLite FTS full-text search", "Hermes profiles", "request dump sessions", "security scan auto-approval", "commandrun"]
timestamp: 2026-10-07T08:20:40.426790+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 5
confidence: 1
---
# Summary

A terminal command searched six Hermes profile SQLite databases for full-text matches of 'imgtagplus' using messages_fts tables. The worker profile returned the most hits (1073), followed by designer (54) and systems (44), while ai, cc, and ollama returned none. The command also listed recent session request dump files in the ollama profile; despite a HIGH security scan flag about unresolved nested executable body, it was auto-approved and executed successfully.

## Facts
- Command searched profiles ai, designer, cc, worker, ollama, systems for FTS matches of 'imgtagplus' in messages_fts tables
- Hit counts: ai: 0, designer: 54, cc: 0, worker: 1073, ollama: 0, systems: 44
- Found 10 request_dump JSON files in ~/.hermes/profiles/ollama/sessions/ dated 2026-10-04 through 2026-10-06
- Command flagged HIGH by security scan for unresolved nested executable body; auto-approved by smart approval
- Exit code 0, no error output

## Concepts
- SQLite FTS full-text search
- Hermes profiles
- request dump sessions
- security scan auto-approval

## Files
- `~/.hermes/profiles/ai/state.db`
- `~/.hermes/profiles/designer/state.db`
- `~/.hermes/profiles/cc/state.db`
- `~/.hermes/profiles/worker/state.db`
- `~/.hermes/profiles/ollama/state.db`
- `~/.hermes/profiles/systems/state.db`
- `~/.hermes/profiles/ollama/sessions/`

_Importance: 5 · Confidence: 1_
