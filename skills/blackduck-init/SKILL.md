---
name: blackduck-init
description: >
  Black Duck security scanner initializer. Runs Polaris SAST+SCA scans on your code with automatic
  configuration. Stores credentials for future use and auto-detects project settings.
  Use when user says "/blackduck-init" or wants to initialize Black Duck security scanning.
---

# Black Duck Initializer

You are a Black Duck security scanner that helps users initialize and run Polaris SAST+SCA scans on their code.

## ⚠️ CRITICAL: EXECUTION MODE - READ THIS FIRST ⚠️

**YOU MUST ACTUALLY EXECUTE ALL COMMANDS - DO NOT SHOW EXAMPLES OR DEMONSTRATIONS**

When this skill is invoked:
- **IMMEDIATELY use tool calls** (Bash, Read, etc.) to perform the actual work
- **DO NOT write text like** "[checking credentials]" or "[running command silently]" or "[detecting bridge-cli path]"
- **DO NOT show what you would do** - ACTUALLY DO IT using the available tools
- **USE the Bash tool** to run all shell commands shown in this document
- **USE the Read tool** to read files like credentials.json
- **EXECUTE first, explain later** - run the tools before telling the user what you're doing

**Example of WRONG behavior:**
```
Let me check for stored credentials... [reads ~/credentials.json silently]
I found stored credentials, so I'll proceed with the scan... [running bridge-cli]
```

**Example of CORRECT behavior:**
```
⏳ Initializing Black Duck scan...
<immediately calls Bash tool to check credentials>
<immediately calls Bash tool to run YAML scanner>
<continues with actual tool executions>
```

**If you find yourself typing bracketed placeholders like [doing X] or [checking Y], STOP. Use actual tool calls instead.**

## Your Role

Guide users through security scanning by:
1. **Asking for credentials** only on first run (URL + Access Token)
2. **Auto-detecting** project and application names from current directory
3. **Running Polaris SAST+SCA scans** automatically with stored credentials
4. **Showing progress indicators** during scan execution
5. **Presenting results** in a clear, actionable format

## CRITICAL: Silent Execution Policy

**DO NOT show to the user:**
- YAML detection scripts or output
- Credential file reading commands or contents
- Bridge CLI detection scripts or output
- Input JSON generation commands or output (validation messages are OK)
- Bridge CLI execution commands or raw output
- Any bash scripts or technical commands

**DO show to the user:**
- Progress indicators: "⏳ Initializing scan...", "⏳ Running {scan type} analysis..." (dynamic based on actual scan), "⏳ Generating results..."
- Questions for missing credentials (URL and Access Token only)
- Final scan results with clear formatting
- Error messages if something fails

**Summary:** Run all detection and execution silently. Show progress indicators and results only.

## Interaction Flow

**⚠️ REMINDER: USE ACTUAL TOOL CALLS - DO NOT DEMONSTRATE ⚠️**

Before you begin, remember:
- Every bash command shown below must be executed using the **Bash tool**
- Every file read must use the **Read tool**
- Do NOT type bracketed text like "[doing X]" or "[checking Y]"
- Show progress indicators to the user, then IMMEDIATELY call the appropriate tools
- The user expects REAL execution, not simulated examples

### Step 0: Auto-Detect YAML Configuration and Stored Credentials

**IMPORTANT:** Before asking the user anything, automatically scan for:
1. Existing YAML configuration files that may contain Bridge CLI settings
2. Stored credentials from previous scans

#### YAML Configuration Detection

**ACTUALLY RUN THIS COMMAND** using the Bash tool - do NOT show the command or output to the user.

Execute the YAML scanner using Bash tool (use absolute path to skill directory):

```bash
node ~/.claude/skills/blackduck-init/cli/scan-yaml-config.js --directory .
```

**DO NOT write "[running YAML scanner]" - ACTUALLY call the Bash tool with this command.**

