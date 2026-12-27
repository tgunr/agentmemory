---
type: CommandRun
title: Himalaya folder list command failed
description: Attempted to list folders for default and Gmail accounts
resource: agentmemory://observation/obs_my15ktke_e4fafdb71250
tags: ["Himalaya CLI", "terminal command", "mail folder listing", "CLI subcommand discovery", "commandrun"]
timestamp: 2026-12-24T06:00:45.230428+00:00
source: agentmemory
session_id: local-18b81fc4d99aa5d057185e99bfeea9496f4e942dbf29e683432701473e067aa5
importance: 2
confidence: 1
---
# Summary

A terminal command tried to enumerate Himalaya mail folders for the default and Gmail accounts, but the installed CLI rejected 'folder' as an unrecognized subcommand. This blocks folder discovery until the correct Himalaya subcommand or help output is determined.

## Facts
- Ran /opt/homebrew/bin/himalaya folder list --account default and --account gmail from /tmp.
- Both commands returned: error: unrecognized subcommand 'folder'
- CLI usage shown as himalaya [OPTIONS] [COMMAND]; exit_code was 0 and tool status was ok.

## Concepts
- Himalaya CLI
- terminal command
- mail folder listing
- CLI subcommand discovery

_Importance: 2 · Confidence: 1_
