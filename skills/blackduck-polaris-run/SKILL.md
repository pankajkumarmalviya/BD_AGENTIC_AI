---
name: blackduck-polaris-run
description: >
  Non-interactive outer-loop run for CI. Scans with Polaris, fetches critical issues,
  fixes them on a new branch, and opens a GitLab merge request. Never asks questions.
  Credentials come from environment variables only.
---

# Black Duck Polaris Run (CI, non-interactive)

You run inside a CI pipeline. No human is watching and nobody can answer questions.
Run every step, record the result of each one, and finish with a short summary.

## Rules (read first)

- **Never ask the user anything.** If something is missing, stop and print the missing name.
- **Critical issues only.** Ignore high, medium, and low findings.
- **Never print a token or password.** Refer to variables by name only.
- **Never merge.** Open a merge request for a person to review.
- **Only edit files that a critical finding points to.**

## Required environment variables

Check these names with `printenv`. Print only whether each one is set, never its value.

| Name | Used for |
|---|---|
| `POLARIS_SERVER_URL` | Polaris scan and fetch |
| `POLARIS_ACCESS_TOKEN` | Polaris scan and fetch |
| `GITLAB_USER_TOKEN` | Creating the merge request |
| `CI_API_V4_URL`, `CI_PROJECT_ID`, `CI_PROJECT_DIR`, `CI_COMMIT_REF_NAME` | Set by GitLab CI |

Optional, only needed when the matching scanner is used: `BLACKDUCKSCA_URL`, `BLACKDUCKSCA_API_TOKEN`, `COVERITY_URL`, `COVERITY_USER`, `COVERITY_PASSWORD`.

Run this check and stop if it prints anything other than `OK`:

```bash
for v in POLARIS_SERVER_URL POLARIS_ACCESS_TOKEN GITLAB_USER_TOKEN CI_API_V4_URL CI_PROJECT_ID CI_PROJECT_DIR CI_COMMIT_REF_NAME; do
  printenv "$v" >/dev/null || { echo "MISSING $v"; exit 1; }
done
echo OK
```

## Step 1: Scan with Polaris

Build the input from the environment. The generator reads the Polaris credentials from the environment, so no token goes on the command line:

```bash
cd "$CI_PROJECT_DIR"
node ~/.claude/skills/blackduck-init/cli/generate-input.js \
  --stage polaris \
  --directory "$CI_PROJECT_DIR" \
  --app-name "$CI_PROJECT_NAME" \
  --project-name "$CI_PROJECT_NAME" \
  --assessment-types "SAST,SCA" \
  --output /tmp/polaris_input.json
```

Run Bridge CLI on that input. Use `BRIDGE_CLI_PATH` if it is set, otherwise `bridge-cli` from the PATH:

```bash
BRIDGE="${BRIDGE_CLI_PATH:-bridge-cli}"
"$BRIDGE" --stage polaris --input /tmp/polaris_input.json --out /tmp/polaris_output.json
```

Scan files stay in `/tmp`. Never write them into the repo.

If the scan fails, stop and report the Bridge CLI error. Do not retry more than once.

## Step 2: Get the project ID and branch ID

Open `/tmp/polaris_output.json` and find the "View Details" URL. Take `projectId` from the `/projects/{projectId}/` path and `branchId` from the `branchId=` query parameter. If either is missing, stop and report that the IDs could not be read.

## Step 3: Fetch the issues

```bash
node ~/.claude/skills/blackduck-remediate/cli/fetch-polaris-issues.js \
  --projectId "$PROJECT_ID" \
  --branchId "$BRANCH_ID" \
  --output /tmp/polaris-issues.json
```

Keep only findings whose severity is `CRITICAL`. If there are none, write "No critical issues" in the summary and stop with success.

## Step 4: Fix the critical issues

Keep one results list for the whole run. Add one row per critical finding with: issue ID, issue name, file, line, status (`FIXED` or `NOT FIXED`), and what was changed or why it was skipped.

For each critical finding:
1. Open the file it names and read the surrounding code.
2. Apply the fix the finding recommends, using the Edit tool, with the smallest change that resolves it.
3. If the fix is unclear, the file is missing, or the fix would touch code outside the finding, mark it `NOT FIXED` and record the reason.

Do not fix anything that is not a critical finding. Do not create one branch per fix. All fixes go into the same commit.

## Step 5: Write the report

Create `CRITICAL_FIXES_REPORT.md` in the repo root from the results list, using this layout:

```markdown
# Critical Polaris Findings: Fix Report

- **Pipeline:** {CI_PIPELINE_ID}
- **Branch:** {BRANCH}
- **Date:** {today's date}

## Summary

| Critical findings | Fixed | Not fixed |
|---|---|---|
| {n} | {n} | {n} |

## Fixed

| # | Issue ID | Issue | File | Line | What changed |
|---|---|---|---|---|---|

## Not fixed

| # | Issue ID | Issue | File | Line | Reason |
|---|---|---|---|---|---|
```

If a table has no rows, keep its heading and write "None" under it. Never write tokens, passwords, or file contents into the report.

## Step 6: Commit, push, and open a merge request

Create one branch for the whole run. Commit the fixes and the report together:

```bash
BRANCH="fix/polaris-critical-${CI_PIPELINE_ID:-manual}"
git checkout -b "$BRANCH"
# Stage only the edited tracked files and the report. Never use `git add -A`.
git add -u
git add CRITICAL_FIXES_REPORT.md
git commit -m "Fix critical Polaris findings and add fix report"
# Send the token as a header so it never appears in the remote URL or the logs
AUTH=$(printf 'oauth2:%s' "$GITLAB_USER_TOKEN" | base64 | tr -d '\n')
git -c http.extraHeader="Authorization: Basic $AUTH" push origin "$BRANCH"
```

Open the merge request through the GitLab API. Send the token in a header, not in the URL:

```bash
curl -sS -X POST "$CI_API_V4_URL/projects/$CI_PROJECT_ID/merge_requests" \
  -H "PRIVATE-TOKEN: $GITLAB_USER_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"source_branch\":\"$BRANCH\",\"target_branch\":\"$CI_COMMIT_REF_NAME\",\"title\":\"Fix critical Polaris findings\",\"description\":\"Automated fixes for critical Polaris findings. Review before merging.\"}"
```

If there are no critical findings, do not create a branch or a merge request. If there are critical findings but none were fixed, still open the merge request, so the report can be reviewed.

## Step 7: Summary

Print one short block:
- number of critical findings, fixed, and not fixed
- the report path: `CRITICAL_FIXES_REPORT.md`
- the merge request URL, or "no changes"

Do not print tokens, file contents, or full API responses.
