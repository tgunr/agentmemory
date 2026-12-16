---
type: Error
title: Contact search failed due to permission error
description: Attempting to find contact 'Dave Carlton' via mcp__apple_mcp__contacts
resource: agentmemory://observation/obs_mts36sqz_95c570c44a78
tags: ["macOS permissions", "system privacy settings", "Apple Contacts API access", "error"]
timestamp: 2026-09-08T03:05:06.822731+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_220042
importance: 3
confidence: 1
---
# Summary

An attempt to retrieve contact information for Dave Carlton failed because the underlying system application (Contacts) does not have the necessary privacy permissions. The agent cannot proceed with contact-related tasks until system-level permissions are granted.

## Facts
- The tool call to search for 'Dave Carlton' failed.
- Error message: Cannot access Contacts app.
- Required resolution: Grant access in System Preferences > Security & Privacy > Privacy > Contacts.

## Concepts
- macOS permissions
- system privacy settings
- Apple Contacts API access

_Importance: 3 · Confidence: 1_
