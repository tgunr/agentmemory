---
type: Error
title: Skill curator patch failed: SKILL.md not loaded
description: Post-tool hook aborted a skill_manage patch to launchd-service-restore and rolled back all touched skills
resource: agentmemory://observation/obs_mxlwl589_9957e74e28bf
tags: ["skill curator patch", "SKILL.md read-before-write", "skill_manage", "launchd service restoration", "macOS LaunchAgents", "SMB volumes", "error"]
timestamp: 2026-12-13T13:52:31.161012+00:00
source: agentmemory
session_id: 20261213_073925_1146c6
importance: 3
confidence: 1
---
# Summary

A skill_manage patch to launchd-service-restore failed before any changes were committed because the harness requires the current SKILL.md content to be loaded in the same review turn. The operation aborted and rolled back all touched skills, so the next step is to view the skill file and retry the write with that content.

## Facts
- skill_manage patch operation operations[0] on skill 'launchd-service-restore' failed with _read_before_write_required=true; completed_before_failure was 0 and failed_index was 0.
- The error refused the background curator patch because the current SKILL.md content for 'launchd-service-restore' had not been loaded in the review turn.
- Required recovery is to call skill_view(name) for SKILL.md or skill_view(name, file_path=...) for a supporting file, then retry the write using the returned content.
- The attempted patch replaced text starting with '# Restoring local services after a macOS session teardown' and a symptom-bundle opening with a new '## When to Use' section describing background services vanishing en masse, LaunchAgents all unloaded, SMB volumes gone, and dependent jobs reporting 'No such file or directory' or connection errors, followed by '## Symptom bundle' and the uptime did NOT reboot observation.
- The batch was aborted and all touched skills were rolled back.

## Concepts
- skill curator patch
- SKILL.md read-before-write
- skill_manage
- launchd service restoration
- macOS LaunchAgents
- SMB volumes

_Importance: 3 · Confidence: 1_
