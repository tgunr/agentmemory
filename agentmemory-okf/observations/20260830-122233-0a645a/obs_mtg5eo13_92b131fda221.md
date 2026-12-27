---
type: CommandRun
title: Tested Hermes one-shot chat invocation over SSH
description: Diagnosed whether hermes chat supports a one-shot prompt on pve.local
resource: agentmemory://observation/obs_mtg5eo13_92b131fda221
tags: ["Hermes CLI", "one-shot invocation", "argparse argument parsing", "SSH remote execution", "commandrun"]
timestamp: 2026-08-30T18:33:59.076204+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 2
confidence: 1
---
# Summary

The agent tested a remote Hermes CLI one-shot mode on pve.local to determine whether local LLM activation could be verified non-interactively. The command syntax was rejected before execution, so the test did not produce the expected marker output.

## Facts
- Ran an SSH command to pve.local that checked ~/.hermes/hermes-agent/venv/bin/hermes chat --help and then attempted a one-shot chat with timeout 120.
- Help output indicated a query argument for one-shot/eval invocations and listed --cli to force the classic prompt_toolkit REPL.
- The attempt used hermes chat -z with the prompt text to reply exactly LOCAL_LLM_ACTIVE, but argparse failed with unrecognized arguments: -z and the prompt string.
- The command result reported exit_code 0 despite the usage error, and no LOCAL_LLM_ACTIVE confirmation was returned.

## Concepts
- Hermes CLI
- one-shot invocation
- argparse argument parsing
- SSH remote execution

## Files
- `~/.hermes/hermes-agent/venv/bin/hermes`

_Importance: 2 · Confidence: 1_
