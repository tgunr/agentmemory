---
type: CommandRun
title: Cleanup verification: npm install/test and git status
description: Running /tmp/hermes-verify-cleanup-npm.sh to verify project cleanup and npm behavior
resource: agentmemory://observation/obs_mupt77nu_f450cabe357f
tags: ["npm install-scripts policy", "postinstall lifecycle script", "egg-info package metadata regeneration", "npm test exit code handling", "git status cleanliness check", "commandrun"]
timestamp: 2026-10-01T17:29:39.974579+00:00
source: agentmemory
session_id: 20261001_122432_0d184a
importance: 3
confidence: 1
---
# Summary

The verification script checked repository cleanliness after cleanup and then ran npm install and npm test. Install succeeded but blocked a package postinstall due to npm install-scripts policy, and the test command revealed there is no test script defined. The egg-info metadata files being modified suggests cleanup or install operations regenerated package metadata, and the misleading exit code should be investigated before treating the check as passing.

## Facts
- Script /tmp/hermes-verify-cleanup-npm.sh completed with exit code 0 (output piped through tail -20).
- git status after cleanup shows modified files: imgtagplus.egg-info/PKG-INFO, imgtagplus.egg-info/SOURCES.txt, imgtagplus.egg-info/requires.txt, imgtagplus.egg-info/top_level.txt.
- npm install emitted warnings: msw@2.12.10 postinstall (node -e "import('./config/scripts/postinstall.js').catch(() => void 0)") blocked by install-scripts policy; suggested `npm install-scripts ls` / `npm install-scripts approve <pkg>`.
- npm test failed with "Error: no test specified" (exit 1), but captured variable npm_test_exit=0, indicating the exit-code capture in the script did not reflect the failure.

## Concepts
- npm install-scripts policy
- postinstall lifecycle script
- egg-info package metadata regeneration
- npm test exit code handling
- git status cleanliness check

## Files
- `/tmp/hermes-verify-cleanup-npm.sh`
- `imgtagplus.egg-info/PKG-INFO`
- `imgtagplus.egg-info/SOURCES.txt`
- `imgtagplus.egg-info/requires.txt`
- `imgtagplus.egg-info/top_level.txt`

_Importance: 3 · Confidence: 1_
