---
type: conversation
title: Consolidated AgentMemory to single pve instance at 10.1.2.1:3111
description: post_tool_use hook output describing migration from local mini AgentMemory to pve remote store
resource: agentmemory://observation/obs_mxvyb734_455dc6b8b84a
tags: ["AgentMemory consolidation", "SSH loopback tunnel LaunchAgent", "Hermes native memory provider", "MCP server configuration", "OKF mirror HTTP paging", "conversation"]
timestamp: 2026-12-20T14:38:28Z
source: agentmemory
session_id: hermes-6159cf81c8631e99e7c0c1e2c4dfcb93135b89e19e4f33a37aac06d464ee8a55
importance: 8
confidence: 1
---
# Summary

All AgentMemory traffic on mini was redirected to the pve host at 10.1.2.1:3111 via an SSH loopback tunnel LaunchAgent. The local iii engine was stopped, its wrapper was made fail-fast, MCP configs were unified to the standalone.mjs command, mini's unique session delta was imported into pve (now 10,722 sessions), and mirror-okf.sh was switched to the pve HTTP export API. Live verification confirmed pve serves 3111, the native provider round-trips correctly, and the observer is writing observations to pve.

## Facts
- pve instance at 10.1.2.1:3111 is now the only AgentMemory in use; local mini engine stopped
- Stopped local AgentMemory on mini: iii --config /Volumes/AI/agentmemory/iii-config.yaml, pid 15343 plus dist/index.mjs worker; LaunchAgent left disabled
- Patched /Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh so it fails fast instead of auto-starting a local engine when 3111 is missing
- Added com.davec.agentmemory-tunnel LaunchAgent: ssh -N -L 127.0.0.1:3111→pve:3111 -L 127.0.0.1:3113→pve:3113 pve.local, KeepAlive, because Hermes native provider only accepts https or loopback http
- Merged 27 sessions / 392 observations delta from mini API to pve via POST /agentmemory/import with strategy: skip; pve now holds 10,722 sessions
- Fixed mcp_servers.agentmemory.command to /Volumes/AI/agentmemory/dist/standalone.mjs in ~/.hermes/config.yaml and all 8 profile configs; URL already http://10.1.2.1:3111
- Patched mirror-okf.sh to skip direct local-store read (now a frozen archive) and use HTTP paging path against pve v0.9.33 export API
- Verified: 127.0.0.1:3111/agentmemory/livez returns pve instance; ssh listening not iii; pgrep iii --config empty
- Native provider round-trip succeeded: saved mem_mxvy5e0x_98b60791e088 and memory_search found it stored in pve; observer returning 201s

## Concepts
- AgentMemory consolidation
- SSH loopback tunnel LaunchAgent
- Hermes native memory provider
- MCP server configuration
- OKF mirror HTTP paging

## Files
- `/Volumes/AI/agentmemory/iii-config.yaml`
- `/Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh`
- `/Volumes/AI/agentmemory/dist/standalone.mjs`
- `~/.hermes/config.yaml`
- `mirror-okf.sh`

_Importance: 8 · Confidence: 1_
