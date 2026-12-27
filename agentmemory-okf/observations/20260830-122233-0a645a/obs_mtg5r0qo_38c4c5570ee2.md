---
type: CommandRun
title: SSH probe of Hermes CLI on pve.local
description: Ran a one-shot Hermes CLI request via SSH and captured tail output
resource: agentmemory://observation/obs_mtg5r0qo_38c4c5570ee2
tags: ["SSH remote command execution", "Hermes CLI one-shot mode", "local LLM activation probe", "shell output piping with tail", "commandrun"]
timestamp: 2026-08-30T18:43:35.421951+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

An SSH command was run on pve.local to invoke the Hermes CLI in one-shot mode and request an exact marker response. The remote command returned success but no stdout was captured, so the expected marker could not be verified.

## Facts
- Command executed remotely via ssh pve.local after cd ~.
- Used ~/.hermes/hermes-agent/venv/bin/hermes -z with prompt "Reply with exactly the words LOCAL_LLM_ACTIVE and nothing else." and --cli.
- Command used timeout 180 and piped output through tail -20, with stderr merged into the pipe.
- Remote command exited with code 0 but produced empty output.

## Concepts
- SSH remote command execution
- Hermes CLI one-shot mode
- local LLM activation probe
- shell output piping with tail

_Importance: 3 · Confidence: 1_
