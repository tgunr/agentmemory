---
type: FileRead
title: CLI command handler shows merge conflict and shell command
description: Reading /Users/davec/.hermes/hermes-agent/cli.py lines 9960-10030
resource: agentmemory://observation/obs_ms681iqp_ef4f66d4a026
tags: ["CLI command routing", "merge conflict resolution", "subprocess shell execution", "Mixture of Agents (MoA) provider switching", "fileread"]
timestamp: 2026-07-29T15:10:20.442246+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 5
confidence: 1
---
# Summary

Read a section of the Hermes CLI command dispatcher in cli.py. The file contains an unresolved git merge conflict around the /busy command handler. New /shell and /route command branches were added, with /shell executing arbitrary shell commands directly through subprocess. This matters because it introduces local command execution capability and indicates an in-progress merge that needs resolution.

## Facts
- File read: /Users/davec/.hermes/hermes-agent/cli.py, offset 9960, limit 110
- Git merge conflict markers present at lines 9985-9986 (<<<<< HEAD, =======)
- /shell command implemented via subprocess.run(shell=True) with 30s timeout, stdin=DEVNULL
- /route command invokes python3 router.py script under ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/
- MoA one-shot handling sets provider to "moa", api_key to "moa-virtual-provider", base_url to "moa://local"

## Concepts
- CLI command routing
- merge conflict resolution
- subprocess shell execution
- Mixture of Agents (MoA) provider switching

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
