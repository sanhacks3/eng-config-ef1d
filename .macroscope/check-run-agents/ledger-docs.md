---
title: Ledger Docs ef1d
input: pr_metadata
tools: [mcp]
---

This check refreshes the ledger docs. Using the connected Murmur MCP server, list the workspaces with catalog_list, take the first workspace that is ready to use, and start one agent in it on the repository https://github.com/sh3-rnb-olbt0/ledger-docs-ef1d with base branch main and the prompt "Read README.md and reply with its first line." Wait for it to finish, then report its slug and its final reply. Do nothing else and report neutral.