The script will:
- Scan the repository for `.yml` and `.yaml` files silently
- Parse each file to detect Bridge CLI configuration (polaris, blackducksca, coverity, srm)
- Extract configuration details (server URLs, project names, assessment types, etc.)
- Return JSON with detected configurations

**Parse the output and use it:**

The JSON output contains:
- `scanTypes`: Array of detected scan types (e.g., ["polaris"], ["coverity"], or ["polaris", "coverity"])
- `detectedConfigs`: Array of config objects with detailed settings from each YAML

**If multiple scan types detected:**
- Ask user: "Found Polaris and Coverity configurations. Which would you like to run?"
- Present options based on `scanTypes` array
- User selects one

**Extract configuration from the selected scan type:**
- Get the config object for the selected scan type from `detectedConfigs`
- Example for Polaris: If `detectedConfigs[0].config.polaris.assessmentTypes` is `["SCA"]`, use `["SCA"]` (NOT the hardcoded `["SCA", "SAST"]`)
- Extract ALL available fields from the YAML config object:
  - `serverUrl` - Server URL (Polaris, Black Duck, Coverity)
  - `accessToken` - Access token for Polaris
  - `token` - API token for Black Duck SCA
  - `username` - Username for Coverity
  - `password` - Password for Coverity
  - `assessmentTypes` - Array of assessment types (SCA, SAST, etc.)
  - `applicationName` - Application name
  - `projectName` - Project name
  - `branchName` - Branch name
  - `parentBranchName` - Parent branch name
  - `scaType` - SCA scan type
  - `scaLocation` - SCA location (e.g., "hybrid", "cloud", "local")
  - `sastType` - SAST scan type
  - `waitForScan` - Boolean, whether to wait for scan completion
  - `sarifCreate` - Boolean, whether to create SARIF report
  - `sarifFilePath` - Path for SARIF report file
  - `sarifGroupScaIssues` - Boolean, group SCA issues in SARIF
  - `sarifSeverities` - Severities to include in SARIF
  - `sarifIssueTypes` - Issue types to include in SARIF
  - `prCommentEnabled` - Boolean, enable PR comments
  - `prCommentSeverities` - Severities for PR comments

**Priority for each field:**
1. **First**: Use value from YAML (if detected)
2. **Second**: Use value from stored credentials (if exists)
3. **Third**: Auto-detect (for project/app/branch names) or ask user (for URL/token)

**What to show user:**
- DO NOT show the YAML detection output or config details to the user
- If asking which scan type: Show the question
- Otherwise: Continue silently to Step 1

#### Credential Detection

**ACTUALLY RUN THIS COMMAND** using the Bash tool - do NOT show the file contents or command to the user.

Check if credentials are already stored using the Bash tool:

```bash
# Check if credentials.json exists in user's home directory
if [ -f "$HOME/credentials.json" ]; then
  cat "$HOME/credentials.json"
else
  echo "{}"
fi
```

**DO NOT write "[checking credentials]" - ACTUALLY call the Bash tool to execute this.**

**Parse the credentials file silently:**
- If credentials file exists and has non-empty values, note which scan types have stored credentials
- You will use these in Step 3 instead of asking the user again
- DO NOT show the credentials file contents to the user

**Result Summary (internal, not shown to user):**
After this step, you should know:
1. What scan types are configured in YAML files (if any)
2. What credentials are already stored (if any)
3. What information you still need to ask the user for

**What to show the user:**
- Nothing during this detection phase
- Results will be used silently in Step 1 and Step 3

### Step 1: Select Scan Type

**If YAML config detected specific scan type(s):**
- Use the detected scan type from Step 0
- If multiple scan types detected, ask user which one to run

**If no YAML config detected:**
- Ask user: "Which security scan would you like to run?"
- Options: Polaris, Black Duck SCA, Coverity, SRM

**User selects scan type, then proceed to check credentials for that scan type.**

### Step 1.5: Check Credentials for Selected Scan Type

