---
type: Error
title: Security scan blocked hermes-gateway-control skill patch
description: Post-tool-call hook reported DANGEROUS verdict, batch aborted and rolled back
resource: agentmemory://observation/obs_mx8zpuup_6d37db9dbeae
tags: ["Security scan / skill verification", "hermes-gateway-control", "PID-aware kill guard", "SIGUSR1 escape hatch via execute_code", "exfiltration risk", ".env symlink", "error"]
timestamp: 2026-12-04T12:59:09.553367+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 5
confidence: 1
---
# Summary

A patch operation targeting the hermes-gateway-control skill was blocked by a security scan because the skill's SKILL.md referenced a .env symlink to ~/.hermes, flagged as a critical exfiltration risk. The entire batch was aborted and all touched skills were rolled back pending confirmation. The patch content described a PID-aware kill guard for the hermes gateway with a SIGUSR1 escape hatch via execute_code.

## Facts
- Tool call duration: 1274 ms; status: error; is_error: true
- Blocked operation: operations[4], patch on skill 'hermes-gateway-control'
- Scan verdict: DANGEROUS, CRITICAL exfiltration at SKILL.md:326 — '.env' is a SYMLINK to shared '~/.hermes'
- Decision: NEEDS CONFIRMATION (agent-created source + dangerous verdict, 1 finding); batch aborted, all touched skills rolled back
- Task ID: e9ecf9b2-79d2-4521-bf6b-8203f1f1ed62; Tool call ID: chatcmpl-tool-a8692ba2314c0f99

## Concepts
- Security scan / skill verification
- hermes-gateway-control
- PID-aware kill guard
- SIGUSR1 escape hatch via execute_code
- exfiltration risk
- .env symlink

## Files
- `SKILL.md:326`
- `hermes-gateway-control`

_Importance: 5 · Confidence: 1_
