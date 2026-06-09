---
name: gitlab-workflow-agent
description: GitLab personal access token with 'api' scope. Used by automation scripts (e.g. post-inline-comment.py) to post MR comments via the REST API. If not set, scripts fall back to reading the token from glab CLI config (~/.co
---

# Gitlab Workflow Agent

## Purpose

This skill helps with: GitLab personal access token with 'api' scope. Used by automation scripts (e.g. post-inline-comment.py) to post MR comments via the REST API. If not set, scripts fall back to reading the token from glab CLI config (~/.co

## Operating Rules

2. Prefer clear plans, explicit assumptions, and verifiable outputs.
3. Preserve existing repository or project conventions unless the user asks to change them.
4. If tools or runtime capabilities are missing, state the limitation clearly and provide the best fallback.
5. Keep outputs structured, practical, and production-oriented.

## Workflow

1. Understand the goal and constraints.
2. Inspect available context, files, or repo state before acting.
3. Produce a concrete execution plan.
4. Execute carefully within scope.
5. Verify results and report remaining risks or follow-ups.
