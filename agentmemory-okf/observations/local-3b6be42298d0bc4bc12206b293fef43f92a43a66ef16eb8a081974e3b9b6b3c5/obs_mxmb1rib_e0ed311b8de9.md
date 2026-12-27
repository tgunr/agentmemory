---
type: file_edit
title: Blocked patch to Hermes config file
description: Attempt to modify /Users/davec/.hermes/config.yaml via file tools was refused
resource: agentmemory://observation/obs_mxmb1rib_e0ed311b8de9
tags: ["security-sensitive config file protection", "hermes config set", "file_edit"]
timestamp: 2026-12-13T20:37:21.155761+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 6
confidence: 1
---
# Summary

A patch operation targeting the Hermes config file at /Users/davec/.hermes/config.yaml was blocked because the file is security-sensitive. The agent is instructed to use the CLI command 'hermes config set' instead of direct file edits for configuration changes.

## Facts
- Tool: patch, path: /Users/davec/.hermes/config.yaml
- Error: Refusing to write to Hermes config file; agent cannot modify security-sensitive configuration with file tools
- Recommended alternative: use 'hermes config set <key> <value>' and 'hermes config get <key>'
- Patch intended to add desktop.macos_signing_identity under existing desktop.repo_scan_enabled
- Duration: 2590ms, status: error

## Concepts
- security-sensitive config file protection
- hermes config set

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
