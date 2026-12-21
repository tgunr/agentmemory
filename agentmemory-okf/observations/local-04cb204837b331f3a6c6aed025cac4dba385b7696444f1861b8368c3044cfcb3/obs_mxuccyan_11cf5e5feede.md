---
type: task
title: Show kanban task t_73196033: Document installation, configuration, and troubleshooting
description: kanban_show returned task details for popclip-hermes README documentation
resource: agentmemory://observation/obs_mxuccyan_11cf5e5feede
tags: ["kanban task", "PopClip extension", "README documentation", "Hermes API server", ".popclipext", "task"]
timestamp: 2026-12-19T11:36:12.191559+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 4
confidence: 1
---
# Summary

The kanban_show tool retrieved task t_73196033, a todo item to author the popclip-hermes README.md based on implemented behavior. The task is blocked by parent t_910c8483 (running) and has child t_025d5325. Prior work includes scaffolding the Hermes PopClip extension bundle and defining the PopClip-to-Hermes integration contract with the local API server.

## Facts
- Task ID: t_73196033, title: "Document installation, configuration, and troubleshooting"
- Status: todo, assignee: default, priority: 0, workspace_kind: scratch
- Parent: t_910c8483 (status: running); Child: t_025d5325
- Task body requires writing popclip-hermes/README.md covering install .popclipext, configure endpoint/token, use action with selection/clipboard, security/privacy notes, troubleshooting, and architecture diagram
- Acceptance: new macOS user can install and use extension from README alone; commands copy-pasteable
- Hermes API server default at 127.0.0.1:8642 with Bearer API_SERVER_KEY auth
- Extension scaffolded at Hermes.popclipext/ (Config.plist, hermes.js, lib/hermes-client.js) and packaged as Hermes.popclipext.zip

## Concepts
- kanban task
- PopClip extension
- README documentation
- Hermes API server
- .popclipext

## Files
- `popclip-hermes/README.md`
- `Hermes.popclipext/`

_Importance: 4 · Confidence: 1_
