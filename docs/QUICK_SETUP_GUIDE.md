# Quick Setup Guide for Security Testing

## Prerequisites

- Git installed
- GitHub CLI (`gh`) installed
- Repository cloned locally

---

## Step 1: Set Default Repository

When using `gh` commands, you need to set a default repository:

```bash
# Navigate to repository
cd /path/to/toolkit

# Set default repository
gh repo set-default

# Select your fork from the menu:
? Which repository should be the default?
  actions/toolkit           # Upstream (base)
> schneidergithub/toolkit   # Your fork (select this)

# Confirm
✓ Set schneidergithub/toolkit as the default repository
```

**Alternative:** Always specify `--repo` flag:
```bash
gh workflow run test.yml --repo schneidergithub/toolkit
gh run list --repo schneidergithub/toolkit
```

---

## Step 2: Authenticate GitHub CLI

If not already authenticated:

```bash
# Login to GitHub
gh auth login

# Follow prompts:
? What account do you want to log into?
> GitHub.com

? What is your preferred protocol?
> HTTPS

? Authenticate Git with your GitHub credentials?
> Yes

? How would you like to authenticate?
> Login with a web browser

# Copy one-time code and open browser
```

---

## Step 3: Verify Setup

```bash
# Check authentication status
gh auth status

# Should show:
# ✓ Logged in to github.com as <your-username>
# ✓ Git operations for https://github.com configured

# Check default repository
gh repo view

# Should show your fork details
```

---

## Step 4: Run Security Tests

### Test 1: Set-Output Vulnerability

```bash
# Run the test workflow
gh workflow run test-set-output-vuln.yml

# Watch progress
gh run watch

# View results
gh run list --workflow=test-set-output-vuln.yml --limit 5
gh run view <RUN_ID> --log
```

### Test 2: Base Repository Secret Access

```bash
# Run secret access test
gh workflow run test-base-repo-secrets.yml

# Check results
gh run list --workflow=test-base-repo-secrets.yml --limit 1
gh run view <RUN_ID> --log
```

### Test 3: Add-Mask Injection

```bash
# Run with test payload
gh workflow run demo-add-mask-injection.yml \
  -f secret_value="my-test-secret-123" \
  -f injection_payload="normal%0A::add-mask::my-test-secret-123"

# View results
gh run watch
```

---

## Common Issues and Fixes

### Issue 1: "No default remote repository has been set"

**Error:**
```
X No default remote repository has been set.
failed to determine base repo
```

**Fix:**
```bash
gh repo set-default
# Select your fork: schneidergithub/toolkit
```

---

### Issue 2: "Resource not accessible by integration"

**Error:**
```
Resource not accessible by integration
```

**Fix:**
This usually means the workflow needs different permissions or is disabled.

```bash
# Check if workflow is enabled
gh workflow list

# Enable workflow if disabled
gh workflow enable test-set-output-vuln.yml

# Or check repository settings:
# Settings → Actions → General → Workflow permissions
```

---

### Issue 3: Workflow not found

**Error:**
```
could not find workflow: test-set-output-vuln.yml
```

**Fix:**
```bash
# List all available workflows
gh workflow list

# Make sure workflow file exists
ls -la .github/workflows/

# Push workflow to remote if not there
git add .github/workflows/test-set-output-vuln.yml
git commit -m "Add security test workflow"
git push origin main
```

---

### Issue 4: Cannot trigger workflow

**Error:**
```
workflow does not have 'workflow_dispatch' trigger
```

**Fix:**
Check that workflow has `workflow_dispatch` in triggers:

```yaml
on:
  workflow_dispatch:  # ← Must have this
  pull_request:
```

---

## Useful Commands Reference

### Workflow Management

```bash
# List all workflows
gh workflow list

# View workflow details
gh workflow view test-set-output-vuln.yml

# Enable/disable workflow
gh workflow enable test-set-output-vuln.yml
gh workflow disable test-set-output-vuln.yml

# Run workflow with inputs
gh workflow run test.yml -f input1=value1 -f input2=value2
```

### Run Management

```bash
# List recent runs
gh run list --limit 10

# List runs for specific workflow
gh run list --workflow=test.yml

# Watch live run
gh run watch <RUN_ID>

# View run details
gh run view <RUN_ID>

# View run logs
gh run view <RUN_ID> --log

# Download run logs
gh run view <RUN_ID> --log > logs.txt

# Cancel running workflow
gh run cancel <RUN_ID>

# Re-run failed jobs
gh run rerun <RUN_ID>
```

### Repository Management

```bash
# View repository info
gh repo view

# View specific repository
gh repo view actions/toolkit

# List repository workflows
gh api repos/{owner}/{repo}/actions/workflows

# Check repository secrets (names only, not values)
gh secret list
```

---

## Testing Workflow

### Complete Test Sequence

```bash
# 1. Setup (one time)
gh repo set-default  # Select your fork
gh auth status       # Verify authenticated

# 2. List available workflows
gh workflow list

# 3. Run all security tests
gh workflow run test-set-output-vuln.yml
gh workflow run demo-add-mask-injection.yml
gh workflow run test-base-repo-secrets.yml

# 4. Monitor results
gh run list --limit 10

# 5. View detailed logs for each
gh run view <RUN_ID_1> --log
gh run view <RUN_ID_2> --log
gh run view <RUN_ID_3> --log

# 6. Check for security issues
gh run view <RUN_ID> --log | grep -i "security\|vulnerable\|exposed"
```

---

## Environment Variables

Set these for convenience:

```bash
# Add to ~/.bashrc or ~/.zshrc
export GH_REPO="schneidergithub/toolkit"
export GH_PAGER=""  # Disable pager for better scripting

# Use in commands
gh workflow run test.yml --repo $GH_REPO
```

---

## Automation Script

Save this as `run-security-tests.sh`:

```bash
#!/bin/bash

set -e

echo "=== Running Security Tests ==="
echo ""

# Set default repo
gh repo set-default schneidergithub/toolkit 2>/dev/null || true

# Run workflows
echo "1. Running set-output vulnerability test..."
RUN1=$(gh workflow run test-set-output-vuln.yml 2>&1)

echo "2. Running add-mask injection test..."
RUN2=$(gh workflow run demo-add-mask-injection.yml 2>&1)

echo "3. Running base repo secret access test..."
RUN3=$(gh workflow run test-base-repo-secrets.yml 2>&1)

echo ""
echo "Workflows triggered. Waiting 10 seconds..."
sleep 10

echo ""
echo "=== Recent Workflow Runs ==="
gh run list --limit 5

echo ""
echo "Use: gh run view <RUN_ID> --log"
echo "to view detailed logs"
```

Make it executable:
```bash
chmod +x run-security-tests.sh
./run-security-tests.sh
```

---

## Next Steps

1. ✅ Complete setup above
2. ✅ Run security test workflows
3. ✅ Review logs for vulnerabilities
4. ✅ Read documentation:
   - `docs/SET_OUTPUT_VULNERABILITY_TESTING.md`
   - `docs/ADD_MASK_INJECTION_EXPLAINED.md`
   - `docs/TESTING_BASE_REPO_SECRETS.md`
   - `SECURITY_AUDIT_UPSTREAM.md`
   - `GIT_HISTORY_SECURITY_AUDIT.md`

5. ✅ Create test PR to upstream (optional)
6. ✅ Monitor for secret exposure
