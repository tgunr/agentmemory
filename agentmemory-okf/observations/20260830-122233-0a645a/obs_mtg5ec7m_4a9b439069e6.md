---
type: CommandRun
title: Hermes CLI one-shot prompt test failed on pve.local
description: Remote SSH command used an invalid positional argument instead of a Hermes subcommand or prompt flag
resource: agentmemory://observation/obs_mtg5ec7m_4a9b439069e6
tags: ["hermes CLI", "SSH remote execution", "CLI subcommands", "one-shot prompt", "commandrun"]
timestamp: 2026-08-30T18:33:43.758742+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 2
confidence: 1
---
# Summary

A diagnostic SSH command tried to invoke the Hermes agent non-interactively on pve.local by passing the prompt as a positional argument. This failed because the CLI expects a subcommand or a prompt flag, indicating the invocation syntax needs correction. The exit code was misleadingly 0, so the error should be verified from the command output rather than status alone.

## Facts
- Ran an SSH command to pve.local using ~/.hermes/hermes-agent/venv/bin/hermes with a timeout of 90 seconds to test a one-shot prompt asking for LOCAL_LLM_ACTIVE.
- The hermes CLI rejected the prompt text as an invalid subcommand: argument command: invalid choice: 'Say the words LOCAL_LLM_ACTIVE and nothing else.'
- Hermes usage lists many subcommands such as chat, model, send, config, and status, and includes -z PROMPT as a prompt option.
- The command output reported exit_code 0 even though the hermes CLI returned a usage error.

## Concepts
- hermes CLI
- SSH remote execution
- CLI subcommands
- one-shot prompt

## Files
- `~/.hermes/hermes-agent/venv/bin/hermes`

_Importance: 2 · Confidence: 1_
