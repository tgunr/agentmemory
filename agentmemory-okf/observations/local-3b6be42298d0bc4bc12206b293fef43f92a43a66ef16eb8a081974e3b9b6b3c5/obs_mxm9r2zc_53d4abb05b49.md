---
type: CommandRun
title: Hermes desktop.log boot sequence extracted via terminal
description: Filtered logs from ~/.hermes/logs/desktop.log starting at 2026-12-13 13:47:06
resource: agentmemory://observation/obs_mxm9r2zc_53d4abb05b49
tags: ["Hermes backend resolution", "gateway restart on owner mismatch", "desktop.log log filtering", "commandrun"]
timestamp: 2026-12-13T20:01:03.192129+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A terminal command extracted and filtered Hermes desktop logs to diagnose boot behavior. The logs show repeated passive-read backend connection errors, a gateway restart triggered by an owner hash mismatch, and eventual gateway readiness after approximately two minutes. This matters because it reveals backend connectivity issues and gateway restart logic during Hermes startup.

## Facts
- Command used awk/grep/sed to extract [hermes] lines from ~/.hermes/logs/desktop.log, excluding stack traces and ssh/gateway noise
- Hermes registered hermes:// deeplink handler and trusted 9 OS CA certificates at 13:47:06
- Backend resolution for "conn:pve::default" and "conn:pro::default" repeatedly failed with "Passive read: no warm backend"
- Gateway restarted because owner hash 97b7187a78cca16fca663b68bff220b65de6116c differed from local Hermes hash 8638d83597e89a1f14c18b5059e7dafa42a9cc1b
- Hermes gateway became ready at 13:49:24,210; fleet-roster local enumeration timed out at 13:47:17
- Default plugins installed successfully with exit=0 and state "nothing-pending"

## Concepts
- Hermes backend resolution
- gateway restart on owner mismatch
- desktop.log log filtering

## Files
- `~/.hermes/logs/desktop.log`

_Importance: 5 · Confidence: 1_
