---
type: CommandRun
title: computer_use click failed — no active window
description: post_tool_call hook captured failed action on element 15
resource: agentmemory://observation/obs_mtda6kvt_28d5e2cfc6f0
tags: ["computer_use click action", "active window", "capture()", "delivery_mode=foreground", "escalation", "commandrun"]
timestamp: 2026-08-28T18:24:21.303358+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A computer_use click action on element 15 failed because no active window existed — capture() must be called first to establish a window context. The system returned an escalate verdict offering two recovery paths: re-issuing by coordinate or with delivery_mode='foreground'. The agent must react to this signal rather than assuming behavior based on the application being Electron or Chromium.

## Facts
- computer_use tool executed click action on element index 15
- Action failed with message: "No active window — call capture() first."
- Verdict decision: escalate
- Recommended recovery: re-issue by coordinate ('px') or re-issue with delivery_mode='foreground'
- Warning: do not predict rung from app being Electron/Chromium — react to the signal

## Concepts
- computer_use click action
- active window
- capture()
- delivery_mode=foreground
- escalation

_Importance: 5 · Confidence: 1_
