# Module 06 — GitHub Actions: Continuous Integration

## Objective
Run static analysis, unit and component tests, and end-to-end (E2E) tests automatically on every Pull
Request, with read-only permissions and downloadable test evidence. The workflow is
`.github/workflows/ci.yml`.

## CI fundamentals
Continuous Integration (CI) checks every proposed change in a clean environment, so problems appear
before the merge and do not depend on one developer's machine. This workflow only does CI: it does not
deploy or publish anything.

| Concept | Meaning | In this project |
|---|---|---|
| Workflow | Automated process defined in YAML | `Continuous Integration` |
| Event (trigger) | What starts the workflow | `pull_request` |
| Job | Group of steps that share one runner | `checks`, `e2e` |
| Step | One command or one action | `Install dependencies` |
| Runner | Machine that executes a job | `ubuntu-latest` |
| Action | Reusable step | `actions/checkout@v4` |

## Architecture
```mermaid
flowchart TD
  A[PR opened, updated or reopened] --> B[Workflow run]
  B --> C
  subgraph C[Job: checks]
    C1[Checkout, Node.js 20, npm ci] --> C2[Type-check server]
    C2 --> C3[Type-check and build web]
    C3 --> C4[Test server]
    C4 --> C5[Test web]
  end
  C -->|success| D
  C -->|failure| S[e2e skipped, run fails]
  subgraph D[Job: e2e]
    D1[Checkout, Node.js 20, npm ci] --> D2[Install Chromium]
    D2 --> D3[Playwright tests]
    D3 --> D4[Upload artifact]
  end
```

## YAML structure
YAML uses indentation to express nesting, `-` for list items and `|` for multi-line text.
`${{ ... }}` is a GitHub Actions expression, evaluated by GitHub.

| Key | Purpose |
|---|---|
| `name` | Name shown in the Actions tab |
| `on` | Events that start the workflow |
| `permissions` | Access granted to `GITHUB_TOKEN` |
| `concurrency` | Controls overlapping runs |
| `jobs` | The work to execute |

## Triggers
```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened]
```
- `opened`: a PR is created. `synchronize`: new commits reach its branch. `reopened`: a closed PR is
  opened again.
- There is no branch filter, so PRs against any base branch are checked. This matters here because
  PR #6 targets `bootcamp/module-05-mcp`, not `main`.
- There is no `push`, `schedule` or `workflow_dispatch` trigger. A push without an open PR runs nothing.

## Jobs, steps and runners
```yaml
jobs:
  checks:
    runs-on: ubuntu-latest
    timeout-minutes: 15
```
- Each job gets its own GitHub-hosted runner. Files are not shared between jobs, so `e2e` checks out
  the code and installs dependencies again.
- Steps in a job run in order and share the same file system.
- `timeout-minutes` stops a blocked job: 15 minutes for `checks`, 20 for `e2e`.
- `ubuntu-latest` is a moving label. Both observed runs used the `ubuntu-26.04` image.

## uses, with and run
```yaml
      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - name: Install dependencies
        id: install
        run: npm ci
```
| Keyword | Purpose |
|---|---|
| `uses` | Runs a published action at a given version |
| `with` | Passes inputs to that action |
| `run` | Executes a shell command |
| `id` | Lets later steps refer to this one, as in `steps.install.outcome` |

## Variables and contexts
The workflow defines no `env` block and uses no `vars`. It reads values from GitHub contexts:

| Expression | Value | Used for |
|---|---|---|
| `github.event.pull_request.number` | PR number | Concurrency group, artifact name |
| `github.run_attempt` | Attempt number; increases on re-runs | Artifact name |
| `steps.install.outcome` | Result of `npm ci` | Conditions of the checks |

GitHub also sets `CI=true` on the runner. The Playwright configuration reads it in
`forbidOnly: !!process.env.CI`, so a forgotten `test.only` fails the run in CI.

## Secrets and GITHUB_TOKEN
- **Secrets** are encrypted values read with `${{ secrets.NAME }}`. This workflow uses none, because
  the tests need no external service.
- **`GITHUB_TOKEN`** is a temporary token that GitHub creates for each job. Nobody has to create or store
  it. The workflow never names it, but `actions/checkout` uses it by default to fetch the code.
- It is unrelated to the personal access token used for MCP in Module 05.

## Permissions
```yaml
permissions:
  contents: read
```
This applies least privilege: when `permissions` is declared, every scope not listed gets no access,
except `metadata`, which is always readable. The logs of both runs confirmed the result:
`Contents: read` and `Metadata: read`. The workflow cannot push commits, comment on PRs or create
releases. Uploading artifacts needs no extra permission.

