---
type: WebFetch
title: Kilo Desktop blank screen and context issues reported in GitHub issue #14953
description: User liar666 reports display, compaction, and upgrade problems with Kilo Desktop
resource: agentmemory://observation/obs_mvatoz4s_d3bced687470
tags: ["Kilo Desktop", "context compaction", "blank screen", "Incus container", "GitHub issue tracking", "webfetch"]
timestamp: 2026-10-16T10:26:38.425096+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 3
confidence: 1
---
# Summary

A user filed GitHub issue #14953 describing a blank screen in Kilo Desktop on Incus containers, context exhaustion without errors, missing compaction controls, and opaque Linux upgrades. A maintainer replied that context compaction is automatic in the Kilo harness, addressing one of the complaints.

## Facts
- GitHub issue #14953 opened by liar666 in Kilo-Org/kilocode, labeled bug, area:desktop, needs-triage, community
- Kilo Desktop shows blank screen after restart when launched via "incus exec" in an Incus container; works with "ssh -X" and VSCode displays correctly
- App exhausts context mid-task, stops with "analyzing the next steps", new lines disappear with no error messages
- No manual or automatic context compaction option visible; no accessible log files or error messages
- Linux upgrade not implemented in settings; .deb filename and download button lack version info
- User asks if Kilo Desktop is open source; no separate desktop repository found; issues for CLI, VSCode ext, and Desktop are mixed
- Maintainer owenprice-anaconda responded that context compaction happens automatically when using the Kilo harness

## Concepts
- Kilo Desktop
- context compaction
- blank screen
- Incus container
- GitHub issue tracking

## Files
- `https://github.com/Kilo-Org/kilocode/issues/14953`

_Importance: 3 · Confidence: 1_
