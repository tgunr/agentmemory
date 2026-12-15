---
type: CommandRun
title: List temporary directory contents
description: Recursive listing of /tmp
resource: agentmemory://observation/obs_mxaleyxu_1e7c27ca5eda
tags: ["filesystem inspection", "log files", "tmp directory", "commandrun"]
timestamp: 2026-12-05T15:54:19.362171+00:00
source: agentmemory
session_id: local-6f8a698d48ef5e60fbeb7df972c1463302f6b4f2c90fcd2a473e5f09773261d6
importance: 2
confidence: 1
---
# Summary

The user executed a recursive directory listing of /tmp to inspect available files. This revealed various log files and socket files, which may be relevant for debugging or system state investigation.

## Facts
- The /tmp directory contains several log files including 10gb-routes.log and custom_routes_20261205.log
- Presence of agentmemory.stderr.log and agentmemory.stdout.log
- Presence of node-compile-cache for Node.js v22.22.3-arm64
- Presence of various service logs like boxtap-printserver and keep-imcp-alive

## Concepts
- filesystem inspection
- log files
- tmp directory

## Files
- `/tmp/10gb-routes.log`
- `/tmp/agentmemory.stderr.log`
- `/tmp/agentmemory.stdout.log`
- `/tmp/custom_routes_20261205.log`

_Importance: 2 · Confidence: 1_
