---
type: Error
title: Security scan blocked skill creation
description: Attempt to create 'hermes-provider-failover' skill failed
resource: agentmemory://observation/obs_mxnqf81p_a35b6ee6c6f5
tags: ["security scan", "secret exfiltration", "configuration management", "failover mechanism", "YAML manipulation", "error"]
timestamp: 2026-12-14T20:35:29.533237+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 8
confidence: 1
---
# Summary

An attempt to create a new configuration skill for Hermes provider failover was blocked by the system's security sandbox. The scanner flagged the skill as dangerous because it contained instructions for managing secrets via environment variables and direct manipulation of the root config.yaml file.

## Facts
- The creation of the 'hermes-provider-failover' skill was aborted due to a 'DANGEROUS' verdict from the security scanner.
- Scanner identified 4 findings: 1 Critical (exfiltration) and 3 Low (persistence).
- Critical finding: Reference to API keys using `${VAR}` syntax in SKILL.md:60.
- Low findings: Instructions to mirror configuration to root config.yaml and direct file path manipulation via Python in SKILL.md.
- The batch was aborted and all touched skills were rolled back.

## Concepts
- security scan
- secret exfiltration
- configuration management
- failover mechanism
- YAML manipulation

## Files
- `SKILL.md`

_Importance: 8 · Confidence: 1_
