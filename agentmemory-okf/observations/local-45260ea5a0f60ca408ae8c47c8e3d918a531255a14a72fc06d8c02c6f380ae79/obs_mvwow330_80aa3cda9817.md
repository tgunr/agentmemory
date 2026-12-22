---
type: file_edit
title: Patch hermes-gateway-control skill description
description: Updated skill description via skill_manage tool
resource: agentmemory://observation/obs_mvwow330_80aa3cda9817
tags: ["skill management", "skill description patch", "Hermes gateway", "file_edit"]
timestamp: 2026-10-31T17:43:07.929597+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 3
confidence: 1
---
# Summary

The hermes-gateway-control skill description was patched using skill_manage. The verbose description about SIGUSR1 drain restarts was replaced with a concise triage-focused description covering restart, adapters, and RPC wire. The operation succeeded with no file path returned.

## Facts
- Skill name: hermes-gateway-control
- Operation: patch description field
- Old description: "Use when the gateway must restart from inside itself or an adapter shows down. SIGUSR1 drain restart + adapter triage."
- New description: "Triage a Hermes gateway: restart, adapters, RPC wire."
- Result: success, 1 operation applied, file_path null

## Concepts
- skill management
- skill description patch
- Hermes gateway

_Importance: 3 · Confidence: 1_
