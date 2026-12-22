---
type: CommandRun
title: Failed skill patch: project-workspace-setup missing from profile 'ai'
description: skill_manage patch attempted on active profile 'ai'
resource: agentmemory://observation/obs_mt9xhc18_119fa016ceca
tags: ["skill management", "workspace directory setup", "profile switching", "cross-profile operations", "Samba mount write permissions", "git repository pollution avoidance", "commandrun"]
timestamp: 2026-08-26T10:05:29.514557+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 5
confidence: 1
---
# Summary

The agent attempted to patch the project-workspace-setup skill in the active 'ai' profile to replace hardcoded Samba share paths with registry-driven location resolution, but the skill does not exist in that profile. It is available in default, develop, shop, and cc profiles, so the edit must be retargeted via profile switch or cross_profile=True. The proposed patch adds base-location inference from projects.yaml, a projects/ vs workspace/ subfolder rule, git-repo pollution warnings, and empirical Samba write testing.

## Facts
- Tool skill_manage invoked with action=patch, name=project-workspace-setup
- Operation failed: skill not found in active profile 'ai'
- Skill exists in other profiles: default, develop, shop, cc
- Suggested fix: switch profiles via hermes -p <name> or use cross_profile=True
- New patch replaces hardcoded /Volumes/projects/<PROJECT_NAME> with registry-based base resolution
- Resolution checks projects.yaml for existing <base>/<something> to infer profile project root
- Subfolder rule: use projects/ subfolder if it exists under root, otherwise fall back to workspace/
- Example resolved path: /Volumes/AI/ai/workspace/<NAME>, not /Volumes/AI/ai/projects/<NAME>
- /Volumes/projects/ and /Volumes/davec are separate mounts; ~/.hermes/profiles/<PROFILE>/workspace/ is not for projects
- Git-repo pollution pitfall: do not scaffold subdirs inside a live git source repo
- Samba write rule is environment-dependent; test with touch <mount>/.writetest_$$ before assuming

## Concepts
- skill management
- workspace directory setup
- profile switching
- cross-profile operations
- Samba mount write permissions
- git repository pollution avoidance

_Importance: 5 · Confidence: 1_
