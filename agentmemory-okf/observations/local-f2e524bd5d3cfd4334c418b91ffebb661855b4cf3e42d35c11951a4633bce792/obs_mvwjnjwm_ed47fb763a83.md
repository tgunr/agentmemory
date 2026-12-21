---
type: CommandRun
title: Hermes RPC probe tests client.rpc against environment
description: Modified probe to use client.rpc(**params), ran it in venv; projects.list succeeded, session.workspace.move failed
resource: agentmemory://observation/obs_mvwjnjwm_ed47fb763a83
tags: ["Hermes RPC client.rpc method call", "GatewayRPCError unknown_method", "sed in-place file edit", "commandrun"]
timestamp: 2026-10-31T15:16:31.746247+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 5
confidence: 1
---
# Summary

Modified hermes-rpc-probe.py to call client.rpc with kwargs unpacking instead of client.request, then ran it against a Hermes environment. The probe confirmed projects.list works but session.workspace.move is not a recognized server method, returning GatewayRPCError: unknown_method.

## Facts
- sed replaced client.request(method, params) with client.rpc(method, **params) in /tmp/hermes-rpc-probe.py
- Script executed with /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/a4244baecfb147fd985df7525acc4d79/venv/bin/python
- projects.list returned successfully in 0.00s with project data including id p_de24ddd0, slug website, name WebSite
- session.workspace.move raised GatewayRPCError: unknown_method in 0.00s
- Exit code was 0, cwd was /private/tmp

## Concepts
- Hermes RPC client.rpc method call
- GatewayRPCError unknown_method
- sed in-place file edit

## Files
- `/tmp/hermes-rpc-probe.py`

_Importance: 5 · Confidence: 1_
