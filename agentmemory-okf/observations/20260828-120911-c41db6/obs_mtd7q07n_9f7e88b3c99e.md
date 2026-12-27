---
type: CommandRun
title: Hermes CLI config inspected for computer-use toolset
description: post_tool_call hook checking Hermes configuration state
resource: agentmemory://observation/obs_mtd7q07n_9f7e88b3c99e
tags: ["Hermes CLI configuration", "computer_use toolset", "CUA (Computer-Use Agent)", "commandrun"]
timestamp: 2026-08-28T17:15:28.784716+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A diagnostic command was run to inspect Hermes CLI configuration for computer-use / CUA toolset support. The active toolsets are hermes-cli and web, but computer_use entries exist in the config file, suggesting computer-use capability may be configured but not surfaced by the toolsets listing.

## Facts
- hermes config get toolsets returns: hermes-cli, web
- hermes binary located at /Users/davec/.pyenv/shims/hermes
- Multiple config backup files exist in ~/.hermes/profiles/default/
- computer_use appears at lines 985, 1019, 1108 in /Users/davec/.hermes/config.yaml
- grep for computer|cua|toolset in config returned no matches beyond the toolsets list

## Concepts
- Hermes CLI configuration
- computer_use toolset
- CUA (Computer-Use Agent)

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.pyenv/shims/hermes`

_Importance: 5 · Confidence: 1_
