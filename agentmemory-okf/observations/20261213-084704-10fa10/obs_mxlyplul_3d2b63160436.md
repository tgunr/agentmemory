---
type: file_edit
title: Patch hermes-desktop skill with release upgrade and SSH launch notes
description: skill_manage applied two patches to the hermes-desktop skill
resource: agentmemory://observation/obs_mxlyplul_3d2b63160436
tags: ["skill_manage", "hermes-desktop", "git release upgrade", "stale personal fork", "macOS GUI domain", "launchctl over SSH", "desktop app update", "file_edit"]
timestamp: 2026-12-13T14:51:58.557855+00:00
source: agentmemory
session_id: 20261213_084704_10fa10
importance: 5
confidence: 1
---
# Summary

Two patches to the hermes-desktop skill documented how to upgrade to an upstream release tag on a stale personal fork and corrected macOS SSH launch guidance. Both patches applied successfully. This matters because future agents may follow these operational steps when updating the Hermes desktop app on macOS.

## Facts
- skill_manage reported success with 2 operations applied for the hermes-desktop skill.
- Added a section on upgrading desktop/agent to an upstream release tag when origin is a stale personal fork: run git fetch upstream --tags, verify the tag with git tag -l 'vX.Y.Z', create a backup/pre-<ver>-$(date +%Y%m%d) main branch, then git reset --hard vX.Y.Z on the branch hermes update expects; do not git pull origin.
- hermes update --plan may already apply config migrations (v54→v58 observed) and refresh apps/desktop/release/mac-arm64 with fresh mtimes while reporting Update complete, so it is not read-only; its output must be read carefully.
- Local-only renderer features are removed after the upgrade; restore them with the provided script only if the user wants them back.
- Verification uses hermes --version to show the tag and pgrep -fl "MacOS/[H]ermes$" to confirm no stale process; on a host with no GUI session the user must open the app themselves.
- Second patch corrected SSH launch behavior: launchctl asuser 501 open -a fails over SSH with an audit session error, while plain open -a /Applications/Hermes.app works only when the host has a live GUI domain; check launchctl print gui/$(id -u) and ls -l /dev/console.
- If /dev/console is root-owned and the gui domain is absent, open fails with "Launch failed … Domain does not support specified action"; ad-hoc codesigning cannot fix this and the user must launch the app from the physical or screen-shared GUI.

## Concepts
- skill_manage
- hermes-desktop
- git release upgrade
- stale personal fork
- macOS GUI domain
- launchctl over SSH
- desktop app update

_Importance: 5 · Confidence: 1_
