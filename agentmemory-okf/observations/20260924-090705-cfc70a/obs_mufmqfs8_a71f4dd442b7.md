---
type: CommandRun
title: Git shows latest commit adding gateway bang-shell support
description: Inspected ~/.hermes/hermes-agent repository HEAD and working tree status
resource: agentmemory://observation/obs_mufmqfs8_a71f4dd442b7
tags: ["bang shell", "gateway dispatch", "approval-safe execution", "WebUI desktop dashboard", "commandrun"]
timestamp: 2026-09-24T14:30:57.892729+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 3
confidence: 1
---
# Summary

The agent inspected the latest commit in the hermes-agent repository to understand recent bang-shell support. The commit adds a gateway module and dispatch wiring so ! commands can run from WebUI, desktop, and dashboard with approval-safe local execution, along with tests and docs. The working tree was clean at inspection time.

## Facts
- Command ran in ~/.hermes/hermes-agent and showed commit 41fd05565ab0cd83c1785858b6d3a83b4f21e718.
- Commit author is Dave Carlton <davec@mac.com> dated Thu Sep 24 05:34:41 2026 -0500.
- Commit message is feat(bang_shell): support ! commands in WebUI/desktop/dashboard via gateway dispatch.
- Changes add gateway/bang_shell.py with shared approval-safe local execution and wire _hm_dispatch_bang_shell into gateway idle-command dispatch in gateway/run_inbound.py.
- Updated tests/gateway/test_bang_shell.py and website/docs/user-guide/cli.md; totals are 4 files changed, 245 insertions, 2 deletions.
- git status --short returned no output, indicating a clean working tree.

## Concepts
- bang shell
- gateway dispatch
- approval-safe execution
- WebUI desktop dashboard

## Files
- `gateway/bang_shell.py`
- `gateway/run_inbound.py`
- `tests/gateway/test_bang_shell.py`
- `website/docs/user-guide/cli.md`

_Importance: 3 · Confidence: 1_
