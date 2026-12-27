---
type: CommandRun
title: Inspected mirror-okf.sh export pipeline and Hermes agentmemory MCP configs
description: Diagnostic check of the OKF mirror hook script and agentmemory server settings across Hermes profiles
resource: agentmemory://observation/obs_mxvy2goo_d15ae96ffbdc
tags: ["OKF (Open Knowledge Format) export mirror", "iii file-based KV store direct read", "HTTP export paging with 413 backoff", "agentmemory MCP server config", "Hermes profiles / config.yaml", "ZFS local bundle build", "commandrun"]
timestamp: 2026-12-20T14:31:40.526506+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 3
confidence: 1
---
# Summary

The script inspection confirmed the mirror hook's two-tier export strategy: direct reading of the iii file-based KV store with HTTP paging as fallback, plus a transfer stage to pve.local. The profile sweep showed agentmemory is consistently pointed at the standalone build on port 3111 except in the develop profile, where it is disabled.

## Facts
- mirror-okf.sh is a hook script whose PRIMARY path reads the iii file-based KV store directly (one JSON value plus an 8-byte trailer per file, parsed with raw_decode) and an HTTP FALLBACK using GET /agentmemory/export, documented as the only export method in v0.9.33.
- The script writes merged export JSON to a mktemp file (/tmp/okf-export-merged-XXXXXX) and uses page temp files, with CHUNK=1000 sessions per export page that is adaptively halved on HTTP 413; direct_export() and http_export() are separate functions and failure falls back from direct to HTTP paging.
- Failure paths print EXPORT_FAILED (exit 1 after removing temp files) or BRIDGE_FAILED (could not transfer export to pve.local, /tmp/okf-export-merged-$$.json); the export is streamed to pve.local and the bundle built locally via ZFS I/O.
- /Volumes/AI/agentmemory/dist/standalone.mjs exists: 49690 bytes, owner davec, mode -rwx------, dated Aug 23 04:19.
- MCP server 'agentmemory' is enabled in ctc, default, desktop, documents, free, mini, systems and the root ~/.hermes/config.yaml, and disabled only in develop; all use command CP_Local/agentmemory/dist/standalone.mjs with AGENTMEMORY_URL=http://10.1.2.1:3111.

## Concepts
- OKF (Open Knowledge Format) export mirror
- iii file-based KV store direct read
- HTTP export paging with 413 backoff
- agentmemory MCP server config
- Hermes profiles / config.yaml
- ZFS local bundle build

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/Volumes/AI/agentmemory/dist/standalone.mjs`

_Importance: 3 · Confidence: 1_
