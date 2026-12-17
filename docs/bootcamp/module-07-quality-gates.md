# Module 07 — Automated Validation & Quality Gates

## Objective
Module 06 made every Pull Request (PR) run the checks. Module 07 makes the results easy to read and
makes them count: each run publishes test reports and a summary, and `main` does not accept a PR unless
its checks pass. The workflow is `.github/workflows/ci.yml`. The merge rule is a GitHub repository
setting, not a file in the repository.

## Automated validation fundamentals
Automated validation answers "is this change acceptable?" with commands instead of opinions. It has
three separate parts:

| Part | Question | In this project |
|---|---|---|
| Validation | Does the change work? | Type checks, web build, Vitest, Playwright |
| Reporting | What happened, and where? | JUnit XML, Playwright report, artifacts, execution summary |
| Enforcement | Can the change be merged? | Branch protection on `main` |

Reports do not block anything, and a failed check does not block a merge until a rule requires it.

## Quality Gates
A Quality Gate is a condition that a change must meet before it moves to the next stage. Its purpose is
to stop defects early and apply the same rule to everyone.

| Gate | Condition | Effect when it fails |
|---|---|---|
| Installation | `npm ci` succeeds | The four checks do not run |
| `checks` job | Type checks, build, backend and frontend tests pass | `e2e` is skipped |
| `e2e` job | All Playwright tests pass | The run fails |
| Branch protection | `checks` and `e2e` satisfy the rule on an up-to-date branch | The PR cannot be merged into `main` |

The first three gates are in the workflow. Only the last one controls the merge.

## Execution statuses
| Status | Meaning | Example in this workflow |
|---|---|---|
| `success` | Finished without errors | All steps of run #4 |
| `failure` | A command returned a non-zero exit code | `checks` in run #5 |
| `skipped` | Did not run because its condition was not met | `e2e` in run #5 |
| `cancelled` | Stopped before finishing | A new commit replaces a run in progress (not observed) |

Status functions decide whether a step runs after a problem:

| Condition | Runs after a failure | Runs after a cancellation | Used by |
|---|---|---|---|
| None (same as `success()`) | No | No | Checkout, Node.js, `npm ci`, E2E tests |
| `!cancelled()` | Yes | No | Checks, artifact uploads, E2E summary |
| `always()` | Yes | Yes | Summary of `checks` |

## Pipeline architecture
```mermaid
flowchart TD
  A[PR opened, updated or reopened] --> C
  subgraph C[Job: checks]
    C1[Checkout, Node.js 20, npm ci] --> C2[Type-check server]
    C2 --> C3[Type-check and build web]
    C3 --> C4[Test server + JUnit]
    C4 --> C5[Test web + JUnit]
    C5 --> C6[Upload JUnit reports]
    C6 --> C7[Write execution summary]
  end
  C -->|success| D
  C -->|failure| S[e2e skipped]
  subgraph D[Job: e2e]
    D1[Checkout, Node.js 20, npm ci] --> D2[Install Chromium]
    D2 --> D3[Playwright tests]
    D3 --> D4[Upload Playwright artifacts]
    D4 --> D5[Write execution summary]
  end
  D --> G{Branch protection on main}
  S --> G
  G -->|checks and e2e satisfied| M[Merge allowed]
  G -->|a required check failed or is missing| X[Merge blocked]
```

### Job dependencies
```yaml
  e2e:
    needs: checks
```
`e2e` starts only if `checks` succeeds. This saves about two minutes of slow tests when a basic check has
already failed. The jobs use different runners, so `e2e` installs everything again.

### What changed from Module 06
| | Module 06 | Module 07 |
|---|---|---|
| Test results | Log only | Log and JUnit XML |
| Artifacts of a complete run | 1 (Playwright) | 2 (JUnit and Playwright) |
| Run page | Job list | Job list and summary tables |
| Step identifiers | `install` | `install`, the four checks and `test_e2e` |
| Merge into `main` | Not protected | Blocked unless the required checks pass |

