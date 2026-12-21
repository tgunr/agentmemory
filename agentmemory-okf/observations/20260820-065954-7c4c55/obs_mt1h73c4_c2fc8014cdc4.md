---
type: CommandRun
title: Checked GitHub metadata for five "OpenWarp"/warp candidate repos
description: Resolved which repos are forks, their parents, and descriptions via GitHub API
resource: agentmemory://observation/obs_mt1h73c4_c2fc8014cdc4
tags: ["GitHub API repository lookup", "fork parent lineage", "OpenWarp project identification", "curl piped to python3 JSON parsing", "warpdotdev/warp", "zerx-lab/zap", "commandrun"]
timestamp: 2026-08-20T12:07:28.415800+00:00
source: agentmemory
session_id: 20260820_065954_7c4c55
importance: 4
confidence: 1
---
# Summary

The agent probed the GitHub API for five candidate repositories matching the "OpenWarp" naming to identify the correct upstream project. Two distinct lineages exist: jjhiza/OpenWarp (fork of warpdotdev/warp, an agentic dev environment) and the jiangplus/luis-keny forks (of zerx-lab/zap, an open-source warp-based client). zerx-lab/warp has moved and OpenWarp/test-repo does not exist, ruling those out as research targets.

## Facts
- jjhiza/OpenWarp is a fork with parent warpdotdev/warp; description: "OpenWarp is an agentic development environment, born out of the terminal."
- jiangplus/openwarp is a fork with parent zerx-lab/zap; description: "OpenWarp is a free version of the open source client based on warp"
- zerx-lab/warp returned ERROR: Moved Permanently (repo renamed/moved)
- luis-keny/openWarp is a fork with parent zerx-lab/zap, same description as jiangplus/openwarp
- OpenWarp/test-repo returned ERROR: Not Found
- Command exit code 0; curl output was piped to python3 for JSON parsing (flagged HIGH by security scan as pipe-to-interpreter, auto-approved)

## Concepts
- GitHub API repository lookup
- fork parent lineage
- OpenWarp project identification
- curl piped to python3 JSON parsing
- warpdotdev/warp
- zerx-lab/zap

_Importance: 4 · Confidence: 1_
