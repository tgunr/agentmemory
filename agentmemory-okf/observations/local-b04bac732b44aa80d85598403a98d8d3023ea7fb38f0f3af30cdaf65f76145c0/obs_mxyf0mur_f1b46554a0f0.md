---
type: CommandRun
title: Hermes gateway ticket CLI help discovered
description: Terminal help for hermes gateway tickets and attach commands
resource: agentmemory://observation/obs_mxyf0mur_f1b46554a0f0
tags: ["Hermes gateway", "single-use tickets", "CLI help", "WebSocket client", "native HTTP", "commandrun"]
timestamp: 2026-12-22T08:01:41.043576+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 1
confidence: 1
---
# Summary

Ran combined terminal help commands for the Hermes gateway ticket and attach commands. The output documents how to mint or serve single-use tickets and attach a local WebSocket client, including lifecycle flags and exit codes. This is reference information for scripting gateway access without exposing credentials.

## Facts
- Combined command ran `hermes gateway tickets --help` and `hermes gateway attach --help`; it exited 0 with no error.
- `hermes gateway tickets` usage is `[-h] [--json] (--probe | --serve)`; `--probe` prints the protocol version and ticket purposes without starting a gateway, while `--serve` prints a hello line with the running gateway endpoint and answers each stdin JSON line containing an id and `native-http` purpose with one stdout single-use ticket until stdin closes.
- A tickets stdin line may add a profile for another profile the same gateway serves; purpose `interactive` is the WebSocket ticket for every profile that gateway serves. Tickets are credentials printed only for the calling process and never logged.
- `hermes gateway attach` usage is `[-h] [--json] [--start | --recover] [--timeout TIMEOUT]`; it prints the WebSocket URL of the gateway serving this profile and one single-use session ticket for a local client that dials `/api/ws` itself.
- The attach ticket expires 30 seconds after minting; `--json` emits one JSON result by default; `--start` starts the gateway when none serves this profile; `--recover` discovers first and starts or replaces an older Hermes gateway only when not ready; `--timeout` is the start deadline in seconds with default 60.
- Exit codes: 0 for attached or probe printed or serve ended at stdin EOF, 2 for invalid invocation, otherwise the exit code from `hermes gateway ensure` applies; neither tickets command starts a gateway, and `hermes gateway attach --start` is used for that.

## Concepts
- Hermes gateway
- single-use tickets
- CLI help
- WebSocket client
- native HTTP

_Importance: 1 · Confidence: 1_
