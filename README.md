# Organization Workflows

Organization-wide reusable workflows for pull request checks. Repository
workflows call them through `jobs.<job_id>.uses` so every repository enforces
the same gates without duplicating logic.

## Workflows

| Workflow | Purpose |
|----------|---------|
| [`user-precheck.yml`](.github/workflows/user-precheck.yml) | Secret scanning with TruffleHog over the PR diff; fails on verified, unknown or unverified leaked credentials. |
| [`pr-issue-link.yml`](.github/workflows/pr-issue-link.yml) | Requires every non-bot PR to link or reference at least one open issue. |
| [`ai-code-review.yml`](.github/workflows/ai-code-review.yml) | Waits for an AI code review (Copilot or Gemini Code Assist) on the PR. |
| [`human-review.yml`](.github/workflows/human-review.yml) | Waits for an approval from a human reviewer with repository write access. |

[`test-review-gates.yml`](.github/workflows/test-review-gates.yml) is this
repository's own CI: it extracts the gate scripts, exercises them against
stubbed `gh`/`sleep` commands, and runs a live check on its own PRs.

## Usage

Call the gates from a `pull_request` / `pull_request_review` triggered workflow
so the PR event context is inherited:

```yaml
on:
  pull_request:
  pull_request_review:

jobs:
  precheck:
    uses: t-head/.github/.github/workflows/user-precheck.yml@main
  issue-link:
    uses: t-head/.github/.github/workflows/pr-issue-link.yml@main
  ai-review:
    uses: t-head/.github/.github/workflows/ai-code-review.yml@main
    permissions:
      contents: read
      pull-requests: write
  human-review:
    uses: t-head/.github/.github/workflows/human-review.yml@main
```

Notes:

- `ai-code-review` waits up to 30 minutes. If no AI review appears it requests
  Copilot itself, which requires the caller to grant `pull-requests: write`
  (a called workflow can only keep or narrow the caller's token scopes).
- `human-review` polls for up to 6 hours. Only approvals from reviewers with
  write access open the gate; `COMMENTED` reviews do not change a verdict.
  If the runner job is killed before approval, the `pull_request_review` event
  from a later approval re-runs the workflow, so the gate still turns green.
- `pr-issue-link` accepts closing keywords, plain `#123` / `owner/repo#123`
  references and issue URLs in the PR description; closed issues and
  inaccessible references are ignored. Bot-authored PRs are skipped. Linking
  via the PR sidebar alone does not re-trigger the check — edit the description
  or re-run the workflow afterwards.
