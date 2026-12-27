---
type: CommandRun
title: Read security alert emails via himalaya CLI
description: Terminal retrieved TurnKey and Smithery security notices
resource: agentmemory://observation/obs_mxztchub_7cdd8252f795
tags: ["email security alerts", "CVE vulnerability notification", "himalaya email client", "commandrun"]
timestamp: 2026-12-23T07:30:35.219953+00:00
source: agentmemory
session_id: local-30e5dccc40c5149e88149f8b1bbf5370b30edda6468ea21d53982a120a9e2c20
importance: 5
confidence: 1
---
# Summary

Retrieved two security emails via himalaya CLI: a TurnKey GNU/Linux alert about actively exploited NGINX and Linux kernel vulnerabilities requiring updates/reboots, and a Smithery breach notice about December 16 unauthorized access potentially exposing account credentials and API keys.

## Facts
- Ran himalaya message read for gmail account message 114935 and default account message 370013
- TurnKey alert covers CVE-2026-123007 (NGINX HTTP/2, exploited in wild) and CVE-2026-98432 (Linux kernel remote takeover)
- Smithery notice reports unauthorized access December 16, potential exposure of email, account name, API keys, and connected service names
- Command completed successfully with exit code 0

## Concepts
- email security alerts
- CVE vulnerability notification
- himalaya email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
