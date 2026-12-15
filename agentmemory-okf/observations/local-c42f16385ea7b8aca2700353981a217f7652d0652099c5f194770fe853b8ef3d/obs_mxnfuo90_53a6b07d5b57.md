---
type: CommandRun
title: Diagnose Hermes update status and macOS logs
description: Checking for interrupted updates and security trust errors
resource: agentmemory://observation/obs_mxnfuo90_53a6b07d5b57
tags: ["cron-update deadlock", "gateway restart", "SecError trust evaluation", "XPC connection interruption", "macOS securityd", "commandrun"]
timestamp: 2026-12-14T15:39:34.596315+00:00
source: agentmemory
session_id: local-c42f16385ea7b8aca2700353981a217f7652d0652099c5f194770fe853b8ef3d
importance: 6
confidence: 1
---
# Summary

The user ran diagnostic commands to investigate the state of a Hermes update. The investigation revealed an interrupted gateway restart and significant macOS security trust evaluation errors, suggesting potential certificate or identity issues during the update process.

## Facts
- No active update marker found at ~/.hermes/.hermes-update-in-progress
- A previous gateway process (PID 40643) was stopped during an update to avoid cron-update deadlock (#100179)
- The 'gateway_restart' follow-up failed to finish; manual recovery suggested via `hermes gateway restart`
- macOS system logs show multiple `com.apple.securityd:SecError` trust evaluation failures (AnchorTrusted, TemporalValidity, MissingIntermediate)
- XPC connection interruption logged during Hermes execution

## Concepts
- cron-update deadlock
- gateway restart
- SecError trust evaluation
- XPC connection interruption
- macOS securityd

## Files
- `~/.hermes/logs/update.log`

_Importance: 6 · Confidence: 1_
