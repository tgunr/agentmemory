---
type: CommandRun
title: Backed up Hermes config.yaml before MCP prune
description: Created timestamped copy and verified it exists
resource: agentmemory://observation/obs_mxz2lumx_9e67cce60c17
tags: ["configuration backup", "MCP prune", "timestamped file copy", "commandrun"]
timestamp: 2026-12-22T19:02:02.073976+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

The agent created a timestamped, permission-preserving backup of ~/.hermes/config.yaml with a "pre-mcp-prune" suffix, then listed the backup to confirm it was written successfully. This is a precautionary snapshot before an MCP prune operation that may modify the configuration.

## Facts
- Ran command: cp -p config.yaml "config.yaml.bak-$(date +%Y%m%dT%H%M%SZ)-pre-mcp-prune" in ~/.hermes
- Backup file created: config.yaml.bak-20261222T130202Z-pre-mcp-prune, 31543 bytes, permissions -rw-------
- ls -la confirmed backup exists; exit code 0, no error
- Original command duration: 158 ms, status ok

## Concepts
- configuration backup
- MCP prune
- timestamped file copy

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/config.yaml.bak-20261222T130202Z-pre-mcp-prune`

_Importance: 5 · Confidence: 1_
