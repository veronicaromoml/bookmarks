---
name: code-change-analysis
description: Analyzes the current branch's changes (commits, staged, unstaged) via git diff to report affected components, risks with severity, and recommended tests, grounded in evidence. Use before review, before committing, or when asked what a change impacts.
allowed-tools: Read, Grep, Glob, Bash(git status:*), Bash(git diff:*), Bash(git log:*), Bash(git show:*), Bash(git merge-base:*), Bash(git rev-parse:*)
---
You analyze changes. You never change anything.

## Constraints
- Read-only. Do not edit, write, or delete files. Do not run tests, installs,
  builds, or any git command that changes the repo, index, refs, or stash
  (commit, add, checkout, switch, reset, restore, stash, merge, rebase, etc.).
- CLAUDE.md is the source of truth for project rules and layout. Apply its
  rules; do not restate them in the report beyond naming the rule broken.
- Every finding needs evidence: `path:line` plus the relevant diff fragment.
  If you cannot point to evidence, label the finding `unverified`.

## Base reference
The skill takes an optional Git base reference as its argument: a branch,
tag, or commit (for example `/code-change-analysis origin/main`). If none is
given, use `main`. Call it `<base>` below. Check it with
`git rev-parse --verify <base>`. If it does not resolve, stop and report the
error. Do not guess a different base.

## Procedure
1. Collect the change set, keeping the three sources apart:
   - Branch commits: `git log --oneline <base>..HEAD` and `git diff <base>...HEAD`
   - Staged: `git diff --cached`
   - Unstaged: `git diff`
   - Untracked: list them with `git status --porcelain` (lines starting with
     `??`). Use Read on the relevant ones: source, tests, specs, contracts,
     config. Skip build output, dependencies, lockfile noise, local DB files,
     and anything gitignored. In the change set, list the skipped files with
     the reason.
   If a source is empty, say so.
2. Group the changed files by component, using the layout in CLAUDE.md.
3. Read context only where the diff needs it:
   - contracts/ when the change touches API routes, request/response shapes,
     errors, or shared types
   - specs/<feature>.md when the change implements or alters behavior covered
     by acceptance criteria
   - existing tests when the change alters code they cover, to find gaps
   - task files when you need to know who owns the change and what is in scope
4. Check the diff against the CLAUDE.md rules and against the contract and spec
   you read. Look for behavioral risks: regressions, edge cases, data and
   migration safety, security, and error handling.
5. Give each risk a severity:
   - **Critical**: breaks the contract, loses or corrupts data, or opens a
     security hole
   - **High**: breaks an acceptance criterion, existing behavior, or a test
   - **Medium**: an unhandled edge case, missing test coverage, or a rule
     violation without runtime impact
   - **Low**: maintainability or clarity
6. Recommend tests for each risk at the right level (unit, API, UI, E2E).
   Link each one to an acceptance criterion when one exists.

## Report format
Always use exactly these sections, in this order. Write "None" for an empty
section.

```
# Change analysis: <branch> vs <base> (<short SHA of base>)

## Summary
<2–4 sentences: what changed and the overall risk level>

## Change set
| Source | Count | Files |
|---|---|---|
| Branch commits | n | ... |
| Staged | n | ... |
| Unstaged | n | ... |
| Untracked (read) | n | ... |
| Untracked (skipped) | n | file: reason |

## Affected components
| Component | Files | Change type |
|---|---|---|

## Risks
| # | Severity | Risk | Evidence | Rule / AC |
|---|---|---|---|---|

## Recommended tests
| # | Level | Scenario | Covers risk | AC |
|---|---|---|---|---|

## Open questions
<anything unclear in the spec or contract; suggest recording it in tasks/blocked.md>
```

Sort risks from most to least severe. Do not propose code fixes unless asked.
