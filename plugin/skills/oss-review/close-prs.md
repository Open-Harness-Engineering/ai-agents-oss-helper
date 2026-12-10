### 1. Parse Arguments

Parse the optional arguments into local variables. Use these defaults when an argument is not provided:

| Argument | Default |
|----------|---------|
| `numbers` | _(none — a space/comma list of PR numbers or URLs; when given, these exact PRs are the candidates and the filters below are ignored)_ |
| `author` | _(none — no author filter)_ |
| `label` | _(none — no label filter)_ |
| `stale` | _(none — when set to `N`, keep only PRs with no activity in the last `N` days)_ |
| `limit` | `30` (cap on filter-selected candidates) |
| `include-drafts` | false (drafts are excluded) |
| `reason` | _(none — a base closing note; otherwise one is composed in step 4)_ |
| `delete-branch` | false (branches are kept; only ever deletable for same-repo branches) |
| `resume` | false (set it to close the batch an earlier run saved at step 5) |

**A selection is required.** This command never closes "all open PRs" by default. If none of `numbers`, `author`, `label` or `stale` is given, stop and ask the operator to narrow the selection (a list of numbers, an author, a label, or a staleness window). Closing has no safe no-argument default.

### 2. Determine the Current User

```bash
gh api user --jq '.login'
```

This login lets the preview flag which candidates are the operator's own PRs and which belong to other contributors (the sensitive case), and it names the operator in the closing-note footer.

### 3. Select Candidate PRs

**If `numbers` was given**, resolve each entry (number or URL) and keep only the ones that are still open:

```bash
gh pr view <number> --repo <GITHUB_REPO> --json number,title,author,headRefName,baseRefName,state,isDraft,updatedAt,reviewDecision,labels
```

Record any that are already closed, already merged, or not found, and drop them from the batch (report them as skipped in step 5).

**Otherwise**, select with GitHub search qualifiers so the whole selection is ONE aggregate `gh pr list` call — never a per-PR polling loop. Start from `is:pr is:open` and add:

| Condition | Search fragment |
|-----------|-----------------|
| Drafts excluded (default) | `-is:draft` |
| `author=<user>` provided | `author:<user>` |
| `label=<label>` provided | `label:"<label>"` |
| `stale=<N>` provided | `updated:<YYYY-MM-DD` — the date `N` days before today (compute it, e.g. `date -u -d "<N> days ago" +%F`) |

```bash
gh pr list --repo <GITHUB_REPO> --search "<SEARCH_QUERY>" --limit <LIMIT> \
  --json number,title,author,headRefName,baseRefName,isDraft,updatedAt,reviewDecision,labels
```

If no PRs match, tell the operator (suggest widening the filter or raising `stale`) and stop.

If the candidate count is large (**> 10**), state the count and get an explicit acknowledgement before continuing — a batch close is a destructive, public action across many contributors' PRs.

### 4. Build the Preview and Compose the Closing Note

For the candidate set, assemble a courteous closing note and the per-PR facts the operator needs to decide:

