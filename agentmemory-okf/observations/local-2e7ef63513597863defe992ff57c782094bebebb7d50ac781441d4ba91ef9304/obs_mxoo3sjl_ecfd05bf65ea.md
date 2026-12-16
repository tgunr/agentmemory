---
type: CommandRun
title: Environment inspection: Node.js and dependencies
description: Checking runtime versions and available modules
resource: agentmemory://observation/obs_mxoo3sjl_ecfd05bf65ea
tags: ["Node.js runtime", "jsdom", "environment inspection", "Python virtual environments", "commandrun"]
timestamp: 2026-12-15T12:18:23.169028+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 3
confidence: 1
---
# Summary

The agent executed a diagnostic command to identify the Node.js environment and check for the presence of jsdom. The inspection confirmed the Node version but revealed that jsdom is missing, which may impact testing or DOM manipulation tasks.

## Facts
- Node.js version is v22.22.3
- Node and npm are located in /Users/davec/.hermes/node/bin/
- jsdom is NOT installed (MODULE_NOT_FOUND)
- Virtual environments found in ~/.venvs include basic-memory-backfill, git-auto-commit, memory-server, and voice-translate

## Concepts
- Node.js runtime
- jsdom
- environment inspection
- Python virtual environments

## Files
- `/Users/davec/.hermes/node/bin/node`
- `/Users/davec/.hermes/node/bin/npm`

_Importance: 3 · Confidence: 1_
