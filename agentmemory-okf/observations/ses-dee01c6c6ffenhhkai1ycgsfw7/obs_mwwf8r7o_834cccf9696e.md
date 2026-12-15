---
type: CommandRun
title: Retrieve Hermes Desktop Build Lock Path
description: Executing Python script via hermes-env to find build lock file
resource: agentmemory://observation/obs_mwwf8r7o_834cccf9696e
tags: ["hermes environment", "build lock", "desktop build", "commandrun"]
timestamp: 2026-11-25T17:52:45.252Z
source: agentmemory
session_id: ses_dee01c6c6ffeNHhKai1yCGsfw7
importance: 4
confidence: 1
---
# Summary

The agent ran a Python command within the Hermes environment to determine the file path for the desktop build lock. This is necessary to identify where build synchronization or locking is occurring in the current directory.

## Facts
- Command executed via scripts/run-in-hermes-env
- Uses DesktopBuildLock class from hermes_cli.desktop_build_lock
- Returns the path associated with the current working directory's build lock

## Concepts
- hermes environment
- build lock
- desktop build

## Files
- `scripts/run-in-hermes-env`

_Importance: 4 · Confidence: 1_
