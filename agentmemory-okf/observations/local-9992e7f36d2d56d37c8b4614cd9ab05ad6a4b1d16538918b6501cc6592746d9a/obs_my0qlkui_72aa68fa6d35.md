---
type: CommandRun
title: Checked profiles for Google Calendar credentials and CLI tools
description: Reconnaissance across Hermes profiles and bin directory
resource: agentmemory://observation/obs_my0qlkui_72aa68fa6d35
tags: ["Google Calendar", "MCP tokens", "Hermes profiles", "CLI tools", "commandrun"]
timestamp: 2026-12-23T23:01:26.346937+00:00
source: agentmemory
session_id: local-9992e7f36d2d56d37c8b4614cd9ab05ad6a4b1d16538918b6501cc6592746d9a
importance: 3
confidence: 1
---
# Summary

A shell reconnaissance command searched Hermes profiles for Google Calendar or token credentials and checked for gws and himalaya CLIs. It found MCP token directories only in ctc and systems profiles, but no directly matching Google Calendar credential files, and neither gws nor himalaya is available.

## Facts
- Profiles ctc and systems contain mcp-tokens directories; default and free do not list matching token files.
- The find search returned plugin catalog YAMLs and calendar-related skill directories, but no Google token or client secret files.
- ~/.hermes/bin contains tirith, uv, and uvx; gws is not installed.
- himalaya is not installed, and the command exited 1 because command -v himalaya failed.

## Concepts
- Google Calendar
- MCP tokens
- Hermes profiles
- CLI tools

## Files
- `/home/davec/.hermes/profiles`

_Importance: 3 · Confidence: 1_
