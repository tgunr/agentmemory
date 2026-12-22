---
type: decision
title: User chooses tg branch commit before building on pro
description: Clarification on distributing the uncommitted Move to profile patch
resource: agentmemory://observation/obs_mvulc7q4_639d730e4aca
tags: ["Move to profile", "profile targets", "tg branch", "commit and pull workflow", "multi-host deployment", "build repack relaunch", "decision"]
timestamp: 2026-10-30T06:28:09.620638+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 6
confidence: 1
---
# Summary

The user resolved how to distribute the Move to profile patch across mini and pro.local. Because pro.local has only the default profile and clean upstream commit, they chose a tg branch on mini for both hosts to pull before building on pro.

## Facts
- The Move to profile code exists only as uncommitted edits on mini.
- pro.local runs a clean upstream build at commit 088f657ecf and has only the default profile.
- Without profile targets on pro.local, even shipping the code would leave the submenu empty.
- User selected: commit the change on mini to a tg branch so both hosts can pull it, then build on pro.
- Alternatives offered were shipping the patch to pro.local now (build + repack + relaunch Hermes) with profiles later, or creating/mirroring profiles on pro.local before shipping the build.

## Concepts
- Move to profile
- profile targets
- tg branch
- commit and pull workflow
- multi-host deployment
- build repack relaunch

_Importance: 6 · Confidence: 1_
