---
type: CommandRun
title: Inspect Subquadratic model references in Hermes config
description: Checked ~/.hermes/config.yaml for SUBQ/subquadratic entries
resource: agentmemory://observation/obs_mxuco2rn_767ccc93dc1e
tags: ["Subquadratic model configuration", "Hermes config", "commandrun"]
timestamp: 2026-12-19T11:44:51.203582+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 2
confidence: 1
---
# Summary

A grep of ~/.hermes/config.yaml found multiple Subquadratic model selections using subquadratic/subq-savant-1.4 and an API key environment variable reference. This confirms the configured model and key source without exposing the secret value.

## Facts
- Model configured as subquadratic/subq-savant-1.4 on config lines 46, 50, 54, 68, and 72
- API key is referenced via ${SUBQ_API_KEY} on config line 850
- Command completed successfully with exit code 0

## Concepts
- Subquadratic model configuration
- Hermes config

## Files
- `~/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
