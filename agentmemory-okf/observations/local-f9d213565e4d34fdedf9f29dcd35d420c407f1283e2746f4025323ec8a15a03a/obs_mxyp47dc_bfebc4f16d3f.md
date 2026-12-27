---
type: CommandRun
title: Read browser_vault_tool.py lines 420-560 via terminal
description: post_tool_call hook; execute_code ran sed to inspect vault origin-guard logic
resource: agentmemory://observation/obs_mxyp47dc_bfebc4f16d3f
tags: ["browser vault origin guard", "CDP session requirement", "Lightpanda unsupported engine", "exact-origin secret fill", "commandrun"]
timestamp: 2026-12-22T12:44:23.760554+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

An agent inspected the browser vault tool's source to understand how stored secrets are guarded by page origin before being filled. The code confirms vault fills require a reachable CDP browser/session, reject Lightpanda, and enforce exact saved-origin matching to prevent cross-site secret leakage.

## Facts
- Tool: execute_code; task_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a; call_3ab9beb70d5b9e2e2a8b00cf
- Command read lines 420-560 of ~/.hermes/hermes-agent/tools/browser_vault_tool.py using sed with 30s timeout
- Output shows _unreadable_page_refusal() returning engine_unsupported for Lightpanda and supervisor_required when no CDP endpoint is reachable
- Output shows _bound_page_origin() implementing exact-origin matching for saved vault item origins before secret fill
- Status ok, duration 6153ms, no error; output truncated at ~6000 chars

## Concepts
- browser vault origin guard
- CDP session requirement
- Lightpanda unsupported engine
- exact-origin secret fill

## Files
- `~/.hermes/hermes-agent/tools/browser_vault_tool.py`

_Importance: 5 · Confidence: 1_
