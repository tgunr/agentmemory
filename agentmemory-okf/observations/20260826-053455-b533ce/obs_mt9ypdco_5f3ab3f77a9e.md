---
type: file_edit
title: Updated session-transfer command argument forwarding
description: Hermes CC profile config.yaml
resource: agentmemory://observation/obs_mt9ypdco_5f3ab3f77a9e
tags: ["shell argument forwarding", "Hermes profile config", "YAML configuration", "file_edit"]
timestamp: 2026-08-26T10:39:44.084956+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 5
confidence: 1
---
# Summary

Modified the session-transfer exec command in the Hermes CC profile config to forward all shell arguments using "$@" instead of fixed positional parameters $1 $2 $3, improving argument passthrough to transfer_session.py. The edit succeeded with no lint errors.

## Facts
- Replaced "$1 $2 $3" with "\"$@\"" in the session-transfer command in /Users/davec/.hermes/profiles/cc/config.yaml
- Patch mode was replace; lint status ok; resolved path matches target file
- Warning issued: file was previously read with offset/limit pagination; full re-read recommended before overwriting

## Concepts
- shell argument forwarding
- Hermes profile config
- YAML configuration

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`

_Importance: 5 · Confidence: 1_
