---
type: file_edit
title: local-model-providers skill patched with listener disclosure guidance
description: skill_manage patch operation added temporary listener communication requirements
resource: agentmemory://observation/obs_mwa6zaob_acb4514ed544
tags: ["skill_manage", "patch edit", "local-model-providers", "listener disclosure", "port binding", "file_edit"]
timestamp: 2026-11-10T04:30:31.112012+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 4
confidence: 1
---
# Summary

The skill_manage tool patched the "local-model-providers" skill, inserting instructions that any temporary probe listener must be disclosed (port, purpose, temporary status, cleanup) in the same message that starts it, to avoid appearing as a stray service like an unexplained second ollama serve. The edit was applied successfully.

## Facts
- skill_manage performed a patch action on skill "local-model-providers"
- old_string ended with "The most common launch-context cause is a"
- new_string inserts guidance to state port, purpose, temporary nature, and kill status of any extra listener in the same message that runs it
- new_string advises binding probe to loopback on an unused port, never the live port, and killing afterwards via lsof PID lookup
- Operation result: success=true, operations_applied=1, file_path=null

## Concepts
- skill_manage
- patch edit
- local-model-providers
- listener disclosure
- port binding

## Files
- `local-model-providers`

_Importance: 4 · Confidence: 1_
