# GitHub Issues

Use `gh` from the clone. Before filing the first issue in a session, check
`gh repo view --json nameWithOwner`. The target is `ruslandoga/testone`.
If it differs, confirm the target with the user. The tracker is public.
Keep private code, conversations and account details out of it.

**PRs as a request surface: no.** Triage issues only.

## Conventions

Use issue numbers for `N`, `PARENT`, `CHILD` and `BLOCKER`.

| Action | Command |
| --- | --- |
| Fetch a ticket | `gh issue view N --json number,title,body,labels,comments` |
| List open issues | `gh issue list --state open --json number,title,body,labels,comments` |
| Publish a spec or ticket | `gh issue create --title "Title" --body-file -` (read the body from standard input) |
| Comment | `gh issue comment N --body "Comment"` |
| Change labels | `gh issue edit N --add-label "New" --remove-label "Old"` |
| Close | Post the reason as a comment first, then run `gh issue close N`. |

## Sub-issues and dependencies

Use GitHub’s native links through `gh` 2.94 or later.

- To create a sub-issue, add `--parent PARENT` to `gh issue create`.
  For an existing issue, run `gh issue edit PARENT --add-sub-issue CHILD`.
- If a ticket must wait for another issue, add `--blocked-by BLOCKER` when
  creating it or run `gh issue edit CHILD --add-blocked-by BLOCKER`.
- A ticket is unblocked when all its blockers are closed. Count open blockers
  with `gh api repos/{owner}/{repo}/issues/N --jq .issue_dependencies_summary.blocked_by`.

## Wayfinding operations

The [roadmap](https://github.com/ruslandoga/testone/issues/1) is the `wayfinder:map` issue.
Link each ticket as a sub-issue and use its [Wayfinder label](triage-labels.md).

To find the next ticket, take the first open, unassigned sub-issue with no
open blockers, in roadmap order.

```sh
gh api --paginate 'repos/{owner}/{repo}/issues/1/sub_issues' --jq '
  .[] | select(.state == "open" and (.assignees | length) == 0
    and .issue_dependencies_summary.blocked_by == 0)
  | "#\(.number) \(.title)"'
```

Claim it first with `gh issue edit N --add-assignee @me`. To resolve it,
comment with the answer, close the ticket and add a short summary with a
link to the ticket under `## Decisions so far` in the roadmap.
