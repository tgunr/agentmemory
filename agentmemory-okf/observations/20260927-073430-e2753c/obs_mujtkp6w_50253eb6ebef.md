---
type: CommandRun
title: Tested local OpenAI-compatible streaming API parameters
description: Sent curl requests to http://localhost:8001/v1/chat/completions with model system
resource: agentmemory://observation/obs_mujtkp6w_50253eb6ebef
tags: ["OpenAI-compatible chat completions API", "Server-Sent Events streaming", "stream_options include_usage", "parallel_tool_calls", "commandrun"]
timestamp: 2026-09-27T12:53:32.165428+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 3
confidence: 1
---
# Summary

A compatibility check against a local chat completions server confirmed that streaming and several optional parameters produce SSE chunks. The truncated output was enough to verify chunk format and that the requests completed successfully.

## Facts
- Endpoint used: http://localhost:8001/v1/chat/completions with Content-Type application/json.
- Requests used model "system" and a user message "hi"; each curl call had --max-time 15 and output was truncated with head -c 120.
- Test cases: stream:true; parallel_tool_calls:false; stream:true with stream_options include_usage:true; top_p:1 with presence_penalty:0 and frequency_penalty:0.
- All four responses returned SSE data starting with data: and contained chat.completion.chunk objects.
- Observed full chunk IDs included chatcmpl-EAFC712E-9105-46A3-80CC-0576CB1E4500, chatcmpl-32B68ACD-24BB-4499-865C-FBC010C17804, and chatcmpl-F11F16AA-F0D7-4F3F-8D18-99EE55E737C5; the parallel_tool_calls:false chunk ID began chatcmpl-F71D69C2-10D and was truncated.
- The parallel_tool_calls:false response showed a chunk with choices delta role assistant and index 0.
- Command exited with code 0 and no error.

## Concepts
- OpenAI-compatible chat completions API
- Server-Sent Events streaming
- stream_options include_usage
- parallel_tool_calls

_Importance: 3 · Confidence: 1_
