---
type: Search
title: Search for config_set command definitions in CLI
description: Searched *.py for cmd_config_set/config_set/add_parser set patterns
resource: agentmemory://observation/obs_muo2f0qv_41742c0614bf
tags: ["argparse subparsers", "CLI command registration", "configuration management", "search"]
timestamp: 2026-09-30T12:12:08.452073+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 4
confidence: 1
---
# Summary

A file search was run to locate Python definitions for configuration-setting commands in the Hermes CLI. Results show the config subcommand defines a "set" parser in config.py, while peer.py defines a peer "add" command aliased as "set". This confirms how CLI subparsers are registered for config and peer management.

## Facts
- Search path: /Users/davec/.hermes/hermes-agent/hermes_cli
- Total matches: 42 across multiple files
- config.py line 27: config_subparsers.add_parser("set", help="Set a configuration value")
- config.py config_set takes optional key and value arguments plus --force flag
- peer.py line 448: peer_sub.add_parser("add", aliases=["set"], ...) registers peer add with "set" alias
- config_get subparser defined at line 20 with --raw and --json flags

## Concepts
- argparse subparsers
- CLI command registration
- configuration management

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/subcommands/config.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/subcommands/peer.py`

_Importance: 4 · Confidence: 1_
