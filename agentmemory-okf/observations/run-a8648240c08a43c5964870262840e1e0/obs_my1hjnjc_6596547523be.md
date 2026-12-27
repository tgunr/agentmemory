---
type: CommandRun
title: Music unified log query on mini.local
description: Remote log show for Music process captured an AV route configuration update
resource: agentmemory://observation/obs_my1hjnjc_6596547523be
tags: ["Apple Unified Logging", "log show predicate", "Music app diagnostics", "AVFoundation routing", "AVFigRoutingContext route configuration", "endpoint descriptor change", "SSH remote log inspection", "commandrun"]
timestamp: 2026-12-24T11:35:46.152142+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

A remote unified-log query on mini.local targeted the Music process for a five-second window. The only retained log line reported an AV output context route configuration update triggered by an endpoint descriptor change. This may point to audio routing or device-change activity in Music.

## Facts
- Executed an SSH command to mini.local running /usr/bin/log show for 2026-12-24 03:29:15 through 2026-12-24 03:29:20 with compact info style and a process predicate for Music.
- Filtered log output excluded SiriRepresentation, MPCExternalPlayback, MusicKit:Model, com.apple.network, CFNetwork, LocalAuthentication, coreauthd, SOD returned, and MusicKit:Siri messages, then limited results to 80 lines.
- The retained entry came from Music[34799:20cb189] and reported AVOutputContext (FigRoutingContext) AVFigRoutingContextRouteConfigUpdated with routeConfigUpdateID=1565263228, reason=configUpdateReasonEndpointDescriptorChanged, context=0x7bc52acd70, errorString=(null), and a redacted deviceID.
- The terminal command completed successfully with status ok and no error in 5059 ms.

## Concepts
- Apple Unified Logging
- log show predicate
- Music app diagnostics
- AVFoundation routing
- AVFigRoutingContext route configuration
- endpoint descriptor change
- SSH remote log inspection

_Importance: 3 · Confidence: 1_
