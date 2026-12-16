---
type: discovery
title: Read Atlassian Email regarding Org Admin Access
description: Himalaya terminal command used to read Gmail message
resource: agentmemory://observation/obs_mxp0egdj_626010e3dc10
tags: ["Role-based access control", "Infrastructure as Code", "API migration", "Atlassian Administration", "discovery"]
timestamp: 2026-12-15T18:02:36.007235+00:00
source: agentmemory
session_id: local-2760f0cd5ddac39db74f8ad383f91712a20bb31b48276d915bb33e3495deb8fe
importance: 7
confidence: 1
---
# Summary

The user retrieved an email from Atlassian via the Himalaya CLI. The email announces a breaking change in how organization admin permissions are managed, requiring updates to any automated infrastructure or scripts.

## Facts
- Atlassian changed organization admin access from group-based (org-admins group) to direct role assignment.
- Existing admins have been moved to direct assignment.
- Workflows using APIs or IaC to manage org admins via group membership must be updated to use direct role-assignment APIs.
- The org-admins group no longer grants or revokes organization admin access.

## Concepts
- Role-based access control
- Infrastructure as Code
- API migration
- Atlassian Administration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 7 · Confidence: 1_
