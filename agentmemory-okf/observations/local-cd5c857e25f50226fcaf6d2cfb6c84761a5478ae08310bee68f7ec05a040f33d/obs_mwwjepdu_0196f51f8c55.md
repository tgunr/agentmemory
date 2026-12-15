---
type: CommandRun
title: Environment Discovery: Node.js Paths
description: Searching for available Node.js binaries and justfile usage
resource: agentmemory://observation/obs_mwwjepdu_0196f51f8c55
tags: ["Node.js runtime environments", "nvm", "homebrew", "justfile", "commandrun"]
timestamp: 2026-11-25T19:49:21.282292+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 1
---
# Summary

The system scanned for available Node.js executables across various managers (Homebrew, NVM, Hermes, fnm) to determine the runtime environment. It also inspected the justfile to understand how Node is utilized in the local development workflow.

## Facts
- Multiple Node.js installations detected: Hermes (.hermes/node/bin/node), Local (.local/bin/node), Homebrew (/opt/homebrew/bin/node v26.8.2), NVM (v20.19.1, v23.9.0)
- Hermes-specific node version: 26.12.1 (darwin-arm64)
- justfile contains several node-based script executions for electron-runtime, workspace-checks, whatsapp-bridge tests, and icon generation

## Concepts
- Node.js runtime environments
- nvm
- homebrew
- justfile

## Files
- `justfile`

_Importance: 3 · Confidence: 1_
