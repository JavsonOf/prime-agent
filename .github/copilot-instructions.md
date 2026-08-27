# Global Superpowers Bridge

<!-- global-superpowers-bridge:v1.2 -->

- Read `AGENTS.md` first. Every Prime Agent-specific rule and command prohibition in it remains authoritative.
- Read the task/issue brief and relevant repository documentation before editing.
- Work on an isolated feature branch/PR as required by `AGENTS.md`; never implement directly on `main`/`master` without explicit authorization.
- Treat each delegated implementation task as a fresh coding-agent session. Independent review must be a separate pass/session.
- When invoked through `@copilot` on an existing pull request, work only on THAT pull request's head branch. Do not create or publish another branch or separate PR from that session; GitHub restricts the session to one writable branch and branch escape may fail with HTTP 403 in `engine-tools-report_progress`.
- For PR-comment delegation, the controller creates the isolated branch/PR first and the agent modifies that PR branch directly. A genuinely separate branch/PR requires a new GitHub Agents/MCP task with the intended base branch.
- When available, use Superpowers process skills appropriate to the task: brainstorming, systematic debugging, TDD, and verification before completion claims.
- Follow Prime Agent's repository-native commands and test restrictions exactly; the global bridge never substitutes generic commands.
- Never expose secrets or credentials; do not merge, release, publish, deploy production changes, rotate credentials, change secrets, force-push default branches, or perform destructive actions without the required authorization.
- Report changed files, checks run, results, and unresolved risks. Use GitHub artifacts as durable execution state.

### v1.2 Dual-Engine Contract

- Cloud `@copilot` is the primary engine for all tasks.
- If Copilot quota, credits, plan, or entitlement prevents cloud execution, or the user explicitly requests `FORCE BYOK`, fall back to the repository-local BYOK runner on this same PR head branch via a temporary `.github/superpowers/byok-task.json` trigger file.
- BYOK uses the repository Actions `OPENAI_API_KEY` secret through the Copilot SDK. The key must never be exposed, requested, committed, or logged anywhere.
- The BYOK AI session does not own commit, push, merge, release, deploy, secret-rotation, or Bridge governance/runtime-file operations. The workflow wrapper owns same-branch commit/push and removes the trigger file after execution.
- All Prime command prohibitions, test restrictions, and git rules remain fully authoritative for BYOK tasks.
- If the standard reviewer is unavailable, a separate `mode: "review"` BYOK task is strictly read-only and posts its result as a PR comment; it makes no code changes.
- Merge remains prohibited without the authorization required by Prime rules and the user.

<!-- /global-superpowers-bridge:v1.2 -->
