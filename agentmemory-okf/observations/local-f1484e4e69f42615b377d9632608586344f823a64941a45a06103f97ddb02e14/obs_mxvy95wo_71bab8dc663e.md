---
type: file_edit
title: Patched agentmemory-wrapper.sh to require existing AgentMemory listener
description: Replaced local iii-engine auto-start with fail-fast check on 127.0.0.1:3111
resource: agentmemory://observation/obs_mxvy95wo_71bab8dc663e
tags: ["AgentMemory single instance", "ssh tunnel fail-fast", "iii-engine", "wrapper script patching", "代理内存单实例", "file_edit"]
timestamp: 2026-12-20T14:36:53.160016+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 7
confidence: 1
---
# Summary

A Python script edited the agentmemory wrapper shell script to stop auto-starting a local iii-engine. It now requires an existing AgentMemory listener on localhost port 3111 (the pve ssh tunnel), failing fast with an error if the tunnel is down. A backup was made and the script passed syntax validation.

## Facts
- Modified /Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh via execute_code
- Created timestamped backup .bak-am-pve-YYYYMMDD-HHMMSS before editing
- Replaced block between '# Start iii-engine if not running' and '# The agentmemory REST service MUST already be running'
- New block checks for listener on TCP:3111; writes PID to $III_PIDFILE if present, exits 1 with error if absent
- Rationale: AgentMemory is single instance on pve (10.1.2.1:3111) reached via ssh tunnel com.davec.agentmemory-tunnel (127.0.0.1:3111); missing listener means tunnel down, fail fast instead of reviving second instance
- Wrapper length changed 4050 -> 3943 bytes; bash -n syntax check returned SYNTAX_OK

## Concepts
- AgentMemory single instance
- ssh tunnel fail-fast
- iii-engine
- wrapper script patching
- 代理内存单实例

## Files
- `/Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh`

_Importance: 7 · Confidence: 1_
