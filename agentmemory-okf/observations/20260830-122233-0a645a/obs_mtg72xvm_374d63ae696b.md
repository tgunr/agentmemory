---
type: CommandRun
title: llama-cpp server not running on pve.local
description: SSH diagnostic: port 8080 not listening, no llama_cpp.server process
resource: agentmemory://observation/obs_mtg72xvm_374d63ae696b
tags: ["service health check", "port listening check", "process monitoring", "llama-cpp server", "SSH remote diagnostics", "commandrun"]
timestamp: 2026-08-30T19:20:51.200167+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

A remote diagnostic command checked whether the llama-cpp inference server was listening on port 8080 and whether its process was active on pve.local. Both checks returned negative: port 8080 is not listening and no llama_cpp.server process exists, indicating the service is down or not started on the host.

## Facts
- Command executed via SSH to pve.local checking port 8080 and llama_cpp.server process
- ss/netstat reported "NOT LISTENING" for port 8080
- pgrep found no llama_cpp.server process; only the shell wrapper appeared
- Exit code 0, no error returned

## Concepts
- service health check
- port listening check
- process monitoring
- llama-cpp server
- SSH remote diagnostics

_Importance: 4 · Confidence: 1_