## Step identifiers and outcomes
```yaml
      - name: Type-check server
        id: typecheck_server
        if: ${{ !cancelled() && steps.install.outcome == 'success' }}
        run: npx --no -- tsc -p server/tsconfig.json
```
An `id` lets later steps read the result of this one.

| `id` | Validation | Job |
|---|---|---|
| `install` | `npm ci` | `checks` |
| `typecheck_server` | Backend type-check | `checks` |
| `build_web` | Frontend type-check and build | `checks` |
| `test_server` | Backend tests | `checks` |
| `test_web` | Frontend tests | `checks` |
| `test_e2e` | Playwright tests | `e2e` |

- `steps.<id>.outcome` is the result **before** `continue-on-error` is applied; `conclusion` is the result
  after it. This workflow does not use `continue-on-error`, so both match. `outcome` is still the safer
  choice for a report, because it cannot hide a failure.
- The four checks depend on `install`, not on each other, so one run reports every problem.

## npm arguments and reporters
```yaml
      # npm is called on the workspace directly: through the root scripts, a second npm would
      # consume the reporter flags. Paths are relative to the workspace folder.
      - name: Test server
        id: test_server
        if: ${{ !cancelled() && steps.install.outcome == 'success' }}
        run: >-
          npm test -w server --
          --reporter=default --reporter=junit
          --outputFile.junit=../reports/results/junit-server.xml
```
| Part | Purpose |
|---|---|
| `>-` | YAML joins the lines into one command |
| `-w server` | Runs the script of the `server` workspace |
| `--` | Everything after it goes to the script, not to npm |
| `--reporter=default` | Keeps the readable output in the log |
| `--reporter=junit` | Adds the XML report |
| `--outputFile.junit=../reports/...` | Output path, relative to `server/` |

The root script `test:server` is `npm test -w server`. Passing flags through it would start a second npm
without its own `--`, and that npm would read the flags as its own options. The log of run #4 shows that
the direct call delivers them to Vitest:

```text
> vitest run --reporter=default --reporter=junit --outputFile.junit=../reports/results/junit-server.xml
JUNIT report written to /home/runner/work/bookmarks/bookmarks/reports/results/junit-server.xml
```

## JUnit XML reporting
JUnit XML is a standard format that many CI tools can read. Vitest writes one file per workspace:

| File | Content |
|---|---|
| `reports/results/junit-server.xml` | Backend tests |
| `reports/results/junit-web.xml` | Frontend tests |

The structure is `<testsuites>` → `<testsuite>` → `<testcase>`. The summary script adds up the
`tests`, `failures`, `errors` and `skipped` attributes of the `<testsuite>` elements only, because the root
repeats the same totals and reading both would count every test twice. If a file is missing or
incomplete, the script writes a warning and shows "not available" instead of a false zero.

## Playwright reporting
The reporters are set in `tests/e2e/playwright.config.ts`, which Module 07 did not change:

| Reporter | Output | Used for |
|---|---|---|
| `list` | Job log | Following the run |
| `html` | `playwright-report/` | Reviewing tests in a browser |
| `json` | `reports/results/playwright.json` | Totals in the summary |

Traces and screenshots are saved in `test-results/` only for failed tests. The summary shows four values:

| Value | Meaning |
|---|---|
| `expected` | Finished with the expected result |
| `unexpected` | Failed |
| `flaky` | Failed, then passed on a retry |
| `skipped` | Did not run |

Retries are set to 0, so `flaky` is always 0: an unstable test appears as `unexpected`.

