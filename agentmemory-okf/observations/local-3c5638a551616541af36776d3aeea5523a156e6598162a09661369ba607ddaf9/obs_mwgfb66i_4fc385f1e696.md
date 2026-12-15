---
type: Error
title: Skill update failed: Description length constraint
description: Attempted to patch 'macos-integrations' skill description
resource: agentmemory://observation/obs_mwgfb66i_4fc385f1e696
tags: ["skill schema constraints", "string length validation", "index truncation", "error"]
timestamp: 2026-11-14T13:10:19.135201+00:00
source: agentmemory
session_id: local-3c5638a551616541af36776d3aeea5523a156e6598162a09661369ba607ddaf9
importance: 4
confidence: 1
---
# Summary

An attempt to update the 'macos-integrations' skill description failed because the content exceeded the 60-character limit required for the skill index. The system requires longer details to be moved into the skill body instead of the index.

## Facts
- The operation to patch 'macos-integrations' failed due to a validation error.
- The new description string was 63 characters long.
- Skill index descriptions must be <= 60 characters.
- Constraints for index descriptions: one sentence, trigger first, ends with a period, no category repetition.

## Concepts
- skill schema constraints
- string length validation
- index truncation

_Importance: 4 · Confidence: 1_
