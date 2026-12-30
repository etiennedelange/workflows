---
type: Reference
title: Claude review workflow
description: When the shared review workflow runs, what it may do, and how it reports failures
tags: [github-actions, code-review]
generated: { by: "claude-code/2.1.358", at: "2026-12-30T07:27:43Z" }
---

# Claude review workflow

[claude-review.yml](../.github/workflows/claude-review.yml) is a reusable workflow (`workflow_call`). The [README](../README.md) has the caller file to copy, the sign-in method and the setup each repository needs.

## When it runs

The job runs only if all of these hold; otherwise it is skipped:

- the event is `pull_request` with action `labeled`, and the label is `claude-review`
- the pull request's branch is in the same repository, not a fork
- the author is not Dependabot

GitHub gives fork and Dependabot pull requests no identity token, so sign-in would fail there.

## What it does

1. Checks out the repository at depth 1, without keeping credentials.
2. Runs `anthropics/claude-code-action` with a review prompt: confident findings only (bugs, security issues, clear breaches of `CLAUDE.md`), posted as inline comments, or one short comment if there are none.
3. If the review fails, prints only the error message, cut to 500 characters. Logs in public repositories are public, so the full session is not printed.

## Limits

- 20 minutes per run.
- One agent: `Task` and `Agent` are disallowed.
- Allowed tools: read and search files, `gh pr diff`, `gh pr view`, `gh pr comment`, and inline comments.
- Token permissions: read for contents, pull requests and issues, plus `id-token: write` for sign-in. The caller has to grant the same set.

The model is set in `claude_args`. Actions are pinned to commit SHAs.
