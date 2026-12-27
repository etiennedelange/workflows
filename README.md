# workflows

Shared GitHub Actions workflows for my own repositories.

## Claude review

`.github/workflows/claude-review.yml` has one Claude Opus 5.6 agent review a pull request and post inline comments. To use it, add this as `.github/workflows/claude-code-review.yml`:

```yaml
name: Claude Code Review

# Claude reviews each pull request once, when it's opened or marked ready. For another review, switch
# the PR to draft and back. The model, prompt and sign-in are in the shared workflow.
on:
  pull_request:
    types: [opened, ready_for_review]

permissions: {}

jobs:
  review:
    permissions:
      contents: read
      pull-requests: read
      issues: read
      id-token: write
    uses: etiennedelange/workflows/.github/workflows/claude-review.yml@main # zizmor: ignore[unpinned-uses] my own repo, so changes reach every repo at once
```

It signs in with [Workload Identity Federation](https://platform.claude.com/docs/en/manage-claude/workload-identity-federation), so there are no API keys. The IDs in the file only work for pull requests in my repositories; to use it elsewhere, copy it and put in your own.

Every repository runs the version on `main`, so test changes with care. The Claude GitHub App must be installed on each repository.
