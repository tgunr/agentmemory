---
type: CommandRun
title: Checked hermes fallback add command help
description: Executed a terminal help command for hermes fallback add
resource: agentmemory://observation/obs_mxudxen1_823a1bb23008
tags: ["hermes CLI", "fallback add", "CLI help output", "shell PATH", "commandrun"]
timestamp: 2026-12-19T12:20:06.109104+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 2
confidence: 1
---
# Summary

The agent invoked the hermes CLI help command after updating PATH. The command succeeded but returned only a minimal usage message, indicating that no additional subcommand flags were documented in the help output.

## Facts
- Ran command: export PATH="$HOME/.hermes/bin:$PATH"; hermes fallback add --help >2>1 | head -20
- Output showed usage: hermes fallback add [-h]
- Help options listed only -h/--help for showing this help message and exiting
- Command completed with exit code 0 and no error

## Concepts
- hermes CLI
- fallback add
- CLI help output
- shell PATH

_Importance: 2 · Confidence: 1_