## npm ci
| | `npm ci` | `npm install` |
|---|---|---|
| Versions | Exactly those in `package-lock.json` | May resolve new ones |
| Lock file | Never changed; fails if it does not match `package.json` | May be updated |
| `node_modules` | Deleted and installed again | Updated in place |

This makes the installation repeatable. One `npm ci` at the root installs both workspaces, `server` and
`web`. Both runs reported 331 packages added.

## Cache
`cache: npm` stores npm's download cache, not `node_modules`. The key includes a hash of
`package-lock.json`, so changing dependencies creates a new cache. `npm ci` still runs every time.

| Run | Job | Observed behavior |
|---|---|---|
| #1 | `checks` | No cache found; the job failed and the save step was skipped |
| #2 | `checks` | Cache saved at the end of the job |
| #2 | `e2e` | Cache hit on the same key, restored successfully |

## Concurrency
```yaml
concurrency:
  group: ci-pr-${{ github.event.pull_request.number }}
  cancel-in-progress: true
```
Each PR has its own group. A new commit cancels the run still in progress for that PR, without affecting
other PRs. No cancellation was observed: the two runs did not overlap.

## Job dependencies with needs
```yaml
  e2e:
    needs: checks
```
Jobs run in parallel by default. With `needs`, `e2e` starts only if `checks` succeeds, which avoids
spending time on slow tests when a basic check has failed. Run #1 showed this: `checks` failed and `e2e`
was skipped.

## Static analysis
```yaml
      # Each check runs even if an earlier one failed, so one run reports every problem.
      - name: Type-check server
        if: ${{ !cancelled() && steps.install.outcome == 'success' }}
        run: npx --no -- tsc -p server/tsconfig.json

      - name: Type-check and build web
        if: ${{ !cancelled() && steps.install.outcome == 'success' }}
        run: npm run build -w web
```
- Static analysis here means TypeScript type checking in strict mode. The project has no linter.
- `npx --no` uses the installed `tsc` and refuses to download a package if it is missing.
- The web build runs `tsc && vite build`, so it also proves that the production bundle can be created.
- By default, a failed step skips the following ones. The `if` condition changes that for the checks, as
  long as the installation succeeded. The job still fails if any check fails.

## Tests
| Step | Command | Tools | Scope |
|---|---|---|---|
| Test server | `npm run test:server` | Vitest, supertest | API and database |
| Test web | `npm run test:web` | Vitest, Testing Library, jsdom | Components and search logic |
| Run end-to-end tests | `npm run test:e2e` | Playwright, Chromium | Full application |

```yaml
      - name: Install Chromium and system dependencies
        run: npm run e2e:install -- --with-deps
```
The `--` passes `--with-deps` to `playwright install chromium`, which also installs the Linux libraries
the browser needs. Playwright starts the API (port 3001), a legacy-database API (3002) and the web app
(5173) by itself. It uses one worker and zero retries, so an unstable test is not hidden.

## Artifacts
```yaml
      - name: Upload Playwright artifacts
        if: ${{ !cancelled() }}
        uses: actions/upload-artifact@v4
        with:
          name: playwright-pr-${{ github.event.pull_request.number }}-attempt-${{ github.run_attempt }}
          path: |
            playwright-report/
            reports/results/playwright.json
            test-results/
          if-no-files-found: ignore
          retention-days: 14
```
Artifacts keep files after the runner is deleted. `!cancelled()` uploads them even when tests fail, which
is when they are most useful. Because of `if-no-files-found: ignore`, a green upload step does not prove
that an artifact exists; check the run's artifact list.

| Run | Artifact | Evidence |
|---|---|---|
| #1 | None | `e2e` was skipped; the GitHub API listed 0 artifacts |
| #2 | `playwright-pr-6-attempt-1` | 2 files, 341,835 bytes, expires 2026-12-30 |

The existence and size of the artifact were confirmed in the log and the GitHub API. It was not
downloaded, so its contents were not inspected.

## Exit codes
A command reports its result with an exit code: `0` means success and any other value means failure.
GitHub marks the step, the job and the run from that value. In run #1:

```text
npm error command sh -c vitest run
##[error]Process completed with exit code 1.
```
The chain was: a failed test → Vitest exits with 1 → `npm` passes it on → the step and `checks` fail →
`e2e` is skipped → the run fails.

## Local results
These results come from the PR #6 description and from files saved on the development machine. The tests
were not run again for this document.

| Check | Result | Source |
|---|---|---|
| Web type check and build | Passed | PR description |
| Server tests | 215 passed | PR description |
| Web tests | 177 passed, 1 failed | PR description |
| E2E tests | 39 passed, with failures under investigation | PR description |
| Last saved E2E run | 1 test run (AC42), 1 failed | `reports/results/playwright.json` |

