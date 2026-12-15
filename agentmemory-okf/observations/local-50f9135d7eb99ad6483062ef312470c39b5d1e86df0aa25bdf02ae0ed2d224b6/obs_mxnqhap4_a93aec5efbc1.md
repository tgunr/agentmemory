---
type: Error
title: Hermes gateway restart failed
description: Attempted to restart gateway but active sessions prevented it
resource: agentmemory://observation/obs_mxnqhap4_a93aec5efbc1
tags: ["gateway restart", "module mismatch", "session interruption", "hermes gateway", "error"]
timestamp: 2026-12-14T20:37:06.280702+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 5
confidence: 1
---
# Summary

The attempt to restart the Hermes gateway failed because there are active chat sessions running. To resolve the potential module mismatch caused by a recent update, the gateway must be restarted using the `--yes` flag to force interruption of these sessions.

## Facts
- Command `hermes gateway restart` exited with status 1
- Two live sessions are currently running and would be interrupted
- Session 1: chat turn agent:free:local:dm:local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b (PID 12297)
- Session 2: chat turn agent:free:local:dm:local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6 (PID 12297)
- A previous `hermes update` left the system in a mixed state (sys.modules mismatch)
- The `--yes` flag is required to force the restart and interrupt sessions

## Concepts
- gateway restart
- module mismatch
- session interruption
- hermes gateway

_Importance: 5 · Confidence: 1_
