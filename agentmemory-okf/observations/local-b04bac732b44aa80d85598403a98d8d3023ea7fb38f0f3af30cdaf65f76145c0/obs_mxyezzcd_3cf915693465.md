---
type: CommandRun
title: Hermes terminal command inspected shell environment and gateway status
description: post_tool_call hook, task local-b04bac73...
resource: agentmemory://observation/obs_mxyezzcd_3cf915693465
tags: ["environment variable passthrough", "Hermes runtime", "process inspection", "API key management", "commandrun"]
timestamp: 2026-12-22T08:01:10.573608+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 4
confidence: 1
---
# Summary

A terminal command was executed via the Hermes post_tool_call hook to inspect the running shell process tree and check hermes gateway status. The output revealed that numerous API key and token environment variables are being passed through the Hermes runtime with _HERMES_RUNTIME_PASSTHROUGH_* prefixes, using shell parameter expansion to indicate presence without exposing actual values. The command output was truncated before the hermes gateway status result could be observed.

## Facts
- Tool: terminal, duration 9086ms, status ok, no error
- Command: ps -o pid,ppid,cmd -p $$ ; echo ---; pstree -sp $$ 2>/dev/null | head -5; echo ---; hermes gateway status 2&>1 | head -25
- Shell PID 2838493, PPID 493143, running /usr/bin/bash -c with _HERMES_RUNTIME_PASSTHROUGH_* environment variable passthroughs
- Output includes environment variable names for BRAVE_API_KEY, BWS_ACCESS_TOKEN, CUA_API_KEY, ELEVENLABS_API_KEY, EXA_API_KEY, FIRECRAWL_API_KEY, HERMES_GOOGLE_*, HERMES_WEB_PASSWORD, KEENABLE_API_KEY, KILOCODE_API_KEY, LINKUP_API_KEY, MONID_API_KEY, OPENROUTER_API_KEY, OP_SERVICE_ACCOUNT_TOKEN, PARALLEL_API_KEY, QUERIT_API_KEY, SERPBASE_API_KEY, SERPER_API_KEY, SUBQ_API_KEY, TAVILY_API_KEY
- Variable values use shell expansion syntax (${VAR+x}, ${VAR-}) indicating presence/absence flags, not actual leaked credentials
- Output was truncated; hermes gateway status portion not visible

## Concepts
- environment variable passthrough
- Hermes runtime
- process inspection
- API key management

_Importance: 4 · Confidence: 1_
