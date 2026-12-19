# Workflow 2: Auto Label PR

**File:** `.github/workflows/label-pr.yml`
**Trigger:** `pull_request` (type: opened)
**What it does:** When a new Pull Request is opened, this workflow uses
`actions/github-script` to call the GitHub REST API and automatically add
the `enhancement` label to the PR. This saves reviewers from manually
triaging and labeling PRs.
**Why it matters:** Consistent labeling helps teams filter, sort, and
report on PRs across the repo without manual effort.
