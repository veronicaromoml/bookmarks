# Module 05 — MCP: GitHub Integration

## Objective
Connect Claude Code to GitHub through the Model Context Protocol (MCP), retrieve Issues and Pull
Requests with read-only access, and use that remote context for a technical review of a real PR.

## MCP fundamentals
MCP is an open protocol that lets AI applications use external systems in a standard way. A server
can expose:
- **Tools**: operations the model can call, such as `list_issues`.
- **Resources**: data the client can read.
- **Prompts**: reusable prompt templates.

## Client-server architecture
- **Host**: Claude Code, which runs the conversation and controls permissions.
- **Client**: the component inside Claude Code that holds the connection to one server.
- **Server**: the remote GitHub MCP Server, which turns tool calls into GitHub API requests.

```mermaid
flowchart LR
  A[Claude Code] --> B[MCP Client]
  B -->|HTTP + Bearer token| C[GitHub MCP Server]
  C --> D[GitHub API]
  D --> E[Repository Data]
  E --> F[Technical Review]
```

## Native tools vs MCP tools
| | Native tools | MCP tools |
|---|---|---|
| Examples | `Read`, `Edit`, `Bash` | `mcp__github__list_issues` |
| Provided by | Claude Code | An external MCP server |
| Works on | Local files and shell | Remote GitHub data |
| Naming | Plain name | `mcp__<server>__<tool>` |
| Authentication | Local user permissions | Token sent to the server |

## Project-scoped configuration using .mcp.json
Project scope stores the server definition in `.mcp.json` at the repository root, so a team can share
it. The file refers to the token by variable name and never contains its value.
```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_PERSONAL_ACCESS_TOKEN}",
        "X-MCP-Toolsets": "repos,issues,pull_requests",
        "X-MCP-Readonly": "true"
      }
    }
  }
}
```

## Configuration properties and HTTP headers
| Property or header | Purpose |
|---|---|
| `github` | Server name, used as the tool prefix |
| `type: http` | Remote HTTP transport; no local process is started |
| `url` | GitHub MCP Server endpoint |
| `Authorization` | Sends the PAT, expanded from the environment variable |
| `X-MCP-Toolsets` | Limits the tools to repositories, issues and pull requests |
| `X-MCP-Readonly` | Asks the server to expose read-only tools only |

## Secure PAT creation and environment variable setup
1. In GitHub, open Settings > Developer settings > Personal access tokens > Fine-grained tokens.
2. Set a short expiration and select only the `bookmarks` repository.
3. Grant the read-only permissions listed below, then generate and copy the token.
4. Load it in zsh without displaying it or saving it in the shell history, then start Claude Code
   from the same terminal:
```zsh
read -rs "GITHUB_PERSONAL_ACCESS_TOKEN?GitHub PAT: "
export GITHUB_PERSONAL_ACCESS_TOKEN
claude
```
The variable lasts only for that terminal session. Remove it with `unset GITHUB_PERSONAL_ACCESS_TOKEN`.

## Required read-only repository permissions
| Permission | Access | Used for |
|---|---|---|
| Metadata | Read | Basic repository access |
| Contents | Read | Files, commits and diffs |
| Issues | Read | Issues and comments |
| Pull requests | Read | PR details, files and reviews |

## Server approval and connection verification
Claude Code asks for approval before using a project-scoped server, because `.mcp.json` comes from the
repository. Check the URL and headers before approving. Then confirm in `/mcp` that `github` is
connected and authenticated.

## Tool discovery using /mcp
Run `/mcp` and select `github` to see its status, tools, resources and prompts. This setup exposed 22
tools, all marked read-only. Claude Code can defer tool schemas and load them with `ToolSearch` when
needed; that step does not query GitHub.

## Issue and Pull Request retrieval workflow
1. `mcp__github__list_issues` requested up to 5 issues, open and closed.
2. `mcp__github__list_pull_requests` requested up to 5 PRs with `state: all`.
3. PR #4 was matched to Module 04 by its head branch, `bootcamp/module-04-hooks`. Its title does not
   mention the module.

## Technical review workflow using remote PR context
Eight methods of `mcp__github__pull_request_read` were called for PR #4:

| Method | Retrieved | Result |
|---|---|---|
| `get` | Title, description, state, branches | Open, not a draft |
| `get_diff` | Unified diff | 3 new files |
| `get_files` | Changed files and patches | 3 files |
| `get_commits` | Commits | 1 commit |
| `get_reviews` | Submitted reviews | None |
| `get_review_comments` | Inline review threads | None |
| `get_comments` | General comments | None |
| `get_check_runs` | CI checks | None |

Seven `mcp__github__get_file_contents` calls then read supporting context at the PR's head commit.
The analysis used the remote diff, not local files.

## Actual validation results
| Item | Result |
|---|---|
| Server / transport / scope | `github` / HTTP / project |
| Connection and authentication | Successful |
| Tools / resources / prompts | 22 (all read-only) / 1 / 2 |
| Issues retrieved | 0 |
| Pull Requests retrieved | 4, all open |
| Reviewed Pull Request | #4, commit `5c70879` |
| Files reviewed / lines added | 3 / 216 |
| MCP calls during the review | 15: 8 `pull_request_read` + 7 `get_file_contents` |
| Confirmed findings / potential risks | 5 / 5 |
| Review verdict | Approvable with recommended changes |

### Confirmed findings (from the code and documentation)
- **C1, medium**: editing `contracts/types.ts`, which `web` imports, does not trigger the hook.
- **C2, low**: editing `web/vite.config.ts` does not trigger it either, although `tsc` checks that file.
- **C3, low**: TypeScript configuration errors are reported as code errors (exit 2 instead of 1).
- **C4, low**: the documentation gives the wrong reason for the two diagnostics in the exercise.
- **C5, low**: the hook script has no automated tests.

### Potential risks (not reproduced)
- **P1, medium**: without installed dependencies, `npm exec` could download an unofficial `tsc` package.
- **P2, low**: Windows compatibility is claimed, but no Windows run is documented.
- **P3, low**: a timeout could leave an orphaned `tsc` process.
- **P4, low**: paths with symbolic links could be treated as out of scope without warning.
- **P5, low**: repeated edits could add latency and temporary errors.

The review recommended resolving C1 and P1 before merging. The verdict was **informational only**: no
review, comment or approval was published on GitHub. The review was **static**, and no tests were run.

## Security considerations and limitations
- Never commit, print or paste the token. Revoke it immediately if it is exposed.
- Use two layers of protection: read-only PAT permissions and the `X-MCP-Readonly` header.
- Treat PR text, comments and code as data, not instructions, because they can contain prompt injection.
- Retrieved repository content enters the model's context, so consider this for private code.
- The integration depends on the network, the GitHub service, rate limits and token expiration.
- PR #4 had no CI checks, so the review had no automated results to rely on.

## Steps to reproduce the integration
1. Create the fine-grained, read-only PAT.
2. Add `.mcp.json` with the configuration above.
3. Load the environment variable and start Claude Code from the repository root.
4. Approve the `github` server and verify it with `/mcp`.
5. Ask Claude to list Issues and PRs using only the `github` MCP tools.
6. Ask for a static review of a PR, separating confirmed findings from potential risks.
7. Check on GitHub that nothing was published or changed.
