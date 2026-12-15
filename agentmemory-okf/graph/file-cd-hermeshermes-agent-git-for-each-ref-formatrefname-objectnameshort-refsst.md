---
type: GraphFile
title: cd ~/.hermes/hermes-agent && git for-each-ref --format='%(refname) %(objectname:short)' refs/stash-archive | sort -t/ -k5 -n; echo \"--- verify one:\"; git log -1 --format='%h %s' refs/stash-archive/2026-10-30/0; echo \"--- stash list:\"; git stash list | wc -l; echo \"--- worktree clean:\"; git status --porcelain | wc -l
description: AgentMemory graph node (file)
tags: ["file"]
timestamp: 2026-11-24T00:42:38.731Z
source: agentmemory
graph_id: gn_mwtz06bv_393b28cdc7fb
---
# Node

- **Type:** file