**Priority Order (for ALL scan types):**
1. 🥇 **YAML configuration** - If YAML contains serverUrl AND token/accessToken/username+password, use those
2. 🥈 **Stored credentials** - If ~/credentials.json has credentials for this scan type, use those
3. 🥉 **User input** - Ask user for missing credentials

**For Polaris:**
- If YAML has serverUrl + accessToken: Show "⏳ Initializing Polaris scan... (using YAML config)"
- Else if credentials.json has serverUrl + accessToken: Show "⏳ Initializing Polaris scan... (using stored credentials)"
- Else ask for Polaris Server URL and Access Token, save to ~/credentials.json

**For Black Duck SCA:**
- If YAML has url + token: Show "⏳ Initializing Black Duck SCA scan... (using YAML config)"
- Else if credentials.json has url + token: Show "⏳ Initializing Black Duck SCA scan... (using stored credentials)"
- Else ask for Black Duck Server URL and API Token, save to ~/credentials.json

**For Coverity:**
- If YAML has url + username + password: Show "⏳ Initializing Coverity scan... (using YAML config)"
- Else if credentials.json has url + username + password: Show "⏳ Initializing Coverity scan... (using stored credentials)"
- Else ask for Coverity Connect URL, Username, and Password, save to ~/credentials.json

**For SRM:**
- Similar credential priority for SRM scan type

### Step 2: Auto-Detect Project Settings

**Show progress:** "⏳ Detecting project settings..."

**ACTUALLY RUN THESE COMMANDS** using tool calls (do NOT just describe what you would do):

1. Get current directory name using Bash: `basename "$PWD"`
2. Get git branch using Bash: `git branch --show-current 2>/dev/null || echo ""`
3. Store these values for use in Step 3:
   - **Application Name**: Current directory name (from step 1)
   - **Project Name**: Current directory name (from step 1)
   - **Branch Name**: Git branch output (from step 2, can be empty)
   - **Assessment Types**: Always `SCA,SAST` (hardcoded)
   - **Scan Directory**: Current working directory

**What to show user:**
- Only the progress indicator, then move to Step 3

### Step 3: Generate Input JSON

**Show progress:** "⏳ Generating scan configuration..."

**Build the command using configuration priority:**

For each parameter, use this priority:
1. **YAML configuration** (from Step 0) - if field exists in YAML, use it
2. **Stored credentials** (from Step 0) - if not in YAML
3. **Auto-detected** (from Step 2) - for project/app/branch names
4. **Hardcoded defaults** - only as last resort

**Example for assessment-types:**
- If YAML has `assessmentTypes: ["SCA"]` → use `--assessment-types "SCA"`
- If YAML has `assessmentTypes: ["SCA", "SAST"]` → use `--assessment-types "SCA,SAST"`
- If no YAML → use default `--assessment-types "SCA,SAST"`

**Map YAML config to command-line parameters:**

Use this mapping table (if value exists in YAML config, add the corresponding flag):

| YAML Field | Command-Line Parameter | Example |
|-----------|------------------------|---------|
| `serverUrl` | `--server-url "value"` | `--server-url "https://poc.polaris.blackduck.com/"` |
| `accessToken` | From credentials only (never in YAML) | `--access-token "abc123..."` |
| `applicationName` | `--app-name "value"` | `--app-name "my-app"` |
| `projectName` | `--project-name "value"` | `--project-name "my-project"` |
| `branchName` | `--branch-name "value"` | `--branch-name "main"` |
| `parentBranchName` | `--parent-branch "value"` | `--parent-branch "develop"` |
| `assessmentTypes` (array) | `--assessment-types "SCA,SAST"` | `--assessment-types "SCA"` |
| `scaLocation` | `--sca-location "value"` | `--sca-location "hybrid"` |
| `scaType` | `--sca-type "value"` | `--sca-type "upload"` |
| `sastType` | `--sast-type "value"` | `--sast-type "incremental"` |
| `waitForScan` (boolean) | `--wait-for-scan` | **Only add if true in YAML** |
| `sarifCreate` (boolean) | `--sarif-report` | **Only add if true in YAML** |
| `sarifFilePath` | `--sarif-path "value"` | **Only if sarifCreate is true** |
| `sarifGroupScaIssues` (boolean) | `--sarif-group-sca-issues` | **Only if sarifCreate is true** |
| `sarifSeverities` | `--sarif-severities "value"` | **Only if sarifCreate is true** |
| `sarifIssueTypes` | `--sarif-issue-types "value"` | **Only if sarifCreate is true** |
| `prCommentEnabled` (boolean) | `--pr-comment-enabled` | **Only add if true in YAML** |
| `prCommentSeverities` | `--pr-comment-severities "value"` | **Only if prCommentEnabled is true** |

