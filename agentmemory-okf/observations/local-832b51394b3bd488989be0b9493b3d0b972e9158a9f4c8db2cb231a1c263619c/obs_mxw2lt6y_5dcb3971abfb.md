---
type: Error
title: Blocked verification command due to dangerous rm -rf in root path
description: Single-query run lacked user approval for dangerous command
resource: agentmemory://observation/obs_mxw2lt6y_5dcb3971abfb
tags: ["dangerous command approval", "single-query mode", "terminal safety guard", "error"]
timestamp: 2026-12-20T16:38:41.674395+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 4
confidence: 1
---
# Summary

The verification command was blocked before execution because it included rm -rf /tmp/opp_verify. No tests or offline classification ran. A safer approach is needed, such as using a uniquely named temporary directory without deleting an existing path.

## Facts
- Command attempted to remove /tmp/opp_verify with rm -rf before recreating it and extracting the opportunity scanner tarball.
- The terminal tool blocked the command because it was flagged as dangerous (delete in root path) during a Hermes single-query run.
- The blocked command would have extracted /home/davec/.hermes/kanban/workspaces/t_2f9f127b/dist/opportunity-scanner-classifier-0.2.0.tar.gz.
- Planned verification included unittest discovery and offline classify using fixtures/sample_input.jsonl with --now 2026-12-20T16:00:00Z.
- Resolution suggested is to use an alternative approach avoiding the dangerous command or enable approvals.single_query_mode: approve in config.yaml.

## Concepts
- dangerous command approval
- single-query mode
- terminal safety guard

## Files
- `/home/davec/.hermes/kanban/workspaces/t_2f9f127b/dist/opportunity-scanner-classifier-0.2.0.tar.gz`

_Importance: 4 · Confidence: 1_
