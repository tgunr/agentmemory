---
type: CommandRun
title: Verified quick commands exist across Hermes configs
description: Checked ~/.hermes/config.yaml and both profiles for tq08, tq14, tq27, tq-stop
resource: agentmemory://observation/obs_mta0qasi_19caaa5243ad
tags: ["Hermes quick commands", "YAML config profiles", "command resolution across profiles", "commandrun"]
timestamp: 2026-08-26T11:36:26.656185+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 4
confidence: 1
---
# Summary

A terminal check confirmed that four quick commands (tq08, tq14, tq27, tq-stop) are defined identically in the global Hermes config and in both the default and systems profiles. This establishes the commands are available regardless of active profile, which matters for command resolution and profile behavior.

## Facts
- Global config at ~/.hermes/config.yaml contains quick_commands tq08, tq14, tq27, tq-stop
- Default profile at ~/.hermes/profiles/default/config.yaml contains the same quick_commands tq08, tq14, tq27, tq-stop
- Systems profile at ~/.hermes/profiles/systems/config.yaml contains the same quick_commands tq08, tq14, tq27, tq-stop
- Command exited with code 0; all three config locations parsed successfully with Python yaml.safe_load

## Concepts
- Hermes quick commands
- YAML config profiles
- command resolution across profiles

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 4 · Confidence: 1_
