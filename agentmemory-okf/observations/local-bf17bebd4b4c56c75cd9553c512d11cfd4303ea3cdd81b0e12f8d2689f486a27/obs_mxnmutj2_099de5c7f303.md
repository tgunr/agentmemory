---
type: Error
title: Security scan blocked skill_manage patch
description: Critical exfiltration finding in references/himalaya.md
resource: agentmemory://observation/obs_mxnmutj2_099de5c7f303
tags: ["security scan", "data exfiltration", "secret management", "credential safety", "error"]
timestamp: 2026-12-14T18:55:38.750267+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 8
confidence: 1
---
# Summary

An attempt to update documentation in `references/himalaya.md` was blocked by a security gate. The scan flagged a recommendation to use a helper script that reads from a `.env` file as a critical exfiltration risk.

## Facts
- The `skill_manage` tool failed during a patch operation on 'productivity-tools'.
- Security scan issued a DANGEROUS verdict due to a potential exfiltration risk.
- The flagged content suggested using a helper script to read passwords from `~/.hermes/.env`.
- The batch was aborted and all touched skills were rolled back.

## Concepts
- security scan
- data exfiltration
- secret management
- credential safety

## Files
- `references/himalaya.md`

_Importance: 8 · Confidence: 1_
