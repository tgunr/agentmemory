---
type: Error
title: skill_manage patch on voipms-sms failed due YAML frontmatter parse error
description: Attempted skill update was rolled back with no changes applied
resource: agentmemory://observation/obs_mxemxjlb_7cb1b5b5d106
tags: ["skill_manage", "YAML frontmatter", "SKILL.md", "VoIP.ms SMS skill", "unquoted colon YAML parse error", "patch rollback", "error"]
timestamp: 2026-12-08T11:47:50.255025+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 4
confidence: 1
---
# Summary

A skill_manage patch to update the voipms-sms SKILL.md description failed before any operation completed. The YAML frontmatter was invalid because the description value contained an unquoted colon, so the update was rolled back and no skill changes were applied.

## Facts
- skill_manage patch operation on skill 'voipms-sms' failed with success=false and failed_index=0.
- The proposed new frontmatter description contained an unquoted colon: 'description: VoIP.ms API: SMS send/receive, DID SMS settings.'; YAML reported 'mapping values are not allowed here' at line 3 column 25.
- The batch aborted, all touched skills were rolled back, and completed_before_failure was 0.

## Concepts
- skill_manage
- YAML frontmatter
- SKILL.md
- VoIP.ms SMS skill
- unquoted colon YAML parse error
- patch rollback

_Importance: 4 · Confidence: 1_
