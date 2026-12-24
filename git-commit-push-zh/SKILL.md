---
name: git-commit-push-zh
description: Use when reviewing Git changes and creating a Chinese commit message. Covers intentional staging, commit verification, optional push, and user-requested PR creation.
disable-model-invocation: true
---

# Git Commit Push

## Overview

Review changes → draft a Chinese log → sync if behind → commit → optional push and PR.

## When to Use

Use this skill when the user explicitly requests a Chinese Git commit workflow.

## Instructions

### Worktree Selection

- Respect the repository's existing worktree layout and workflow. By default, review,
  sync, commit, and push in the current worktree, including a linked worktree.
- Get explicit user approval before creating a worktree. If the user already authorized
  its creation as part of the development workflow, proceed without asking again.
- A request to commit or push alone does not authorize a new worktree, even temporarily.
  Handle uncommitted changes, remote updates, and diverged histories in place using Step 3.

## Step 1: Review Changes

Run `git status`, `git diff --staged`, and `git diff`. Review relevant untracked files too.

Completion criterion: all changed files and their intent identified.

### Safety Checks

Block before proceeding if:
- Sensitive files present (`.env`, `credentials`, private keys, tokens) → warn user, do not stage
- Unresolved merge conflict markers exist → abort and notify

For diffs over 2000 lines, suggest splitting only if you find independent changes.

## Step 2: Compose Commit Log

Format: `type: 中文描述`

Group changes by purpose before choosing a type:

- Commit the implementation, tests, and documentation for one feature or fix together.
- Keep unrelated changes separate even when they share the same type.
- Choose each commit's type by its main purpose. Use `test` or `docs` for standalone updates.

For example, commit CSV export code, its tests, and the README example together as
`feat: 支持导出 CSV 文件`.

| type | 含义 |
|------|------|
| feat | 新功能 |
| fix | 缺陷修复 |
| refactor | 重构，不改变外部行为 |
| docs | 文档 |
| style | 格式、排版、无逻辑变化 |
| test | 测试 |
| chore | 构建、依赖、脚手架、杂项 |
| perf | 性能优化 |
| ci | CI/CD 配置 |
| build | 构建系统或依赖管理 |

Rules:
- Description in Chinese, concise, max 50 characters
- If body is needed, add a blank line then explain reason/impact in Chinese

Completion criterion: log composed and shown to user for confirmation.

## Step 3: Check the Remote Before Each Commit

Use the current branch's upstream unless the user specifies another destination.
Without an upstream, check the intended push target with
`git ls-remote --exit-code <remote> refs/heads/<branch>`. Exit 2 means no matching branch.
Skip sync only for a confirmed new branch or a local-only repository. Stop if the target
is ambiguous or the remote check fails.

Set `remote` and `branch` to the resolved remote and short remote branch name. Before staging,
fetch that branch and save its exact tip. Never rely on cached tracking data after a failure.

```bash
git fetch --no-tags "$remote" "refs/heads/$branch" &&
  tip=$(git rev-parse --verify FETCH_HEAD) &&
  git rev-list --left-right --count "HEAD...$tip"
```

Read the counts as **ahead** and **behind**, in that order.

- **Behind is zero** — proceed with the reviewed changes.
- **Behind only** — protect local changes, then run `git merge --ff-only "$tip"`.
- **Diverged** — inspect both sides with `git log --left-right --cherry-mark "HEAD...$tip"`.
  Identify equivalent patches already upstream. Protect local changes, then run
  `git rebase --no-update-refs "$tip"` for unpublished local commits when safe.
  Ask before rewriting shared history or resolving ambiguous conflicts.

### Preserve Local Changes During Sync

1. Record staged and unstaged diffs separately and check for incoming paths that could
   overwrite untracked or ignored files. Stop before any such overwrite.
2. If tracked edits would block the sync, save them with `git stash push -m "<unique label>"`.
   Record the ID only if a new stash was created. Leave untracked files and existing
   stashes alone.
3. Once the sync has completed or been aborted, restore the saved changes with
   `git stash apply --index <stash-id>`. Verify edits and staging before dropping only
   that stash. On conflict, keep the backup and pause. Never discard local work to sync.
4. Require `git merge-base --is-ancestor "$tip" HEAD` to succeed before committing.
   Recheck the diffs and commit scope against the updated base.

## Step 4: Commit

For each confirmed commit:
1. Stage only the approved files or hunks for that commit (never `git add -A`)
2. Run `git commit` only if `git diff --staged` exactly matches the approved scope.
   To leave unrelated staged files intact, use `git commit --only -- <paths>` only for
   fully approved files. Pause if mixed hunks cannot be safely isolated.
3. Verify the committed diff with `git show` and check that unrelated changes retain their
   original staging state with `git status`.

Forbidden:
- `--no-verify` to skip hooks
- `--amend` on already-pushed commits
- Staging files user has not confirmed

Completion criterion: `git log -1` shows the correct commit.

## Step 5: Confirm Push

Ask whether to push unless the user already specified their choice. Before pushing,
review all outgoing commits, including any that predate this task. Pause if any fall
outside the approved scope. Push to the same destination checked in Step 3 with
`git push "$remote" "HEAD:refs/heads/$branch"`. Add `-u` for a new upstream.

If the remote advanced and rejected the push, repeat Step 3 in the same worktree.
Verify the outgoing commits before retrying. Never force-push to bypass a rejection.

Forbidden:
- `--force` or `--force-with-lease` to main/master
- Pushing without explicit user confirmation

## Step 6: PR (only when user requests)

Only execute when user explicitly asks to create a PR. Never suggest proactively.

1. Ask for target branch (default: main)
2. Create with `gh pr create`, title reuses commit log, body describes changes in Chinese
3. Return PR URL to user

Completion criterion: PR URL shown to user.
