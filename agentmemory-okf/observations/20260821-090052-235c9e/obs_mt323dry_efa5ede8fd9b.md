---
type: CommandRun
title: Inspected quick_commands entries in ~/.hermes/config.yaml
description: python3 YAML probe of quick commands; entry 'am' is a plain string, not a dict
resource: agentmemory://observation/obs_mt323dry_efa5ede8fd9b
tags: ["quick_commands configuration", "YAML schema validation", "Hermes config", "exec-type command entries", "autonomous-ai-agents skills", "AttributeError on string entry", "commandrun"]
timestamp: 2026-08-21T14:40:13.433913+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A one-liner Python probe read ~/.hermes/config.yaml to enumerate quick_commands definitions. Four entries (optimize, route, classify, action) follow the expected {type: exec, command: ...} schema, while the 'am' entry is a raw string, causing an AttributeError when the script called .get on it. This reveals a schema inconsistency in the Hermes quick_commands config that any consumer assuming dict-shaped entries would trip over.

## Facts
- File inspected: /Users/davec/.hermes/config.yaml, loaded with yaml.safe_load
- quick_commands entries 'optimize', 'route', 'classify', 'action' are mappings with type=exec and a 'command' field
- optimize: type=exec command='python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1"'
- route: type=exec command='python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py "$1"'
- classify: type=exec command='python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "$1"'
- action: type=exec command='python3 ~/.hermes/scripts/action.py "$1"'
- Script raised AttributeError: 'str' object has no attribute 'get' on the 'am' entry, meaning quick_commands.am is a bare string rather than a mapping (exit_code still reported 0)
- Working directory /Users/davec; commands all pass positional arg via "$1"

## Concepts
- quick_commands configuration
- YAML schema validation
- Hermes config
- exec-type command entries
- autonomous-ai-agents skills
- AttributeError on string entry

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`
- `/Users/davec/.hermes/scripts/action.py`

_Importance: 5 · Confidence: 1_