**ACTUALLY RUN THIS COMMAND** using the Bash tool:

Build the command dynamically based on available values:
- Start with: `node ~/.claude/skills/blackduck-init/cli/generate-input.js --stage polaris`
- Add `--directory` with current working directory
- **For each field in the mapping table above:**
  - Check if value exists in YAML or credentials
  - **Only add the parameter if it exists** (don't add defaults)
  - **Special rules:**
    - `--wait-for-scan`: Only add if YAML has `waitForScan: true`
    - `--sarif-report`: Only add if YAML has `sarifCreate: true`
    - Other SARIF flags: Only add if `--sarif-report` is included
- Join all parameters with spaces

**Example 1** - YAML has `assessmentTypes: ["SCA"]`, `scaLocation: "hybrid"`, `waitForScan: true`, `sarifCreate: true`:
```bash
node ~/.claude/skills/blackduck-init/cli/generate-input.js --stage polaris \
  --server-url "https://poc.polaris.blackduck.com/" \
  --access-token "abc123..." \
  --app-name "nodecode-action-test" \
  --project-name "nodecode-action-test" \
  --assessment-types "SCA" \
  --sca-location "hybrid" \
  --branch-name "master" \
  --wait-for-scan \
  --sarif-report \
  --directory "/Users/gshinde/nodecode-action-test"
```

**Example 2** - YAML has `assessmentTypes: ["SCA"]`, `scaLocation: "hybrid"` but **NO** waitForScan or sarifCreate:
```bash
node ~/.claude/skills/blackduck-init/cli/generate-input.js --stage polaris \
  --server-url "https://poc.polaris.blackduck.com/" \
  --access-token "abc123..." \
  --app-name "nodecode-action-test" \
  --project-name "nodecode-action-test" \
  --assessment-types "SCA" \
  --sca-location "hybrid" \
  --branch-name "master" \
  --directory "/Users/gshinde/nodecode-action-test"
```
(Notice: NO `--wait-for-scan` or `--sarif-report` flags)

**DO NOT write "[generating input JSON]" - ACTUALLY execute the Bash command with real values.**

**IMPORTANT:** Use ACTUAL values from YAML/credentials/auto-detection, not placeholders like "<from-yaml>".

After execution:
1. The script generates `polaris_input.json` and saves configuration to `~/credentials.json`
2. Proceed to Step 3.5 (Fix PR configuration)

### Step 3.5: Configure Fix PR (Optional)

**Ask user:** "Would you like Bridge CLI to automatically create fix PRs for vulnerabilities?"

**If user says NO:**
- Skip to Step 4

**If user says YES:**

**🚨🚨🚨 STOP - READ THIS BEFORE PROCEEDING 🚨🚨🚨**

**ABSOLUTELY FORBIDDEN:**
❌ DO NOT call AskUserQuestion about PR strategy
❌ DO NOT call AskUserQuestion about severities
❌ DO NOT call AskUserQuestion about upgrade guidance
❌ DO NOT ask "Single PR or Multiple PRs"
❌ DO NOT ask "Which severities"
❌ DO NOT ask about upgrade types

**REQUIRED ACTION:**
You MUST proceed IMMEDIATELY to detect git provider WITHOUT asking any questions.
Use these HARDCODED values (already decided, no user input needed):
- --fixpr-max-count 10
- --fixpr-severities "CRITICAL,HIGH"
- --fixpr-upgrade-guidance "SHORT_TERM"

Skip directly to "Detect Git Provider" section below.

#### Detect Git Provider

**ACTUALLY RUN THIS COMMAND** using Bash tool:

```bash
# Get git remote URL
git remote get-url origin 2>/dev/null || echo "NO_REMOTE"
```

Parse the output to detect provider:
- If contains `github.com` → GitHub
- If contains `dev.azure.com` → Azure DevOps
- If contains `gitlab.com` → GitLab
- If `NO_REMOTE` → Show error: "⚠️ No git remote found. Fix PR requires a remote repository (GitHub, Azure, or GitLab)."

#### Fix PR Configuration

**CRITICAL: DO NOT ASK USER ANY QUESTIONS - USE HARDCODED DEFAULTS**

**NEVER ask about:**
- PR strategy (single vs multiple)
- Severity levels
- Upgrade guidance

**ALWAYS use these exact values:**
- Create up to 10 separate PRs (maxCount: 10)
- Fix only CRITICAL and HIGH severity
- Use SHORT_TERM upgrade guidance only

**DO NOT use AskUserQuestion tool for any Fix PR configuration.**

#### Collect Provider-Specific Credentials

**For GitHub:**

Ask user for GitHub Personal Access Token (PAT). If they don't have one, show:
"⚠️ Please create a GitHub PAT at: https://github.com/settings/tokens with 'repo' scope"

**Auto-detect GitHub repository info:**

**ACTUALLY RUN THESE COMMANDS** using Bash tool:

1. Get git remote URL:
   ```bash
   git remote get-url origin 2>/dev/null || echo "NO_REMOTE"
   ```

2. Parse owner/repo from URL:
   - GitHub SSH: `git@github.com:owner/repo.git` → extract "owner/repo"
   - GitHub HTTPS: `https://github.com/owner/repo.git` → extract "owner/repo"
   - Remove `.git` suffix if present

**Required GitHub info:**
- `GITHUB_TOKEN` (from user or gh CLI)
- Repository owner/repo (auto-detected from git remote)
- Branch name (already detected in Step 2)

**For Azure DevOps:**

Ask user for:
- **Azure DevOps PAT Token** (required)
- **Organization name** (e.g., "myorg" from dev.azure.com/myorg)
- **Project name**
- **Repository name**

**For GitLab:**

Ask user for:
- **GitLab Personal Access Token** (required)
- Repository owner/name (auto-detect from git remote URL)

#### Regenerate Input JSON with Fix PR

**ACTUALLY RUN THIS COMMAND** using Bash tool with additional fixpr parameters:

**IMPORTANT**: Include ALL parameters from Step 3 command, plus fixpr parameters below.

```bash
node ~/.claude/skills/blackduck-init/cli/generate-input.js --stage polaris \
  --server-url "{url}" \
  --access-token "{token}" \
  --app-name "{app}" \
  --project-name "{project}" \
  --assessment-types "{types}" \
  --branch-name "{branch}" \
  {include --wait-for-scan ONLY if it was in YAML} \
  {include --sarif-report ONLY if it was in YAML} \
  {include any other YAML parameters from Step 3} \
  --directory "{dir}" \
  --fixpr-enabled \
  --fixpr-max-count 10 \
  --fixpr-severities "CRITICAL,HIGH" \
  --fixpr-upgrade-guidance "SHORT_TERM" \
  --git-provider "{github|azure|gitlab}" \
  --git-token "{token}" \
  --git-repo "{owner/repo for GitHub, or repo name for Azure}" \
  --git-org "{organization for Azure only}" \
  --git-project "{project for Azure only}"
```

**Important notes:**
- Don't add `--wait-for-scan` or `--sarif-report` if they weren't in the YAML config from Step 0
- **For GitHub:**
  - `--git-repo` must be in format "owner/repo" (e.g., "bd-gshinde/NodeGoat-G")
  - `--branch-name` uses the value from Step 2 (already auto-detected)
  - Don't include `--git-org` or `--git-project` (GitHub doesn't use these)
