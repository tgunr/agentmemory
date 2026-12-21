---
type: CommandRun
title: List Hermes skills and search for amazon references
description: Terminal command executed with exit code 0
resource: agentmemory://observation/obs_mxue52gg_f05ad0caa50e
tags: ["Hermes skills", "terminal command", "file search", "commandrun"]
timestamp: 2026-12-19T12:26:03.568127+00:00
source: agentmemory
session_id: local-b9b17ad804bc7de3cea1c296259f6374a67493d1823e2497d51f28c924347c60
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list project directories, list Hermes skills, and search SKILL.md files for "amazon" references. The command completed successfully, finding two SKILL.md files containing the term "amazon" in the productivity/product-research and archive/audiobook-library skill directories.

## Facts
- Command: ls ~/projects/ 2>/dev/null | head -50; echo ---; ls ~/.hermes/skills | head -40; echo ---; grep -ril "amazon" ~/.hermes/skills --include=SKILL.md | head
- Tool: terminal, duration_ms: 1135, status: ok, exit_code: 0
- Skills directory listing shows: agent-memory-infrastructure, api-key-testing, apple, apple-docs, autonomous-ai-agents, and many others
- Two SKILL.md files contain "amazon": /home/davec/.hermes/skills/productivity/product-research/SKILL.md and /home/davec/.hermes/skills/.archive/audiobook-library/SKILL.md

## Concepts
- Hermes skills
- terminal command
- file search

## Files
- `/home/davec/.hermes/skills/productivity/product-research/SKILL.md`
- `/home/davec/.hermes/skills/.archive/audiobook-library/SKILL.md`

_Importance: 3 · Confidence: 1_
