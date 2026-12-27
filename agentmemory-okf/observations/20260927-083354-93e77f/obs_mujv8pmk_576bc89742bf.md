---
type: Error
title: Remote kernel protocol failure during affinity-sdk download
description: execute_code call killed after 144.61s with no output
resource: agentmemory://observation/obs_mujv8pmk_576bc89742bf
tags: ["remote kernel failure", "SDK download", "Affinity Studio", "error"]
timestamp: 2026-09-27T13:40:12.087011+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

The attempt to fetch and extract the Affinity Studio SDK JSLib archive failed due to a remote kernel protocol failure after roughly 145 seconds. No files were created or inspected because the call never completed. The operation may need to be retried with a longer timeout or split into separate download and unzip steps.

## Facts
- Command attempted to download https://sdk.affinity.studio/33000/JSLib.zip into /tmp/affinity-sdk and unzip it
- Remote kernel protocol failure; kernel killed, state lost
- Duration was 144.61 seconds before failure
- No stdout captured (0 bytes)
- tool_calls_made was 0, indicating the terminal call never completed

## Concepts
- remote kernel failure
- SDK download
- Affinity Studio

_Importance: 3 · Confidence: 1_