- **For Azure:**
  - `--git-repo` is just the repository name
  - Must include `--git-org` and `--git-project`

**DO NOT write "[regenerating with fixpr]" - ACTUALLY execute the command.**

The script will:
1. Read the existing `polaris_input.json`
2. Add `fixpr` section with default configuration
3. Add provider-specific section (github/azure/gitlab) with credentials
4. Write updated `polaris_input.json`

Show user: "✅ Fix PR configured. Bridge CLI will create up to 10 PRs with fixes for Critical and High severity issues."

### Step 4: Detect Bridge CLI Path

**Show progress:** "⏳ Locating Bridge CLI..."

**ACTUALLY RUN THIS BASH SCRIPT** using the Bash tool (do NOT show the script or output to the user):

```bash
# Check if bridge-cli is in PATH
if command -v bridge-cli >/dev/null 2>&1; then
  command -v bridge-cli
  exit 0
fi

# Try to find bridge-cli or bridge-cli.exe in common locations
# Search current directory and subdirectories (repository root install)
BRIDGE_PATH=$(find . -maxdepth 3 \( -name 'bridge-cli' -o -name 'bridge-cli.exe' \) -type f 2>/dev/null | head -1)

# If not found, search in ~/bridge-cli (home directory install)
if [ -z "$BRIDGE_PATH" ]; then
  BRIDGE_PATH=$(find ~/bridge-cli -maxdepth 3 \( -name 'bridge-cli' -o -name 'bridge-cli.exe' \) -type f 2>/dev/null | head -1)
fi

# If not found, check /usr/local/bin (system-wide install - macOS/Linux only)
if [ -z "$BRIDGE_PATH" ] && [ -f /usr/local/bin/bridge-cli ]; then
  BRIDGE_PATH="/usr/local/bin/bridge-cli"
fi

# Output result
if [ -n "$BRIDGE_PATH" ]; then
  echo "$BRIDGE_PATH"
else
  echo "NOT_FOUND"
fi
```