The last saved E2E run failed because the Chromium executable was not installed
(`browserType.launch: Executable doesn't exist`), not because of an application assertion. It does not
explain the other local failures. No complete local E2E pass is recorded here.

## GitHub results
Both runs belong to [PR #6](https://github.com/veronicaromoml/bookmarks/pull/6), on 2026-12-16.

| | [Run #1](https://github.com/veronicaromoml/bookmarks/actions/runs/49862613401) | [Run #2](https://github.com/veronicaromoml/bookmarks/actions/runs/49906907923) |
|---|---|---|
| Commit | `5b19427` | `ca8a9c0` |
| Result | Failure | Success |
| Duration | 33 s | 2 min 22 s |
| Type-check server | Passed | Passed |
| Type-check and build web | Passed | Passed |
| Server tests | 215 passed | 215 passed |
| Web tests | 177 passed, 1 failed | 178 passed |
| E2E tests | Skipped | 136 passed |
| Artifacts | 0 | 1 |

### Failure and fix
Run #1 failed in `web/src/search.test.ts`, in the test "F1: matches a term found only in the URL
fragment", with the message `Expect test to fail`. The test was marked `it.fails`, which passes only
while its assertions fail. The assertions now passed, so Vitest reported an error. Commit `ca8a9c0`
changed `it.fails` to `it`, which turned it into a normal regression test. Application code did not
change. Run #2 then passed.

### Actions runtime warning
Both runs showed this warning. It did not cause the failure of run #1.

```text
Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on
Node.js 24: actions/checkout@v4, actions/setup-node@v4, actions/upload-artifact@v4.
```
- The text above is from `e2e`. In `checks` it lists only `checkout` and `setup-node`.
- It refers to the runtime **inside the actions**, not to `node-version: 20`, which selects the version
  for the project's commands. The logs showed the project running on Node.js `v20.20.2`.
- The actions worked on Node.js 24, so nothing is broken today.
- Recommended follow-up: move to major versions of these actions that target Node.js 24, after reading
  their release notes. Changing `node-version` would not remove the warning.

## Security
- The token is read-only and the workflow uses no secrets.
- `pull_request` is safer than `pull_request_target` for running PR code: for PRs from forks, GitHub
  gives a read-only token and does not pass repository secrets.
- The expressions used inside the workflow are numbers or fixed outcomes. No PR title, branch name or
  other user-controlled text is inserted into a `run` command.
- The actions use the `v4` tag, which can be moved. Pinning a full commit SHA would be stricter.
- `npm ci` runs the installation scripts of dependencies, so the lock file must be reviewed in PRs.
- The repository is public. Do not put sensitive data in logs, reports or traces.
- `npm ci` reported 8 known vulnerabilities in both runs (run #2: 4 moderate, 1 high, 3 critical). The
  workflow does not fail because of them, and they were not analyzed in this module.

## Limitations
- `main` had no branch protection rule when checked, so a failed run does not block a merge by itself.
- Only Linux, Node.js 20 and Chromium are tested. Other systems and browsers are not covered.
- There is no linter, coverage threshold, dependency audit or deployment.
- The E2E test files are outside both `tsconfig.json` scopes, so they are not type-checked.
- Merging to `main` does not trigger a new run.
- Only two runs were observed, which is not enough to judge long-term stability.

## Reproduction
### Locally
Use Node.js 20 and keep ports 3001, 3002 and 5173 free. From the repository root:
```zsh
npm ci
npx --no -- tsc -p server/tsconfig.json
npm run build -w web
npm run test:server
npm run test:web
npm run e2e:install
npm run test:e2e
```
Run `echo $?` right after a command to see its exit code. On Linux, use
`npm run e2e:install -- --with-deps` as in CI.

### On GitHub
1. Push a branch and open a PR, or push a new commit to an open PR.
2. Open the PR's **Checks** tab and select **Continuous Integration**.
3. Review `checks` first, then `e2e`. Open a failed step to read its log.
4. Download the artifact from the run summary before it expires.

With the GitHub CLI:
```zsh
gh run list --branch bootcamp/module-06-github-actions
gh run view 49906907923 --log
gh run download 49906907923 --name playwright-pr-6-attempt-1
```

## Conclusion
Every PR now gets type checking, a production build, and unit, component and E2E tests in a clean
environment with minimal permissions. The first run found an outdated test expectation, and the second
confirmed the fix with all checks passing. The main follow-ups are updating the v4 actions and requiring
the checks before merging.
