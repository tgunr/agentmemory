---
type: CommandRun
title: h11 LocalProtocolError in llama proxy log on pve.local
description: SSH tail of /tmp/llama_proxy.log revealed HTTP Content-Length mismatch
resource: agentmemory://observation/obs_mtk9ph8s_859c4b08ea32
tags: ["h11 LocalProtocolError", "httpcore", "HTTP Content-Length mismatch", "llama proxy", "SSH log inspection", "commandrun"]
timestamp: 2026-09-02T15:45:26.665395+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH command was used to inspect the last 20 lines of /tmp/llama_proxy.log on pve.local. The log contains a Python traceback showing an h11 LocalProtocolError ("Too little data for declared Content-Length") raised while sending an HTTP request body through httpcore in a Python 3.11 virtualenv. This indicates an HTTP protocol mismatch where less data was sent than declared in the Content-Length header, likely originating from the llama proxy service.

## Facts
- Executed: ssh pve.local 'tail -20 /tmp/llama_proxy.log 2>/dev/null || echo "no log"'
- Log contains h11._util.LocalProtocolError: Too little data for declared Content-Length
- Traceback path: /home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/httpcore/_sync/http11.py
- Traceback path: /home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/h11/_connection.py
- Traceback path: /home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/h11/_writers.py
- Command exit code: 0, error: null

## Concepts
- h11 LocalProtocolError
- httpcore
- HTTP Content-Length mismatch
- llama proxy
- SSH log inspection

## Files
- `/tmp/llama_proxy.log`
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/httpcore/_sync/http11.py`
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/h11/_connection.py`
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/h11/_writers.py`

_Importance: 5 · Confidence: 1_
