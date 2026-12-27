---
type: file_edit
title: Updated tq_switch.sh to target global Hermes config
description: Fixed profile model selection for the live gateway with no --profile flag
resource: agentmemory://observation/obs_mta7elnc_2a94e13f9d93
tags: ["Hermes configuration", "profile model selection", "gateway configuration", "shell script editing", "file_edit"]
timestamp: 2026-08-26T14:43:18.163477+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 7
confidence: 1
---
# Summary

The tq_switch.sh script was corrected because the live gateway uses the global Hermes configuration instead of the default profile sub-config. This change ensures model edits are applied to the configuration the gateway actually reads.

## Facts
- Patched /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh replacing the profile config path.
- Changed PROFILE_CFG from /Users/davec/.hermes/profiles/default/config.yaml to /Users/davec/.hermes/config.yaml.
- Documented that the live gateway ai.hermes.gateway plist runs without a --profile flag and resolves models from the global config.yaml rather than a profiles/<name>/ sub-config.
- Kept MODEL_EDIT as /Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py.
- Patch reported success with diff confirming the two-line comment and PROFILE_CFG change; lint skipped for shell files.

## Concepts
- Hermes configuration
- profile model selection
- gateway configuration
- shell script editing

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py`

_Importance: 7 · Confidence: 1_
