---
type: Error
title: Security scan blocked write of hermes-agent skill file
description: 14 findings triggered dangerous verdict; all touched skills rolled back
resource: agentmemory://observation/obs_mxmakv91_4d64bef0727c
tags: ["security scan", "credential exposure", "MCP client", "agent-created skill", "error"]
timestamp: 2026-12-13T20:24:12.853210+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 8
confidence: 1
---
# Summary

A write_file attempt for the hermes-agent skill was aborted by the security scanner because the markdown content contained credential-like patterns (GitHub PAT placeholders and Authorization headers) plus supply-chain and persistence references. The batch was rolled back and requires confirmation before proceeding.

## Facts
- write_file on 'hermes-agent' failed with Security scan blocked: agent-created source + dangerous verdict, 14 findings
- CRITICAL credential_exposure in references/native-mcp.md lines 297 and 331: GITHUB_PERSONAL_ACCESS_TOKEN placeholders
- CRITICAL credential_exposure in references/native-mcp.md lines 310 and 336: Authorization header tokens
- MEDIUM network finding: localhost callback ports 27890-27894 at line 356
- MEDIUM supply_chain findings: pip install mcp references at lines 18, 25, 27, 230, 250
- LOW persistence findings: config.yaml and profile paths at lines 32, 116, 129, 235
- Decision: NEEDS CONFIRMATION; batch aborted and all touched skills rolled back
- Content being written was a Native MCP Client skill markdown document

## Concepts
- security scan
- credential exposure
- MCP client
- agent-created skill

## Files
- `hermes-agent/references/native-mcp.md`

_Importance: 8 · Confidence: 1_
