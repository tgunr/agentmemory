---
type: Error
title: Code execution failed: Modal credential error
description: Attempted to probe environment via shell commands
resource: agentmemory://observation/obs_mt6bt0mb_3103d2dabdc8
tags: ["Modal backend", "environment probing", "credential configuration", "error"]
timestamp: 2026-08-23T21:35:24.512715+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_163035
importance: 5
confidence: 1
---
# Summary

An attempt to inspect the execution environment (checking for Mac host vs. Modal sandbox) failed. The tool environment is configured to use a Modal backend, but it cannot find the necessary credentials or configuration to proceed.

## Facts
- The execution of `execute_code` failed with a `ValueError`
- Error message indicates: "Modal backend selected but no direct Modal credentials/config was found."
- The code attempted to probe the environment for Hermes profiles and state files

## Concepts
- Modal backend
- environment probing
- credential configuration

_Importance: 5 · Confidence: 1_
