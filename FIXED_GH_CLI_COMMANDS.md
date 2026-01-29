# ✅ Fixed: GitHub CLI Commands

## The Problem

You were getting this error:
```
X No default remote repository has been set.
failed to determine base repo: please run `gh repo set-default` to select a default remote repository.
```

## The Solution

Set the default repository first:

```bash
# Navigate to repository
cd /Users/aaronschneider/projects/toolkit.worktrees/copilot-worktree-2026-01-29T03-35-53

# Set default repository
gh repo set-default

# Select: schneidergithub/toolkit (your fork)
# Result: ✓ Set schneidergithub/toolkit as the default repository
```

---

## Now Your Commands Will Work

### ✅ Working Commands:

```bash
# List workflows
gh workflow list

# Run workflow
gh workflow run test-set-output-vuln.yml

# List runs
gh run list --limit 10

# Watch run
gh run watch

# View run logs
gh run view <RUN_ID> --log
```

---

## Alternative: Always Specify Repository

If you don't want to set a default, use `--repo` flag:

```bash
gh workflow run test-set-output-vuln.yml --repo schneidergithub/toolkit
gh run list --repo schneidergithub/toolkit
gh run view <RUN_ID> --log --repo schneidergithub/toolkit
```

---

## Quick Test Now

```bash
# 1. Verify setup
gh repo view
# Should show: schneidergithub/toolkit

# 2. List available security test workflows
ls -1 .github/workflows/ | grep -E "(test|demo|security)"
# Shows:
# - demo-add-mask-injection.yml
# - security-tests.yml
# - test-base-repo-secrets.yml
# - test-set-output-vuln.yml

# 3. Run a test workflow
gh workflow run test-set-output-vuln.yml

# 4. Check status (wait a few seconds first)
gh run list --workflow=test-set-output-vuln.yml --limit 1

# 5. View logs (replace <RUN_ID> with actual ID from step 4)
gh run view <RUN_ID> --log
```

---

## Complete Testing Sequence

```bash
# Setup (one time)
gh repo set-default  # Select your fork

# Run all security tests
gh workflow run test-set-output-vuln.yml
gh workflow run demo-add-mask-injection.yml  
gh workflow run test-base-repo-secrets.yml

# Wait 10-15 seconds for workflows to start
sleep 15

# Check all recent runs
gh run list --limit 10

# View logs for each (get RUN_ID from list above)
gh run view <RUN_ID_1> --log | less
gh run view <RUN_ID_2> --log | less  
gh run view <RUN_ID_3> --log | less

# Search for security issues
gh run view <RUN_ID> --log | grep -i "vulnerable\|exposed\|security"
```

---

## Troubleshooting

### Still getting "no default repo" error?

```bash
# Check current directory
pwd
# Should be: /Users/aaronschneider/projects/toolkit.worktrees/copilot-worktree-2026-01-29T03-35-53

# Check git remotes
git remote -v
# Should show both origin (your fork) and upstream

# Re-set default
gh repo set-default --force
```

### Want to switch between repos?

```bash
# View current default
gh repo view

# Change default
gh repo set-default
# Select different repo from list

# Or just use --repo flag
gh workflow run test.yml --repo actions/toolkit      # upstream
gh workflow run test.yml --repo schneidergithub/toolkit  # your fork
```

---

## Summary

✅ **Fixed:** Set default repository with `gh repo set-default`  
✅ **Now working:** All `gh` commands will use your fork  
✅ **Alternative:** Use `--repo schneidergithub/toolkit` flag  
✅ **Ready to test:** Run security test workflows

## Next Steps

1. ✅ Default repo is set
2. ✅ Run security tests:
   ```bash
   gh workflow run test-set-output-vuln.yml
   gh workflow run demo-add-mask-injection.yml
   gh workflow run test-base-repo-secrets.yml
   ```
3. ✅ Monitor results:
   ```bash
   gh run list --limit 10
   gh run view <RUN_ID> --log
   ```
4. ✅ Read documentation:
   - `docs/QUICK_SETUP_GUIDE.md` - Complete setup instructions
   - `docs/SET_OUTPUT_VULNERABILITY_TESTING.md` - set-output tests
   - `docs/ADD_MASK_INJECTION_EXPLAINED.md` - add-mask injection
   - `docs/TESTING_BASE_REPO_SECRETS.md` - Secret access tests
   - `SECURITY_AUDIT_UPSTREAM.md` - Upstream analysis
   - `GIT_HISTORY_SECURITY_AUDIT.md` - Git history audit
