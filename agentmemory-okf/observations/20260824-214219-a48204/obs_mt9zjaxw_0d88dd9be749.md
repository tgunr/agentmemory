---
type: Error
title: Skill patch blocked: macos-computer-use not curator-managed
description: Attempted background patch to add TCC/process-restart troubleshooting notes was rejected
resource: agentmemory://observation/obs_mt9zjaxw_0d88dd9be749
tags: ["skill curation", "curator adoption", "TCC permissions", "cua-driver", "macOS accessibility", "hermes computer-use doctor", "error"]
timestamp: 2026-08-26T11:03:00.642125+00:00
source: agentmemory
session_id: 20260824_214219_a48204
importance: 2
confidence: 1
---
# Summary

An attempt was made to patch the macos-computer-use skill with troubleshooting notes about dangerous shell patterns and TCC grants requiring a driver restart. The background curator rejected the patch because the skill is user-owned and not curator-managed. Future edits would require explicitly adopting the skill first.

## Facts
- Patch targeted skill 'macos-computer-use' to append guidance about the 'blocked pattern in type text' error and TCC grants requiring a process restart.
- The patch would note that granting Screen Recording or Accessibility to com.trycua.driver / CuaDriver.app does not affect an already-running cua-driver process; TCC entitlements attach to the process token, not the binary.
- Suggested fix in the patch text: pgrep -fl cua-driver, kill the PIDs, let launchd/hermes respawn the driver, then re-run hermes computer-use doctor; vision capture works without Screen Recording, and the grant is only needed for SOM/structured-click workflows.
- The tool returned success=false with: Refusing background curator patch for skill 'macos-computer-use': the skill is not curator-managed (created_by=None). User-owned skills are off-limits to autonomous curation.
- The error advises running `hermes curator adopt macos-computer-use` to opt the skill into autonomous curation.

## Concepts
- skill curation
- curator adoption
- TCC permissions
- cua-driver
- macOS accessibility
- hermes computer-use doctor

_Importance: 2 · Confidence: 1_