## Artifacts and retention
```yaml
      - name: Upload JUnit reports
        if: ${{ !cancelled() && steps.install.outcome == 'success' }}
        uses: actions/upload-artifact@v4
        with:
          name: junit-pr-${{ github.event.pull_request.number }}-attempt-${{ github.run_attempt }}
          path: |
            reports/results/junit-server.xml
            reports/results/junit-web.xml
          if-no-files-found: error
          retention-days: 14
```
| | JUnit artifact | Playwright artifact |
|---|---|---|
| Name | `junit-pr-<PR>-attempt-<N>` | `playwright-pr-<PR>-attempt-<N>` |
| Job | `checks` | `e2e` |
| `if-no-files-found` | `error`: no reports at all is a problem | `ignore`: a run may stop before creating files |
| Retention | 14 days | 14 days |

- The attempt number keeps the artifacts of a re-run separate.
- `error` applies only when **no** file matches. If one of the two XML files is missing, the upload still
  succeeds, and the warning of the summary is what reveals it.
- After 14 days GitHub deletes the artifacts. Anything needed for longer must be saved elsewhere.

## Execution summary
`GITHUB_STEP_SUMMARY` is the path of a temporary file. Markdown written to it appears on the run page, so
nobody has to search the logs.

```yaml
      - name: Write execution summary
        if: ${{ always() }}
        env:
          RUN_ID: ${{ github.run_id }}
          TEST_SERVER: ${{ steps.test_server.outcome }}
```
```js
fs.appendFileSync(env.GITHUB_STEP_SUMMARY, [
  "## Checks: execution summary",
  "",
  `- **Pull Request:** #${env.PR_NUMBER}`,
```
These are shortened extracts. Each job writes its own summary with the PR, the commit SHA, the execution
ID and its results. The summary only reports: the job result still comes from the checks.

## Status Checks vs Required Status Checks
| | Status check | Required status check |
|---|---|---|
| What it is | A result attached to a commit | A status check named in a protection rule |
| Who creates it | The workflow, one per job | A repository administrator |
| If it fails | The PR shows a red mark | The PR cannot be merged |
| If it never reports | Nothing happens | The PR stays blocked |
| In this project | `checks` and `e2e` on every PR | `checks` and `e2e` on PRs to `main` |

The names come from the job names. Renaming a job without updating the rule would leave PRs waiting for a
check that never arrives.

### Why a skipped `e2e` is not enough
GitHub reports a job skipped by a condition as successful for required checks. When `checks` fails,
`e2e` is skipped, and that skipped result does not block the merge by itself. If `e2e` were the only
required check, a PR with failing unit tests could be merged.

| Result | Required: only `e2e` | Required: `checks` and `e2e` |
|---|---|---|
| `checks` fails, `e2e` skipped | **Not blocked** | Blocked by `checks` |
| `checks` passes, `e2e` fails | Blocked | Blocked by `e2e` |
| Both pass | Allowed | Allowed |

This is why both jobs are required. This table describes GitHub's documented behavior; the "only `e2e`"
configuration was not tested.

## Branch Protection Rules
A branch protection rule sets the conditions for changing a branch. The values below were read from the
GitHub API on 2026-12-17 and match the planned configuration.

| Setting for `main` | Value | Reason |
|---|---|---|
| Require a pull request before merging | Enabled | No direct pushes |
| Require approvals | Disabled (0 approvals) | One-person training repository |
| Require status checks to pass | Enabled | Turns the checks into a gate |
| Required checks | `checks`, `e2e` (GitHub Actions) | Covers the skipped case above |
| Require branches to be up to date | Enabled | Tests the result of combining both branches |
| Do not allow bypassing | Enabled | Administrators follow the same rule |
| Allow force pushes | Disabled | Protects history |
| Allow deletions | Disabled | Protects the branch |

### Configuration steps
1. Open **Settings → Branches** and add a classic branch protection rule for `main`.
2. Enable **Require a pull request before merging** and leave **Require approvals** off.
3. Enable **Require status checks to pass before merging** and **Require branches to be up to date
   before merging**.
4. Search for `checks` and `e2e` and add both. They appear only after the workflow has run.
5. Enable **Do not allow bypassing the above settings**.
6. Leave **Allow force pushes** and **Allow deletions** off, then save.

An administrator can read the rule with:
```zsh
gh api repos/veronicaromoml/bookmarks/branches/main/protection
```

## Why two Pull Requests
| | [PR #7](https://github.com/veronicaromoml/bookmarks/pull/7) — official | [PR #8](https://github.com/veronicaromoml/bookmarks/pull/8) — experimental |
|---|---|---|
| Source | `bootcamp/module-07-quality-gates` | `bootcamp/m07-fault-injection` |
| Target | `bootcamp/module-06-github-actions` | `main` |
| Purpose | Deliver the permanent implementation | Prove blocking and recovery |
| Target protected | No | Yes |
| State on 2026-12-17 | Open | Closed without merging |

The official PR targets the previous module's branch, so its diff shows only this module. That branch is
not protected, so PR #7 cannot demonstrate merge blocking. The experiment needed a PR against `main`, and
a separate branch kept the intentional failure out of the official history. PR #8 also contains the
commits of earlier modules, because they are not in `main` yet. It was never intended to be merged.

## Controlled Fault Injection
Controlled fault injection means causing a known failure on purpose to confirm that a protection works. A
gate that has never failed has not been proven. Commit `aa65fb4` added one step at the end of `checks`:

```yaml
      - name: Controlled quality gate failure
        run: |
          echo "::error::Intentional quality gate failure"
          exit 1
