# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Model Context Protocol (MCP) server that exposes GitHub operations as MCP tools. It uses the MCP Python SDK (`mcp` 1.26.0) with stdio transport and PyGithub (`PyGithub` 2.9.0) to interact with the GitHub API.

The entire server is a single file: `server.py`.

## Setup & Running

Python 3.14 virtualenv lives in `.venv/`. Activate and run:

```bash
source .venv/bin/activate
python server.py
```

The server communicates over stdio (stdin/stdout) using the MCP protocol — it is not an HTTP server. It is designed to be launched by an MCP client (e.g., Claude Desktop, Claude Code).

## Environment

Requires a `GITHUB_TOKEN` environment variable (loaded from `.env` via python-dotenv). **Never commit or display the token.**

## Key Dependencies

- `mcp` (1.26.0) — MCP SDK; provides `Server`, `stdio_server`, and `types`
- `PyGithub` (2.9.0) — GitHub REST API wrapper; imported as `from github import Github`
- `python-dotenv` (1.2.2) — loads `.env`

## Architecture

`server.py` defines a single MCP `Server` instance (`app`) and registers two handler functions:

- `list_tools()` — declares four tools with JSON Schema input definitions
- `call_tool(name, arguments)` — dispatches by tool name, calls PyGithub, returns `TextContent`

### Available MCP Tools

| Tool | Purpose |
|------|---------|
| `list_pull_requests` | List PRs for a repo (filterable by state) |
| `get_pr_details` | Full PR details including diff summary, reviews, file changes |
| `list_issues` | List issues for a repo (filterable by state/labels); skips PRs |
| `get_issue_details` | Full issue details including comments |

All tools take `repo` in `owner/name` format (e.g., `octocat/Hello-World`).

## Patterns

- The `gh` client is a module-level singleton initialized at import time.
- Tool dispatch uses if/elif chains in `call_tool`; new tools require adding to both `list_tools` (schema) and `call_tool` (implementation).
- `list_issues` explicitly filters out pull requests (`issue.pull_request` check) since the GitHub API returns PRs in issue listings.
