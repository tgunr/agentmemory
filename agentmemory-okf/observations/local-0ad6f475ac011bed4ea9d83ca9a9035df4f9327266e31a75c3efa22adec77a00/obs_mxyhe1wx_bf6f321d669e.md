---
type: CommandRun
title: Web search for hermes-agent projects and folders CLI docs
description: execute_code ran hermes_tools.web_search for primary folder CLI command documentation
resource: agentmemory://observation/obs_mxyhe1wx_bf6f321d669e
tags: ["hermes-agent CLI commands", "projects and folders reference", "web_search tool", "hermes_cli projects_cmd.py", "commandrun"]
timestamp: 2026-12-22T09:08:06.321981+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

A code execution tool performed a web search to locate hermes-agent documentation on projects, folders, and primary folder CLI commands. The search successfully surfaced official CLI references, a projects-and-folders skill reference, and the projects_cmd.py implementation source, providing the documentation needed to understand folder primary/set/remove operations.

## Facts
- Tool execute_code ran code importing hermes_tools and calling web_search with query "hermes-agent.nousresearch.com docs projects folder primary set primary remove folder", limit=8
- Search returned 8 results including CLI commands reference, projects-and-folders.md skill reference, hermes_cli/projects_cmd.py, and hermes-agent-lab.com command reference
- Execution status ok, duration_ms 2232, exit_code 0, stdout_bytes_total 1699, no error_message
- Key result URLs: opendeep.wiki CLI Commands Reference, github projects-and-folders.md at 67664e23, github apps/docs/content/en/reference/cli-commands.md at main, github hermes_cli/projects_cmd.py at 1eb1c8f

## Concepts
- hermes-agent CLI commands
- projects and folders reference
- web_search tool
- hermes_cli projects_cmd.py

## Files
- `hermes-agent/hermes_cli/projects_cmd.py`
- `hermes-agent/skills/autonomous-ai-agents/hermes-agent/references/projects-and-folders.md`
- `hermes-agent/apps/docs/content/en/reference/cli-commands.md`

_Importance: 4 · Confidence: 1_
