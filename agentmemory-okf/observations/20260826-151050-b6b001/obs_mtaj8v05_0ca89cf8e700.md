---
type: FileRead
title: Read agentmemory standalone bundle: version, tools registry, env, REST proxy config
description: Lines 1300-1420 of dist/standalone.mjs (version 0.9.27 build output)
resource: agentmemory://observation/obs_mtaj8v05_0ca89cf8e700
tags: ["TypeScript bundled output (dist/standalone.mjs)", "MCP tool registry concatenation", ".env parsing with quote and comment stripping", "environment variable precedence", "REST proxy with health probe fallback", "InMemoryKV fallback", "standalone persistence path", "fileread"]
timestamp: 2026-08-26T20:14:45.744878+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 4
confidence: 1
---
# Summary

The read covered the tail of the bundled standalone.mjs build, exposing version 0.9.27, the versioned MCP tool registries, ~/.agentmemory/.env loading precedence, and the REST proxy defaults and health-probe logic. These details matter because they define how the standalone server resolves configuration and whether it talks to a remote HTTP endpoint or falls back to in-process memory.

## Facts
- Bundled build version is 0.9.27 (src/version.ts region).
- getAllTools() concatenates CORE_TOOLS, V040_TOOLS, V050_TOOLS, V051_TOOLS, V061_TOOLS, V070_TOOLS, V073_TOOLS, V010_SLOTS_TOOLS.
- ENV_FILE is ~/.agentmemory/.env; loadEnvFile parses KEY=VALUE, skips blank/comment lines, strips surrounding single or double quotes, and strips inline " #" comments.
- getMergedEnv spreads loadEnvFile(), then process.env, then overrides, so real environment variables and explicit overrides take precedence over the .env file.
- getStandalonePersistPath returns STANDALONE_PERSIST_PATH or defaults to ~/.agentmemory/standalone.json.
- generateId(prefix) returns prefix + "_" + Date.now().toString(36) + "_" + first 12 chars of a UUID with dashes removed.
- REST proxy defaults: DEFAULT_URL http://localhost:3111, health probe timeout 2000 ms, call timeout 15000 ms, local-mode TTL 30000 ms.
- probeTimeoutMs() reads AGENTMEMORY_PROBE_TIMEOUT_MS; uses it only when finite and positive, otherwise falls back to 2000 ms.
- forceProxy() is true when AGENTMEMORY_FORCE_PROXY is "1" or "true".
- resolveEnvOrEmpty returns "" when the variable is unset or an unresolved ${...} placeholder, preventing literal template text from being sent.
- baseUrl() reads AGENTMEMORY_URL and strips trailing slashes; authHeader() reads AGENTMEMORY_SECRET and returns a Bearer authorization header when set.
- defaultLivezProbe issues GET {url}/agentmemory/livez with AbortSignal.timeout and returns ok/status/statusText; failure triggers fallback to a local InMemoryKV, and livezProbe is overridable/testable.

## Concepts
- TypeScript bundled output (dist/standalone.mjs)
- MCP tool registry concatenation
- .env parsing with quote and comment stripping
- environment variable precedence
- REST proxy with health probe fallback
- InMemoryKV fallback
- standalone persistence path

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 4 · Confidence: 1_
