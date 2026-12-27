---
type: CommandRun
title: Deployed Hermes PopClip extension to pro.local via tar over SSH
description: Transferred workspace t_cfb53eb2 contents to /tmp/popclip-e2e-t_cfb53eb2 for e2e testing
resource: agentmemory://observation/obs_mxuei3ro_eedc0a139906
tags: ["tar over SSH deployment", "PopClip extension", "e2e test environment setup", "commandrun"]
timestamp: 2026-12-19T12:36:11.796306+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 5
confidence: 1
---
# Summary

A terminal command packaged the Hermes PopClip extension, tools directory, and INTEGRATION.md from the kanban workspace t_cfb53eb2 and streamed them over SSH to pro.local, extracting into /tmp/popclip-e2e-t_cfb53eb2. The listing confirmed all files arrived intact, setting up the remote environment for end-to-end testing of the PopClip extension.

## Facts
- Command used tar czf piped through ssh to pro.local to copy Hermes.popclipext, tools, and INTEGRATION.md
- Remote extraction target: /tmp/popclip-e2e-t_cfb53eb2
- Transferred Hermes.popclipext contents: Config.plist, hermes.js, lib/hermes-client.js, README.md
- Transferred tools contents: e2e-matrix.js, mock_hermes.py, smoke-test.js, validate-config.py
- Command completed successfully with exit_code 0 and duration 404ms
- Task ID: 7df0dabc-304a-4671-8af9-f55040d946ca, tool_call_id: call_5547de46fe1520ccbeb19b01

## Concepts
- tar over SSH deployment
- PopClip extension
- e2e test environment setup

## Files
- `/home/davec/.hermes/kanban/workspaces/t_cfb53eb2/Hermes.popclipext`
- `/home/davec/.hermes/kanban/workspaces/t_cfb53eb2/tools`
- `/home/davec/.hermes/kanban/workspaces/t_cfb53eb2/INTEGRATION.md`
- `/tmp/popclip-e2e-t_cfb53eb2`

_Importance: 5 · Confidence: 1_
