---
type: file_edit
title: Updated hermes-desktop SKILL.md cold IPC and MCP notes
description: skill_manage patch to SKILL.md for the hermes-desktop skill
resource: agentmemory://observation/obs_mxmakike_fedc1187d804
tags: ["passive IPC cold reads", "Electron main process", "cloud sign-in IPC envelope", "lazy MCP tool discovery", "mcp_servers", "MCP schema cache", "file_edit"]
timestamp: 2026-12-13T20:23:56.414700+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

Updated the hermes-desktop skill's SKILL.md to clarify that passive cold IPC reads are expected before the cold-envelope fix but should be absent after a rebuild, including exact code markers and warnings against dialing or retrying. It also added guidance for attributing serial per-profile MCP tool-discovery delays and a lazy mcp_servers lever backed by per-profile schema cache. These changes keep troubleshooting documentation aligned with the implemented cold-envelope behavior and boot performance levers.

## Facts
- skill_manage applied 2 successful patches to SKILL.md for skill hermes-desktop, with operations_applied set to 2.
- Updated passive cold-read documentation: machine-version fan-out probes remotes passively before sockets exist; main refuses cold-dial via assertNotPassiveSpawn in electron/host-backend-singleton.ts; PassiveColdError and isPassiveColdError mark rejections; withCloudSignInSentinel maps them to an { hermesIpc: 'cold' } envelope using ipcCold() in shared/cloud-signin-ipc.ts; preload unwrapCloudSignInIpc makes the renderer reject with the same message as before.
- Expected after the fix ships or rebuilds: zero Passive read lines and zero stack traces in the launch log. If they persist, the running app predates the fix, so rebuild and relaunch are required or check for a genuinely new unmapped Passive read source; the message prefix is the marker and covers any call site throwing it. Never fix this by dialing the remote or retrying harder.
- The patch replaces older guidance that the renderer mapped the rejection to unknown and Electron logged rejected IPC handler stacks, with the newer envelope approach modeled on ExpectedApiNotFound and a same-message rejection passed through apps/shared preload.
- Added MCP boot-latency attribution: grep "MCP tool discovery finished for profile" ~/.hermes/logs/agent.log; per-profile discovery is serial at about 2-24 s each, about 80 s for the 7-profile fleet, and is gateway work the desktop cannot shrink, so a black window during one gateway cold start is expected.
- Added the fleet-wide lever of lazy: true on each mcp_servers entry in every profile so tools register from that profile's cache/mcp_schema_cache.json instead of respawning servers at boot, with first use spawning; see hermes-agent references/native-mcp.md "Lazy tool-manifest caching" for TTL caveats before promising a number.

## Concepts
- passive IPC cold reads
- Electron main process
- cloud sign-in IPC envelope
- lazy MCP tool discovery
- mcp_servers
- MCP schema cache

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