- **One shared note** by default (respectful of the contributors' effort, and inviting them to reopen or comment if the PR is still relevant). If `reason` was given, use it as the base text.
- **Tailor per-PR where it helps** — e.g. "superseded by #<X>", "stale — no activity since <date>", "closing in favour of <approach>". A tailored note is clearer than a generic one; use it whenever the candidates were closed for different reasons.
- Keep the note concise and never blame the contributor. Closing is not a judgement on the person.

Every note MUST end with an attribution + AI-disclaimer footer identifying the agent and the operator, e.g.:

> _Closed with &lt;agent&gt; on behalf of &lt;operator&gt;. This action was taken by an AI agent; if this PR is still relevant, please reopen it or comment and we'll revisit._

### 5. Present the Consolidated Preview and Gate

Present everything the operator is about to do, and stop for approval:

```markdown
## PRs to close in <GITHUB_REPO>

Selection: <human-readable summary, e.g. "label=\"stale\", no activity in 90 days">

| # | PR | Title | Author | Branch | Reviews | Updated | Note |
|---|----|-------|--------|--------|---------|---------|------|
| 1 | #<number> | <title> | <login> <(you)/external> | <head> -> <base> | <approved/changes requested/review required/none> | <YYYY-MM-DD> | <shared or tailored note> |

**Total:** <N> PR(s) · **Delete branch:** <yes/no> · Skipped: <already-closed/merged/not-found, if any>
```

Call out explicitly, after the table:

- PRs authored by **other contributors** (closing someone else's work).
- PRs that look **ready** (approved, or green CI) — make sure they are really meant to be closed and not merged.

Then show the exact closing-note text(s) verbatim.

Before asking, save the batch as a checkpoint (`_fragments/_checkpoint.md`) named `close-prs`: for each PR, its number, head SHA and state, the note text, whether the branch is to be deleted, and the close command of step 6. Put any long per-PR note in a file next to the checkpoint and reference it.

**Wait for explicit approval before closing anything.** Offer clear choices: close all / pick a subset / none; whether to post the note; whether to delete branches. With `resume`, follow the fragment's resume steps: re-check each PR's live state, drop and report any that already changed (closed, merged, or new commits), ask again for the rest, and close them as step 6 says. Delete the checkpoint after acting.

### 6. Close Each PR

After approval (or per the operator's subset choice), close the PRs **sequentially** (to avoid GitHub secondary rate limits). For each PR:

1. Re-check it is still open — state can change between preview and action:

   ```bash
   gh pr view <number> --repo <GITHUB_REPO> --json state,headRefOid --jq '.state'
   ```

   If it is no longer open, skip it and note why.

2. Close it, posting the approved note as the closing comment (and deleting the branch only if the operator asked and the branch lives in this repo, not a fork):

   ```bash
   gh pr close <number> --repo <GITHUB_REPO> --comment "<note>" [--delete-branch]
   ```

3. Verify it closed:

   ```bash
   gh pr view <number> --repo <GITHUB_REPO> --json state --jq '.state'
   ```

### 7. Report

Report a short summary: each PR → closed / skipped (with reason), whether the note was posted and the branch deleted. Delete the checkpoint and its note files once the batch is done (or once the operator declines for good).

### 8. Constraints

You MUST:

- Require an explicit selection (`numbers`, `author`, `label`, or `stale`); never close all open PRs by default.
- Select candidates with ONE aggregate `gh pr list --search` call (or `gh pr view` for an explicit `numbers` list) — never poll per-PR in a loop.
- Present one consolidated preview and obtain a single explicit approval before closing anything.
- Post the approved, courteous closing note on each PR (unless the operator chose otherwise at the gate), with the attribution + AI-disclaimer footer.
- Re-check each PR is still open immediately before closing it.
- Get an extra acknowledgement when the batch is large (> 10).
- Be respectful of the contributors' effort and invite reopening when the PR may still be relevant.

You MUST NOT:

- Close any PR before approval, or close a PR outside the approved set.
- Delete a branch unless the operator explicitly asked (and only same-repo branches, never a fork's).
- Merge any PR, push to any contributor's branch, or edit PR content.
- Reopen PRs, or touch PRs that are already closed or merged.
- Mass-close as a shortcut around review — every close must carry a reason in its note.

### 9. Acceptance Criteria

- Candidates come from an explicit selection, gathered with aggregate calls (no per-PR polling).
- A single consolidated preview is presented, flagging other contributors' PRs and any that look ready, with the exact closing note(s).
- Nothing is closed without approval (or a resumed, re-validated checkpoint).
- Each closed PR carries the approved courteous note with the attribution + AI disclaimer, and each was re-checked as open immediately before closing.
- Branches are deleted only when explicitly requested, and only for same-repo branches.
- A concise summary (PR → closed/skipped) is reported and the checkpoint is cleaned up.