```
The failure was added to the **workflow**, not to the application or its tests. This keeps the cause
certain, leaves the tests correct and makes the change easy to remove.

```mermaid
sequenceDiagram
  participant Dev as Developer
  participant CI as GitHub Actions
  participant PR as PR #8 to main
  Dev->>PR: Push aa65fb4 (injected failure)
  PR->>CI: Run #5
  CI-->>PR: checks = failure, e2e = skipped
  Note over PR: Required check failed
  Dev->>PR: Push e062ede (git revert)
  PR->>CI: Run #6
  CI-->>PR: checks = success, e2e = success
  Note over PR: Required checks satisfied
  Dev->>PR: Close without merging
```

### Why the JUnit reports show success in a failed run
In run #5 all 393 tests passed, and the job still failed. Both facts are correct:

1. The test steps finished and wrote their XML files.
2. The reports were uploaded and the summary was written.
3. Only then did the injected step fail.

JUnit describes tests, not the whole job. The summary covers four named validations, and the injected step
was not one of them, so the log shows all four passed to it as `success`. To know whether a run passed,
read the job status, not only the test report.

## Exit codes and error annotations
| Line | Effect |
|---|---|
| `echo "::error::..."` | Creates a red annotation. It does **not** fail the step |
| `exit 1` | Returns a non-zero exit code. This is what fails the step |

Run #5 recorded both:
```text
##[error]Intentional quality gate failure
##[error]Process completed with exit code 1.
```
The chain was: `exit 1` → the step fails → `checks` fails → `e2e` is skipped → the run fails → the
required check `checks` is not satisfied. `::warning::`, used by the summary script, works the same way
with a yellow annotation.

## Recovery with git revert
```zsh
git revert --no-edit aa65fb4
git push
```
| | `git revert` | `git reset` and force push |
|---|---|---|
| History | Adds a commit that undoes the change | Removes the commit |
| Force push | Not needed | Needed |
| Evidence | Failure and recovery stay visible | The failure disappears |

`--no-edit` accepts the default commit message. The result was commit `e062ede`, which removed the five
added lines. Comparing the code before `aa65fb4` with `e062ede` shows no differences. The push started run
#6, so the recovery was validated by the same gate.

## Execution evidence
All runs are from 2026-12-17. Results were read from the GitHub API and the job logs.

| | [Run #4](https://github.com/veronicaromoml/bookmarks/actions/runs/50114490128) | [Run #5](https://github.com/veronicaromoml/bookmarks/actions/runs/50118239760) | [Run #6](https://github.com/veronicaromoml/bookmarks/actions/runs/50119708323) |
|---|---|---|---|
| Purpose | Official implementation | Injected failure | Recovery |
| Execution ID | 50114490128 | 50118239760 | 50119708323 |
| PR | #7 | #8 | #8 |
| Commit | `35e1a39` | `aa65fb4` | `e062ede` |
| Result | Success | Failure | Success |
| `checks` | Success, 34 s | Failure, 32 s | Success, 31 s |
| `e2e` | Success, 1 min 41 s | Skipped | Success, 2 min 16 s |
| Backend tests | 215 passed | 215 passed | 215 passed |
| Frontend tests | 178 passed | 178 passed | 178 passed |
| Playwright tests | 136 passed | Not run | 136 passed |
| Total | 529 passed | 393 passed | 529 passed |
| Artifacts | 2 | 1 | 2 |
| Total duration | 2 min 23 s | 35 s | 2 min 53 s |

| Run | Artifact | Size | Expires |
|---|---|---|---|
| #4 | `junit-pr-7-attempt-1` | 11,908 bytes | 2026-12-31 |
| #4 | `playwright-pr-7-attempt-1` | 343,154 bytes | 2026-12-31 |
| #5 | `junit-pr-8-attempt-1` | 11,883 bytes | 2026-12-31 |
| #6 | `junit-pr-8-attempt-1` | 11,884 bytes | 2026-12-31 |
| #6 | `playwright-pr-8-attempt-1` | 422,062 bytes | 2026-12-31 |

### Merge blocking
| Fact | Status |
|---|---|
| `main` requires `checks` and `e2e`, also for administrators | Verified in the API |
| `checks` failed for `aa65fb4` | Verified in the API and the log |
| GitHub enforces the rule: PR #1, which targets `main` and has no checks, is `BLOCKED` | Verified in the API |
| PR #8 is `CLEAN` after the recovery | Verified in the API |
| The merge box of PR #8 while run #5 was the latest run | Not captured; blocking follows from the facts above |

For a failed required check, GitHub shows a message such as "Merging is blocked due to failing merge
requirements." The API reports only the current state, so the past state of PR #8 cannot be read now.

### Actions runtime warning
Every job that ran showed this warning. It did not cause the failure of run #5.

```text
Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on
Node.js 24: actions/checkout@v4, actions/setup-node@v4, actions/upload-artifact@v4.
```
| | Actions runtime | Project runtime |
|---|---|---|
| What it runs | The code inside `checkout`, `setup-node` and `upload-artifact` | `npm ci`, type checks, build and tests |
| Who chooses it | The authors of each action | `node-version: 20` in the workflow |
| Version observed | Forced to Node.js 24 | `v20.20.2` |
| How to remove the warning | Use action versions that target Node.js 24 | Changing it has no effect on the warning |

## Security considerations
- The token is read-only (`contents: read`) and the workflow uses no secrets. Reports and summaries need
  no extra permission.
- Values reach the summary script through `env`, not by inserting expressions into the code. They are
  numbers, a commit SHA and fixed outcomes, never text written by a user.
- Administrators cannot bypass the rule, but they can still edit or remove it.
- For `pull_request` events, the workflow comes from the PR itself. A PR can therefore weaken its own
  checks, so changes to `.github/workflows/` need human review. Approvals are disabled, so GitHub does not
  enforce that review.
- The repository is public. Do not put sensitive data in tests, reports, traces or summaries.
- The actions use the `v4` tag, which can be moved. Pinning a full commit SHA would be stricter.
- `npm ci` reported 8 known vulnerabilities (4 moderate, 1 high, 3 critical). No gate covers them, and they
  were not analyzed in this module.

## Limitations
- **Artifacts were not downloaded.** Their names, sizes and expiry dates are verified; their contents were
  not inspected.
- **The rendered summaries were not captured.** The steps succeeded and the logs show the values passed to
  them. Test totals in this document come from the test output in the logs.
- **The merge box of PR #8 was not captured** during the failure, as explained above.
- Only `main` is protected. PRs between module branches run the checks but can be merged without them.
- Cancellation, a real test failure and a missing report were not tested in this module.
- A passing gate proves only what the checks cover. There is no linter, coverage threshold or dependency
  audit, and only Linux, Node.js 20 and Chromium are tested.
- The rule is not stored in the repository, so changes to it do not appear in a PR.
- If a cancelled run stops `e2e`, its summary is not written, because that step uses `!cancelled()`.

## Reproduction
### 1. Run the validations locally
Use Node.js 20 and keep ports 3001, 3002 and 5173 free. From the repository root:
```zsh
npm ci
npx --no -- tsc -p server/tsconfig.json
npm run build -w web
npm test -w server -- --reporter=default --reporter=junit --outputFile.junit=../reports/results/junit-server.xml
npm test -w web -- --reporter=default --reporter=junit --outputFile.junit=../reports/results/junit-web.xml
npm run e2e:install
npm run test:e2e
```
The reports are saved in `reports/results/`, which Git ignores.

### 2. Validate the implementation on GitHub
1. Push the module branch and open a PR.
2. Wait for `checks` and `e2e`, then open the run page.
3. Confirm the two summaries and the two artifacts.

### 3. Protect `main`
Follow [Configuration steps](#configuration-steps).

### 4. Inject the failure
```zsh
git switch -c bootcamp/m07-fault-injection bootcamp/module-07-quality-gates
```
Add the step shown in [Controlled Fault Injection](#controlled-fault-injection) at the end of `checks`,
then:
```zsh
git add .github/workflows/ci.yml
git commit -m "test: inject controlled quality gate failure"
git push -u origin bootcamp/m07-fault-injection
gh pr create --base main --title "Module 07 - Controlled Quality Gate Failure" --body "Do not merge."
```
Confirm that `checks` fails, `e2e` is skipped and the merge is blocked. Take a screenshot of the merge box
now, because this state cannot be recovered later.

### 5. Recover
```zsh
git revert --no-edit <failure-commit>
git push
```
Confirm that both jobs pass and the merge button is enabled. Close the PR **without merging**.

### 6. Review the evidence
```zsh
gh run view 50118239760
gh run view 50118239760 --log-failed
gh pr view 8 --json state,mergeStateStatus
gh run download 50114490128 --name junit-pr-7-attempt-1
```

## Final deliverables
| Deliverable | Location |
|---|---|
| Workflow with reports, artifacts and summaries | `.github/workflows/ci.yml` |
| Official implementation | [PR #7](https://github.com/veronicaromoml/bookmarks/pull/7) |
| Blocking and recovery experiment | [PR #8](https://github.com/veronicaromoml/bookmarks/pull/8) |
| Successful, failed and recovery runs | [#4](https://github.com/veronicaromoml/bookmarks/actions/runs/50114490128), [#5](https://github.com/veronicaromoml/bookmarks/actions/runs/50118239760), [#6](https://github.com/veronicaromoml/bookmarks/actions/runs/50119708323) |
| Branch protection rule | Repository settings, branch `main` |
| Documentation | `docs/bootcamp/module-07-quality-gates.md` |

## Conclusion
The pipeline now validates each PR, publishes evidence and controls what reaches `main`. The experiment
showed that one failed step makes `checks` fail and `e2e` skip even when all tests that ran pass, and that
`git revert` restores a passing state without rewriting history. Requiring both jobs is essential, because
a skipped `e2e` does not block a merge. The main follow-ups are updating the v4 actions, reviewing the
reported vulnerabilities and requiring approval for workflow changes.
