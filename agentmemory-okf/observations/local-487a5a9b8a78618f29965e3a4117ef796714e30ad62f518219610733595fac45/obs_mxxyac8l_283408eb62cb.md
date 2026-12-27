---
type: discovery
title: Inventory of ~/.hermes backups and state.db files
description: Terminal listing of backup directories and *.bak* globs
resource: agentmemory://observation/obs_mxxyac8l_283408eb62cb
tags: ["backup inventory", "hermes config management", "state.db", "discovery"]
timestamp: 2026-12-22T00:13:20.373244+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

A terminal listing enumerated backup artifacts under ~/.hermes/backups and ~/.hermes/*.bak*. The directory contains many timestamped config backups, project/state DB backups, and a large pre-restructure git bundle, indicating a heavily versioned configuration history. Output was truncated before fully showing state.db details.

## Facts
- ~/.hermes/backups/ contains subdirectories: config, profiles, develop-delete-20261001_141619, apple-fm-switch-20261009_025815, hermes-agent-stashes-20261030, launchagents-retired-20261217, plus files like ai.hermes.webui.plist.bak.20261022092439, config-interpreter-manifest JSONs, config.yaml.bak-interpreter files, and a 749MB hermes-agent-pre-restructure bundle
- ~/.hermes/ root holds numerous config.yaml.bak* variants (dated Aug-Dec 2026) including pre-ollama-cleanup, tqrestore, vision, browserfix, external-dirs, naspath, audit-context backups
- Other backed-up state files: email-triage-lastrun.txt.bak, mail-triage-state.json.bak-20261219, projects.db.bak-20261101 (predelete/zerosess), and a large state.db* file (output truncated)
- Command exited successfully (status ok, no error)

## Concepts
- backup inventory
- hermes config management
- state.db

## Files
- `~/.hermes/backups`
- `~/.hermes/config.yaml`
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
