---
type: CommandRun
title: Himalaya email read fails due to unsupported -w flag
description: Terminal loop reading messages from default and gmail accounts
resource: agentmemory://observation/obs_my3g3fhf_7f91d52bdab5
tags: ["himalaya CLI", "email client", "command-line argument error", "commandrun"]
timestamp: 2026-12-25T20:30:41.955918+00:00
source: agentmemory
session_id: local-d44085bd5163686a4c2c125ba5266f476a870035ed79fecbb6c04083ef6660dc
importance: 3
confidence: 1
---
# Summary

A shell loop attempted to read 5 email messages using the himalaya CLI with the -w width flag across default and gmail accounts. The installed himalaya version rejects the -w argument, causing every message read to fail with the same usage error while the loop continued to completion.

## Facts
- Command duration 175ms, exit code 0, no shell error
- Himalaya message read does not support -w flag; error: unexpected argument '-w' found
- 5 message specs attempted: default:370255, default:370208, default:370254, gmail:115053, gmail:115044
- All reads failed identically; tip suggests using '-- -w' to pass '-w' as a value

## Concepts
- himalaya CLI
- email client
- command-line argument error

_Importance: 3 · Confidence: 1_
