---
type: file_edit
title: Service debugging skill updated with upstream 500 and SSH hygiene guidance
description: skill_manage applied two patches to service-debugging
resource: agentmemory://observation/obs_mx90oym5_d9edb093c89f
tags: ["service debugging", "upstream error propagation", "systemd user units", "SSH remote operations", "file_edit"]
timestamp: 2026-12-04T13:26:27.389238+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 5
confidence: 1
---
# Summary

The service-debugging skill documentation received two successful patches. Phase 3b explains how to recognize and handle a local 500 that is really an upstream provider error being relayed, including adding observability before changing behavior and resolving proxied paths to backend processes. The Hygiene section now covers restarting user systemd units over SSH without sudo -u, plus mandatory backups and remote syntax checks before overwriting service files.

## Facts
- skill_manage applied 2 patch operations to the service-debugging skill; both succeeded
- Added Phase 3b section diagnosing local 500 errors that are upstream provider errors passed through, with observability advice and proxy path resolution via grep ProxyPass, ss, and /proc inspection
- Extended Hygiene section with systemctl --user restart over SSH using XDG_RUNTIME_DIR=/run/user/<uid> runuser -u <user> -- systemctl --user restart <unit>
- Documented backup-before-remote-overwrite procedure: cp -p, scp, then language syntax check (e.g. node --check) before restarting

## Concepts
- service debugging
- upstream error propagation
- systemd user units
- SSH remote operations

## Files
- `service-debugging`

_Importance: 5 · Confidence: 1_
