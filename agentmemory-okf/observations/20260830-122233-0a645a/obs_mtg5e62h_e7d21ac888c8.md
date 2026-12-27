---
type: CommandRun
title: Verified Hermes model config on pve.local via SSH
description: Remote status check confirming active model and provider; no dashboard logs found
resource: agentmemory://observation/obs_mtg5e62h_e7d21ac888c8
tags: ["Hermes agent status check", "model configuration", "custom endpoint provider", "journalctl service logs", "SSH remote execution", "commandrun"]
timestamp: 2026-08-30T18:33:35.795267+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 2
confidence: 1
---
# Summary

An SSH command to pve.local ran a status check on the hermes agent and filtered for model/provider/base config lines. It confirmed the active model is a Qwen2.5 14B GGUF served through a custom endpoint, but the dashboard service journal was empty, so the change could not be confirmed via logs.

## Facts
- hermes status reports Model: /home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- Provider is set to Custom endpoint
- Browserbase is not set (not configured)
- journalctl --user -u hermes-dashboard.service -n 15 --no-pager returned "No entries", so no log evidence the gateway picked up the new model

## Concepts
- Hermes agent status check
- model configuration
- custom endpoint provider
- journalctl service logs
- SSH remote execution

## Files
- `/home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 2 · Confidence: 1_
