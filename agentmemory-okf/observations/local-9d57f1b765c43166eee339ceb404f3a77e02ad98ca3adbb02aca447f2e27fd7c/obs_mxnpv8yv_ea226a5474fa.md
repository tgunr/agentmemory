---
type: CommandRun
title: PHP not found when linting/rendering index.php
description: Attempted PHP syntax check and render in designs directory; php binary unavailable in PATH
resource: agentmemory://observation/obs_mxnpv8yv_ea226a5474fa
tags: ["PHP lint", "environment setup", "command not found", "local development", "commandrun"]
timestamp: 2026-12-14T20:19:57.607487+00:00
source: agentmemory
session_id: local-9d57f1b765c43166eee339ceb404f3a77e02ad98ca3adbb02aca447f2e27fd7c
importance: 3
confidence: 1
---
# Summary

The agent tried to lint and render index.php in /Volumes/alpha/sites/cc/designs, but PHP is not installed or not on PATH in the /opt/homebrew/bin/bash shell. No syntax or rendering output was produced, so PHP environment setup must be resolved before validating the file.

## Facts
- Command ran in /Volumes/alpha/sites/cc/designs
- Target file: index.php
- Attempted php -l index.php syntax check and php index.php render (first 5 and last 5 lines)
- All php invocations failed with: /opt/homebrew/bin/bash: line 39: php: command not found
- Reported exit_code 0 despite failures, likely due to echo/sed pipeline masking the error

## Concepts
- PHP lint
- environment setup
- command not found
- local development

## Files
- `/Volumes/alpha/sites/cc/designs/index.php`

_Importance: 3 · Confidence: 1_
