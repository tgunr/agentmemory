---
type: CommandRun
title: himalaya envelope search failed
description: Terminal command execution error
resource: agentmemory://observation/obs_mwurijvo_9739680dcf55
tags: ["CLI configuration", "himalaya backend configuration", "commandrun"]
timestamp: 2026-11-24T14:00:45.348577+00:00
source: agentmemory
session_id: local-09d27c47d57cd6f403f5442e37959dad290f64bb3b42858ec91279078e371731
importance: 4
confidence: 1
---
# Summary

An attempt to search for envelopes using the himalaya CLI failed because the 'default' account lacks a configured backend matching the 'auto' setting. The tool suggests using --log-level for more details.

## Facts
- Command run: himalaya envelope search --account default --page-size 20 after 2026-11-22 and not flag seen
- Error: No backend matching `auto` is configured for this account
- Exit code: 1

## Concepts
- CLI configuration
- himalaya backend configuration

_Importance: 4 · Confidence: 1_
