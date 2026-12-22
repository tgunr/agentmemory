---
type: FileRead
title: Read deeplink-routes.ts deep link resolver
description: Tool read_file on /home/davec/.hermes/hermes-agent/apps/desktop/src/lib/deeplink-routes.ts returned TypeScript source with DeepLinkPayload/DeepLinkAction types and resolveDeepLinkAction function
resource: agentmemory://observation/obs_mxuai8km_29c22bbd0f51
tags: ["deep link routing", "TypeScript union types", "hermes:// protocol handling", "fileread"]
timestamp: 2026-12-19T10:44:19.558763+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

The agent read the deeplink-routes.ts module, which defines how hermes:// deep links are parsed and resolved into actions. The file contains TypeScript interfaces and a resolver function handling plugin installs (including catalog and agent variants), skill installs, composer blueprints, connection completion, and ignore cases. This is core routing logic for the desktop app's deep link handling.

## Facts
- File path: /home/davec/.hermes/hermes-agent/apps/desktop/src/lib/deeplink-routes.ts
- Exports interface DeepLinkPayload with kind, name, params fields
- Exports union type DeepLinkAction with variants: plugin-install, plugin-catalog-install, skill-install, composer-blueprint, connection-done, ignore
- Exports function resolveDeepLinkAction(payload) that routes by payload.kind and payload.name
- Helper truthyParam normalizes string params to boolean with defaults
- plugin-install defaults enable=true, force=false, legacyHint=null
- plugin-agent variant sets legacyHint='agent'
- Catalog param takes precedence over repo for plugin install links
- Tool call status: ok, duration 32ms, no error

## Concepts
- deep link routing
- TypeScript union types
- hermes:// protocol handling

## Files
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/lib/deeplink-routes.ts`

_Importance: 5 · Confidence: 1_
