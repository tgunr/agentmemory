---
type: CommandRun
title: Ollama model list query failed with JSON decode error
description: Terminal command polling http://127.0.0.1:11434/api/tags after 120s sleep
resource: agentmemory://observation/obs_mwupyb11_7f9e4a3338cf
tags: ["terminal command pipeline", "JSON parsing error", "Ollama API", "exit code masking in pipelines", "commandrun"]
timestamp: 2026-11-24T13:17:01.141294+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

A terminal command slept for 120 seconds then queried the Ollama API at localhost:11434 to list models, piping curl output into python3 to parse and print model names. Python received empty or malformed input and crashed with JSONDecodeError, but the pipeline masked this because exit_code 0 came from head rather than the failing curl/python stages. Despite status ok/is_error false, the run failed and must be re-executed without piping to diagnose the true Ollama response and exit code.

## Facts
- Command: sleep 120; curl -s --max-time 15 http://127.0.0.1:11434/api/tags | python3 -c "import sys,json; d=json.load(sys.stdin); [print(m['name']) for m in d.get('models',[])]" 2&1 | head -20
- Tool: terminal, duration 155102ms (~2min 35s), task_id local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
- Python raised json.decoder.JSONDecodeError: Expecting value at line 1 column 1 (char 0), indicating empty or invalid stdin from curl
- Reported exit_code 0 is from head (last pipeline command), not from curl or python; actual command stage failed
- Top-level status field says ok and is_error false, but tool_output contains failure indicators; treat run as FAILED
- Hint instructs re-running without pipe to obtain the real exit code and full untruncated output

## Concepts
- terminal command pipeline
- JSON parsing error
- Ollama API
- exit code masking in pipelines

_Importance: 5 · Confidence: 1_
