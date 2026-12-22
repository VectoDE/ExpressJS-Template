# GitHub workflows (owner activation required)

The GitHub App integration has no `workflows` permission
(creating `.github/workflows/*.yml` via the connector returns
`403 Resource not accessible by integration`), so pending workflow files are
delivered here instead of under `.github/workflows/`.

Owner: either grant the app the Workflows permission, or move each `*.yml`
in this folder to `.github/workflows/` (same filenames) in the GitHub web
UI. Until then this automation is **not active**.

- `issue-checklist-guard.yml` (full text in
  [issue-checklist-guard.md](../issue-checklist-guard.md)): reopens closed issues that still contain
  unchecked task-list items or open sub-issues (on close and in a daily sweep).

The branch cleanup is active in `.github/workflows/branch-cleanup.yml` since #89, so this folder no longer
carries a copy. It deletes only provably merged branches (merged PR in this repo and branch tip unchanged since
the merge), never `main`, the default branch, protected branches, branches with an open PR, or unmerged branches.
Also consider "Automatically delete head branches" under Settings > General > Pull Requests.
