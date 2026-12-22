---
type: CommandRun
title: Reviewed ~/.hermes/config.yaml quick_commands diff
description: Post-tool inspection of Hermes agent config changes to quick commands
resource: agentmemory://observation/obs_mt4mwg9n_ffbacf1ff31b
tags: ["Hermes agent configuration", "quick_commands YAML", "Git diff", "skill script dispatch", "model selection routing", "session transfer", "project detection", "llama.cpp model swap", "commandrun"]
timestamp: 2026-08-22T17:10:28.183892+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the Git diff for ~/.hermes/config.yaml. It shows quick_commands entries were reorganized and expanded with model routing, classification and optimization, session transfer, project management, and llama.cpp model swap. This matters because quick_commands define how Hermes dispatches user quick commands to exec scripts.

## Facts
- Command ran in ~/.hermes as git diff config.yaml through head -120 and exited 0; output is a diff excerpt possibly truncated by head.
- The diff modifies quick_commands by adding route, classify, optimize, and session-transfer entries near the top.
- route invokes python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py with quoted $1 and type exec.
- classify invokes python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py with quoted $1 and type exec; optimize invokes the sibling optimize.py with the same argument style and type exec.
- session-transfer invokes python3 ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py with positional args $1 $2 $3 unquoted and type exec.
- session-merge and session-move commands were reflowed onto single lines calling session_move.py merge and session_move.py move respectively.
- New project-list, project-stats, and project-detect quick commands call ~/.hermes/skills/productivity/projects/scripts/projects.py with list, stats, and detect subcommands and type exec.
- New llamacpp-swap quick command runs bash ~/.hermes/scripts/swap-llamacpp-model.sh with type exec.
- classify and optimize also appear as removals from a later quick_commands block, consistent with moving those entries to the top.

## Concepts
- Hermes agent configuration
- quick_commands YAML
- Git diff
- skill script dispatch
- model selection routing
- session transfer
- project detection
- llama.cpp model swap

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
