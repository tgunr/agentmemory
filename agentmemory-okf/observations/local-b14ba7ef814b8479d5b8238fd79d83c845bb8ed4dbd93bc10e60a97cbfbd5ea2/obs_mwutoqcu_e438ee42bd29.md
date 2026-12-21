---
type: Search
title: Search for HTTP server/router patterns in agentmemory src
description: Regex search over *.ts files for server, router, and listen usage
resource: agentmemory://observation/obs_mwutoqcu_e438ee42bd29
tags: ["Node.js HTTP server", "createServer / server.listen", "request handler routing", "OpenRouter provider", "codebase search", "search"]
timestamp: 2026-11-24T15:01:32.910704+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

This search mapped how HTTP serving is implemented in the agentmemory codebase. It confirmed the viewer uses Node's built-in createServer with a manual request handler and server.listen, rather than an Express router, while remaining matches were unrelated OpenRouter provider references and a path comment.

## Facts
- Search pattern was app\.|router\.|createServer|http\.|listen( across *.ts in /Users/davec/MCP_Local/agentmemory/src with limit 20.
- 9 total matches; the only real HTTP server is in src/viewer/server.ts, which imports createServer (line 2) and calls createServer(async (req, res) => {...}) at line 249.
- src/viewer/server.ts line 350 calls server.listen(currentPort, host); a comment notes currentPort is passed to listen() and stays 0 for some case.
- No Express-style app./router. usage was found; routing is handled by a raw Node HTTP server.
- Other matches are false positives: cursor/workspace.ts comment containing "router", providers/index.ts importing OpenRouterProvider and the OpenRouter chat completions URL, providers/embedding/index.ts importing OpenRouterEmbeddingProvider, and providers/embedding/openrouter.ts defining the embeddings API_URL.

## Concepts
- Node.js HTTP server
- createServer / server.listen
- request handler routing
- OpenRouter provider
- codebase search

## Files
- `/Users/davec/MCP_Local/agentmemory/src/viewer/server.ts`
- `/Users/davec/MCP_Local/agentmemory/src/hooks/cursor/workspace.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/index.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/embedding/index.ts`
- `/Users/davec/MCP_Local/agentmemory/src/providers/embedding/openrouter.ts`

_Importance: 3 · Confidence: 1_
