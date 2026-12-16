---
type: Error
title: Tool Execution Blocked: execute_code security violation
description: Security policy blocked a subprocess call in an unattended session
resource: agentmemory://observation/obs_mxonzco3_8a4c3936817e
tags: ["security sandbox", "subprocess execution policy", "unattended session restrictions", "error"]
timestamp: 2026-12-15T12:14:55.971992+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 5
confidence: 1
---
# Summary

An attempt to use `execute_code` to probe the environment for image processing binaries was intercepted by the security layer. The system requires normal tools or explicit approval settings to allow subprocess calls in unattended sessions.

## Facts
- The tool `execute_code` was blocked because it attempted to run arbitrary Python with `subprocess` calls.
- The security policy prevents single-query runs (`-q`) from executing during Hermes turns without user approval.
- The attempted code was checking for the existence of image conversion tools: `rsvg-convert`, `magick`, `inkscape`, and `sips`.

## Concepts
- security sandbox
- subprocess execution policy
- unattended session restrictions

_Importance: 5 · Confidence: 1_
