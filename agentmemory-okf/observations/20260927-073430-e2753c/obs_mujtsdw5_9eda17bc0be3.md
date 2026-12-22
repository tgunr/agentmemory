---
type: CommandRun
title: Inspected Kilo compaction settings and AGENTS.md prompt
description: Terminal extraction from /tmp/kilo-strings.txt
resource: agentmemory://observation/obs_mujtsdw5_9eda17bc0be3
tags: ["Kilo agent", "compaction settings", "system prompt registration", "AGENTS.md generation", "repository instruction files", "bundled JavaScript strings", "commandrun"]
timestamp: 2026-09-27T12:59:30.770282+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

A terminal extraction inspected bundled Kilo strings and revealed hidden compaction/title/summary system prompt registrations plus the AGENTS.md creation instruction. This is useful because it documents agent mode, permissions, and repository onboarding guidance embedded in the Kilo bundle. The result was a truncated 1400-character excerpt around the targeted string match.

## Facts
- The command read /tmp/kilo-strings.txt with errors='replace' and searched for the index of h.update(JH.ID.make("compaction")), printing up to 1400 characters around the match.
- It found registrations for compaction, title, and summary agents setting mode="primary", hidden=!0, and system values sS5, eS5, and Az5 respectively.
- Each registration appended deny-all permissions using XD.merge(B,[{action:"*",resource:"*",effect:"deny"}]).
- A string variable OW2 contains an instruction to create or update AGENTS.md for a repository, aiming for a compact file where every line should answer whether an agent would likely miss the information without help.
- The AGENTS.md prompt says to honor user-provided focus or constraints in $ARGUMENTS and to investigate README*, root manifests, workspace config, lockfiles, build/test/lint/formatter/typecheck/codegen config, CI/pre-commit/task runner config, existing instruction files such as AGENTS.md, CLAUDE.md, .cursor/rules/, .cursorrules, .github/copilot-instructions.md, and repo-local kilo.json.
- The excerpt also begins guidance to inspect representative code files when architecture remains unclear, focusing on entrypoints, package boundaries, and execution flow; output was limited to the first 1400 characters.
- The command exited with code 0 and no error.

## Concepts
- Kilo agent
- compaction settings
- system prompt registration
- AGENTS.md generation
- repository instruction files
- bundled JavaScript strings

## Files
- `/tmp/kilo-strings.txt`

_Importance: 4 · Confidence: 1_
