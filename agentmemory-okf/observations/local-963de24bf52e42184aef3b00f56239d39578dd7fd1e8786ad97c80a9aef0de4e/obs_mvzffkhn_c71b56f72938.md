---
type: CommandRun
title: Inspected Hermes desktop deep-link resolver and protocol registration
description: Ran terminal commands to read hermes-open-target.ts and deep-link-protocol.ts
resource: agentmemory://observation/obs_mvzffkhn_c71b56f72938
tags: ["deep link normalization", "hermes:// protocol", "hash-router path resolution", "OS protocol registration", "commandrun"]
timestamp: 2026-11-02T15:41:39.320598+00:00
source: agentmemory
session_id: local-963de24bf52e42184aef3b00f56239d39578dd7fd1e8786ad97c80a9aef0de4e
importance: 5
confidence: 1
---
# Summary

Read the Hermes desktop deep-link normalization logic and electron protocol registration to understand how hermes:// URLs map to in-app hash-router paths and how OS-level protocol handling is controlled via environment variable.

## Facts
- hermes-open-target.ts defines normalizeHermesOpenString() which converts hermes:// deep links to hash-router paths
- Supported shapes: hermes://index-network/intent/1 → /index-network/intent/1; hermes://open/my-page?item=x → /my-page?item=x; hash-router paths /my-page?item=x
- Reserved deep-link hosts never treated as plugin routes: blueprint, chat, install, mcp, open, plugin, plugin-agent, plugin-desktop, settings
- Plugin deep-link hosts must match /^[a-z0-9][a-z0-9-]*$/ and not be in RESERVED_DEEP_LINK_KINDS
- Path safety blocks traversal (..), backslashes, and colons in the path segment
- deep-link-protocol.ts registers the hermes:// OS handler; HERMES_DESKTOP_SKIP_PROTOCOL_REGISTRATION=1 leaves OS registration untouched (used by E2E harnesses)

## Concepts
- deep link normalization
- hermes:// protocol
- hash-router path resolution
- OS protocol registration

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/lib/hermes-open-target.ts`
- `~/.hermes/hermes-agent/apps/desktop/electron/deep-link-protocol.ts`

_Importance: 5 · Confidence: 1_
