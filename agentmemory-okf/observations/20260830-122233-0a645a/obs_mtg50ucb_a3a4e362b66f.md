---
type: CommandRun
title: Failed to list t4cpu.zip contents via SSH
description: SSH to pve.local, unzip reports invalid archive
resource: agentmemory://observation/obs_mtg50ucb_a3a4e362b66f
tags: ["SSH remote command execution", "ZIP archive validation", "commandrun"]
timestamp: 2026-08-30T18:23:14.070663+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

An SSH command to pve.local attempted to list the contents of /tmp/t4cpu.zip using unzip -l, but the file is not a valid ZIP archive. The unzip utility reported a missing end-of-central-directory signature, indicating the file may be corrupted, not a zip file, or part of a multi-volume archive. Despite the error output, the command returned exit code 0.

## Facts
- SSH command executed on pve.local targeting /tmp/t4cpu.zip
- unzip -l failed: End-of-central-directory signature not found
- File is not a valid ZIP archive or is a multi-part archive segment
- Command exit code was 0 despite error output

## Concepts
- SSH remote command execution
- ZIP archive validation

## Files
- `/tmp/t4cpu.zip`

_Importance: 3 · Confidence: 1_