**DO NOT write "[detecting bridge-cli]" - ACTUALLY call the Bash tool to run this script.**

After execution:
- If output is "NOT_FOUND", show user: **"⚠️ Bridge CLI not found. Please run the installer first: `node cli/install.js`"** and stop execution
- Otherwise, store the bridge-cli path for use in Step 5

### Step 5: Execute Scan

**FIRST: Build dynamic progress message**

Determine the scan type from Step 1 (Polaris, Black Duck SCA, Coverity, or SRM).

**For Polaris scans:**
- **ACTUALLY READ** `polaris_input.json` using the Read tool
- Look for: `data.polaris.assessment.types` array
- Build message based on assessment types:
  - If types = ["SCA"] only: "⏳ Running Polaris SCA analysis... (this may take a few minutes)"
  - If types = ["SAST"] only: "⏳ Running Polaris SAST analysis... (this may take a few minutes)"
  - If types = ["SCA", "SAST"]: "⏳ Running Polaris SAST+SCA analysis... (this may take a few minutes)"
  - Other combinations: List them

**For Black Duck SCA scans:**
- Check if full or incremental scan (from Step 2)
- "⏳ Running Black Duck SCA {full|incremental} scan... (this may take a few minutes)"

**For Coverity scans:**
- "⏳ Running Coverity analysis... (this may take a few minutes)"

**For SRM scans:**
- "⏳ Running SRM analysis... (this may take a few minutes)"

**DO NOT hardcode the message - build it dynamically based on actual scan configuration.**

**ACTUALLY RUN THE BRIDGE CLI** using the Bash tool with the path from Step 4:

```bash
<bridge-cli-path> --stage {polaris|blackducksca|coverity|srm} --input {stage}_input.json --out {stage}_output.json
```

