---
type: CommandRun
title: macOS Disk Cleaner skill installation failed
description: hermes skills install clawhub/macos-disk-cleaner via manage_catalog
resource: agentmemory://observation/obs_mxvqdn8n_6b87a650fee5
tags: ["skill installation", "hermes skills", "package management", "commandrun"]
timestamp: 2026-12-20T10:56:25.318316+00:00
source: agentmemory
session_id: local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
importance: 5
confidence: 1
---
# Summary

A request to install the macos-disk-cleaner skill via hermes skills install was processed by manage_catalog but the installation failed. The operation settled with status "settled" and the failed row carries the reason in its detail field, advising the user to inspect the skill instead. The skill targets the desktop profile, is approved for enablement but not forced, and provides macOS disk space analysis and cleanup recommendations.

## Facts
- Skill id: macos-disk-cleaner, kind: skill, action: install
- Installation state: failed, status: settled, settled_by: all_resolved
- op_id: 1934b2433169, seq: 4
- Tier: community, target_profile: desktop, display: macOS Disk Cleaner
- Approved: force=false, enable=true, ref=null
- Detail advises running `hermes skills inspect macos-disk-cleaner` to read without installing

## Concepts
- skill installation
- hermes skills
- package management

_Importance: 5 · Confidence: 1_
