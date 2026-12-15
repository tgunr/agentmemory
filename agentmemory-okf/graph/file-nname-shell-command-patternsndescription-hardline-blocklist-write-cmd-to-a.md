---
type: GraphFile
title: ---\nname: shell-command-patterns\ndescription: Hardline blocklist? Write cmd to a file, run with bash.\n---\n\n# shell-command-patterns\n\nUse when any task needs to run bash/sh on the host: builds, installs, git, network probes, log inspection, diagnostics.\n\n## Trigger\nAbout to send a command to the `terminal` tool — particularly when it is multi-line, uses heredocs, loops, or is a large pipeline.\n\n## The terminal \"hardline\" blocklist and its recovery\nThe terminal tool rejects oversized or malformed ...
description: AgentMemory graph node (file)
tags: ["file"]
timestamp: 2026-11-24T00:42:38.557Z
source: agentmemory
graph_id: gn_mwtz0673_1fe9369f2c77
---
# Node

- **Type:** file
