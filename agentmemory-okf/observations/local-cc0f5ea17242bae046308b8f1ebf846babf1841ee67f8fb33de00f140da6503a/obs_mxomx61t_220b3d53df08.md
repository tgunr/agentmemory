---
type: CommandRun
title: Deployment SCP failure
description: Attempted to sync site files to remote staging server
resource: agentmemory://observation/obs_mxomx61t_220b3d53df08
tags: ["scp failure", "remote deployment", "file synchronization", "PHP linting", "commandrun"]
timestamp: 2026-12-15T11:45:14.465059+00:00
source: agentmemory
session_id: local-cc0f5ea17242bae046308b8f1ebf846babf1841ee67f8fb33de00f140da6503a
importance: 5
confidence: 1
---
# Summary

An attempt to deploy site edits via SCP and run lint checks via SSH failed. The remote SCP operation failed because the destination path could not be opened, indicating a directory existence or permission issue on the remote host.

## Facts
- Command attempted to scp multiple PHP and HTML files to root@10.1.2.1:/tmp/cc-stage/
- Error: scp: dest open "/tmp/cc-stage/index.php": No such file or directory
- The remote directory /tmp/cc-stage/ might not exist or is not writable despite the attempt to mkdir on local

## Concepts
- scp failure
- remote deployment
- file synchronization
- PHP linting

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_40e732e3/site-edits/index.php`
- `/Users/davec/.hermes/kanban/workspaces/t_40e732e3/site-edits/designs-index.php`
- `/Users/davec/.hermes/kanban/workspaces/t_40e732e3/site-edits/contact.php`
- `/Users/davec/.hermes/kanban/workspaces/t_40e732e3/site-edits/aboutus.html`
- `/Users/davec/.hermes/kanban/workspaces/t_40e732e3/site-edits/signs.html`
- `/Users/davec/.hermes/kanban/workspaces/t_40e732e3/site-edits/coming-soon.html`
- `/Users/davec/.hermes/kanban/workspaces/t_40e732e3/site-edits/wall.html`

_Importance: 5 · Confidence: 1_
