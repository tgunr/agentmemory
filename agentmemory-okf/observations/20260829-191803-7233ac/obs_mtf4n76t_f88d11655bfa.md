---
type: CommandRun
title: Test apply_classify.py --enable flag behavior with real profile copy
description: Validated selective enable and disable-all modes against a copied default profile config
resource: agentmemory://observation/obs_mtf4n76t_f88d11655bfa
tags: ["MCP server enable/disable toggling", "HERMES_HOME config resolution", "classify apply script", "commandrun"]
timestamp: 2026-08-30T01:24:51.360612+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

Tested the classify apply script against a copy of the real default profile config. Selective mode (--enable context7) enabled only context7 and disabled every other server including no-key ones. Empty --enable disabled all servers. First invocation failed only due to a missing config file at the chosen HERMES_HOME, not a script defect.

## Facts
- Script path: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py
- Config path resolves to $HERMES_HOME/config.yaml (first run with HERMES_HOME=/tmp failed: /tmp/config.yaml missing)
- With HERMES_HOME=/tmp/realhome, --enable context7 --apply flipped 24 server flags and enabled only context7
- canva and desktop-commander explicitly set enabled=False after selective enable
- --enable with no args disables ALL servers, including no-key servers like context7 and canva
- Script prints "Now reload MCP so the change takes effect" guidance after writing

## Concepts
- MCP server enable/disable toggling
- HERMES_HOME config resolution
- classify apply script

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `/tmp/realhome/config.yaml`

_Importance: 5 · Confidence: 1_
