---
type: Search
title: Session search failed: session_id not found
description: Attempted session_search for session 20261029_233055_974394
resource: agentmemory://observation/obs_mvulyn9d_38eb298ce34d
tags: ["session_search", "session profile scoping", "session lookup error", "search"]
timestamp: 2026-10-30T06:45:36.190247+00:00
source: agentmemory
session_id: 20261030_014458_fc51f2
importance: 1
confidence: 1
---
# Summary

The session search request could not resolve the requested session in the current profile. This suggests the session ID is scoped to a different profile or does not exist, so retrieval must specify the correct profile or link.

## Facts
- Tool called: session_search with session_id 20261029_233055_974394.
- Response success was false with error: session_id not found in this profile: 20261029_233055_974394.
- The error advises passing the profile name if the session belongs to another profile, or using the @session profile/id link.

## Concepts
- session_search
- session profile scoping
- session lookup error

_Importance: 1 · Confidence: 1_
