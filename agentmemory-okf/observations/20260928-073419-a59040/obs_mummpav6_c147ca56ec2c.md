---
type: CommandRun
title: himalaya envelope search failed: no backend configured for default account
description: Command `himalaya envelope search --account default "after 2026-09-12"` exited with code 1
resource: agentmemory://observation/obs_mummpav6_c147ca56ec2c
tags: ["Himalaya email CLI", "backend configuration (auto backend)", "envelope search", "account configuration", "commandrun"]
timestamp: 2026-09-29T12:04:28.096203+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

A search for mail envelopes received after 2026-09-12 on the default Himalaya account failed immediately because the account has no backend configured (the `auto` backend is unavailable). This blocks any mail listing/inspection via the CLI until the account backend is set explicitly or configured. Verbose logging via --log-level is recommended to confirm the configuration issue.

## Facts
- Command: himalaya envelope search --account default "after 2026-09-12"
- Exit code 1; stderr/stdout reported: "Error: No backend matching `auto` is configured for this account"
- Suggested next step from tool: run with --log-level to enable more verbose logs
- Cause: the default account's backend resolver fell back to `auto`, which is not configured in the Himalaya account setup

## Concepts
- Himalaya email CLI
- backend configuration (auto backend)
- envelope search
- account configuration

_Importance: 4 · Confidence: 1_
