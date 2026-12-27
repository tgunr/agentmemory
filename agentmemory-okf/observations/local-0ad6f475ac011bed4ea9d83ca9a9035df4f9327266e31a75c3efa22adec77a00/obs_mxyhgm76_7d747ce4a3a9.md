---
type: CommandRun
title: Tested hermes project folder management commands
description: End-to-end smoke test of create/show/remove/add/set-primary against a temp profile
resource: agentmemory://observation/obs_mxyhgm76_7d747ce4a3a9
tags: ["hermes project CLI", "project folder management", "primary folder", "commandrun"]
timestamp: 2026-12-22T09:10:05.922466+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 5
confidence: 1
---
# Summary

A full smoke test of the hermes project CLI was run in a temporary HERMES_HOME. It exercised project creation, folder removal, labeled folder addition with --primary, and set-primary switching. Every command succeeded and the displayed state stayed consistent, confirming the project folder management workflow works end to end.

## Facts
- Created project "Demo" (slug demo, id p_d1d3889a) with initial folders /tmp/demo-repo and /tmp/demo-docs
- hermes project show displays name, primary folder, and labeled folder list
- hermes project remove-folder demo /tmp/demo-docs succeeded ("Removed ... from demo")
- hermes project add-folder demo /tmp/demo-real --label real --primary succeeded and made it primary
- hermes project set-primary demo /tmp/demo-repo succeeded, switching primary back
- All commands exited 0; final state: primary /tmp/demo-repo, folders /tmp/demo-repo and /tmp/demo-real (real)

## Concepts
- hermes project CLI
- project folder management
- primary folder

_Importance: 5 · Confidence: 1_
