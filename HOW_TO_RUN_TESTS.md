# How to Run the Security Tests

## The Issue You Hit

**Wrong command:**
```bash
gh workflow test-base-repo-secrets.yml  # ❌ Missing "run"
```

**Correct command:**
```bash
gh workflow run test-base-repo-secrets.yml  # ✅ Has "run" subcommand
```

---

## But There's Another Issue!

The workflows are on branch `copilot-worktree-2026-01-29T03-35-53`, but GitHub Actions workflows must be on the **default branch** (usually `main`) to be triggered.

---

## Solution: Merge to Main Branch

### Option 1: Merge via Pull Request (Recommended)

```bash
# Create PR to merge workflows into main
gh pr create \
  --title "Add security testing workflows and documentation" \
  --body "Adds comprehensive security testing suite for testing:
- set-output vulnerability
- add-mask injection attacks  
- fork vs base repo secret isolation
- Intentionally insecure workflows for security research

Includes complete documentation and audit reports." \
  --base main \
  --head copilot-worktree-2026-01-29T03-35-53

# View the PR
gh pr view --web

# Merge the PR (after review)
gh pr merge --merge
```

### Option 2: Direct Merge (Fast)

```bash
# Switch to main
git checkout main

# Merge the branch
git merge copilot-worktree-2026-01-29T03-35-53

# Push to origin
git push origin main

# Wait 30 seconds for GitHub to process
sleep 30

# Now workflows should be available
gh workflow list
```

---

## After Merging: Run the Tests

```bash
# 1. Verify workflows are available
gh workflow list | grep -E "(test|demo|security)"

# Should show:
# Demo add-mask Injection          active  <ID>
# Test Base Repository Secret...   active  <ID>
# Test set-output Vulnerability    active  <ID>
# security-tests                   active  <ID>

# 2. Run individual tests
gh workflow run test-set-output-vuln.yml
gh workflow run demo-add-mask-injection.yml
gh workflow run test-base-repo-secrets.yml

# 3. Wait a few seconds
sleep 10

# 4. Check status
gh run list --limit 10

# 5. View logs (replace <RUN_ID> with actual ID)
gh run view <RUN_ID> --log
```

---

## Quick Commands Reference

### Correct gh workflow commands:

| Command | What it does |
|---------|-------------|
| `gh workflow list` | List all workflows |
| `gh workflow run <name>` | Trigger a workflow |
| `gh workflow view <name>` | View workflow details |
| `gh workflow enable <name>` | Enable a workflow |
| `gh workflow disable <name>` | Disable a workflow |

### Common mistakes:

| ❌ Wrong | ✅ Correct |
|---------|-----------|
| `gh workflow test.yml` | `gh workflow run test.yml` |
| `gh run view --log` | `gh run view <RUN_ID> --log` |
| `gh workflow run` (no name) | `gh workflow run test.yml` |

---

## Complete Testing Workflow

```bash
# Step 1: Merge to main (choose one option above)
git checkout main
git merge copilot-worktree-2026-01-29T03-35-53
git push origin main

# Step 2: Wait for GitHub to process
echo "Waiting 30 seconds for GitHub..."
sleep 30

# Step 3: List available workflows
gh workflow list

# Step 4: Run all security tests
echo "Running security tests..."
gh workflow run test-set-output-vuln.yml
gh workflow run demo-add-mask-injection.yml
gh workflow run test-base-repo-secrets.yml

# Step 5: Wait for workflows to start
echo "Waiting for workflows to start..."
sleep 15

# Step 6: Check status
echo "Checking workflow runs..."
gh run list --limit 10

# Step 7: View logs for latest runs
echo "To view logs, run:"
echo "gh run view <RUN_ID> --log"
echo ""
echo "Get RUN_ID from the list above"
```

---

## Alternative: Test on Current Branch

If you want to test without merging to main, you can manually trigger from the GitHub UI:

1. Go to: https://github.com/schneidergithub/toolkit/actions
2. Select the workflow from the left sidebar
3. Click "Run workflow" button
4. Select branch: `copilot-worktree-2026-01-29T03-35-53`
5. Click "Run workflow"

---

## Verification

After merging to main, verify everything works:

```bash
# Should list your new workflows
gh workflow list | grep -E "(test|demo|security)"

# Should show:
# Demo add-mask Injection                    active  228221626
# Test Base Repository Secret Access         active  <ID>
# Test set-output Vulnerability              active  <ID>  
# security-tests                             active  <ID>

# Run a test
gh workflow run test-set-output-vuln.yml

# Verify it's queued
gh run list --workflow=test-set-output-vuln.yml --limit 1

# Watch it run
gh run watch
```

---

## Summary

✅ **Fix 1:** Use `gh workflow run` not `gh workflow`  
✅ **Fix 2:** Merge branch to `main` so workflows are available  
✅ **Then:** Run tests with `gh workflow run <name>`  
✅ **View:** Use `gh run view <RUN_ID> --log`

## Next: Merge to Main

Choose your preferred method:
- **Safe:** Create PR and review → `gh pr create`
- **Fast:** Direct merge → `git merge copilot-worktree-2026-01-29T03-35-53`
