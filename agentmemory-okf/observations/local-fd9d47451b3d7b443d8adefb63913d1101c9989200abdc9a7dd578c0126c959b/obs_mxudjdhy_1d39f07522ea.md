---
type: CommandRun
title: Ollama benchmark attempt failed with JSON decode error after timeout
description: Tried to score qwen3:8b against the extracted agentmemory system prompt via localhost:11434
resource: agentmemory://observation/obs_mxudjdhy_1d39f07522ea
tags: ["Ollama chat completions API", "system prompt extraction", "memory compression", "shell one-liner scripting with node -e", "JSON decode error on empty response", "request timeout / curl -m", "commandrun"]
timestamp: 2026-12-19T12:09:11.446445+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

An attempt to benchmark the local qwen3:8b model against the agentmemory system prompt stalled because the Ollama call exceeded its 300-second curl timeout, returning an empty or non-JSON body that the parser rejected. The failure is most likely a slow inference on the 1698-char prompt rather than a malformed request.

## Facts
- Ran in /opt/mcp/agentmemory and located the system prompt in dist/index.mjs via lastIndexOf of "You are a memory compression engine" (start index 357165), writing 1698 chars to /tmp/am_sys.txt
- Built /tmp/am_req.json (2112 bytes) with model qwen3:8b, max_tokens 512, stream false, using the extracted system prompt plus a sample user message containing a read_file output for /home/davec/.hermes/config.yaml
- Posted to http://localhost:11434/v1/chat/completions with curl -m 300; elapsed wall time was 5m0.054s, so the request hit the 300s cap
- Response body was not valid JSON: python json.load failed with JSONDecodeError: Expecting value: line 1 column 1 (char 0), causing exit code 1
- The command was flagged for script execution via -e/-c and auto-approved by a previously saved 'always' approval

## Concepts
- Ollama chat completions API
- system prompt extraction
- memory compression
- shell one-liner scripting with node -e
- JSON decode error on empty response
- request timeout / curl -m

## Files
- `/opt/mcp/agentmemory/dist/index.mjs`
- `/tmp/am_sys.txt`
- `/tmp/am_req.json`
- `/home/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