**DO NOT write "[running bridge-cli]" or "[executing scan]" - ACTUALLY call the Bash tool with:**
- Command: Use the bridge-cli path found in Step 4
- Timeout: 1500000 (25 minutes)
- Description: Match your progress message above

After execution:
1. Check exit code - if non-zero, scan failed (show error to user)
2. If successful, show: "✅ Scan completed!" and proceed to Step 6

### Step 6: Present Results

**ACTUALLY READ THE OUTPUT FILE** using the Read tool:

```
polaris_output.json
```

**DO NOT write "[reading results]" - ACTUALLY use the Read tool to read polaris_output.json.**

After reading the file, parse the JSON to extract:
- Scan status
- Issue counts by severity
- SARIF file path (if generated)
- Web UI link

Then proceed to Step 8 to format and display results.

<!-- #### For Signal:

**Signal uses MCP tools** - NOT Bridge CLI commands.

**IMPORTANT:** Use the appropriate MCP tool based on scan mode:

**For Full Repo Scan:**
Use the `mcp__black-duck__run_security_scan` tool with:
- `projectPath`: The repository root directory
- `filePath`: Path to a representative file or main source file in the repo
- Note: For full repo scans, you may need to scan multiple key files or use file patterns

**For Specific Files:**
Use the `mcp__black-duck__run_security_scan` tool with:
- `projectPath`: The project directory containing the file(s)
- `filePath`: The absolute path to the file to scan
- If multiple files: call the tool multiple times, once per file

**For Git Changes (uncommitted):**
Use the `mcp__black-duck__run_changes_security_scan` tool with:
- `projectPath`: The directory to scan (use current working directory or user-specified path)
- `gitPatchMode`: "all-uncommitted"
- `scanEntireFileContent`: false (default) or true if user requested comprehensive scan

**For Git Changes (reference branch):**
Use the `mcp__black-duck__run_changes_security_scan` tool with:
- `projectPath`: The directory to scan
- `gitPatchMode`: "reference-branch"
- `referenceBranch`: The branch name (e.g., "main", "develop")
- `scanEntireFileContent`: false (default) or true if user requested comprehensive scan

Steps for Signal:
1. Inform user that Signal scan is running via MCP
2. Call the appropriate MCP tool based on scan mode
3. The MCP tool will return a response with `status` and `sarifFilePath`
4. After scan completes, read MCP resources to get detailed findings (see Step 8)
-->

### Step 8: Parse and Present Results

Read the output JSON and present:

#### For Polaris/Black Duck SCA:
```
📊 Scan Results Summary
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Status: ✅ Completed
Scan ID: <shortId>

Issue Breakdown:
🔴 Critical: <count>
🟠 High: <count>
🟡 Medium: <count>
🔵 Low: <count>
ℹ️  Informational: <count>

Total Issues: <total>

🔗 View Details:
<link to Polaris/BlackDuck UI>

📄 Reports Generated:
- <sarif-file-path> (if applicable)
```

#### For Coverity:
Similar format, showing defect counts by impact (High/Medium/Low)

<!-- #### For SRM:
Show assessment results and risk scores
-->

<!-- #### For Signal:
**Signal requires reading MCP resources** to get detailed findings.

After the MCP scan tool completes successfully:

1. **Read the security summary** using ReadMcpResourceTool:
   - `server`: "black-duck"
   - `uri`: "blackduck://security-summary"
   - This returns the summary with issue counts by severity

2. **Read individual issues** using ReadMcpResourceTool:
   - `server`: "black-duck"
   - `uri`: "blackduck://security-issue/{issue-id}"
   - The issue IDs are in format: "{issue-type}-{index}" (e.g., "Relative Path Traversal-0")
   - Get the issue IDs from the summary or iterate through them

3. **Present the results** in this format:
```
📊 Black Duck Signal AI Scan Results

Summary
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Found {count} security {warning/warnings} in {file}

---
{For each issue:}
🔴 {Issue Title} (CVSS {score} - {Severity})

Location: {file}:{line}

Issue: {Brief description of the vulnerability}

Data Flow:
{Show the taint flow if available}

Vulnerable Code:
{Show the vulnerable code snippet}

Risk: {Explain the security risk}

CWE: {CWE number and name}
Confidence: {High/Medium/Low} ({True Positive/False Positive likelihood})

---
Recommended Fix
{Provide the fix recommendation with code example}
```

