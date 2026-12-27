---
type: CommandRun
title: Verified imessage-exporter installation via Homebrew
description: Terminal command checked multiple locations for the imessage-exporter binary
resource: agentmemory://observation/obs_mu5oof2r_a13c0ef1509c
tags: ["Homebrew package management", "CLI tool verification", "imessage-exporter", "commandrun"]
timestamp: 2026-09-17T15:27:41.136819+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 3
confidence: 1
---
# Summary

Ran a discovery command to locate imessage-exporter on the system. The tool is installed via Homebrew with the binary at /opt/homebrew/bin/imessage-exporter and package files under /opt/homebrew/opt/imessage-exporter and /opt/homebrew/Cellar/imessage-exporter. It is not installed as a global npm package. This confirms the CLI tool is available for subsequent use.

## Facts
- imessage-exporter binary exists at /opt/homebrew/bin/imessage-exporter
- Homebrew prefix for imessage-exporter is /opt/homebrew/opt/imessage-exporter
- Package also present in /opt/homebrew/Cellar/imessage-exporter
- No global npm installation of imessage-exporter (npm ls -g returned empty)
- Command exit code was 0

## Concepts
- Homebrew package management
- CLI tool verification
- imessage-exporter

## Files
- `/opt/homebrew/bin/imessage-exporter`
- `/opt/homebrew/opt/imessage-exporter`
- `/opt/homebrew/Cellar/imessage-exporter`

_Importance: 3 · Confidence: 1_
