---
type: CommandRun
title: apply_classify.py --enable brave-search forces agentmemory ON
description: Test config where agentmemory starts disabled to prove apply forces it ON
resource: agentmemory://observation/obs_mtfa8654_fd573dccee39
tags: ["MCP server configuration", "apply_classify.py", "agentmemory forcing", "HERMES_HOME", "commandrun"]
timestamp: 2026-08-30T04:01:07.860365+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

Ran apply_classify.py with --enable brave-search against a temp config where agentmemory was initially disabled. The apply forced agentmemory ON (False->True) even though it was omitted from the --enable flag, disabled context7, and enabled brave-search. YAML verification confirmed the final state matches the expected forced behavior.

## Facts
- Command ran in /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts
- Temp config at /private/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/tmp.EgZxkkweln/profiles/default/config.yaml
- Initial state: agentmemory=false, context7=true, brave-search=false, desktop-commander=false
- Command: HERMES_HOME="$TMP" python3 apply_classify.py --enable brave-search --apply
- Planned changes: agentmemory False->True, context7 True->False, brave-search False->True
- Final verified state: agentmemory=true, context7=false, brave-search=true, desktop-commander=false
- 4 server flag(s) flipped; exit code 0

## Concepts
- MCP server configuration
- apply_classify.py
- agentmemory forcing
- HERMES_HOME

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `/private/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/tmp.EgZxkkweln/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
