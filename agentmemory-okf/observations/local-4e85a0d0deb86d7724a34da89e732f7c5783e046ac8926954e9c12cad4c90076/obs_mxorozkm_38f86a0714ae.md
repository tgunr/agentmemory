---
type: Error
title: Terminal command failed: afrecord not found
description: Attempted to record audio using afrecord in /tmp
resource: agentmemory://observation/obs_mxorozkm_38f86a0714ae
tags: ["audio recording", "command not found", "afrecord", "error"]
timestamp: 2026-12-15T13:58:50.902423+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 3
confidence: 1
---
# Summary

An attempt to record audio for testing purposes failed because the `afrecord` utility is either not installed or not present in the system PATH. This prevents the creation of the mictest.wav file.

## Facts
- Command `afrecord` failed with "command not found"
- The expected output file /tmp/mictest.wav does not exist
- The environment is running bash via /opt/homebrew/bin/bash

## Concepts
- audio recording
- command not found
- afrecord

## Files
- `/tmp/mictest.wav`

_Importance: 3 · Confidence: 1_
