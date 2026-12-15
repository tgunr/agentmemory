---
type: Error
title: Security scan blocked skill patch
description: skill_manage tool failed due to critical exfiltration findings
resource: agentmemory://observation/obs_mxnsnq9v_46ca0422609f
tags: ["security scan blocking", "data exfiltration", "environment variable security", "hermes-cron", "TERMINAL_CWD", "error"]
timestamp: 2026-12-14T21:38:05.635865+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 7
confidence: 1
---
# Summary

An attempt to update the 'hermes-cron' skill documentation was intercepted by the security engine. The scanner flagged mentions of environment variables and file paths as potential exfiltration risks, preventing the patch from being applied.

## Facts
- The patch to 'hermes-cron' was blocked by a security scan.
- The scan returned a DANGEROUS verdict with 2 CRITICAL findings.
- Findings flagged potential exfiltration related to `TERMINAL_CWD` in `~/.hermes/.env`.
- The blocked content attempted to document a fix for `invalid_params field=cwd` errors.
- All touched skills were rolled back due to the batch abortion.

## Concepts
- security scan blocking
- data exfiltration
- environment variable security
- hermes-cron
- TERMINAL_CWD

## Files
- `SKILL.md`
- `~/.hermes/.env`
- `~/.hermes/logs/gateway.log`

_Importance: 7 · Confidence: 1_
