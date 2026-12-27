---
type: task
title: Kanban task t_cfb53eb2: Test PopClip extension end-to-end on macOS
description: Reviewing test requirements for the PopClip-to-Hermes extension; parent t_910c8483 still running
resource: agentmemory://observation/obs_mxuccyfx_20381e7342d9
tags: ["PopClip macOS extension testing", "Hermes API integration", "kanban task workflow", "end-to-end test coverage", "task"]
timestamp: 2026-12-19T11:36:12.381418+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 3
confidence: 1
---
# Summary

The agent read kanban task t_cfb53eb2 to plan end-to-end macOS testing of the PopClip extension against Hermes. The task sits under a running parent and follows earlier scaffolding of the extension bundle and the integration contract. Next step is to run the defined test matrix and document results in popclip-hermes/TESTING.md.

## Facts
- Task t_cfb53eb2 is "Test PopClip extension end-to-end on macOS", status todo, assignee default, workspace scratch (unresolved), created by auto-decomposer from t_025d5325
- Test scope: selected text, no selection plus clipboard content, empty clipboard, long text, endpoint unavailable, bad token, timeout, and successful send to a mock Hermes endpoint (and real endpoint if credentials exist)
- Acceptance: payload matches contract, no duplicate sends, errors visible but not disruptive; results recorded in popclip-hermes/TESTING.md with exact steps and pass/fail status; blockers filed as concrete issues
- Task has parent t_910c8483 (status running, unsatisfied) and child t_025d5325
- Prior work t_68d87b6d scaffolded Hermes.popclipext/ with Config.plist, hermes.js, lib/hermes-client.js, README.md, packaged as Hermes.popclipext.zip
- Prior work t_1d79f8ff defined popclip-hermes/INTEGRATION.md: ingest via API server at default 127.0.0.1:8642 with Bearer API_SERVER_KEY auth

## Concepts
- PopClip macOS extension testing
- Hermes API integration
- kanban task workflow
- end-to-end test coverage

## Files
- `popclip-hermes/TESTING.md`
- `popclip-hermes/INTEGRATION.md`
- `Hermes.popclipext/Config.plist`
- `Hermes.popclipext/hermes.js`
- `Hermes.popclipext/lib/hermes-client.js`

_Importance: 3 · Confidence: 1_
