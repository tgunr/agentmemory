---
type: CommandRun
title: hermes skills list command executed
description: Terminal command listing installed Hermes AI skills
resource: agentmemory://observation/obs_mxvqge3u_231d60c15d71
tags: ["Hermes skills management", "CLI skill enumeration", "autonomous-ai-agents integration", "commandrun"]
timestamp: 2026-12-20T10:58:33.448046+00:00
source: agentmemory
session_id: local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list installed Hermes skills using hermes skills list 2>>1 | head -50. The command returned a box-drawing table showing skill names, categories, sources, trust levels, and enabled status for numerous skills across local, community, and builtin sources. The output was truncated after 50 lines while listing the "autonomous-ai-agents" category entries.

## Facts
- Command: hermes skills list 2&>1 | head -50
- Tool: terminal
- Output table columns: Name, Category, Source, Trust, Status
- All visible skills have status: enabled
- Sources observed: local, clawhub, lobehub, skills.sh, builtin, external, autonomous-ai-agents
- Categories observed: apple, autonomous-ai-agents
- Output truncated at entry "hermes-cron" due to head -50 limit

## Concepts
- Hermes skills management
- CLI skill enumeration
- autonomous-ai-agents integration

_Importance: 3 · Confidence: 1_
