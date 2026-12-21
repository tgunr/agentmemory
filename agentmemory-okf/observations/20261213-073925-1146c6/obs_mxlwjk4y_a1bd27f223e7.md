---
type: CommandRun
title: Tested agentmemory export API pagination and size limits
description: Three curl requests to local agentmemory export endpoint
resource: agentmemory://observation/obs_mxlwjk4y_a1bd27f223e7
tags: ["agentmemory export API", "API pagination", "response size limit", "curl testing", "HTTP 413", "commandrun"]
timestamp: 2026-12-13T13:51:17.170667+00:00
source: agentmemory
session_id: 20261213_073925_1146c6
importance: 5
confidence: 1
---
# Summary

The agentmemory export API rejects large unfiltered collections responses with HTTP 413 because they exceed the transport size limit. The tests confirmed that subset selection, collection pagination, and maxSessions narrowing allow successful HTTP 200 responses, making those query parameters necessary for exporting large memory datasets.

## Facts
- Endpoint tested: http://127.0.0.1:3111/agentmemory/export with Bearer authorization header.
- Query collections=sessions&collectionLimit=5&collectionOffset=0 returned HTTP 413 with oversized=true and 323 bytes.
- Error reported response size 66210073 bytes, over the 62914560-byte (~60 MiB) engine transport message limit.
- Error suggested narrowing via maxSessions/offset, paging via collectionLimit/collectionOffset, or selecting a subset via collections.
- Query collections=memories&collectionLimit=5&collectionOffset=0 returned HTTP 200 with 4326 bytes and hasMore=true in collectionPagination.
- Reported collection totals included memories=7219, insights=2135, facets=147, graphEdges=47396, graphNodes=33456, actions=13, actionEdges=1, and lessons=9.
- Query maxSessions=1&offset=0&collectionLimit=5&collectionOffset=0 returned HTTP 200 with 31475 bytes.
- The maxSessions=1 response included actionEdges and actions arrays, confirming session-range limiting works.
- Command completed successfully in 5158 ms with exit_code 0; temporary response body was written to /tmp/exp_try.txt.

## Concepts
- agentmemory export API
- API pagination
- response size limit
- curl testing
- HTTP 413

## Files
- `/tmp/exp_try.txt`

_Importance: 5 · Confidence: 1_
