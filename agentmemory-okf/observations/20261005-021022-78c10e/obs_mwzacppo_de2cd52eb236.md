---
type: file_edit
title: Patched recover-broken-python-project skill metadata
description: skill_manage tool applied one patch operation successfully
resource: agentmemory://observation/obs_mwzacppo_de2cd52eb236
tags: ["skill metadata patching", "Python project recovery", "skill documentation", "file_edit"]
timestamp: 2026-11-27T17:59:10.380651+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

The skill_manage tool patched the recover-broken-python-project skill definition, enriching its frontmatter with version, author, license, tags, and related skills, and adding a usage guidance section. This improves skill discoverability and clarifies when to apply it for Python project recovery after filesystem corruption or server crashes.

## Facts
- Tool: skill_manage, action: patch, skill name: recover-broken-python-project
- Added metadata: version 1, author hermes-agent, license MIT
- Added hermes tags: python, project-recovery, filesystem, server-crash
- Added related_skills: service-debugging, systematic-debugging
- Added "When to Use" section covering 0-byte/unreadable files and server 500 errors on file reads
- Result: success true, 1 operation applied, duration 163 ms

## Concepts
- skill metadata patching
- Python project recovery
- skill documentation

## Files
- `recover-broken-python-project`

_Importance: 5 · Confidence: 1_
