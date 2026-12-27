---
type: CommandRun
title: Hermes /route quick_command type:slash unsupported
description: Testing route command configuration in develop profile revealed slash type falls to error branch
resource: agentmemory://observation/obs_mt4idpbi_416cf2335606
tags: ["Hermes quick_commands configuration", "command type dispatch (exec, alias, slash)", "unsupported command type bug", "commandrun"]
timestamp: 2026-08-22T15:03:54.987141+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 6
confidence: 1
---
# Summary

Inspected Hermes quick_commands configuration and tested the /route command in the develop profile. The route command is configured with type: slash, but the application code only supports exec and alias types, causing slash to hit the unsupported-type error branch. This indicates a missing handler for slash-type quick commands.

## Facts
- ~/.hermes/profiles/default/skills/autonomous-ai-agents/ directory is empty
- ~/.hermes/profiles/default/config.yaml quick_commands.route has type: slash and command: python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py "$1"
- Loading config in develop profile returns route type: 'slash'
- Code only handles 'exec' and 'alias' types; 'slash' falls to else branch and prints ERROR: unsupported type -> 'slash'
- Command exited with code 0 despite the error message being printed

## Concepts
- Hermes quick_commands configuration
- command type dispatch (exec, alias, slash)
- unsupported command type bug

## Files
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/hermes-agent`
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`

_Importance: 6 · Confidence: 1_
