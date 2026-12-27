---
type: CommandRun
title: Locate agentmemory directory and iii binary
description: Cron task path discovery probe
resource: agentmemory://observation/obs_my1de8q3_ac5976b468a3
tags: ["path discovery", "agentmemory", "iii CLI", "commandrun"]
timestamp: 2026-12-24T09:39:35.211123+00:00
source: agentmemory
session_id: local-a83385db4c0b240be9bf7038e88955c348bb8e294d96632f29ccfa7477665f5b
importance: 3
confidence: 1
---
# Summary

A cron task probed candidate paths for the agentmemory project and the iii binary. The agentmemory directory actually lives at /Volumes/AI/agentmemory rather than the expected /Users/davec/MCP_Local location, and the iii CLI is installed at /Users/davec/.local/bin/iii.

## Facts
- /Users/davec/MCP_Local/agentmemory does not exist
- /Volumes/AI/agentmemory exists as a directory (drwx------, owner davec, modified Aug 13)
- /Users/davec/MCP_Local/agentmemory/dist/index.mjs does not exist
- /Users/davec/.local/bin/iii exists and is executable (28,371,136 bytes, modified Apr 20 2026)

## Concepts
- path discovery
- agentmemory
- iii CLI

## Files
- `/Volumes/AI/agentmemory`
- `/Users/davec/.local/bin/iii`

_Importance: 3 · Confidence: 1_