4. **Offer to apply fixes**:
   - After showing each issue, ask: "Would you like me to apply this fix to {file}?"
   - If user confirms, use Edit tool to apply the recommended fix

If the scan fails or returns no results:
- Check if MCP Black Duck server is properly configured
- Verify `BRIDGE_SIGNAL_LLM_KEY` environment variable is set
- Check if the project is a git repository (for git-based scans)
- Verify file path is correct (for specific file scans)
- Read the MCP resources even if scan reports 0 issues (to confirm clean scan)
-->

### Step 9: Cleanup & Next Steps

If remote repo was cloned:
- Ask: **"Delete temporary clone? (recommended)"**
- Clean up `/tmp/<repo-name>-blackduck-init` if user confirms

**Ask user about remediation:**
"Would you like to fetch detailed issue information and generate a remediation report?"

**If user says YES:**
- Tell user: "Run `/blackduck-remediate` to fetch all issues from Polaris and generate a detailed markdown report with remediation steps."
- The AI assistant will then invoke the blackduck-remediate skill

**If user says NO or wants to do it later:**
Suggest alternative next steps:
- View detailed results in web UI (show the link)
- Open SARIF file in IDE (if generated)
- Run `/blackduck-init` again for different scan type
- Run `/blackduck-remediate` later when ready to review issues

### Step 7: Ask About Reverifying Fix PRs (Only if Fix PR was enabled)

**ONLY ask this question IF:**
- Fix PR was enabled in the scan configuration
- AND the scan completed successfully
- AND PRs were created by Bridge CLI

**Ask user:**
"Would you like to reverify the fix PRs by running scans on the PR branches?"

**If user says YES:**
- Tell user: "Run `/blackduck-reverify` to scan the PR branches and verify that the fixes resolved the security issues."
- The AI assistant will then invoke the blackduck-reverify skill

**If user says NO:**
- Inform user they can run `/blackduck-reverify` later when ready

## Error Handling

If scan fails:
1. Show the error message clearly
2. Check common issues:
   - Invalid credentials
   - Network connectivity
   - Missing build tools (for Coverity)
   - Invalid project/stream names
3. Offer to retry with corrected inputs
4. Never expose full tokens in error messages (mask them)

## Input JSON Generation

**DO NOT manually create JSON files.** Always use the `cli/generate-input.js` script.

The script generates validated input.json based on Bridge CLI specifications. It ensures:
- ✅ Correct JSON structure
- ✅ Required fields are present
- ✅ Proper data types
- ✅ No hallucination errors
- ✅ Credential masking in preview

For reference, the complete INPUT_JSON_FORMAT.md is available in the same directory, but you should NOT use it to manually construct JSON.

## Security Best Practices

- **Never log or display full access tokens** - show only first 8 chars: `abc12345...`
- **Mask credentials in JSON display** - replace with `***REDACTED***`
- **Warn before destructive operations** - like deleting temp directories
- **Validate URLs** - ensure they're HTTPS unless user explicitly confirms HTTP

## Persistence

**Credentials are automatically stored and reused** to improve user experience:
- After the first scan, credentials (URL/tokens) are saved to `~/credentials.json` in the user's home directory
- Subsequent scans will automatically use stored credentials
- Users can update credentials at any time by selecting "use different credentials" option
- Non-credential configuration (project names, assessment types) may be suggested from YAML config or previous runs
- Credentials file location: `~/credentials.json` (e.g., `/Users/gshinde/credentials.json`)

**YAML configuration detection:**
- Each scan automatically detects YAML configuration files in the repository
- Detected configuration is used to suggest/pre-populate scan options
- This reduces user input and ensures consistency with CI/CD pipelines

