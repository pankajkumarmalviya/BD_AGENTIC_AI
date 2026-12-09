# Bridge CLI Plugin: How It Helps the Inner Loop

**Status:** Draft. Based on the "Agentic Inner Loop - GPL 2H26" requirements doc and the current repo.

---

## Quick terms

- **Inner loop:** the developer and their AI agent find and fix security issues on their own branch, before merging.
- **Plugin:** a set of instructions (called skills) that teaches the AI agent to run security scans and act on the results.
- **Bridge CLI:** Black Duck's command-line tool that runs the scans.
- **Polaris:** Black Duck's platform where scan results are stored and tracked.

---

## The idea in one sentence

The developer asks the AI agent in plain language. The plugin runs Bridge CLI and Polaris, and the agent reports back in the same chat. The developer approves each step.

---

## The loop

Setup happens once. Then the developer goes through six steps: **Find, Fetch, Filter, Triage, Fix, Verify**.

| Step | What the developer asks | What the plugin does today | Status |
|---|---|---|---|
| **Setup** (once) | "Set up security scanning" | Saves the server URL and token, reads existing CI config | Works (`/blackduck-init`) |
| **Find** | "Scan my changes" | Scans the current branch and shows a severity count | Works |
| **Fetch** | "Show me the issues" | Pulls existing issues from Polaris without rescanning, and writes a report file | Works for up to 500 issues. Paging planned. |
| **Filter** | "Only the critical ones in this folder" | Not a separate step. Choosing all, critical, or specific issues happens during Fix. | Not built |
| **Triage** | "Which of these are real?" | Not built | Not built |
| **Fix** | "Fix the ones I picked" | Creates a branch, applies fixes, commits, pushes, and opens a pull request after approval | Works. Gap: each run creates a new branch instead of updating the existing one. |
| **Verify** | "Check the fix" | Reruns the scan on the fix branch and compares results | Partly. Build checks, tests, and retry are planned. |

**In short:** Setup, Find, Fetch, and Fix work today. Filter and Triage are not built. Verify only checks the scan.

---

## Example session

This shows the intended flow. The numbers are made up.

```
Dev:   /blackduck-init          → Polaris set up, token saved
Agent: Scan done. 23 issues: 2 critical, 5 high, 10 medium, 6 low.
Dev:   /blackduck-remediate     → Issue report written
Agent: 23 issues listed, with file and fix steps for each.
Dev:   /blackduck-triage        → "Critical and high in src/auth/"
Agent: Made branch fix/..., applied 7 fixes. Commit, push, and open a PR?
Dev:   yes
Agent: PR opened. Run /blackduck-reverify after CI.
Dev:   /blackduck-reverify      → 7 fixed, 0 new issues
```

---

## Why it helps

- **No switching tools.** The developer stays in the agent and repo they already use.
- **Set up once.** Credentials and project settings are saved.
- **The agent does the tedious work.** It reads reports, edits files, writes commit messages, and opens PRs. The developer approves each step.
- **Same result every time.** The skills run the same Bridge CLI commands.

---

## A naming note: "triage"

The requirements doc uses **triage** to mean deciding what matters. In this repo, `/blackduck-triage` **applies fixes**. The doc calls that step **Fix**. This page uses the doc's meaning. The skill name will change later.

---

## Roadmap (planned, not committed)

- Filter and triage, using Polaris history and org rules
- Verify with build checks, tests, and retry on failure
- Update the existing PR instead of creating a new branch
- Central settings for policies and project context, plus token tracking
- A Polaris MCP server, so the agent calls tools directly instead of running scripts

---

## Open decisions

1. Does the developer or the agent make the final call on triage?
2. Which verification checks are in Phase 1?
3. Can the plugin create a project in Polaris if one doesn't exist yet?
4. Who chooses which AI model runs each step?

---

## Safety note

Fixes change code, so every change should be reviewed before it is committed. A document or report could contain text that misleads the AI agent. There is no policy against this yet, so review remains the safeguard.
