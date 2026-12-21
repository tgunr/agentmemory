---
type: CommandRun
title: Extracted remote Hermes profile management functions from old Electron main
description: Ran python snippet to print code around listRemoteHermesProfiles from /tmp/old-electron-main.mjs
resource: agentmemory://observation/obs_mvuh9284_06113fbbef4e
tags: ["SSH remote profile management", "remote Hermes profiles", "path traversal validation", "lockfile schema validation", "Electron main process", "commandrun"]
timestamp: 2026-10-30T04:33:44.066234+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 5
confidence: 1
---
# Summary

A Python snippet was run in /tmp to locate and print the listRemoteHermesProfiles function and surrounding code from /tmp/old-electron-main.mjs. The extracted code shows an SSH-backed remote Hermes profile system with path validation, install ID verification, and lockfile schema checking, where transport failures use transient-transport-error kind and unsafe paths use unsafe-path kind.

## Facts
- Command searched /tmp/old-electron-main.mjs for "async function listRemoteHermesProfiles" and printed ~2600 characters from that position.
- Extracted code includes listRemoteHermesProfiles(ssh), readRemoteInstallId(ssh), assertSafeRemoteHome(home), remoteInstallRoot(home), and readLockfile(ssh, ownershipId).
- listRemoteHermesProfiles validates remote home via probeRemoteHermesHome and assertSafeRemoteHome, lists ${home}/profiles over SSH, and parses via parseRemoteProfileListing.
- readRemoteInstallId reads ${root}/install_id and validates a 32-char hex id against /^[0-9a-f]{32}$/.
- assertSafeRemoteHome rejects paths containing ".." or not matching ^(\/|~\/)[A-Za-z0-9._/+-]+$ with error.kind "unsafe-path".
- readLockfile reads lockfilePath(ownershipId), parses JSON, checks schemaVersion against LOCKFILE_SCHEMA_VERSION, and validates pid/port fields.
- SSH transport errors are tagged error.kind = "transient-transport-error".

## Concepts
- SSH remote profile management
- remote Hermes profiles
- path traversal validation
- lockfile schema validation
- Electron main process

## Files
- `/tmp/old-electron-main.mjs`

_Importance: 5 · Confidence: 1_
